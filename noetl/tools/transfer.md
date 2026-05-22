# Transfer Tool

`kind: transfer` — **generic data-transfer** between systems using
a uniform `source / target` pattern. The direction is inferred from
the source / target `type`s; each side carries its own auth. Today
it covers Snowflake ↔ Postgres and HTTP → Postgres; the same shape
is the planned home for BigQuery / Redshift / MySQL as adapters are
added.

**Source:** [`noetl/tools/transfer/`](https://github.com/noetl/noetl/tree/main/noetl/tools/transfer)
([`executor.py`](https://github.com/noetl/noetl/blob/main/noetl/tools/transfer/executor.py),
[`snowflake_transfer/`](https://github.com/noetl/noetl/tree/main/noetl/tools/transfer/snowflake_transfer))

## YAML surface

```yaml
- name: load_widgets
  kind: transfer
  source:
    type: snowflake
    auth: prod_snowflake
    query: |
      SELECT id, name, status, updated_at
      FROM warehouse.widgets
      WHERE updated_at >= '{{ workload.since }}'
  target:
    type: postgres
    auth: warehouse_pg
    table: public.widgets_mirror
    mode: upsert
    key_columns: [id]
  chunk_size: 5000
```

```yaml
- name: ingest_rest_feed
  kind: transfer
  source:
    type: http
    method: GET
    url: "https://api.example.com/widgets"
    headers:
      Authorization: "Bearer {{ secrets.api_token }}"
    data_path: data.items                 # JSON path into the response
  target:
    type: postgres
    auth: warehouse_pg
    table: ingest.raw_widgets
    mapping:
      external_id: id
      name: name
      ts: created_at
```

## Supported directions

| Source type | Target type | Effect |
|---|---|---|
| `snowflake` | `postgres` | Stream Snowflake query result → Postgres via `snowflake_transfer.transfer_snowflake_to_postgres`. |
| `postgres` | `snowflake` | Stream Postgres query result → Snowflake via `snowflake_transfer.transfer_postgres_to_snowflake`. |
| `http` | `postgres` | Fetch JSON from an HTTP endpoint, extract via `data_path`, bulk-insert via `transfer_http_to_postgres`. |

Direction is inferred — there's no explicit `direction:` field. The
executor inspects `source.type` and `target.type` and dispatches to
the matching adapter.

## Executor signature

```python
def execute_transfer_action(
    task_config: dict[str, Any],
    context: dict[str, Any],
    jinja_env: Environment,
    task_with: dict[str, Any],
    log_event_callback: Optional[Callable] = None,
) -> dict[str, Any]: ...
```

Synchronous. Each adapter manages its own connections internally —
the executor's job is to validate the config and dispatch.

## `source:` block

| Field | Used by | Notes |
|---|---|---|
| `type` | all | One of `snowflake`, `postgres`, `http`. Required. |
| `auth` | snowflake, postgres | Credential name (keychain). |
| `query` | snowflake, postgres | SQL query to extract data. Jinja-rendered. |
| `url` / `endpoint` | http | URL to fetch. |
| `method` | http | Default `GET`. |
| `headers` | http | Headers dict. |
| `params` | http | Query string params. |
| `data_path` | http | Dotted JSON path into the response body to extract rows. Default: top-level if it's an array, else `data` / `result` / `items`. |

## `target:` block

| Field | Used by | Notes |
|---|---|---|
| `type` | all | One of `snowflake`, `postgres`. Required. |
| `auth` | both | Credential name. |
| `table` | both | Target table name. Required when `query` is not set. Auto-generates the INSERT. |
| `query` | both | Custom INSERT / UPSERT / MERGE statement (overrides auto-generation). |
| `mode` | both | `append` (default) / `truncate` / `upsert`. |
| `key_columns` | both | List of columns forming the conflict key for `mode: upsert`. |
| `mapping` | http | Dict of `<target_column>: <source_field>` — pulls fields from the source JSON into target columns. |

## Chunking

`chunk_size` (default `1000`) controls how many rows per source
fetch / target insert round-trip:

- **Snowflake source:** uses the driver's `fetchmany(chunk_size)`.
- **Postgres source:** uses a server-side cursor with `fetchmany`.
- **HTTP source:** paginates the response if `next_url` /
  `next_cursor` is supplied (otherwise loads the full response and
  slices into chunks).
- **Postgres target:** batches `execute_values` per chunk.
- **Snowflake target:** uses `write_pandas` per chunk for bulk
  insert efficiency.

Larger chunks mean fewer round-trips but more memory. Default 1000
is conservative; tune up to 10000+ for large bulk loads.

## Modes

| `mode` | Behavior |
|---|---|
| `append` (default) | `INSERT INTO target` for every row. Duplicates → DB-level conflict / dup-key error if the table has a unique constraint. |
| `truncate` | `TRUNCATE` the target table once before inserts. Useful for "rebuild from source" jobs. |
| `upsert` | `INSERT INTO target ON CONFLICT (key_columns) DO UPDATE`. Requires `key_columns:`. Postgres only today; Snowflake `MERGE` is planned. |

## Result shape

```python
{
    "status": "ok",
    "data": {
        "source_type": "snowflake",
        "target_type": "postgres",
        "rows_transferred": 25000,
        "chunks": 5,
        "mode": "upsert",
        "duration_ms": 8200,
        "source_duration_ms": 3400,         # time spent fetching
        "target_duration_ms": 4500,         # time spent inserting
    },
    "text": "transfer: snowflake → postgres 25000 rows in 8.2s",
}
```

## Error taxonomy

| Failure | `status` | `error` |
|---|---|---|
| Missing `source.type` / `target.type` | `"error"` | `"transfer requires source.type and target.type"`. Fail-fast pre-connect. |
| Unsupported direction (e.g., `snowflake → snowflake`) | `"error"` | `"unsupported transfer direction: <src> → <tgt>"`. |
| Source query / HTTP fetch error | `"error"` | Wrapped with `"source error: <details>"`. |
| Target insert error (constraint violation, type mismatch) | `"error"` | Wrapped with `"target error: <details>"` and the offending chunk index. |
| Mid-transfer failure | `"error"` | The transfer is **not** atomic across chunks; rows from completed chunks remain in the target. The retry layer typically pairs with `mode: upsert` for idempotent restart. |

## Configuration

| Env var | Default | Effect |
|---|---|---|
| `NOETL_TRANSFER_DEFAULT_CHUNK_SIZE` | `1000` | Default `chunk_size`. |
| `NOETL_TRANSFER_PROGRESS_INTERVAL_CHUNKS` | `10` | Emit a progress log line every N chunks. |

## Operations

### "I need an idempotent restart"

Use `mode: upsert` with the natural key in `key_columns`. A partial
transfer can be re-run safely — the upsert quietly skips rows that
already match.

### "I want to filter rows on the way through"

Push the filter into the source query (`SELECT … WHERE …`). Keep
the target side dumb — it's just an INSERT/UPSERT generator.

### "I need a column transformation"

Either:
- Do it in the source query (`SELECT lower(name) AS name, …`).
- For HTTP sources, the `mapping:` block does name remapping. For
  value transformation, fetch via [HTTP](http) tool, transform in a
  [Python](python) step, then insert via [Postgres](postgres).

## Related

- [Tools](tools) — dispatch contract
- [Snowflake](snowflake) — the source/target adapter for Snowflake
  ends of a transfer; `kind: snowflake_transfer` is the specialized
  alias for SF ↔ PG (same backend as `kind: transfer` with
  Snowflake on one side)
- [Postgres](postgres) — typical other end
- [HTTP](http) — when the source is a REST API instead of a
  database
- [Retry](retry) — pair with `mode: upsert` for safe restart
