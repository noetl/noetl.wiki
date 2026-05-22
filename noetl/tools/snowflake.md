# Snowflake Tool

`kind: snowflake` — run SQL against a Snowflake warehouse with
unified credential resolution, multi-statement support, and
warehouse / database / schema scoping. Sibling tool
`snowflake_transfer` (`kind: snowflake_transfer`) does chunked
Snowflake ↔ Postgres data movement.

**Source:** [`noetl/tools/snowflake/`](https://github.com/noetl/noetl/tree/main/noetl/tools/snowflake)
([`executor.py`](https://github.com/noetl/noetl/blob/main/noetl/tools/snowflake/executor.py),
[`execution.py`](https://github.com/noetl/noetl/blob/main/noetl/tools/snowflake/execution.py),
[`auth.py`](https://github.com/noetl/noetl/blob/main/noetl/tools/snowflake/auth.py),
[`command.py`](https://github.com/noetl/noetl/blob/main/noetl/tools/snowflake/command.py),
[`response.py`](https://github.com/noetl/noetl/blob/main/noetl/tools/snowflake/response.py),
[`transfer.py`](https://github.com/noetl/noetl/blob/main/noetl/tools/snowflake/transfer.py))

## YAML surface — `kind: snowflake`

```yaml
- name: load_facts
  kind: snowflake
  auth: prod_snowflake
  warehouse: COMPUTE_WH
  database: ANALYTICS
  schema: PUBLIC
  command: |
    SELECT region, sum(amount) AS total
    FROM sales
    WHERE captured_at >= '{{ workload.since }}'
    GROUP BY region;
```

Common shapes:

| Shape | Notes |
|---|---|
| `command:` (single string) | Single SQL statement. |
| `commands:` (list of strings) | Multi-statement. |
| `command_b64:` (base64-encoded string) | Useful when shipping multi-statement SQL through transports that mangle YAML. |
| `query:` | Backward-compatible alias for `command`. |

## Executor signature

```python
def execute_snowflake_task(
    task_config: dict[str, Any],
    context: dict[str, Any],
    jinja_env: Environment,
    task_with: dict[str, Any],
    log_event_callback: Optional[Callable] = None,
) -> dict[str, Any]: ...
```

Synchronous. The `snowflake-connector-python` driver is sync; the
executor uses it directly.

## Stages

1. **Auth resolution** —
   [`auth.py`](https://github.com/noetl/noetl/blob/main/noetl/tools/snowflake/auth.py)
   pulls the credential from the keychain. Legacy `with:` inline
   credentials (`account`, `user`, `password`, …) are still
   accepted. Connection params are merged in priority order:
   `task_config` > `task_with` > resolved credential.
2. **Command parsing** —
   [`command.py`](https://github.com/noetl/noetl/blob/main/noetl/tools/snowflake/command.py)
   decodes `command_b64`, splits multi-statement SQL while
   preserving string literals and comments, and renders Jinja
   templates per statement.
3. **Connect** — open a Snowflake connection with `account`, `user`,
   `password`, `warehouse`, `database`, `schema`, `role`. Optional
   `private_key` (PEM bytes) for key-pair auth.
4. **Execute** —
   [`execution.py`](https://github.com/noetl/noetl/blob/main/noetl/tools/snowflake/execution.py)
   runs each rendered statement against the connection. Result sets
   are materialized into `list[dict]`.
5. **Format response** —
   [`response.py`](https://github.com/noetl/noetl/blob/main/noetl/tools/snowflake/response.py)
   walks the result rows and coerces them into JSON-safe values
   (datetimes → ISO, decimals → strings, `VARIANT` → parsed JSON).

## Credential fields

Stored in the keychain under a Snowflake credential
(`type: snowflake` or `generic` — both work):

| Field | Required | Notes |
|---|---|---|
| `account` | yes | Snowflake account identifier (`xy12345.us-east-1.aws`). |
| `user` | yes | Snowflake username. |
| `password` | one of | Password for password auth. |
| `private_key` | one of | PEM-encoded private key for key-pair auth. |
| `private_key_passphrase` | optional | Passphrase for the private key. |
| `warehouse` | recommended | Default warehouse (can override per-task). |
| `database` | optional | Default database. |
| `schema` | optional | Default schema. |
| `role` | optional | Default role. |

Per-task `task_config["warehouse"]` / `database` / `schema` / `role`
override the credential defaults.

## Result shape

```python
{
    "status": "ok",
    "data": {
        "rows": [...],                # last statement's rows
        "rowcount": 1000,
        "command_count": 2,
        "executed_commands": [
            {"sql_preview": "USE WAREHOUSE …", "rowcount": 0, "duration_ms": 8},
            {"sql_preview": "SELECT …",        "rowcount": 1000, "duration_ms": 1234},
        ],
        "duration_ms": 1242,
    },
    "text": "snowflake: 2 commands ok (1242ms)",
}
```

## Error taxonomy

| Failure | `status` | `error` |
|---|---|---|
| Missing required credential field (account / user) | `"error"` | `"snowflake auth missing 'account'"` etc. Fail-fast pre-connect. |
| `snowflake.connector.errors.DatabaseError` | `"error"` | Snowflake error code + message preserved (e.g., `"002003: Object 'SALES' does not exist"`). |
| Network / TLS failure | `"error"` | Surfaced from the driver. |
| SQL syntax error | `"error"` | `"SQL compilation error: ..."` with statement preview. |

## `kind: snowflake_transfer` — chunked transfer to/from Postgres

For bulk data movement, this dedicated kind is faster than running
`SELECT` + `INSERT` pairs through generic tools. It streams in
chunks via the Snowflake driver and bulk-inserts on the Postgres
side.

```yaml
- name: sync_sales_to_pg
  kind: snowflake_transfer
  transfer_direction: sf_to_pg          # or pg_to_sf
  source:
    auth: prod_snowflake
    query: "SELECT * FROM sales WHERE captured_at >= '{{ workload.since }}'"
  target:
    auth: warehouse_pg
    table: public.sales_ingest
  chunk_size: 5000
  mode: append                          # append | truncate | upsert
```

See [transfer](transfer) for the generic source/target pattern —
`snowflake_transfer` is the specialized fast path, while `transfer`
covers the more general case.

### Modes

| `mode` | Effect |
|---|---|
| `append` | `INSERT INTO target_table` rows. |
| `truncate` | `TRUNCATE` target, then insert. |
| `upsert` | Per-chunk `INSERT … ON CONFLICT DO UPDATE` (requires `key_columns:`). |

### Result shape

```python
{
    "status": "ok",
    "data": {
        "direction": "sf_to_pg",
        "rows_transferred": 25000,
        "chunks": 5,
        "duration_ms": 8000,
    },
}
```

## Configuration

| Env var | Default | Effect |
|---|---|---|
| `NOETL_SNOWFLAKE_DEFAULT_WAREHOUSE` | unset | Default `warehouse:` when the credential doesn't set one. |
| `NOETL_SNOWFLAKE_LOGIN_TIMEOUT_SECONDS` | driver default | Connect timeout. |
| `NOETL_SNOWFLAKE_QUERY_TIMEOUT_SECONDS` | driver default | Per-statement timeout. |

## Operations

### "I want to use key-pair auth"

Store the PEM bytes under `private_key` in the credential `data`.
The driver detects it and switches to key-pair auth automatically.
For encrypted keys, also set `private_key_passphrase`.

### "My large query times out"

Bump `NOETL_SNOWFLAKE_QUERY_TIMEOUT_SECONDS`, or use a smaller
warehouse + `ALTER WAREHOUSE … SET STATEMENT_TIMEOUT_IN_SECONDS = N`
on the Snowflake side.

### "I need to load a CSV into Snowflake"

Use `kind: snowflake_transfer` with `transfer_direction: pg_to_sf`
after staging the CSV in Postgres, or upload to a Snowflake stage
and run `COPY INTO` via `kind: snowflake`.

## Related

- [Tools](tools) — dispatch contract
- [Transfer](transfer) — generic data-transfer pattern;
  `snowflake_transfer` is the specialized form
- [Postgres](postgres) — the typical other end of Snowflake
  transfers
- [Auth](auth) — credential resolution; Snowflake credentials live
  in the keychain
