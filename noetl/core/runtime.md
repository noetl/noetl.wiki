# Runtime

The `noetl.core.runtime` package is the **pure runtime engine** —
side-effect-free utilities that workers and the server share for
task dispatch, event reporting, retry, SQL parsing, topology, and
the placeholder execution-context skeleton. Pages further down the
hierarchy cover the load-bearing modules in depth; the smaller
skeletons are listed here for orientation.

**Source:** [`noetl/core/runtime/`](https://github.com/noetl/noetl/tree/main/noetl/core/runtime)
([`__init__.py`](https://github.com/noetl/noetl/blob/main/noetl/core/runtime/__init__.py))

## What's exported

```python
from noetl.core.runtime import (
    # SQL utilities
    sql_split,
    # Event reporting
    report_event, report_event_async,
    # Task execution dispatch
    execute_task, execute_task_resolved,
    # Retry / pagination engine
    execute_with_retry, execute_with_retry_async,
    # Execution context skeleton
    ExecutionContext,
)
```

The package is **side-effect free** by design — importing it must not
trigger DB connections, NATS clients, or any I/O. This lets the
server, workers, and tests share the runtime engine without
bootstrapping divergent state.

## Module map

| Module | Lines | Status | Page |
|---|---:|---|---|
| `execution.py` | ~310 | Load-bearing | [Execution](execution_runtime) |
| `events.py` | ~270 | Load-bearing | [Runtime Events](runtime_events) |
| `retry.py` | ~795 | Load-bearing | [Retry](retry) |
| `topology.py` | ~170 | Load-bearing | [Runtime Topology](topology) |
| `sql.py` | ~60 | Utility | inline below |
| `loop.py` | ~10 | **Skeleton** | inline below |
| `router.py` | ~10 | **Skeleton** | inline below |
| `context.py` | ~10 | **Skeleton** | inline below |
| `registry.py` | ~15 | **Skeleton** | inline below |
| `executor.py` | ~20 | **Skeleton** | inline below |

The four skeletons are placeholders for a future "pure runtime
engine" refactor (the package docstring says as much) where dispatch
would flow through a typed `executor(task, ctx)` against a typed
`registry`. Today, the real dispatch is in `execution.execute_task`
and the registry-via-imports pattern. The skeletons aren't dead code
— they're stable public API stubs that imports already use, and
they'll be filled in as the refactor lands.

## `sql_split(sql_text) -> list[str]`

[`sql.py`](https://github.com/noetl/noetl/blob/main/noetl/core/runtime/sql.py)
splits a multi-statement SQL string into individual statements while
respecting string literals. Used by the Postgres, DuckDB, DuckLake,
and Snowflake tools to feed one statement at a time to the driver.

```python
from noetl.core.runtime import sql_split

sql_split("SELECT * FROM users; DELETE FROM logs;")
# → ['SELECT * FROM users', 'DELETE FROM logs']
```

Quotes (`"…"` and `'…'`) are tracked so semicolons inside string
literals don't split:

```python
sql_split("INSERT INTO t VALUES ('a;b'); SELECT 1;")
# → ["INSERT INTO t VALUES ('a;b')", 'SELECT 1']
```

It's **not** a SQL parser — comments and dollar-quoted strings
aren't handled. The Postgres tool's
[`render_and_split_commands`](postgres) wraps this with comment
preservation for those cases.

## Skeleton modules (forward-looking)

### `loop.py`

```python
def iterate(items: Iterable[Any]):
    for i, item in enumerate(items or []):
        yield i, item
```

A trivial enumerate wrapper. Real loop semantics today live in:

- [DSL](dsl) — `loop:` block in step YAML.
- [Frames](frames) — frame-shaped row-window leases.
- [Workflow](workflow) — `process_loop_aggregation_job` for
  per-iteration result aggregation.

`iterate()` is the future pure-runtime hook this convention will
collapse into.

### `router.py`

```python
def select_next_steps(playbook_steps, state) -> list: return []
```

Empty placeholder. Real next-step selection lives in the
[DSL engine executor's `transitions.py`](https://github.com/noetl/noetl/blob/main/noetl/core/dsl/engine/executor/transitions.py).

### `context.py`

```python
class ExecutionContext:
    def __init__(self, workload=None, results=None):
        self.workload = workload or {}
        self.results = results or {}
```

A typed pair. Real execution context flows through plain dicts in
the current dispatch; the typed version is the planned canonical
shape.

### `registry.py`

```python
def register(task_tool, handler): _registry[task_tool.lower()] = handler
def get(task_tool): return _registry.get(task_tool.lower())
```

An in-memory tool → handler dict. **Not yet wired** to the real
dispatch in `execution.execute_task` — that file has the
`task_type == "http" / "python" / …` chain hardcoded. The future
dispatch will go through this registry, populated by the tool
packages' `__init__.py` files at import time.

### `executor.py`

```python
def execute(task_config, context) -> dict:
    handler = get_handler(task_config.get("tool"))
    if not handler: raise ValueError(...)
    return handler(task_config, context)
```

The thin entry that consumes the future registry. Today, callers
use `execute_task` directly with explicit `task_name` /
`jinja_env` / `args` parameters; `execute()` is the simpler shape
that drops with the registry refactor.

## Where dispatch flows today

```
DSL engine executor / workbook executor / playbook executor
                            │
                            ▼
              noetl.core.runtime.execution.execute_task(
                  task_config, task_name, context, jinja_env, args, event_callback
              )
                            │
                            ▼
              _resolve_task_type(task_config)  →  "http" / "python" / …
                            │
                            ▼
              hardcoded if/elif chain dispatching to
              the right tool's execute_<kind>_task
```

Once the registry-based path goes live, the chain becomes
`registry.get(task_type)(task_config, context)` and the tool
packages register themselves at import.

## Related

- [Execution](execution_runtime) — the live dispatcher
- [Runtime Events](runtime_events) — `report_event` / `report_event_async`
- [Retry](retry) — `execute_with_retry`
- [Runtime Topology](topology) — worker locator + locality
- [DSL](dsl) — the language layer above the dispatcher
- [Tools](tools) — the plugin executors the dispatcher routes to
