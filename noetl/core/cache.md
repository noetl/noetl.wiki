# Cache

`noetl.core.cache.nats_kv.NATSKVCache` — NATS-JetStream-K/V-backed
**distributed cache for execution state**. Replaces the legacy
in-memory cache so multiple server pods can coordinate on loop
metadata, completion counters, and execution-scoped pointers.
Sized for **small metadata only** — actual result data lives in
the [Event Store](event_store) or the [Storage](storage) tier.

**Source:** [`noetl/core/cache/`](https://github.com/noetl/noetl/tree/main/noetl/core/cache)
([`nats_kv.py`](https://github.com/noetl/noetl/blob/main/noetl/core/cache/nats_kv.py))

## ⚠️ NATS K/V has a 1MB max value size

The module docstring is explicit:

> NATS K/V has a 1MB max value size limit. This module stores ONLY:
> - Loop metadata (collection_size, iterator, mode)
> - Completion counts (completed_count integer)
> - Pointers/references (event_id, execution_id)
>
> **NEVER store actual result values in NATS K/V** — they are stored
> in the event table and retrieved via the aggregate service when
> needed.

Result data uses the [Storage](storage) tier (memory → kv → disk →
s3/gcs/db); the cache here is purely for **control-flow state** the
server needs to read and write frequently without round-tripping to
Postgres on every call.

## What's cached

| Use case | Key shape | Value |
|---|---|---|
| Loop metadata | `loop/<execution_id>/<step_name>` | `{collection_size, iterator_name, mode}` |
| Completion counters | `loop/<execution_id>/<step_name>/completed` | `<int>` — how many iterations finished |
| Iteration pointers | `loop/<execution_id>/<step_name>/iter/<i>` | `{event_id, status}` — pointer to the per-iteration event |
| Execution checkpoints | `exec/<execution_id>/checkpoint` | `{last_event_id, last_step}` — for fast resume |
| Workflow phase | `exec/<execution_id>/phase` | `<str>` — current high-level phase |

Specific bucket layouts evolve; the rule is constant: **metadata
pointing at events, never result payloads**.

## Public API

```python
from noetl.core.cache.nats_kv import NATSKVCache

cache = NATSKVCache()
await cache.connect()

# Generic K/V operations
await cache.put(bucket, key, value, ttl_seconds=None)
revision = await cache.put_if_match(bucket, key, value, expected_revision)
value, revision = await cache.get(bucket, key)
keys = await cache.keys(bucket, pattern=None)
await cache.delete(bucket, key)

# Loop-specific helpers
await cache.increment_completion(execution_id, step_name)
count = await cache.get_completion_count(execution_id, step_name)

await cache.close()
```

## Key normalization

NATS K/V keys are restricted to `[-_/=.A-Za-z0-9]`. The cache
sanitizes inputs:

```python
_NATS_KEY_INVALID_RE = re.compile(r"[^-/_=.a-zA-Z0-9]")
```

Invalid characters are replaced with `_` to keep keys deterministic.
The `/`-delimited structure is preserved — NATS K/V treats it as
hierarchical for `keys(pattern=...)` filtering.

## Value encoding

Values are JSON-encoded on write, JSON-decoded on read:

```python
async def put(self, bucket, key, value, ttl_seconds=None):
    payload = json.dumps(value, default=str).encode("utf-8")
    if len(payload) > 1_000_000:
        raise ValueError(f"value too large for K/V: {len(payload)} bytes (max 1MB)")
    ...
```

The 1MB ceiling is enforced client-side — if you hit it, you're
storing the wrong thing; move it to the [Storage](storage) tier and
keep the reference here.

Datetimes are serialized with `default=str` (ISO 8601). UUIDs are
serialized via `str()`. Anything else non-JSON raises at
serialization time.

## Optimistic concurrency

`put_if_match(bucket, key, value, expected_revision)` performs a
compare-and-swap update. The NATS K/V revision number is the
optimistic concurrency token:

```python
# read with current revision
value, rev = await cache.get(bucket, key)

# update only if nobody else wrote since
new_rev = await cache.put_if_match(bucket, key, modified_value, expected_revision=rev)
# returns new revision on success, raises ConcurrencyError on stale rev
```

Used by the loop-completion increment helper to safely increment
across multiple server pods racing on the same loop step.

## Bucket lifecycle

Buckets are created lazily on first use with sensible defaults:

| Setting | Default | Notes |
|---|---|---|
| `ttl` | per-bucket | Bucket-level TTL applies if no per-key TTL. |
| `history` | `1` | We don't need history; saves storage. |
| `storage` | `"file"` | Persistent across NATS restarts. |
| `max_value_size` | 1 MB | NATS hard ceiling. |
| `max_bucket_size` | unset | No global cap unless deployment sets one. |

Bucket names are convention-based:

- `noetl-loop-state` — loop metadata + completion counters
- `noetl-exec-state` — execution-level checkpoints
- `noetl-aggregate` — pending aggregation pointers

Deployments can rename via env vars (typically prefixed with the
cluster identifier for multi-cluster isolation).

## Lifecycle

```python
cache = NATSKVCache()
await cache.connect()        # connects + caches bucket handles

# ... use ...

await cache.close()          # closes NATS client
```

In long-running processes (the server), the cache is initialized
once at lifespan startup and reused — there's no per-request
connect/disconnect cycle.

## Comparison: cache vs. session store vs. messaging

All three use NATS JetStream, but at different layers:

| Module | NATS surface | Purpose |
|---|---|---|
| [Cache](cache) | K/V bucket(s) | Execution-state metadata, completion counters. |
| [Session Store](session) | K/V bucket | Session tokens with PG fallback. |
| [Messaging](messaging) | JetStream streams + consumers | Event mirror stream, command notifications. |

The three are deliberately separate clients with separate connection
pools — they have different reliability requirements (the messaging
layer must survive K/V outages; the cache can degrade to Postgres
reads on K/V outage; the session store always falls back to PG).

## Failure semantics

- **NATS unreachable** — operations raise. The server's calling
  layer either retries with backoff or falls back to Postgres
  (e.g., loop completion counts can be reconstructed from the
  event stream — slow, but correct).
- **K/V bucket missing** — auto-created on first use.
- **Value too large** — `ValueError` at `put()`. Move the payload
  to the [Storage](storage) tier; keep only the reference in the
  cache.
- **Stale read** — bounded by per-bucket TTL. Optimistic-concurrency
  paths use the revision token to detect and retry.

## Configuration

| Env var | Default | Effect |
|---|---|---|
| `NATS_URL` | `nats://localhost:4222` | NATS endpoint. |
| `NOETL_CACHE_LOOP_BUCKET` | `noetl-loop-state` | Loop-metadata bucket name. |
| `NOETL_CACHE_EXEC_BUCKET` | `noetl-exec-state` | Execution-state bucket name. |
| `NOETL_CACHE_DEFAULT_TTL_SECONDS` | matches execution lifetime | Default TTL on bucket entries. |

## Operations

### "I see 'value too large for K/V' errors"

Code is trying to store result data, not metadata. Find the call
site and route the data through the [Storage](storage) tier. Keep
only a `ResultRef` (or just the event_id + offset) in the cache.

### "Cache state survived a restart but is stale"

NATS K/V's `storage: "file"` mode persists across restarts. If the
cache is stale after a restart, either:

- The cache contains pointers to events that no longer exist
  (e.g., test data wiped from `noetl.event`) — the consumer should
  fall back to Postgres for the actual value.
- TTL was set too high for the cache's purpose. Tighten via
  `NOETL_CACHE_DEFAULT_TTL_SECONDS`.

### "Multiple pods are racing on completion counts"

The completion-count helpers use `put_if_match` with the K/V
revision number. Concurrent incrementers retry on stale revisions —
expect some log noise, but the final count is correct.

### "I want to inspect cache state"

```bash
nats kv ls noetl-loop-state                # list keys
nats kv get noetl-loop-state <key>         # read value
nats kv del noetl-loop-state <key>         # force-delete
```

Useful for ops investigations into stuck loops.

## Related

- [Session Store](session) — neighbor; same NATS K/V backend, but
  serves auth sessions, not execution state
- [Messaging](messaging) — JetStream streams and consumers, separate
  client layer
- [Event Store](event_store) — authoritative source. Cache holds
  pointers; payloads live here.
- [Storage](storage) — for non-metadata result data
- [Workflow](workflow) — loop iteration / aggregation reads
  completion counters from this cache
