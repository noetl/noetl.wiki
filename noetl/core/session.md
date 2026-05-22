# Session Store

`noetl.core.session.nats_session_store.NatsSessionStore` —
NATS-JetStream-K/V-backed **session cache** with PostgreSQL as the
source of truth. Used by the server's auth surface to validate
session tokens on every request without round-tripping to Postgres.

**Source:** [`noetl/core/session/`](https://github.com/noetl/noetl/tree/main/noetl/core/session)
([`nats_session_store.py`](https://github.com/noetl/noetl/blob/main/noetl/core/session/nats_session_store.py))

## Architecture

```
incoming request with session token
              │
              ▼
       NatsSessionStore.validate(token)
              │
       check NATS K/V (fast path)
              │
   ┌──────────┴──────────┐
   │                     │
   ▼ hit                  ▼ miss
SessionValidation         query PostgreSQL
(returned)                       │
                          ┌──────┴──────┐
                          ▼ found       ▼ not found
                       populate cache   SessionValidation(invalid)
                       return
```

- **PostgreSQL is the source of truth.** Sessions written to
  `noetl.keychain` (or whatever the deployment's session table is)
  during login.
- **NATS K/V is the cache.** TTL matches session expiration; entries
  auto-expire without explicit cleanup.
- **Version tracking** on K/V entries enables optimistic concurrency
  — a session refresh atomically increments the version, beating
  any stale cache entry.
- **Invalidation** — explicit logout writes a tombstone to K/V so
  the cache never returns the revoked session even if Postgres
  hasn't reflected the change yet.

## Public API

```python
from noetl.core.session import (
    NatsSessionStore,
    SessionData,
    SessionValidationResult,
)
```

### `NatsSessionStore`

```python
class NatsSessionStore:
    def __init__(
        self,
        bucket_name: str = "noetl-sessions",
        ttl_seconds: int = 86400,            # 24h default
        nats_url: Optional[str] = None,
    ): ...

    async def connect(self) -> None: ...
    async def close(self) -> None: ...

    async def put(self, token: str, session: SessionData, *, ttl: Optional[int] = None) -> int: ...
    async def get(self, token: str) -> Optional[SessionData]: ...
    async def invalidate(self, token: str) -> None: ...
    async def validate(self, token: str, *, validator: Callable) -> SessionValidationResult: ...
```

- `put` returns the revision number from K/V — the optimistic
  concurrency token for atomic refreshes.
- `validate(token, validator=...)` is the integration entry point:
  it tries the cache first, and on a cache miss calls the supplied
  `validator(token)` against Postgres (or any backing store),
  populates the cache from the result, and returns a typed result.

### `SessionData`

```python
@dataclass
class SessionData:
    token: str
    user_id: str
    tenant_id: str = "default"
    organization_id: str = "default"
    expires_at: datetime
    created_at: datetime
    metadata: dict[str, Any] = field(default_factory=dict)
    version: int = 1
```

### `SessionValidationResult`

```python
@dataclass
class SessionValidationResult:
    valid: bool
    session: Optional[SessionData]
    reason: Optional[str] = None        # "expired" | "revoked" | "not_found"
    from_cache: bool = False             # observability — was it a cache hit?
```

## NATS K/V bucket

The bucket is created lazily on first `connect()`:

```python
await js.create_key_value(KeyValueConfig(
    bucket=self.bucket_name,
    ttl=self.ttl_seconds,           # auto-expire matching session lifetime
    history=1,                       # we don't need history
    storage="file",
))
```

| Knob | Default | Effect |
|---|---|---|
| `bucket_name` | `"noetl-sessions"` | K/V bucket identifier. Override per-deployment for multi-tenant isolation. |
| `ttl_seconds` | `86400` (24h) | Default TTL on entries. Per-`put` TTL overrides via the `ttl=` kwarg. |
| `nats_url` | `os.environ["NATS_URL"]` | NATS endpoint. |

## Key validation

NATS K/V keys are restricted to `[-_/=.A-Za-z0-9]`. Session tokens
may contain other characters (UUIDs are fine; opaque base64 tokens
are not). The store normalizes tokens before use:

```python
_NATS_KEY_INVALID_RE = re.compile(r"[^-/_=.a-zA-Z0-9]")
```

Invalid characters are stripped or replaced — exact behavior
depends on the deployment's token format. UUID tokens (the typical
case) pass through cleanly.

## Cache hit / miss flow

`validate(token, validator=fn)`:

1. **Fast path** — call `get(token)`. If a session is returned and
   `session.expires_at > now()`, return
   `SessionValidationResult(valid=True, session=session, from_cache=True)`.
2. **Cache miss** — call `validator(token)` (typically a Postgres
   query). If it returns a `SessionData`, populate the cache via
   `put(token, session)` and return
   `SessionValidationResult(valid=True, session=session, from_cache=False)`.
3. **Validator returns None** — return
   `SessionValidationResult(valid=False, reason="not_found")`.
   Don't populate the cache (avoids stale negatives).

The `from_cache` field lets the server log cache hit ratio without
a separate metric — pipe it to the structured logger.

## Invalidation flow

`invalidate(token)`:

1. Delete the K/V entry for `token`.
2. (Optionally) write a short-lived tombstone — useful when the
   server runs multiple replicas and a stale read could race the
   delete. The tombstone has a tiny TTL (a few seconds) so it
   doesn't accumulate.

Postgres-side invalidation (revoking the row in the session table)
is the caller's responsibility — this method only manages the K/V
cache state. The PG → K/V coherence guarantee comes from logout
flows always doing both.

## Failure semantics

- **NATS unreachable** — `connect()` raises. The session store
  isn't usable in that state. Callers must fall back to Postgres
  directly. The server's auth layer typically does this with a
  circuit breaker.
- **K/V bucket missing** — auto-created on first connect.
- **Cache stale** — bounded by `ttl_seconds`. Worst case: a refreshed
  session presents the old token within TTL; the version check on
  refresh catches it. For total invalidation immediacy, call
  `invalidate()` explicitly.
- **K/V key collision** (two sessions normalize to the same key
  after stripping invalid chars) — accept as the cost of the K/V
  key constraint. Standard token formats (UUID, hex, alphanumeric
  base32) don't collide.

## Configuration

| Env var | Default | Effect |
|---|---|---|
| `NATS_URL` | `nats://localhost:4222` | NATS endpoint. |
| `NOETL_SESSION_BUCKET` | `noetl-sessions` | K/V bucket name (when constructor doesn't override). |
| `NOETL_SESSION_TTL_SECONDS` | `86400` | Default session TTL. |

## Operations

### "Sessions are randomly invalid"

Likely a clock skew between the NATS server, the NoETL server, and
the K/V TTL machinery. NATS uses the broker's clock; if the broker
clock is ahead of the application's clock, sessions can expire
"early" from the K/V perspective while the application thinks they
should still be valid. Use NTP on all nodes.

### "Cache hit ratio is low"

Check `from_cache` ratios in the auth-layer logs. Low hits usually
mean:

- TTL is set too short for the session's natural lifetime — bump
  `ttl_seconds` to match the session-table TTL.
- Tokens are being rotated faster than they're being reused —
  the cache pays off proportionally to per-session reuse.
- NATS K/V bucket is being recreated frequently (e.g., a deploy
  pattern that drops the bucket) — wiring the bucket as a
  long-lived JetStream object avoids this.

### "I want a different backing store"

The store interface is intentionally narrow. To swap in Redis,
Memcached, or a different K/V backend, implement the same five
methods (`connect`, `close`, `put`, `get`, `invalidate`, `validate`)
and wire it where the auth layer instantiates the session store.
The interface is stable enough to be a Protocol — adding the
formal Protocol is a planned refactor.

## Related

- [Messaging](messaging) — the same NATS JetStream surface the
  session store rides on (different client lifecycle, similar
  patterns)
- [Cache](cache) — adjacent NATS-K/V-backed cache for **execution
  state** (loop counters, completion counts). Separate bucket,
  same backend.
- [Credential API](credential) — Postgres-backed source of truth
  for credentials; the session table sits alongside in
  `noetl.keychain` / `noetl.session`
- [Auth](auth) — broader auth/credential resolution; sessions are
  one piece of that surface
