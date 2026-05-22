# DuckDB Tool

`kind: duckdb` — run SQL against an embedded DuckDB connection with
attached databases (Postgres / MySQL / SQLite), cloud-storage
integration (GCS / S3 via `httpfs`), and DuckDB-native extensions.
The most-used "do analytics here" tool — pull data from multiple
sources, compute, materialize.

**Source:** [`noetl/tools/duckdb/`](https://github.com/noetl/noetl/tree/main/noetl/tools/duckdb)
([`__init__.py`](https://github.com/noetl/noetl/blob/main/noetl/tools/duckdb/__init__.py),
[`config.py`](https://github.com/noetl/noetl/blob/main/noetl/tools/duckdb/config.py),
[`connections.py`](https://github.com/noetl/noetl/blob/main/noetl/tools/duckdb/connections.py),
[`extensions.py`](https://github.com/noetl/noetl/blob/main/noetl/tools/duckdb/extensions.py),
[`excel.py`](https://github.com/noetl/noetl/blob/main/noetl/tools/duckdb/excel.py))

## YAML surface

```yaml
- name: build_report
  kind: duckdb
  auth:
    pg:
      type: postgres
      key: warehouse_pg                # attach as ATTACH '...' AS pg
    gcs:
      type: hmac
      service: gcs
      key: gcs_hmac_acct               # CREATE SECRET for httpfs reads/writes
  commands:
    - |
      ATTACH 'host=... user=... password=... dbname=...' AS pg (TYPE postgres);
    - |
      COPY (
        SELECT widget_id, count(*) AS sales
        FROM pg.public.sales
        WHERE date >= '{{ workload.since }}'
        GROUP BY widget_id
      ) TO 'gs://reports/{{ workload.run_id }}/sales.parquet' (FORMAT parquet);
```

Common usage shapes:

| Shape | Notes |
|---|---|
| `commands:` (list of SQL strings) | Canonical multi-statement form. |
| `command:` (single string) | Single statement / one-line query. |
| `query:` (single string, alias of `command`) | Backward compatibility. |
| `excel:` (block) | Read/write Excel files via the `excel.py` helper. |

## Executor signature

```python
def execute_duckdb_task(
    task_config: dict[str, Any],
    context: dict[str, Any],
    jinja_env: Environment,
    task_with: dict[str, Any],
    log_event_callback: Optional[Callable] = None,
) -> dict[str, Any]: ...
```

Synchronous — DuckDB's Python API is sync; the executor wraps it.

## Auth model

DuckDB has its own first-class **secret manager** (`CREATE SECRET …`).
NoETL bridges its [unified auth layer](auth) to DuckDB secrets:

1. [`resolve_unified_auth`](https://github.com/noetl/noetl/blob/main/noetl/tools/duckdb/auth) →
   resolved auth map (Postgres / HMAC / S3 / bearer / …).
2. [`generate_duckdb_secrets`](https://github.com/noetl/noetl/blob/main/noetl/tools/duckdb/auth) →
   `CREATE SECRET <name> (TYPE …, KEY_ID …, SECRET …, REGION …, …)`
   statements, one per alias.
3. Statements are executed against the connection **before** the
   playbook's `commands:` run, so the playbook can reference secrets
   by their alias name (the auth map's key).

The alias becomes DuckDB's `secret_name`:

```yaml
auth:
  prod_s3: { type: s3, key: prod_aws_keys }
# inside SQL:
COPY my_table TO 's3://bucket/path/data.parquet';   # uses prod_s3 secret automatically
```

For Postgres / MySQL / SQLite, the auth maps build a connection
string that's passed to `ATTACH '...' AS alias (TYPE postgres)`. The
[`get_duckdb_secrets`](auth#type-specific-helpers) helper in the
unified auth layer is the entry point.

## Required extensions

[`extensions.py`](https://github.com/noetl/noetl/blob/main/noetl/tools/duckdb/extensions.py)
walks the resolved auth map and the SQL commands to figure out which
DuckDB extensions need to be installed and loaded. Examples:

| Auth type / URI scheme | Extension |
|---|---|
| `type: s3` / URI starts with `s3://` | `httpfs` |
| `type: hmac` (service: gcs) / `gs://` | `httpfs` |
| `type: postgres` / `ATTACH '...' AS x (TYPE postgres)` | `postgres` |
| `ATTACH '...' (TYPE mysql)` | `mysql` |
| `ATTACH '...' (TYPE sqlite)` | `sqlite` |
| Excel I/O | `excel` (via the helper) |

`install_and_load_extensions(conn, extensions)` and
`install_database_extensions(conn, auth_map)` handle the bootstrap
idempotently — installed extensions are cached by DuckDB so a hot
worker doesn't reinstall on every step.

## Cloud URI detection

[`cloud.detect_uri_scopes(sql)`](https://github.com/noetl/noetl/blob/main/noetl/tools/duckdb/cloud)
scans the rendered SQL for `s3://`, `gs://`, `az://`, and `http://`
URIs and matches them against the resolved auth map. Each scope is
validated:

- An S3 URI requires an `s3` auth alias.
- A `gs://` URI requires an `hmac` auth alias with `service: gcs`.
- Missing alias → `ValueError` *before* the SQL runs (fail fast).

`validate_cloud_output_requirement` further enforces that any URI in
a `COPY ... TO ...` clause has the matching auth alias declared.

## Connection model

[`connections.get_duckdb_connection(...)`](https://github.com/noetl/noetl/blob/main/noetl/tools/duckdb/connections.py)
is a context manager. The default mode is **ephemeral** — a fresh
DuckDB connection per task call. Persistent mode (`config.database`
set to a filesystem path) opens a stable database file the worker
keeps across tasks.

`create_standalone_connection(config)` is used by tests and
operational tooling that need a connection outside the task lifecycle.

## SQL rendering

Commands go through [`render_commands`](https://github.com/noetl/noetl/blob/main/noetl/tools/duckdb/sql)
which delegates to [`render_duckdb_commands`](render#render_duckdb_commands--multi-statement-duckdb)
— SQL comments are preserved, multi-statement input is split per
statement before rendering.

## Result shape

```python
{
    "status": "ok",
    "data": {
        "rows": [...],                # last statement's rows (when SELECT-ish)
        "rowcount": 1000,
        "command_count": 3,
        "executed_commands": [
            {"sql_preview": "ATTACH …", "rowcount": 0, "duration_ms": 12},
            {"sql_preview": "CREATE SECRET …", "rowcount": 0, "duration_ms": 4},
            {"sql_preview": "COPY (SELECT …) TO …", "rowcount": 1000, "duration_ms": 230},
        ],
        "duration_ms": 246,
    },
    "text": "duckdb: 3 commands ok (246ms)",
}
```

[`serialize_results`](https://github.com/noetl/noetl/blob/main/noetl/tools/duckdb/sql)
walks the result rows and coerces them into JSON-safe values
(datetimes → ISO strings, decimals → strings, bytes → base64).

## Excel I/O

[`excel.py`](https://github.com/noetl/noetl/blob/main/noetl/tools/duckdb/excel.py)
provides a higher-level convenience for reading and writing Excel
files via DuckDB's `excel` extension. The playbook YAML stays
compact:

```yaml
- name: load_excel
  kind: duckdb
  excel:
    read: /workspace/inputs/data.xlsx
    sheet: "Sheet1"
    table_name: my_data
  commands:
    - "SELECT count(*) FROM my_data;"
```

## Error taxonomy

| Failure | `status` | `error` |
|---|---|---|
| Missing auth alias referenced by SQL URI | `"error"` | `"missing auth alias for s3://..."` (fail-fast, pre-SQL). |
| Extension install failure | `"error"` | `"failed to install extension <name>: ..."`. |
| SQL syntax / runtime error | `"error"` | `DuckDBPluginError(message, sql_preview)`. |
| Cloud auth failure (HMAC reject, IAM deny) | `"error"` | Surfaced via DuckDB's HTTP error message. |

## Configuration

| Env var | Default | Effect |
|---|---|---|
| `DUCKDB_DATABASE` | `:memory:` | Override the default ephemeral database with a persistent file path. |
| `DUCKDB_EXTENSION_REPOSITORY` | DuckDB default | Override where extensions are downloaded from (for air-gapped deployments). |
| `NOETL_DUCKDB_THREADS` | DuckDB default | Cap on DuckDB's internal thread pool. |

## Related

- [Tools](tools) — dispatch contract
- [Auth](auth) — `get_duckdb_secrets` is the bridge from unified
  auth to DuckDB `CREATE SECRET` statements
- [GCS](gcs) — alternative for simple file uploads when full DuckDB
  isn't needed
- [Postgres](postgres) — when the source is purely Postgres and
  doesn't need cloud / multi-source joins
- [Render](render) — `render_duckdb_commands` drives the
  per-statement Jinja rendering
