# DB Pool

`noetl.core.db.pool` — **server-side** PostgreSQL connection pools.
One global pool for command dispatch + event handling, plus a
dedicated small pool for background tasks that must never be
starved by burst traffic. Workers shouldn't import this — they get
their per-credential pools through the tool layer (see
[Postgres](postgres) and [Cursor Drivers](cursor_drivers)).

**Source:** [`noetl/core/db/`](https://github.com/noetl/noetl/tree/main/noetl/core/db)
([`pool.py`](https://github.com/noetl/noetl/blob/main/noetl/core/db/pool.py),
[`__init__.py`](https://github.com/noetl/noetl/blob/main/noetl/core/db/__init__.py))

## ⚠️ Server-only

The package docstring is explicit:

> All state is persisted in PostgreSQL, and this package centralizes
> access patterns for reliability and maintainability.
>
> **!!! DON'T import this package in steps worked with databases.**

Worker / tool / step code paths get DB access through the per-tool
pools (the [Postgres tool](postgres) and [Cursor Drivers](cursor_drivers)
each manage their own shared pool keyed by DSN). This package is
the **internal control-plane** pool — server-side event handling,
command dispatch, the runtime reaper, etc.

## Public API

```python
from noetl.core.db.pool import (
    get_pool_connection,        # async context manager — main pool
    get_bg_pool_connection,     # async context manager — background pool
    init_pool,                  # async; lazy init wired by server lifespan
    close_pool,                 # async; called on shutdown
)
```

Plus typed re-exports via `noetl.core.db`:

- `AsyncConnection[DictRow]` — the connection type that comes back.
- `dict_row` — psycopg row factory for dict-style row access.

## Two pools, two purposes

### Main pool (`get_pool_connection`)

Used by the high-traffic paths: command dispatch (`POST /api/events/batch`,
the broker, command-claim endpoints), event store appends, projection
worker queries, replay folding. Sized for burst handling — typically
`min_size=4, max_size=50` (configurable via env).

### Background pool (`get_bg_pool_connection`)

Reserved for tasks that **must run even when the main pool is
saturated**:

- The [runtime sweeper](command_reaper) — looks for orphaned
  commands and republishes notifications.
- The [Command Reaper](command_reaper) itself — scans `noetl.command`
  for stale rows.
- The checkpointer.
- Snowflake-id allocation (used by every event insert; needs
  guaranteed access).

Sized very small (`min_size=1, max_size=4`) but always available.
This separation prevents the deadlock pattern where command bursts
saturate the main pool, blocking the reaper from cleaning up the
very commands that caused the saturation.

## Connection acquisition

```python
async with get_pool_connection() as conn:
    async with conn.cursor(row_factory=dict_row) as cur:
        await cur.execute("INSERT INTO noetl.event (...) VALUES (...)")
    await conn.commit()
```

`get_pool_connection()` and `get_bg_pool_connection()` are
`asynccontextmanager`s; on `__aenter__` they acquire a connection
from the underlying `AsyncConnectionPool`, on `__aexit__` they
return it. Transactions are explicit — call `conn.commit()` or
`conn.rollback()` yourself.

For shorter explicit-transaction syntax:

```python
async with get_pool_connection() as conn:
    async with conn.transaction():       # auto-commit on exit, rollback on exception
        async with conn.cursor(row_factory=dict_row) as cur:
            await cur.execute(...)
```

## Lazy initialization

The pools are **lazy** — the first call to `get_pool_connection()`
checks `_pool` and initializes if `None`. Initialization is
double-checked under `_pool_lock` so concurrent first-calls don't
race. The server's startup hook also calls `init_pool()` explicitly
to warm the pool before the first request lands.

The DSN comes from `noetl.core.config.get_settings().pgdb` —
typically the `NOETL_PGDB` env var (`postgresql://noetl:noetl@…`).

## Connection lifecycle

| Knob | Default | Env var | Effect |
|---|---|---|---|
| `min_size` (main) | `4` | `NOETL_DB_POOL_MIN_SIZE` | Lower bound on warm connections. |
| `max_size` (main) | `50` | `NOETL_DB_POOL_MAX_SIZE` | Upper bound. |
| `min_size` (bg) | `1` | `NOETL_DB_BG_POOL_MIN_SIZE` | Background pool lower bound. |
| `max_size` (bg) | `4` | `NOETL_DB_BG_POOL_MAX_SIZE` | Background pool upper bound. Tiny on purpose. |
| `timeout` | `30.0` | `NOETL_DB_POOL_TIMEOUT_SECONDS` | Max wait when the pool is saturated. |
| `max_lifetime` | `3600` | `NOETL_DB_POOL_MAX_LIFETIME_SECONDS` | Connection age before recycle. |
| `max_idle` | `600` | `NOETL_DB_POOL_MAX_IDLE_SECONDS` | Idle age before close. |

`_env_int(name, default)` reads from the env with safe int parsing
— empty / unparseable values fall back to the default rather than
crashing the server.

## Row factory

Both pools default to `dict_row` so consumers get dict rows
out-of-the-box (`row["event_id"]` instead of `row[0]`). This is
deliberate: most server code does dict access, and forgetting to
set the factory per-cursor is a common cause of bugs.

If you need tuples specifically, override per-cursor:

```python
async with conn.cursor() as cur:    # no row_factory → tuple
    await cur.execute(...)
```

## Shutdown

`close_pool()` (called from the server's lifespan teardown):

1. Calls `_pool.close()` on both pools.
2. Sets the module-level vars back to `None` so a subsequent
   `get_pool_connection()` would re-initialize.

In tests, also call `close_pool()` between integration runs to
avoid leaked connections holding onto the test database.

## Future direction (from the docstring)

The current implementation **already** uses `psycopg_pool.AsyncConnectionPool`
— the docstring's "consider implementing a connection pool" note
predates the conversion. The pool is properly typed
(`AsyncConnectionPool[AsyncConnection[DictRow]]`) and uses
`psycopg`-native transaction management.

The cited pattern in the docstring (using `pool.connection()` /
`conn.transaction()`) is the convention for new code — explicit
transaction blocks over implicit commit-on-exit.

## Operations

### "Connections are exhausted"

Symptoms: `couldn't get a connection after 30.00 sec`,
`the pool 'noetl_server' has already 50 requests waiting`.
Mitigations in order:

1. Check that callers are using async-context-manager release
   (`async with`) — leaked connections never return to the pool.
2. Check for long-running transactions (open a `pg_stat_activity`
   query for the noetl user).
3. Raise `NOETL_DB_POOL_MAX_SIZE` if traffic genuinely outgrew the
   pool.
4. Check Postgres `max_connections` — if the cluster is at the
   server-side limit, more `max_size` won't help.

The GKE PFT v2 amber-validation memory entry from 2026-05-15 has
the canonical incident pattern: DB pool exhaustion during MDS-heavy
phases. The runtime self-healing layer
([Command Reaper](command_reaper) + [Recovery: Auto-Resume](recovery_autoresume))
handles the consequences; the fix is pool sizing + query
optimization, not the recovery surface.

### "Background tasks are slow"

The background pool is intentionally tiny. If sweeper / reaper /
checkpointer are slow, raise `NOETL_DB_BG_POOL_MAX_SIZE` — but
verify first that the slowness isn't actually waiting for the main
pool by accident (calling `get_pool_connection` from a background
path).

### "How do I tell a query is using the right pool?"

Wrap the call site with `logger.debug(...)` showing which acquire
you used. There's no automatic tagging — pool-ownership is
discipline at the call site. The convention: anything in
`noetl.server.command_reaper`, `noetl.server.runtime_sweeper`, and
the snowflake-id allocator uses `get_bg_pool_connection`; everything
else uses `get_pool_connection`.

## Related

- [Event Store](event_store) — primary consumer of the main pool
- [Command Reaper](command_reaper) — primary consumer of the
  background pool
- [Postgres](postgres) — the **tool** flavor (worker-side
  per-credential pools — completely separate from this)
- [Cursor Drivers](cursor_drivers) — also worker-side pools,
  separate registry
