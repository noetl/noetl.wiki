# Cursor Drivers

Pluggable **pull-model cursor drivers**: a uniform `claim → process →
release` contract over a backing store, used by `loop.cursor` workloads
to atomically pull work items from a distributed queue. Workers pull
rows; the driver guarantees that no two workers ever claim the same row.

**Source:** [`noetl/core/cursor_drivers/`](https://github.com/noetl/noetl/tree/main/noetl/core/cursor_drivers)
([__init__.py](https://github.com/noetl/noetl/blob/main/noetl/core/cursor_drivers/__init__.py),
[postgres.py](https://github.com/noetl/noetl/blob/main/noetl/core/cursor_drivers/postgres.py))

## Status

- **Registry:** [`CursorDriver`](https://github.com/noetl/noetl/blob/main/noetl/core/cursor_drivers/__init__.py#L37)
  Protocol + `register_driver` / `get_driver` / `registered_kinds`
- **Reference adapter:** [`PostgresCursorDriver`](https://github.com/noetl/noetl/blob/main/noetl/core/cursor_drivers/postgres.py)
  with `UPDATE … FROM (SELECT … FOR UPDATE SKIP LOCKED LIMIT N) RETURNING`
- **Phase:** worker-side counterpart to the v2 distributed-runtime spec
  phase 1 [Frames API](frames). The Frames API mints row windows; the
  cursor driver runs the underlying claim SQL.

## Contract

```python
@runtime_checkable
class CursorDriver(Protocol):
    kind: str

    async def open(self, auth: Any, spec: dict[str, Any]) -> Any: ...
    async def claim(self, handle, context: dict[str, Any]) -> Optional[dict[str, Any]]: ...
    async def claim_many(self, handle, context, max_rows: int) -> list[dict[str, Any]]: ...
    async def close(self, handle) -> None: ...
```

- `open(auth, spec)` — open a handle for the cursor's lifetime. `auth`
  is the resolved credential record; `spec` is the full cursor spec
  (`kind / auth / claim / options`). The returned handle is opaque to
  callers.
- `claim(handle, context)` — atomically claim and return one row, or
  `None` when the cursor is drained. Atomicity is driver-specific
  (`UPDATE … FOR UPDATE SKIP LOCKED RETURNING` for Postgres,
  `XREADGROUP` for Redis Streams, etc.).
- `claim_many(handle, context, max_rows)` — optional fast path that
  claims up to `max_rows` in one driver round-trip. Drivers without an
  efficient batch path continue to work through repeated `claim` calls.
- `close(handle)` — release the driver-specific handle. Implementations
  with shared pools should be a no-op here and tear the pool down on
  process exit instead.

Drivers register themselves at import time via
`register_driver(kind, driver)`. The engine and worker look up by
`cursor.kind`. Unknown kinds raise
`CursorDriverNotFoundError` at load time so playbook authors get a fast,
clear failure.

```python
from noetl.core.cursor_drivers import (
    CursorDriverError,
    CursorDriverNotFoundError,
    get_driver,
    register_driver,
    registered_kinds,
)
```

## Postgres reference adapter

[`PostgresCursorDriver`](https://github.com/noetl/noetl/blob/main/noetl/core/cursor_drivers/postgres.py)
is the canonical implementation. Key design points:

### Caller-supplied claim SQL

The driver does **not** synthesize SQL. The playbook author supplies a
full claim statement in `spec["claim"]`, typically of the form:

```sql
UPDATE my_app.work_queue q
SET claimed_at = now(), worker_id = '{{ worker_slot_id }}',
    status = 'CLAIMED'
FROM (
    SELECT id
    FROM my_app.work_queue
    WHERE status = 'PENDING'
    ORDER BY priority DESC, created_at ASC
    FOR UPDATE SKIP LOCKED
    LIMIT 50
) selected
WHERE q.id = selected.id
RETURNING q.id, q.payload;
```

This keeps the driver flexible enough for re-queueing, retry counters,
partitioning columns, multi-table joins, etc. — any templating
(`{{ worker_slot_id }}`, `{{ execution_id }}`) happens **upstream** of
the driver, in the engine layer. The driver passes no parameters; it
just executes the rendered SQL.

### Shared connection pool

Pools are keyed `(connection_dsn, event_loop_id)` in a module-level
registry. N cursor workers in the same pod against the same credential
share one pool, sized to the caller's `options.pool_size` (default 8).

This was a real production fix: before sharing, 500 workers × 5 cursor
loops × 100 slots each blew past Postgres `max_connections`. Now the
pool cap is replicated per pod, not per worker slot. Pools grow if a
later caller needs more concurrency; they never shrink within a
process.

`_Handle` carries `(pool, claim_sql, options)` so each call reuses the
shared pool while applying the call-specific rendered SQL.

### Autocommit per claim

Each `claim` / `claim_many` call runs with `set_autocommit(True)` so
the row lock is released the instant the claim round-trip returns.
The worker then runs the iteration body (the actual work, which may
take seconds-to-minutes) in a separate transaction outside the claim
boundary. This is what makes `FOR UPDATE SKIP LOCKED` cheap — locks
exist only during the claim itself.

### Configuration

| Field in `spec["options"]` | Default | Effect |
|---|---|---|
| `pool_size` | `8` | Sets the pool's `max_size`. Grows automatically if a later caller asks for more. |

`spec["claim"]` is required.

## Where this fits

```
worker (loop.cursor body)              cursor_drivers
       │                                     │
       │ get_driver("postgres")              │
       │ → driver.open(auth, spec)           │  shared pool registry
       │◄────── handle ──────────────────────│
       │                                     │
       │ loop:                               │
       │   driver.claim_many(handle, ctx, 50)│  one DB round-trip
       │◄────── up to 50 rows ───────────────│  rows are now CLAIMED
       │                                     │
       │   process the 50-row window         │  separate txn for body
       │   emit work events                  │
       │                                     │
       │ driver.close(handle)  (no-op)       │
```

In the v2 distributed-runtime spec phase 1, the [Frames API](frames)
sits **above** the cursor driver: stages mint frames whose `cursor`
points at a row window. A worker claims a frame via the Frames API,
then opens a cursor driver to claim the actual underlying rows in
that window — at-least-once delivery on the frame is paired with
exactly-once row claim semantics here.

## Adding a new driver

```python
# in your package
from noetl.core.cursor_drivers import CursorDriver, register_driver


class MySQLCursorDriver:
    kind = "mysql"

    async def open(self, auth, spec):
        ...

    async def claim(self, handle, context):
        ...

    async def claim_many(self, handle, context, max_rows):
        ...

    async def close(self, handle):
        ...


register_driver("mysql", MySQLCursorDriver())
```

Trigger registration by importing your module at process start (e.g.,
via a server/worker plugin hook). After import, `get_driver("mysql")`
returns the instance and `registered_kinds()` lists it for diagnostics.

## Related

- [Frames](frames) — server-side counterpart that mints frame leases
  per row window; the Frames API tells workers which window to claim,
  and cursor drivers do the actual atomic row claim
- [Event Store](event_store) — `claim.completed` events emitted after a
  cursor-driven loop body finishes
- [Claim Policy](claim_policy) — the arbitration policy that decides
  what to do when a claim collides with an existing one (operates on
  `noetl.command`, not on cursor rows; conceptually adjacent)
- Spec: [noetl_distributed_runtime_spec.md](https://github.com/noetl/docs/blob/main/docs/features/noetl_distributed_runtime_spec.md)
  Phase 1 — frame-shaped cursor loops
