# Postgres Tool

`kind: postgres` — run one or more SQL statements against a PostgreSQL
database with credential resolution, Jinja-rendered SQL, optional
pooled connections, and structured row results.

**Source:** [`noetl/tools/postgres/`](https://github.com/noetl/noetl/tree/main/noetl/tools/postgres)
([`executor.py`](https://github.com/noetl/noetl/blob/main/noetl/tools/postgres/executor.py),
[`execution.py`](https://github.com/noetl/noetl/blob/main/noetl/tools/postgres/execution.py),
[`auth.py`](https://github.com/noetl/noetl/blob/main/noetl/tools/postgres/auth.py),
[`pool.py`](https://github.com/noetl/noetl/blob/main/noetl/tools/postgres/pool.py),
[`models.py`](https://github.com/noetl/noetl/blob/main/noetl/tools/postgres/models.py),
[`response.py`](https://github.com/noetl/noetl/blob/main/noetl/tools/postgres/response.py))

## YAML surface

```yaml
- name: load_widgets
  kind: postgres
  auth: warehouse_pg                       # keychain credential name
  command: |
    SELECT id, name, status
    FROM widgets
    WHERE created_at >= '{{ workload.since }}'
    ORDER BY created_at DESC
    LIMIT 1000;
  fetch_rows: true                         # default
  pool:                                    # optional, see Pool config
    min_size: 1
    max_size: 8
```

Multiple statements are supported via `commands:` (list) or by passing
multi-statement SQL in `command:`; the executor splits by statement
and runs them in order against the same connection.

```yaml
- name: upsert_facility
  kind: postgres
  auth: warehouse_pg
  commands:
    - "BEGIN;"
    - |
      INSERT INTO facilities (id, name) VALUES
        ({{ args.facility_id }}, '{{ args.name }}')
      ON CONFLICT (id) DO UPDATE SET name = EXCLUDED.name;
    - "COMMIT;"
```

## Executor signature

```python
def execute_postgres_task(
    task_config: dict,
    context: dict,
    jinja_env: Environment,
    task_with: dict,
    log_event_callback=None,
) -> dict: ...

async def execute_postgres_task_async(
    task_config: dict,
    context: dict,
    jinja_env: Environment,
    task_with: dict,
    log_event_callback=None,
) -> dict: ...
```

Both signatures exist; the async path uses
`psycopg.AsyncConnection` with the pool, and the sync path delegates
to it via `asyncio.run` for legacy call sites.

## Stages

1. **Auth resolution** —
   [`resolve_postgres_auth`](https://github.com/noetl/noetl/blob/main/noetl/tools/postgres/auth.py)
   pulls the credential from the keychain, validates required fields
   (`db_host` / `db_user` / `db_password` / `db_name`), and builds a
   `psycopg`-compatible DSN. Connection params are rendered against
   the context via `validate_and_render_connection_params`.
2. **Command parsing** —
   [`escape_task_with_params`](https://github.com/noetl/noetl/blob/main/noetl/tools/postgres/command.py)
   escapes Jinja-templated literals so they're safe to embed, then
   `decode_base64_commands` handles base64 transport (used when the
   playbook ships a large SQL blob), and `render_and_split_commands`
   renders templates and splits multi-statement input into a list.
3. **Execution** —
   [`execute_sql_with_connection`](https://github.com/noetl/noetl/blob/main/noetl/tools/postgres/execution.py)
   acquires a connection from the (per-DSN, per-process) pool, runs
   each statement, and collects results.
4. **Result processing** —
   [`process_results`](https://github.com/noetl/noetl/blob/main/noetl/tools/postgres/response.py)
   coerces rows into JSON-safe dicts;
   `collapse_results_to_last_command` returns only the final
   statement's rows when the caller cares only about the
   `RETURNING` /`SELECT` tail.

## Connection pool

The Postgres tool uses a **shared, per-process pool** keyed by DSN.
Same pattern as the [cursor_drivers](cursor_drivers) Postgres adapter —
N concurrent Postgres steps in the same worker process share one pool
and don't blow past Postgres `max_connections`.

[`models.py`](https://github.com/noetl/noetl/blob/main/noetl/tools/postgres/models.py)
defines `PoolConfig`:

| Field | Default | Effect |
|---|---|---|
| `min_size` | `1` | Lower bound on warm connections. |
| `max_size` | `8` | Cap on concurrent connections per DSN per process. Grows on demand if a caller requests more. |
| `max_lifetime_seconds` | `3600` | Connection age before recycle. |
| `max_idle_seconds` | `600` | Idle connection age before close. |

```yaml
- name: bulk_load
  kind: postgres
  auth: warehouse_pg
  pool:
    min_size: 2
    max_size: 16
  command: "..."
```

`validate_pool_config()` enforces sane ranges (no negatives, max ≥
min, etc.).

## Result shape

```python
{
    "status": "ok",
    "data": {
        "rows": [{"id": 1, "name": "..."}, ...],
        "rowcount": 1000,
        "command_count": 1,                # number of statements executed
        "executed_commands": [
            {"sql_preview": "SELECT ...", "rowcount": 1000,
             "duration_ms": 87}
        ],
        "duration_ms": 87,
    },
    "text": "postgres: 1 command, 1000 rows in 87ms",
}
```

When `commands:` runs multiple statements, `data.rows` defaults to the
last statement's rows (`collapse_results_to_last_command`). Set
`fetch_rows: false` to skip row collection entirely (useful for
write-only batches where the caller only wants `rowcount`s).

## Error taxonomy

| Failure | `status` | `error` contents |
|---|---|---|
| SQL error (`psycopg.Error`) | `"error"` | `format_error_response(exc)` — pgcode + message + offending statement preview. |
| Auth resolve failure | `"error"` | `"auth resolution failed: <reason>"`. |
| Pool acquire timeout | `"error"` | `"pool acquire timeout: <seconds>s"`. |
| Connection error (DSN unreachable) | `"error"` | `format_exception_response(exc)`. |
| Uncaught exception | `"error"` | `format_exception_response(exc)` — class + message + truncated traceback. |

Errors include `pg_code` and a `sql_preview` field so [retry](retry)
policies can match on specific SQLSTATEs:

```yaml
retry:
  - when: "{{ error.pg_code == '40001' }}"   # serialization failure
    then:
      max_attempts: 5
      backoff_multiplier: 2.0
```

## Configuration

| Env var | Default | Effect |
|---|---|---|
| `NOETL_POSTGRES_COMMAND_TIMEOUT_SECONDS` | `300` | Per-statement timeout. |
| `NOETL_POSTGRES_POOL_TIMEOUT_SECONDS` | `30` | Pool acquire wait. |
| `NOETL_POSTGRES_POOL_MAX_SIZE` | `8` | Default `pool.max_size` when not specified in YAML. |
| `NOETL_POSTGRES_POOL_MIN_SIZE` | `1` | Default `pool.min_size`. |
| `NOETL_POSTGRES_AUTOCOMMIT` | `false` | Default autocommit (use per-step `autocommit: true` to override). |

## Related

- [Tools](tools) — dispatch contract
- [Cursor Drivers](cursor_drivers) — same shared-pool pattern, used
  for `loop.cursor` workloads (pull-model row claims) instead of
  one-shot SQL statements
- [Retry](retry) — `pg_code` makes serialization-failure / deadlock
  retries first-class
- [Storage](storage) — large result sets should use `extract_to:` to
  spill to the storage tier
