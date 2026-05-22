# DuckLake Tool

`kind: ducklake` — **distributed DuckDB** with a PostgreSQL-backed
metastore. Multiple workers read and write the same tables
concurrently without file-locking conflicts; supports ACID
transactions, snapshots, time-travel queries, and schema evolution.
Sibling of [DuckDB](duckdb) — same SQL surface, different storage
backend.

**Source:** [`noetl/tools/ducklake/`](https://github.com/noetl/noetl/tree/main/noetl/tools/ducklake)
([`__init__.py`](https://github.com/noetl/noetl/blob/main/noetl/tools/ducklake/__init__.py),
[`config.py`](https://github.com/noetl/noetl/blob/main/noetl/tools/ducklake/config.py),
[`connections.py`](https://github.com/noetl/noetl/blob/main/noetl/tools/ducklake/connections.py),
[`extensions.py`](https://github.com/noetl/noetl/blob/main/noetl/tools/ducklake/extensions.py))

## When to use DuckLake vs. DuckDB

| You want | Use |
|---|---|
| Embedded analytics, single worker, ephemeral or one-file local DB | [DuckDB](duckdb) |
| Multi-worker concurrent writes against the same tables | **DuckLake** |
| ACID transactions across workers | **DuckLake** |
| Time-travel queries (`AT (TIMESTAMP 'YYYY-...')`) | **DuckLake** |
| Schema evolution tracked over time | **DuckLake** |
| Persistent file DB with file locking acceptable | DuckDB with a `database:` path |

DuckLake's `INSTALL ducklake` + `ATTACH 'ducklake:postgres:...'`
sequence is what lets several DuckDB processes coordinate via the
shared metastore instead of fighting for a single file lock.

## YAML surface

```yaml
- name: append_daily_metrics
  kind: ducklake
  catalog_connection: "host=warehouse-pg user=ducklake password={{ secrets.dl_pw }} dbname=ducklake_meta"
  catalog_name: chemistry_warehouse
  data_path: /opt/noetl/data/ducklake/chemistry
  commands:
    - |
      INSERT INTO docking_results
      SELECT
        '{{ workload.execution_id }}'::TEXT AS execution_id,
        ligand_id, score, pose_count, now() AS captured_at
      FROM read_parquet('gs://chem-artifacts/{{ workload.run_id }}/*.parquet');
```

## Required fields

| Field | Notes |
|---|---|
| `catalog_connection` | Postgres connection string for the **metastore**. Must point at a database where DuckLake has DDL privileges. |
| `catalog_name` | Logical name of the DuckLake catalog. Multiple catalogs can share one metastore Postgres. |
| `data_path` | Filesystem directory (or `gs://` / `s3://` URI on supported builds) where DuckLake stores actual Parquet data files. |
| `command` or `commands` | SQL statement(s) to execute. Same shapes as [DuckDB](duckdb). |

## Executor signature

```python
def execute_ducklake_task(
    task_config: dict[str, Any],
    context: dict[str, Any],
    jinja_env: Environment,
    task_with: dict[str, Any],
    log_event_callback: Optional[Callable] = None,
) -> dict[str, Any]: ...
```

Synchronous. Mirrors the [DuckDB tool](duckdb) signature; the
difference is internal — connection bootstrap installs the
`ducklake` extension and runs `ATTACH 'ducklake:postgres:<conn>' AS <catalog_name>`
before user commands.

## Stages

1. **Build config** — [`create_ducklake_config`](https://github.com/noetl/noetl/blob/main/noetl/tools/ducklake/config.py)
   validates required fields and renders connection params against
   the context.
2. **Open connection** — [`get_ducklake_connection`](https://github.com/noetl/noetl/blob/main/noetl/tools/ducklake/connections.py)
   opens a DuckDB connection, then:
   - `INSTALL ducklake` (idempotent).
   - `LOAD ducklake`.
   - `ATTACH 'ducklake:postgres:<catalog_connection>' AS <catalog_name>
      (DATA_PATH '<data_path>')`.
   - `USE <catalog_name>`.
3. **Install extra extensions** — [`install_ducklake_extensions`](https://github.com/noetl/noetl/blob/main/noetl/tools/ducklake/extensions.py)
   walks the SQL for cloud URIs (`gs://`, `s3://`) and installs
   `httpfs` + cloud secret machinery — same logic as the DuckDB
   tool.
4. **Render commands** — `render_commands` runs each statement
   through Jinja with SQL-comment preservation.
5. **Execute** — `execute_sql_commands` runs statements in order.
   Each statement runs in DuckDB's auto-commit mode by default; wrap
   in explicit `BEGIN / COMMIT` for atomic multi-statement writes.
6. **Serialize results** — `serialize_results` produces JSON-safe row
   dicts (datetimes → ISO, decimals → strings, bytes → base64).

## Time travel

DuckLake's metastore tracks snapshots; you can query any historical
state without a separate restore step:

```sql
-- Read the table as of a specific timestamp
SELECT * FROM docking_results AT (TIMESTAMP '2026-05-20 10:00:00');

-- Or by snapshot id
SELECT * FROM docking_results AT (VERSION 17);
```

Snapshot identifiers and timestamps surface via the DuckLake catalog
metadata stored in the Postgres metastore.

## Schema evolution

DuckLake records schema changes per snapshot. `ALTER TABLE … ADD
COLUMN …` is non-destructive; older snapshots continue to return the
pre-evolution shape. The catalog metadata in Postgres holds the
column-history projection.

## Concurrency model

- **Reads:** any number of workers can `ATTACH` the same catalog
  and read concurrently.
- **Writes:** the metastore serializes writes via Postgres
  transactions — DuckLake commits the data file *and* the catalog
  update atomically.
- **Conflict resolution:** writers grab a metastore lock on the
  affected table; the loser sees a transient error and the playbook's
  [retry](retry) policy decides whether to re-attempt.

This is the load-bearing difference from running raw DuckDB against
a shared filesystem — DuckLake never relies on filesystem locking,
which doesn't work on object stores and is unreliable on networked
filesystems.

## Result shape

Same envelope as [DuckDB](duckdb#result-shape):

```python
{
    "status": "ok",
    "data": {
        "rows": [...],
        "rowcount": 1000,
        "command_count": 1,
        "executed_commands": [...],
        "duration_ms": 234,
        "catalog_info": {
            "catalog_name": "chemistry_warehouse",
            "data_path": "/opt/noetl/data/ducklake/chemistry",
            "snapshot_id": 18,
        },
    },
    "text": "ducklake: 1 command ok (234ms)",
}
```

The `catalog_info` block exposes the snapshot id resulting from the
last write — useful for emitting `dataset.updated` events that
downstream consumers can replay against a fixed snapshot.

## Error taxonomy

| Failure | `status` | `error` |
|---|---|---|
| Missing required field | `"error"` | `"DuckLake task requires <field>"`. |
| Metastore Postgres unreachable | `"error"` | Surfaced from `psycopg.OperationalError`. |
| `ATTACH` fails (catalog exists with different `DATA_PATH`) | `"error"` | DuckLake error message preserved. |
| Write conflict (concurrent write to the same table) | `"error"` | `DuckLakePluginError("write conflict on <table>", retryable=True)`. The retry layer can match on this. |

## Configuration

| Env var | Default | Effect |
|---|---|---|
| `NOETL_DUCKLAKE_DEFAULT_DATA_PATH` | unset | Default `data_path` when the playbook doesn't set one (typically a per-pod persistent volume). |
| `DUCKDB_EXTENSION_REPOSITORY` | DuckDB default | Mirror for the `ducklake` extension binary. Air-gapped clusters override here. |
| `NOETL_DUCKLAKE_THREADS` | DuckDB default | Cap on DuckDB's internal thread pool for DuckLake connections. |

## Operations

### "Two workers wrote the same row simultaneously"

DuckLake's metastore lock prevents lost writes — one worker
succeeds, the other gets `write conflict`. The retry layer
re-attempts with backoff; the second write reads the new state
before deciding what to do (typical pattern: re-evaluate the source
and skip if the row is already present).

### "Snapshots are growing unbounded"

DuckLake supports `VACUUM` / snapshot expiry via `CALL
ducklake_expire_snapshots(catalog, retention_interval)`. Schedule
this as a daily playbook to keep data path size bounded.

### "Multiple catalogs on one Postgres metastore"

Yes — each `catalog_name` is namespaced in the metastore tables.
Useful for tenant isolation: one Postgres database, one DuckLake
catalog per tenant, separate `data_path` per tenant.

## Related

- [DuckDB](duckdb) — the embedded sibling. Same SQL surface,
  no metastore.
- [Postgres](postgres) — DuckLake's metastore *is* a Postgres
  database. Provision and manage it with the Postgres tool.
- [Retry](retry) — write-conflict retries match on
  `DuckLakePluginError(... , retryable=True)` via `when:` policies.
- [Storage](storage) — `data_path` may point at a `gs://` or
  `s3://` URI for cloud-native deployments; the storage tier
  documents the underlying backend integration.
