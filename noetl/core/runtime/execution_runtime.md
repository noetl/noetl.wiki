# Runtime Execution Dispatch

`execute_task` — the **single tool dispatcher** every step runs
through. Resolves the declared `kind:` to the matching tool
executor, wraps the context for attribute-style access, and handles
the async/sync transitions between the synchronous step driver and
async tool calls (HTTP, Postgres, MCP, NATS).

**Source:** [`noetl/core/runtime/execution.py`](https://github.com/noetl/noetl/blob/main/noetl/core/runtime/execution.py)

## Entry point

```python
from noetl.core.runtime import execute_task

result = execute_task(
    task_config,        # the step's tool/kind config (already DSL-resolved)
    task_name,          # the step name (used in logging / event meta)
    context,            # merged execution context
    jinja_env,          # Jinja2 environment with NoETL filters
    args=None,          # per-call args (the with: block)
    event_callback=None,
)
```

Synchronous. Internal async tool calls (`execute_http_task`,
`execute_workbook_task`) are bridged via `asyncio.run` /
`run_until_complete` / a one-shot `ThreadPoolExecutor` depending on
whether a loop is already running.

`execute_task_resolved` is a backwards-compatible alias —
identical signature, identical behavior.

## `ResultWrapper`

```python
class ResultWrapper(dict):
    def __getattr__(self, name): ...   # supports {{ step.data }} access
    def __setattr__(self, name, value): ...
```

Step results flow through the context as dicts; the wrapper makes
them accessible both as `step["data"]` and `step.data` in Jinja
templates. The [DSL render fast-path](render#type-preserving-lookups)
relies on this — `{{ load.data.rows }}` walks attribute chains on
the wrapper without stringifying.

[`_wrap_context_results(context)`](https://github.com/noetl/noetl/blob/main/noetl/core/runtime/execution.py#L56)
iterates the context and wraps every dict value that looks like a
step result. Reserved keys (`workload`, `execution_id`, `job_id`,
`job`, `env`) pass through unwrapped.

## Tool-type resolution

[`_resolve_task_type(task_config) -> (normalized, raw)`](https://github.com/noetl/noetl/blob/main/noetl/core/runtime/execution.py#L17)

```python
raw_type = task_config["tool"]            # required string
normalized = raw_type.strip().lower()     # for dispatch comparison
task_config["tool"] = raw_type            # preserved for downstream
```

The dispatch keys off the lowercase form (`"http"`, `"python"`,
`"postgres"`, …) while preserving the raw value for tools that
care about the original case. Missing or empty `tool` raises
`ValueError("Task configuration must include a 'tool' field")`.

## Dispatch table

The `if/elif` chain inside `execute_task` covers every registered
kind. Imports are **inside the function** to avoid circular import
cycles between the runtime and the tool packages.

| `task_type` | Dispatched to | Notes |
|---|---|---|
| `http` | `execute_http_task` (async) | Wrapped in `_http_coro_with_cleanup` that closes shared httpx clients post-call. Pagination retry (`next_call` / `collect`) uses `execute_with_retry_async`. |
| `python` | `execute_python_task` | Sync. |
| `duckdb` | `execute_duckdb_task` | Sync. |
| `container` | `execute_container_task` | **Lazy import** — avoids loading the kubernetes client unless used. |
| `postgres` | `execute_postgres_task` | Sync wrapper around async. |
| `snowflake` | `execute_snowflake_task` | Sync. |
| `snowflake_transfer` | `execute_snowflake_transfer_action` | Sync. |
| `transfer` | `execute_transfer_action` | Sync; direction inferred from source/target types. |
| `secrets` | `execute_secrets_task(secret_manager=…)` | The `secret_manager` is pulled out of the context dict — workers inject it at task-prep time. |
| `playbook` | `execute_playbook_task` | Sub-playbook invocation. |
| `workbook` | `_execute_workbook_async(execute_workbook_task, …)` | Wraps the async workbook executor for sync callers via `loop.run_until_complete`. |
| unknown | `ValueError` | Lists the valid kinds in the message; explicitly notes `loop:` is server-side, not a tool kind. |

Tools not listed (`gcs`, `artifact`, `nats`, `mcp`, `agent`,
`shell`, `ducklake`) **don't** flow through this dispatcher today —
they're invoked through different paths (the DSL engine's executor
for `kind: shell`, the workbook layer for cataloged actions, etc.).
Folding them all under a single registered dispatcher is what the
[runtime](runtime) skeleton modules are positioning for.

## HTTP — the special case

HTTP is the only tool with **two retry surfaces**: the generic
[retry](retry) policy (`when: …` / `then: …`) and the pagination /
streaming variant (`next_call:`, `collect:`).

```python
retry_config = task_config.get('retry')
needs_worker_retry = False

if retry_config:
    if isinstance(retry_config, list):
        # any policy with next_call or collect → worker retry
        needs_worker_retry = any(
            'next_call' in p.get('then', {}) or 'collect' in p.get('then', {})
            for p in retry_config
        )
    elif isinstance(retry_config, dict):
        needs_worker_retry = 'on_success' in retry_config
```

When `needs_worker_retry` is true, the call goes through
`execute_with_retry_async(execute_http_task, ...)` so the retry
engine drives pagination loops. Otherwise it's a single
`await execute_http_task(...)`.

After the call, `close_shared_async_http_clients()` runs in a
`finally` — the dispatcher creates a fresh asyncio loop per HTTP
step (since it's sync-driving-async) and the per-loop httpx clients
must be torn down before the loop closes.

## Sync ↔ async bridge

The dispatcher is sync. HTTP and workbook executors are async. The
bridge pattern:

```python
try:
    asyncio.get_running_loop()
    # we're already inside a loop (notebook / test harness)
    import concurrent.futures
    with concurrent.futures.ThreadPoolExecutor(max_workers=1) as pool:
        return pool.submit(lambda: asyncio.run(coro())).result()
except RuntimeError:
    # no running loop — safe to spin one up
    return asyncio.run(coro())
```

This pattern surfaces in two places (HTTP and workbook). It exists
so the dispatcher works equally well from:

- A worker thread (no event loop running) → `asyncio.run` directly.
- A notebook / pytest-asyncio environment (loop already running) →
  spawn a thread and run a fresh loop inside it.

## Calling pattern from the DSL engine

The DSL engine's executor (`noetl/core/dsl/engine/executor/`) calls
`execute_task` once per scheduled step. The integration looks roughly
like:

```python
result = execute_task(
    task_config=step.tool_spec,
    task_name=step.name,
    context=merged_workload_and_prior_results,
    jinja_env=engine_jinja_env,
    args=step.with_args,
    event_callback=engine_event_emitter,
)
# step status emitted via the existing executor lifecycle
```

The `event_callback` (when set) lets the dispatcher emit
iterator / loop iteration events from inside tool execution back to
the DSL engine — used by `kind: iterator` (legacy) and by some
internal control-flow tools.

## Return shape

The same envelope every tool returns:

```python
{
    "status": "ok" | "error",
    "data": <tool-specific>,
    "text": str,           # human-readable summary
    "error": str | None,   # set when status == "error"
}
```

The dispatcher itself doesn't reshape — whatever the tool returned
is what `execute_task` returns.

## Error taxonomy

| Failure | Result |
|---|---|
| Missing `tool` field | `ValueError("Task configuration must include a 'tool' field")`. |
| Unknown tool kind | `ValueError("Unknown task tool '<raw>'. Available tools: …")`. |
| Tool executor raised | Bubbles up — the caller (DSL engine) catches and writes a `step.failed` event. |
| Async-bridge failure (loop already closed, etc.) | Bubbles up; usually indicates a test harness misconfiguration. |

Tool executors that handle their own errors (most of them) return
`{"status": "error", "error": "..."}` instead of raising — those
flow through the dispatcher transparently.

## Configuration

The dispatcher itself has no env vars; all configuration belongs
to the dispatched tools. Indirect knobs:

| Env var | Affects | Notes |
|---|---|---|
| `NOETL_WORKER_COMMAND_TIMEOUT_SECONDS` | All tools | Upper bound on per-step execution time; enforced by the worker, not the dispatcher. |
| Per-tool env vars | Individual tools | See each tool's wiki page. |

## Related

- [Tools](tools) — dispatch contract and the per-tool pages
- [Runtime](runtime) — package overview and the planned
  registry-based dispatch
- [Retry](retry) — wraps tool calls when `retry:` is set
- [DSL](dsl) — the engine that orchestrates step-by-step calls into
  `execute_task`
- [Workflow](workflow) — `kind: playbook` and `kind: workbook` are
  themselves dispatched here, then recurse into sub-execution
