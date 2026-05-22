# Tools — Dispatch Contract & Index

The `noetl.tools` package is the **plugin surface** playbook authors
write against. Each tool implements one or more `kind:` values in
playbook YAML (`kind: python`, `kind: postgres`, `kind: http`, …) and
all tools share a single executor calling convention.

**Source:** [`noetl/tools/`](https://github.com/noetl/noetl/tree/main/noetl/tools)
([`__init__.py`](https://github.com/noetl/noetl/blob/main/noetl/tools/__init__.py))

## Dispatch contract

Every tool executor accepts the same positional shape and returns the
same result dict shape. The dispatcher (`noetl.core.runtime.execution.execute_task`)
calls the matching executor based on `task_config["kind"]`.

```python
def execute_<tool>_task(
    task_config: dict[str, Any],
    context: dict[str, Any],
    jinja_env: Environment,
    task_with: dict[str, Any] | None = None,
    log_event_callback: Optional[Callable] = None,   # optional
) -> dict[str, Any]:
    """Synchronous executor."""

async def execute_<tool>_task_async(
    task_config: dict[str, Any],
    context: dict[str, Any],
    jinja_env: Environment,
    task_with: dict[str, Any] | None = None,
    log_event_callback: Optional[Callable] = None,
) -> dict[str, Any]:
    """Async counterpart (where supported)."""
```

| Argument | Purpose |
|---|---|
| `task_config` | The full step body from the playbook YAML — `kind`, `code` / `command` / `query`, `auth`, `deps`, `env`, etc. |
| `context` | Merged workload context (`workload.*` + previous step results bound under their names). Jinja-rendered against this. |
| `jinja_env` | Jinja2 environment with NoETL filters pre-installed. |
| `task_with` | Per-call `with:` block from the playbook (caller arguments). Merged with `task_config["args"]` per-tool. |
| `log_event_callback` | Optional callable for emitting structured events from inside the tool. |

## Return shape

Every executor returns the same envelope:

```python
{
    "status": "ok" | "error",
    "data": <tool-specific result>,
    "text": str,            # human-readable summary for the GUI run dialog
    "error": str | None,    # set when status="error"
}
```

`data` shape is tool-specific (e.g., `{"rows": [...], "rowcount": N}`
for Postgres, `{"status_code": int, "body": ...}` for HTTP). The
common envelope means a [retry](retry) policy or downstream
condition can inspect `error` and `data` uniformly.

## Registry

The `REGISTRY` dict and lazy-loaded `_EXECUTORS` map in
[`noetl/tools/__init__.py`](https://github.com/noetl/noetl/blob/main/noetl/tools/__init__.py)
declare the public dispatch surface. Modules are imported lazily on
first reference to avoid circular initialization — tool modules
import worker helpers, and workers import tool executors.

### Tool index

| Kind | Module | Page |
|---|---|---|
| `python` | [`noetl.tools.python`](https://github.com/noetl/noetl/tree/main/noetl/tools/python) | [Python](python) |
| `http` | [`noetl.tools.http`](https://github.com/noetl/noetl/tree/main/noetl/tools/http) | [HTTP](http) |
| `postgres` | [`noetl.tools.postgres`](https://github.com/noetl/noetl/tree/main/noetl/tools/postgres) | [Postgres](postgres) |
| `shell` | [`noetl.tools.shell`](https://github.com/noetl/noetl/tree/main/noetl/tools/shell) | [Shell](shell) |
| `duckdb` | [`noetl.tools.duckdb`](https://github.com/noetl/noetl/tree/main/noetl/tools/duckdb) | [DuckDB](duckdb) |
| `ducklake` | [`noetl.tools.ducklake`](https://github.com/noetl/noetl/tree/main/noetl/tools/ducklake) | [DuckLake](ducklake) |
| `snowflake` | [`noetl.tools.snowflake`](https://github.com/noetl/noetl/tree/main/noetl/tools/snowflake) | [Snowflake](snowflake) |
| `snowflake_transfer` | `noetl.tools.transfer.snowflake_transfer` | [Snowflake](snowflake) |
| `transfer` | [`noetl.tools.transfer`](https://github.com/noetl/noetl/tree/main/noetl/tools/transfer) | [Transfer](transfer) |
| `container` | [`noetl.tools.container`](https://github.com/noetl/noetl/tree/main/noetl/tools/container) | [Container](container) |
| `gcs` | [`noetl.tools.gcs`](https://github.com/noetl/noetl/tree/main/noetl/tools/gcs) | [GCS](gcs) |
| `artifact` | [`noetl.tools.artifact`](https://github.com/noetl/noetl/tree/main/noetl/tools/artifact) | [Artifact](artifact) |
| `nats` | [`noetl.tools.nats`](https://github.com/noetl/noetl/tree/main/noetl/tools/nats) | [NATS](nats) |
| `agent` | [`noetl.tools.agent`](https://github.com/noetl/noetl/tree/main/noetl/tools/agent) | [Agent](agent) |
| `mcp` | [`noetl.tools.mcp`](https://github.com/noetl/noetl/tree/main/noetl/tools/mcp) | [MCP](mcp) |
| `script` | [`noetl.tools.script`](https://github.com/noetl/noetl/tree/main/noetl/tools/script) | — |
| `ibkr` | [`noetl.tools.ibkr`](https://github.com/noetl/noetl/tree/main/noetl/tools/ibkr) | — |
| `ollama_bridge` | [`noetl.tools.ollama_bridge`](https://github.com/noetl/noetl/tree/main/noetl/tools/ollama_bridge) | — |

Pages marked "—" don't have dedicated wiki entries yet — they're
covered well by their inline docstrings until a doc round prioritizes
them.

## Auth and credentials

All tools resolve credentials through the same chain:

1. `task_config["auth"]` — the playbook declares which credential keys
   it needs.
2. The worker's [auth resolver](https://github.com/noetl/noetl/blob/main/noetl/worker/auth_resolver.py)
   looks them up in the keychain (`noetl.keychain` table).
3. Resolved values land in either `context["auth"]` (passed to
   templates) or process env vars (where the tool needs them as env
   — see the Python tool's `_inject_auth_credentials` helper).

Per-provider details live in
[`noetl.core.auth`](https://github.com/noetl/noetl/tree/main/noetl/core/auth)
— a future doc round will give that its own page.

## Adding a new tool

1. Create `noetl/tools/<name>/` with:
   - `__init__.py` — re-exports `execute_<name>_task` (and optionally
     `_async`).
   - `executor.py` — implements the contract above.
2. Register the module and the executor in
   [`noetl/tools/__init__.py`](https://github.com/noetl/noetl/blob/main/noetl/tools/__init__.py)
   (`_MODULES` and `_EXECUTORS`).
3. Add the `kind` to the dispatcher's known kinds in
   [`noetl.core.runtime.execution.execute_task`](https://github.com/noetl/noetl/blob/main/noetl/core/runtime/execution.py).
4. Add tests under `tests/tools/test_<name>_tool*.py` exercising both
   the happy path and the structured-error path.
5. (Optional) Add a wiki page under `noetl/tools/<name>.md` covering
   the YAML surface, auth contract, env vars, error taxonomy, and any
   non-obvious gotchas.

### Tool shape conventions

- **Coerce inputs forgivingly.** The shell tool accepts `cmds`, `cmd`,
  or `command`; the Python tool accepts `code`, `code_b64`,
  `code_base64`, or `script`. Decode base64 transparently.
- **Render with Jinja late and locally.** Each tool renders its own
  strings against `context` rather than relying on a pre-rendered
  blob — keeps the rendering layer simple.
- **Return structured errors, don't raise.** A `RuntimeError` inside a
  tool becomes `{"status": "error", "error": str(exc), ...}` so retry
  policies and the projector get a uniform shape.
- **Don't leak the worker pod's env.** The shell tool only forwards
  variables explicitly under `env:` (plus `PATH` and Kubernetes
  service vars). Other tools should follow the same discipline.

## Related

- [Retry](retry) — wraps any tool executor; uses the structured
  `error` / `data` shape to evaluate `when` policies
- [Storage](storage) — large tool results land in the result store
  and the event carries a `payload_ref`
- [Catalog](catalog) — playbook YAML that references `kind:` values
  validates against this registry at register time
- [Frames](frames) — frame-shaped cursor workers run tool executors
  for each row in a window
