# Container Tool

`kind: container` — execute a shell script inside an external
container by submitting a **Kubernetes Job**. Bridges NoETL
playbooks to anything that needs to run in a different image (a GPU
job, a specific Python version, a binary you can't install on the
worker). The Job runs to completion; the executor waits and harvests
the result.

**Source:** [`noetl/tools/container/`](https://github.com/noetl/noetl/tree/main/noetl/tools/container)
([`executor.py`](https://github.com/noetl/noetl/blob/main/noetl/tools/container/executor.py),
[`job.py`](https://github.com/noetl/noetl/blob/main/noetl/tools/container/job.py),
[`configmap.py`](https://github.com/noetl/noetl/blob/main/noetl/tools/container/configmap.py),
[`loader.py`](https://github.com/noetl/noetl/blob/main/noetl/tools/container/loader.py))

## YAML surface

```yaml
- name: run_gnina_docking
  kind: container
  runtime:
    image: gnina/gnina:cuda11
    image_pull_policy: IfNotPresent
    namespace: noetl
    service_account: chemistry-worker
    resources:
      requests:
        nvidia.com/gpu: "1"
        cpu: "2"
        memory: "8Gi"
      limits:
        nvidia.com/gpu: "1"
    node_selector:
      cloud.google.com/gke-accelerator: nvidia-tesla-t4
    env:
      LIGAND_PATH: "/workspace/inputs/{{ workload.ligand_file }}"
      RECEPTOR_PATH: "/workspace/inputs/{{ workload.receptor_file }}"
    timeout_seconds: 1800
  script:
    source:
      type: inline
      content: |
        #!/bin/bash
        gnina --ligand "$LIGAND_PATH" --receptor "$RECEPTOR_PATH" \
              --out /workspace/out/poses.sdf
        cat /workspace/out/poses.sdf
  args:
    ligand_file: "{{ workload.ligand_file }}"
```

## Executor signature

```python
def execute_container_task(
    task_config: dict[str, Any],
    context: dict[str, Any],
    jinja_env: Environment,
    task_with: dict[str, Any],
    log_event_callback: Optional[Callable] = None,
) -> dict[str, Any]: ...
```

The `kubernetes` Python client is an **optional dependency** — the
package's `__init__.py` lazy-imports the real executor so workers
without the K8s client can still load `noetl.tools` without errors.
Container tasks fail at execution time, not import time.

## Stages

1. **Render** —
   [`_render_value` / `_render_dict`](https://github.com/noetl/noetl/blob/main/noetl/tools/container/executor.py)
   walk `task_config["runtime"]` and `task_config["script"]`,
   running every string through `render_template` against the merged
   context.
2. **Resolve script** —
   [`resolve_script(script_cfg, ...)`](https://github.com/noetl/noetl/blob/main/noetl/core/script/__init__.py)
   produces the actual shell script body. Sources: `inline`,
   filesystem path, GCS, etc. (same resolver the [Python](python)
   tool uses for external scripts).
3. **Build ConfigMap** —
   [`configmap.py`](https://github.com/noetl/noetl/blob/main/noetl/tools/container/configmap.py)
   creates a Kubernetes ConfigMap holding the rendered
   `script.sh` (key `SCRIPT_FILENAME`). The Job mounts it at
   `/workspace`.
4. **Build Job spec** —
   [`job.py`](https://github.com/noetl/noetl/blob/main/noetl/tools/container/job.py)
   constructs the Kubernetes Job manifest from the rendered
   `runtime` block: image, command (`["/bin/bash", "/workspace/script.sh"]`),
   env vars, resources, node selector, service account, secrets,
   volumes.
5. **Submit + wait** — submit the Job via the K8s API; poll status
   every `POLL_INTERVAL_SECONDS=2` until the Job completes or
   `timeout_seconds` elapses.
6. **Harvest** — read the Pod's stdout / stderr; parse the result.
7. **Cleanup** — delete the Job and the ConfigMap (controlled by
   `runtime.keep_resources_on_success` / `_on_failure`).

## `runtime` block

| Field | Notes |
|---|---|
| `image` | Container image (required). |
| `image_pull_policy` | Default `IfNotPresent`. |
| `namespace` | Default `noetl` (or the value of `NOETL_CONTAINER_NAMESPACE`). |
| `service_account` | Workload Identity / RBAC binding. |
| `resources.requests` / `.limits` | K8s resource block — supports `nvidia.com/gpu`, `cpu`, `memory`, `ephemeral-storage`, etc. |
| `node_selector` | K8s node selector for scheduling (e.g., GPU node pools). |
| `tolerations` | K8s tolerations. |
| `env` | Dict of env vars to set on the container (rendered per value). |
| `secrets` | Mount K8s secrets into the container env. |
| `volumes` | Extra volumes / mounts beyond the script ConfigMap. |
| `timeout_seconds` | Wall-clock cap (default `DEFAULT_TIMEOUT_SECONDS=900`). |
| `keep_resources_on_success` / `keep_resources_on_failure` | Cleanup overrides for debugging. |

## `script` block

`script:` is the same shape the [Python](python) tool uses for
external scripts. Most common: `script.source.type: inline` with the
shell body in `script.source.content`. Other sources include:

```yaml
script:
  source:
    type: gcs
    bucket: my-playbook-scripts
    path: dock/run_gnina.sh
```

The resolver reads the script content into a string; `loader.py`
writes it to the ConfigMap that the Job mounts at
`/workspace/script.sh`.

## Cluster discovery

`kubernetes.config.load_incluster_config()` is tried first
(workers running inside the cluster). Falls back to
`load_kube_config()` (reading `~/.kube/config`) when not in-cluster
— useful for local dev against a kind cluster.

## Result shape

```python
{
    "status": "ok",                # or "error"
    "data": {
        "job_name": "noetl-container-<uuid>",
        "namespace": "noetl",
        "stdout": "...",            # Pod stdout (captured)
        "stderr": "...",            # Pod stderr
        "exit_code": 0,
        "duration_ms": 432000,
        "phase": "Succeeded",       # K8s Pod phase
    },
    "text": "container: <image> Succeeded (exit 0) 432s",
}
```

If the Pod produced JSON on stdout, the executor parses it and binds
it to `data.parsed_stdout` for easier downstream chaining.

## Error taxonomy

| Failure | `status` | `error` |
|---|---|---|
| K8s client not installed | `"error"` | `"kubernetes Python client is required for kind: container"`. |
| Cluster unreachable | `"error"` | Surfaced from `kubernetes.client.ApiException`. |
| Image pull / RBAC failure | `"error"` | `ContainerExecutionError("Pod failed: <reason>")` after K8s emits the Pod event. |
| Timeout exceeded | `"error"` | `ContainerExecutionError("timeout after Ns: Job=...")`. Job is killed and cleaned up. |
| Non-zero exit code | `"error"` | `ContainerExecutionError("Container exited <code>")` — stdout/stderr still captured. |

## Configuration

| Env var | Default | Effect |
|---|---|---|
| `NOETL_CONTAINER_NAMESPACE` | `noetl` | Default namespace when `runtime.namespace` is unset. |
| `NOETL_CONTAINER_DEFAULT_TIMEOUT_SECONDS` | `900` | Default `timeout_seconds`. |
| `NOETL_CONTAINER_POLL_INTERVAL_SECONDS` | `2` | Status poll interval (lower bound). |
| `KUBECONFIG` | unset (in-cluster) | Standard kubeconfig path for out-of-cluster execution. |

## Operations

### "The Pod is stuck Pending"

Check K8s scheduling:

```bash
kubectl describe pod -n noetl <pod-name>
```

Common causes: missing GPU node pool / insufficient quota / node
selector matches no nodes / image pull credentials missing. The
container executor logs the Pod's `events` on timeout so the failure
message contains the K8s reason.

### "I need to debug a failed run without losing the Job"

```yaml
runtime:
  keep_resources_on_failure: true
```

Job + ConfigMap stay around for `kubectl logs` and `kubectl describe`
inspection. The next run reuses fresh names so this doesn't conflict.

## Related

- [Tools](tools) — dispatch contract
- [Python](python) — when the work can run inline on the worker
  (cheaper, no K8s overhead, but inherits worker image dependencies)
- [Shell](shell) — when the work is local-shell-out (kubectl / helm
  / gcloud calls)
- [Frames](frames) — frame-shaped row-window claims pair naturally
  with container batches when each iteration runs a separate Job
- glut-probe-design — the pilot tenant that exercises this tool
  with GPU docking workloads
