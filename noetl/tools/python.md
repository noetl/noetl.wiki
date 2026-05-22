# Python Tool

`kind: python` — execute Python code from a playbook step. The
canonical extension point for arbitrary logic. Supports inline code,
base64 transport, external scripts, **hot-pluggable per-tenant
dependencies** (sys_path / pre-built venv / pip-installed packages),
and credential injection as env vars.

**Source:** [`noetl/tools/python/`](https://github.com/noetl/noetl/tree/main/noetl/tools/python)
([`executor.py`](https://github.com/noetl/noetl/blob/main/noetl/tools/python/executor.py))

## YAML surface

### Inline code

```yaml
- name: prep_ligand
  kind: python
  code: |
    from rdkit import Chem
    mol = Chem.MolFromSmiles(args.smiles)
    return {"canonical_smiles": Chem.MolToSmiles(mol)}
  args:
    smiles: "{{ workload.smiles }}"
  deps:
    packages:
      glut-probe-design: ["rdkit==2024.3.1"]
```

### Base64 code

```yaml
- name: prep_ligand
  kind: python
  code_b64: "<base64-encoded source>"
  args: { smiles: "{{ workload.smiles }}" }
```

Useful when shipping playbooks through transports that mangle YAML
multiline strings.

### External script

```yaml
- name: prep_ligand
  kind: python
  script:
    source:
      type: gcs
      bucket: my-playbook-scripts
      path: ligand_prep/main.py
  args: { smiles: "{{ workload.smiles }}" }
```

[`noetl.core.script.resolve_script`](https://github.com/noetl/noetl/blob/main/noetl/core/script/__init__.py)
handles the resolution. Supported `source.type`: `gcs`, `s3`, `inline`,
filesystem path, …

## Executor signature

```python
async def execute_python_task_async(
    task_config: dict[str, Any],
    context: dict[str, Any],
    jinja_env: Environment,
    args: dict[str, Any] | None = None,
    log_event_callback: Optional[Callable] = None,
) -> dict[str, Any]: ...

def execute_python_task(task_config, context, jinja_env, args, log_event_callback=None) -> dict:
    """Synchronous wrapper around the async path."""
```

Both signatures exist; workers run the async path.

## Hot-pluggable dependencies — `deps`

`task_config["deps"]` is the load-bearing feature for multi-tenant
chemistry / data-science workloads. It lets a playbook declare its
runtime imports without baking them into the worker image. Resolved
by [`_resolve_deps`](https://github.com/noetl/noetl/blob/main/noetl/tools/python/executor.py#L71)
before the code runs.

Three sub-keys, processed in order:

### 1. `sys_path` — direct injection

```yaml
deps:
  sys_path:
    - /opt/shared/python-libs
    - /mnt/data/code
```

Each existing directory is prepended to `sys.path`. Missing
directories log a warning and are skipped.

### 2. `venv_path` — use a pre-built venv

```yaml
deps:
  venv_path: /opt/noetl/tenant-venvs/glut-probe-design
```

Locates the venv's `site-packages` (handles both Unix and Windows
layouts) and prepends it to `sys.path`. Missing path raises a fatal
`RuntimeError` — the playbook can't degrade gracefully when its venv
is gone.

### 3. `packages` — per-tenant pip-installed venv

```yaml
deps:
  packages:
    glut-probe-design:
      - "rdkit==2024.3.1"
      - "openmm>=8.0"
      - "vina"
```

Each `<tenant_key>: [pip-spec, ...]` entry:

1. Resolves `<NOETL_TENANT_ENVS_DIR>/<tenant_key>` (default
   `/opt/noetl/tenant-envs/<tenant_key>`).
2. Creates the venv if it doesn't exist (`python -m venv` with pip).
3. Runs `pip install --quiet <specs...>` (skips packages already at
   the requested version).
4. Injects the resulting `site-packages` into `sys.path` for the
   running process.

Subsequent runs of the same tenant key reuse the cached venv — the
first invocation is slow (cold install), then it's free.

### Skip flag

`NOETL_SKIP_DEPS_RESOLUTION=true` short-circuits the entire deps
resolution. Used in CI test runs that don't have outbound network
access for pip.

### `NOETL_TENANT_ENVS_DIR`

| Env var | Default | Effect |
|---|---|---|
| `NOETL_TENANT_ENVS_DIR` | `/opt/noetl/tenant-envs` | Root directory under which tenant venvs are cached. Worker pods should mount a persistent volume here. |
| `NOETL_SKIP_DEPS_RESOLUTION` | unset | Set to `true` to disable all `deps` resolution (CI / restricted networks). |

## Auth — credentials as env vars

Unlike HTTP and Postgres tools that bind credentials to specific
schemes, the Python tool injects credentials into the **process
environment** so user code can read them via `os.environ`.

```yaml
- name: upload_to_gcs
  kind: python
  auth: gcs_service_account
  code: |
    from google.cloud import storage
    client = storage.Client.from_service_account_info(
        json.loads(os.environ["GCS_SERVICE_ACCOUNT_JSON"])
    )
    ...
```

[`_inject_auth_credentials`](https://github.com/noetl/noetl/blob/main/noetl/tools/python/executor.py)
resolves the credential and sets the appropriate env vars per
provider. Original env values are saved and restored after the step
runs so concurrent steps don't see leaked credentials.

## Argument passing

`task_config["args"]` and the per-call `task_with` dict are merged
(per-call wins) and exposed to user code as `args`:

```python
# in user code
def main(args):
    print(args.smiles)         # works via DotDict-like wrapper
    return {"length": len(args.smiles)}
```

The wrapper allows attribute access (`args.smiles`), dict access
(`args["smiles"]`), and missing-key safety (`args.missing` returns
`None`, doesn't raise).

If user code defines a `def main(args)` (or `async def main(args)`)
function, it's called with the resolved args. Otherwise, the module
body runs and its locals (excluding underscore-prefixed names) become
the result.

## Return value

User code's return is wrapped in the standard envelope:

```python
{
    "status": "ok",
    "data": {
        "result": <user-return-value>,
        "stdout": "...",       # captured stdout
        "stderr": "...",       # captured stderr
        "duration_ms": 87,
    },
    "text": "python: <task_name> ok (87ms)",
}
```

Large `result` values should be streamed to the [storage](storage)
tier via `extract_to:` rather than ride the event stream inline.

## Error taxonomy

| Failure | `status` | `error` contents |
|---|---|---|
| `_resolve_deps` failure (missing venv path, pip install error) | `"error"` | `"PYTHON.DEPS: ..."` — fatal before code runs. |
| Syntax error / compile error | `"error"` | `"SyntaxError: ..."` with line/col. |
| Runtime exception inside user code | `"error"` | `"<ExceptionClass>: <msg>"` with truncated traceback. `data.stderr` still populated. |
| `main(args)` raised | same as above | The exception bubbles through the wrapper. |
| Empty `code` / unresolved `script` | `"error"` | `"Empty code provided."` or script-resolver error. |

## Configuration

| Env var | Default | Effect |
|---|---|---|
| `NOETL_TENANT_ENVS_DIR` | `/opt/noetl/tenant-envs` | Per-tenant venv root. |
| `NOETL_SKIP_DEPS_RESOLUTION` | unset | Disable `deps` resolution entirely. |
| `NOETL_PYTHON_TIMEOUT_SECONDS` | none | Optional wall-clock cap on code execution. |

## Operations

### "A tenant's packages need updating"

Bump the version in the playbook's `deps.packages`:

```yaml
deps:
  packages:
    glut-probe-design: ["rdkit==2024.9.5"]   # bumped from 2024.3.1
```

Next run, `_resolve_deps` invokes `pip install --quiet` against the
existing venv. Pip handles the upgrade in-place. To force a clean
venv, delete `<NOETL_TENANT_ENVS_DIR>/<tenant_key>` and let the next
run recreate it.

### "Tenant venvs are eating disk"

The venvs live at `<NOETL_TENANT_ENVS_DIR>/<tenant_key>`. Safe to
delete any unused tenant's directory — the next playbook run for that
tenant will rebuild it.

### "I need to debug what's on sys.path inside user code"

```python
import sys
print(sys.path)
```

Then look at `data.stdout` in the step result. The DEPS log lines at
DEBUG level (`PYTHON.DEPS: injected sys_path ...` etc.) also show
exactly what was added.

## Related

- [Tools](tools) — dispatch contract
- [Catalog](catalog) — `auth:` references resolve through the catalog's
  credential entries
- [Storage](storage) — `extract_to:` for spilling large `result`
  values out of the event stream
- [Retry](retry) — `error` shape works with `when:` policies (e.g.,
  match on `error` exception class name)
- glut-probe-design — the pilot tenant that drove the
  pluggable-deps feature; its
  [`kadyapam/ligand-prep-worker-local-deps`](https://github.com/kadyapam/glut-probe-design/tree/main)
  branch is the canonical integration test for the `deps` mechanism
