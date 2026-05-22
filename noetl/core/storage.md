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
is a placeholder cache for the v2 distributed-runtime spec's **Tier 1.5
zero-copy data plane**: when producer and consumer are on the same host,
the producing worker can stage an Arrow RecordBatch in shared memory and
embed an `IpcHint` in the `PayloadReference`. The consumer attempts the
zero-copy path first and falls back to durable Tier 3 if the segment
isn't available. The full Tier 1.5 wiring is still in flight — see the
[distributed runtime spec](https://github.com/noetl/docs/blob/main/docs/features/noetl_distributed_runtime_spec.md)
Phase 3.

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
