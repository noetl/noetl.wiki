# Storage

NoETL's **result storage subsystem**: tiered, backend-pluggable storage
for payloads that flow between playbook steps. Small payloads stay in
event envelopes; larger payloads are externalized to a backend tier and
referenced by `ResultRef` IDs so the event stream stays slim.

**Source:** [`noetl/core/storage/`](https://github.com/noetl/noetl/tree/main/noetl/core/storage)

## Tier model

Aligned with RisingWave's hot/warm/cold separation:

| Tier | Backend ID | Typical size | Use |
|---|---|---|---|
| Hot | `memory` | < 10 KB | In-process, step-scoped |
| Hot | `kv` | < 1 MB | NATS KV, execution-scoped |
| Warm | `disk` | ≥ 1 MB | Local SSD cache + async cloud spill |
| Cold | `s3` / `gcs` | unbounded | Durable cloud blob storage (S3-compatible endpoints supported) |
| Queryable | `db` | small-medium | PostgreSQL — for intermediate data callers want to SQL-query |

The deprecated `object` tier (NATS Object Store) is auto-mapped to
`disk` on load with a one-time deprecation warning.

## Scopes

A `ResultRef` carries a `Scope` enum that drives GC:

| Scope | Cleaned when |
|---|---|
| `step` | The producing step completes |
| `execution` | The playbook execution finishes (success or failure) |
| `workflow` | Parent execution finishes (persists across nested playbook calls) |
| `forever` | Never auto-cleaned |

The [`ScopeTracker`](https://github.com/noetl/noetl/blob/main/noetl/core/storage/scope_tracker.py)
records which `ResultRef`s belong to which scope. The
[`TempGarbageCollector`](https://github.com/noetl/noetl/blob/main/noetl/core/storage/gc.py)
walks the tracker and deletes objects from their backends.

## Core types

Exported from
[`noetl.core.storage`](https://github.com/noetl/noetl/blob/main/noetl/core/storage/__init__.py):

| Type | Purpose |
|---|---|
| `StoreTier` | Enum of tier identifiers (`memory`, `kv`, `disk`, `s3`, `gcs`, `db`). |
| `Scope` | Enum of lifecycle scopes (`step`, `execution`, `workflow`, `forever`). |
| `ResultRef` | MCP-compatible pointer to externalized data. Carries tier, scope, key, size, content-type, and an optional `IpcHint`. |
| `ResultRefMeta` | Inline metadata for a stored result (size, checksum, content type, etc.). |
| `IpcHint` | Optional reference to a same-host Arrow IPC shared-memory segment for zero-copy local access. |
| `Manifest` / `ManifestPart` | Aggregated reference set for pagination/loops. |
| `AnyRef` | Discriminated union of `ResultRef`, `Manifest`, or inline value. |
| `TempRef` / `TempRefMeta` | Legacy aliases of `ResultRef` / `ResultRefMeta`. |

## Result store

[`TempStore`](https://github.com/noetl/noetl/blob/main/noetl/core/storage/result_store.py)
(also exported as `ResultStore`) is the unified service callers use to
store, fetch, and resolve references. The default singleton is
`default_store` / `default_result_store`.

```python
from noetl.core.storage import ResultStore, default_result_store

# put — auto-selects tier via the StorageRouter
ref = await default_result_store.put(
    data=large_dict,
    scope="execution",
    content_type="application/json",
)

# get — returns the materialized value, hydrating from the right backend
value = await default_result_store.get(ref)

# resolve — recursively replaces nested refs inside a structured value
materialized = await default_result_store.resolve(envelope)
```

The store routes to the appropriate `StorageBackend` (see below) by
inspecting `ref.tier`. Inline values bypass the backend layer entirely.

## Tier selection — `StorageRouter`

[`StorageRouter`](https://github.com/noetl/noetl/blob/main/noetl/core/storage/router.py)
maps a `(size, scope, content_type)` triple to a tier. The default policy
follows the table above; pluggable routers can be installed via
`default_router` for custom workloads.

## Backend registry

Backends are pluggable. Built-in tiers are `memory`, `kv`, `disk`, `s3`,
and `gcs`. Register a custom backend in either of two ways:

```python
from noetl.core.storage import StorageBackend, register_backend


class AzureBlobBackend(StorageBackend):
    ...


register_backend("azure-blob", AzureBlobBackend)
```

Or set an env var that's resolved at first lookup:

```bash
export NOETL_STORAGE_BACKEND_AZURE_BLOB=mypkg.storage:AzureBlobBackend
```

The factory receives keyword arguments from the caller and must return a
`StorageBackend` instance — it may be a class or a function. To override
a built-in tier intentionally, call
`register_backend("s3", factory, replace=True)` or set the corresponding
env var (e.g., `NOETL_STORAGE_BACKEND_S3=mypkg.storage:MyS3Backend`).

`TempStore`, `artifact.get`, and the agent result-fallback resolution
all resolve KV/S3/GCS/DISK access through the registry, so plugin
backends participate in normal result storage, resolution, cleanup,
`nats-kv://` artifact reads, and direct disk-ref hydration.

## Arrow IPC helpers

[`noetl/core/storage/arrow_ipc.py`](https://github.com/noetl/noetl/blob/main/noetl/core/storage/arrow_ipc.py)
provides the language-neutral row ↔ Arrow IPC bridge used by the
[outbox](outbox) (Feather codec) and the [projector](projector)
(decoder):

| Helper | Returns |
|---|---|
| `rows_to_arrow_ipc(rows)` | `(stream_bytes, schema_digest, row_count)` — Arrow streaming IPC for pipe-style transport. |
| `arrow_ipc_to_rows(payload)` | `list[dict[str, Any]]` — decode streaming IPC. |
| `rows_to_arrow_feather(rows)` | `(file_bytes, schema_digest, row_count)` — Arrow Feather / file format used by the outbox at-rest. |
| `arrow_feather_to_rows(payload)` | `list[dict[str, Any]]` — decode Feather. |

The `schema_digest` is a SHA-256 over Arrow's serialized schema (not the
row values), so consumers can cheaply tell whether two frames share a
logical shape.

Media types are exported as `ARROW_STREAM_MEDIA_TYPE`
(`application/vnd.apache.arrow.stream`) and `ARROW_FEATHER_MEDIA_TYPE`
(`application/vnd.apache.arrow.file`).

## Tier 1.5 — IPC shared-memory cache

[`ArrowIpcSharedMemoryCache`](https://github.com/noetl/noetl/blob/main/noetl/core/storage/ipc_cache.py)
implements the v2 distributed-runtime spec's **Tier 1.5 zero-copy
data plane**. The data plane is **live since v2.91.x** and Phase 3
is **complete as of v2.92.0** (PR #587 closed the observability gap
with 7 Prometheus counters + a `summary["ipc"]` block on the
projector endpoint).

Producer + consumer wiring + graceful fallback + per-pod
observability all ship today. Broader producer adoption (promoting
the `python` and `http` tools to stage their results in IPC) is an
out-of-spec follow-up — not required by the v2 distributed-runtime
spec audit, tracked separately if a future round needs it.

### How it works

- The producing worker (e.g.
  [`cursor_worker.py`](https://github.com/noetl/noetl/blob/main/noetl/worker/cursor_worker.py))
  stages an Arrow RecordBatch in shared memory via
  `ArrowIpcSharedMemoryCache.put_arrow_ipc(payload, schema_digest=…)`.
  The call returns an `IpcHint(shm_name, byte_length, lease_expires_at,
  node_id, producer, schema_digest, row_count, media_type)`.
- The worker writes the same payload to the durable tier (S3 / GCS
  / disk) and embeds the `IpcHint` in `ResultRef.ipc` alongside the
  durable `ref`.
- The consuming worker resolves the `ResultRef` through the storage
  layer; [`TempStore.get_ipc_bytes`](https://github.com/noetl/noetl/blob/main/noetl/core/storage/result_store.py#L450)
  attempts the shared-memory read first
  (`ArrowIpcSharedMemoryCache.get(hint)`) and falls back to the
  durable tier when:
  - The hint is expired (`IpcHint.is_expired()`).
  - The hint belongs to a different node (cross-node consumption).
  - The shared-memory segment was evicted or unlinked.
- Per-segment lease defaults to 60 seconds
  (`NOETL_IPC_LEASE_SECONDS`). Cache budget defaults to 256 MiB
  (`NOETL_IPC_CACHE_BUDGET_BYTES`); when exceeded, the cache evicts
  least-recently-leased entries until the new payload fits.

### Stats and observability

`TempStore` tracks IPC counters at `self._ipc_stats` (read via
`temp_store.ipc_stats()` or the module-level
`default_ipc_stats()`):

| Counter | Increment trigger |
|---|---|
| `admit_attempts` | A producer calls `put_arrow_ipc(...)`. |
| `admit_success` | Admit landed bytes into shared memory + minted a hint. |
| `admit_failures` | Admit failed (budget exceeded, write error). |
| `read_attempts` | A consumer called `get_ipc_bytes` with a valid hint. |
| `read_hits` | Shared-memory read succeeded. |
| `read_misses` | Shared-memory read failed (expired / cross-node / unlinked). |
| `fallback_reads` | Consumer fell through to the durable tier (no hint, or miss). |

These are exposed via the [projector](projector)'s metrics endpoint
as `noetl_ipc_*_total` Prometheus counters and under
`summary["ipc"]` in the `/summary` JSON. The summary also computes
derived ratios:

- `admit_success_ratio = admit_success / admit_attempts`
- `read_hit_ratio = read_hits / read_attempts`
- `fallback_ratio = fallback_reads / (read_attempts + fallback_reads)`

A healthy multi-worker workload on the same node sees `read_hit_ratio`
close to `1.0`; cross-node workloads see most reads in
`fallback_reads`. Operators can use these to spot eviction storms
(rising `admit_failures` despite headroom in budget) or expired-
hint patterns (rising `read_misses`).

### Configuration

| Env var | Default | Effect |
|---|---|---|
| `NOETL_IPC_CACHE_BUDGET_BYTES` | `268435456` (256 MiB) | Total bytes the per-process cache can hold across all entries. |
| `NOETL_IPC_LEASE_SECONDS` | implicit (60s) | Default per-segment lease. Producers can override per-call. |
| `NOETL_NODE_ID` / `NODE_NAME` / `K8S_NODE_NAME` / `HOSTNAME` | first-set wins | Identifies the node — used by consumers to reject cross-node hints fast. |
| `NOETL_CURSOR_FRAME_IPC_NAMESPACE` | `noetl_frame` | Shared-memory namespace prefix when the cursor worker mints the cache. |

## Output extraction

[`noetl/core/storage/extractor.py`](https://github.com/noetl/noetl/blob/main/noetl/core/storage/extractor.py)
provides helpers callers use before storing:

| Helper | Purpose |
|---|---|
| `extract_output_select(payload, fields)` | Pull a configurable subset of fields from a structured result (drops everything else). |
| `estimate_size(value)` | Cheap byte-size estimate driving the inline-vs-externalize decision. |
| `should_externalize(value, threshold_bytes)` | Boolean check against the configured threshold. |
| `create_preview(value, max_bytes)` | Bounded, truncatable preview for logs and event-store `result` fields. |
| `DEFAULT_EXTRACT_FIELDS` | Default field set when no select is provided. |

## Related

- [Event Store](event_store) — events carry `ResultRef` IDs in
  `payload_ref` for externalized payloads
- [Outbox](outbox) — uses `rows_to_arrow_feather` to serialize event
  envelopes for transport
- [Projector](projector) — uses `arrow_feather_to_rows` to decode
- Spec: [noetl_distributed_runtime_spec.md](https://github.com/noetl/docs/blob/main/docs/features/noetl_distributed_runtime_spec.md)
  — Tier 1.5 Arrow IPC design (Phase 3)
