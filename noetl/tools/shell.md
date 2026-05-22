# Shell Tool

`kind: shell` — run one or more shell programs via `/bin/sh -c` from a
playbook step. Deliberately conservative: no parent-env leakage,
per-command timeout, failure-aware aggregation.

**Source:** [`noetl/tools/shell/`](https://github.com/noetl/noetl/tree/main/noetl/tools/shell)
([`executor.py`](https://github.com/noetl/noetl/blob/main/noetl/tools/shell/executor.py))

## YAML surface

```yaml
- name: provision_ns
  kind: shell
  cmds:
    - |
      kubectl get namespace noetl >/dev/null 2>&1 || \
      kubectl create namespace noetl
    - |
      helm upgrade --install nats nats-io/nats \
        --namespace noetl \
        --set jetstream.enabled=true
  env:
    KUBECONFIG: "{{ workload.kubeconfig_path }}"
    HELM_EXPERIMENTAL_OCI: "1"
  timeout_seconds: 600
```

The canonical input is `cmds:` (list of program strings). For
convenience, two aliases are accepted:

- `cmd:` — a single string. Wrapped as a one-element list.
- `command:` — same as `cmd:`.
- `cmds:` as a string (not a list) — wrapped as a one-element list.

Anything else → empty `cmds` and a structured error.

## Executor signature

```python
def execute_shell_task(
    task_config: dict,
    context: dict,
    jinja_env,
    args: dict | None = None,
) -> dict[str, Any]: ...
```

Synchronous only — shell-outs block by nature.

## What it does

For each program in `cmds`:

1. **Jinja-render** the string against `context` (only if it contains
   `{{` or `{%`). Render failures log a warning and pass the original
   string through — let the shell surface the error itself rather
   than failing the whole step on a template typo.
2. **Build a clean env** via
   [`_build_env`](https://github.com/noetl/noetl/blob/main/noetl/tools/shell/executor.py#L70)
   (see [Env hygiene](#env-hygiene) below).
3. **Execute** with `subprocess.run([/bin/sh, -c, program],
   timeout=timeout_seconds, env=env, capture_output=True, text=True)`.
4. **Aggregate**: capture stdout/stderr/duration. If `returncode != 0`,
   stop the loop, mark the result `status: error`, and surface the
   failing command's outputs.

## Env hygiene

The shell tool **does not inherit the worker pod's parent
environment**. By default the subprocess only sees:

| Var | Source |
|---|---|
| `PATH` | `os.environ["PATH"]` or a known-safe default (`/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin`). |
| `KUBERNETES_SERVICE_HOST` / `KUBERNETES_SERVICE_PORT` | If present in the worker's env (non-secret, in-cluster API discovery). |
| Each `task_config["env"][k]` | After Jinja rendering; coerced to string. |

This was a deliberate choice: defaulting to inherit would leak
NATS credentials, Postgres URLs, and other secrets from the worker's
environment into every shell-out. Agents that need specific env vars
pass them through explicitly under `env:`.

## Timeout

```yaml
timeout_seconds: 600     # default 600s (10 min) per command
```

Applied per command. If a command exceeds the timeout, `subprocess`
raises `TimeoutExpired`; the executor stops the loop and returns
`status: error` with `error: "timeout after Ns: <cmd preview>"`.

Lifecycle deploys that legitimately need more time should set this
explicitly — a worker pinned indefinitely is worse than a known
upper bound.

## Result shape

```python
{
    "status": "ok" | "error",
    "data": {
        "returncode": 0,                  # last command's returncode
        "stdout": "...",                  # concatenated across commands
        "stderr": "...",
        "commands": [
            {"cmd_preview": "kubectl get namespace ...",   # first line
             "returncode": 0,
             "stdout": "...",
             "stderr": "...",
             "duration_ms": 87}
        ],
        "duration_ms": 312,               # total elapsed
    },
    "text": "shell: 2 commands ok (312ms)",   # GUI run-dialog summary
    "error": None,                            # set only when status=error
}
```

`data.commands` gives the per-command breakdown so the GUI can show
which command failed; `data.stdout` / `data.stderr` are the
concatenated tails for the common "just show me the log" case.

## Failure-aware aggregation

When a command exits non-zero:

1. The loop **stops** — remaining commands are not executed.
2. `status: "error"`.
3. `data.commands` shows the executed prefix up to and including the
   failed command.
4. `error: "command N exited <code>: <preview>"`.
5. `data.returncode` is the failing command's returncode.

Same shape as `kind: python` produces on uncaught exceptions.

## Tier classification (claude-code policy)

The shell tool is intentionally narrow. **Don't reach for it when a
real tool exists.** Specifically:

- **For SQL**, use [`kind: postgres`](postgres). The Postgres tool
  has pooling, structured row results, retry-aware error codes.
- **For HTTP**, use [`kind: http`](http). The HTTP tool has auth
  scheme handling, structured response parsing, retry policies.
- **For Python logic**, use [`kind: python`](python). It's safer than
  `python -c "..."` shell-out and supports pluggable deps.
- **For Kubernetes / Helm / cloud CLI**, the shell tool is the right
  call — there's no equivalent native tool.

## Configuration

| Env var | Default | Effect |
|---|---|---|
| `NOETL_SHELL_DEFAULT_TIMEOUT_SECONDS` | `600` | Default `timeout_seconds`. |
| Worker pod `PATH` | varies | Inherited into the subprocess (the one parent-env value that's intentionally passed through). |

## Error taxonomy

| Failure | `status` | `error` contents |
|---|---|---|
| Empty / missing `cmds` | `"error"` | `"shell tool requires task_config['cmds'] to be a non-empty list..."`. |
| Command exited non-zero | `"error"` | `"command <N> exited <code>: <preview>"`. |
| Timeout | `"error"` | `"timeout after Ns: <preview>"`. |
| `subprocess` raised an unexpected exception | `"error"` | `"shell exec failed: <ExceptionClass>: <msg>"`. |

## Related

- [Tools](tools) — dispatch contract
- [Python](python) — when shelling out to `python -c "..."` would be
  better as a real Python step
- [Postgres](postgres) — when shelling out to `psql ...` would be
  better as a real Postgres step
- [HTTP](http) — when shelling out to `curl ...` would be better as a
  real HTTP step
