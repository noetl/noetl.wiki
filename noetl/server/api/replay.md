# Replay API

In-process replay folding: reconstruct lightweight state from canonical
events. The HTTP surface is `GET /api/replay/state`; the underlying
[`fold_replay_state`](https://github.com/noetl/noetl/blob/main/noetl/server/api/replay/service.py)
kernel is shared with the out-of-process [projector](projector), so
both produce identical projection state for the same input.

**Source:** [`noetl/server/api/replay/`](https://github.com/noetl/noetl/tree/main/noetl/server/api/replay)
([endpoint.py](https://github.com/noetl/noetl/blob/main/noetl/server/api/replay/endpoint.py),
[service.py](https://github.com/noetl/noetl/blob/main/noetl/server/api/replay/service.py),
[event_reader.py](https://github.com/noetl/noetl/blob/main/noetl/server/api/replay/event_reader.py),
[payload_resolver.py](https://github.com/noetl/noetl/blob/main/noetl/server/api/replay/payload_resolver.py),
[types.py](https://github.com/noetl/noetl/blob/main/noetl/server/api/replay/types.py))

## Status

- **Phase:** v2 distributed-runtime spec phase 0 (canonical-event
  baseline). Snapshot selection, full payload resolution, and schema
  upcasters land in later phases.
- **HTTP route:** `GET /api/replay/state` (FastAPI, prefix `/replay`).

## `GET /api/replay/state`

Reconstructs the folded projection state for one execution.

### Query parameters

| Name | Type | Required | Notes |
|---|---|---|---|
| `execution_id` | `int` | yes | The NoETL execution to replay. |
| `tenant_id` | `str` | no — default `"default"` | Tenant boundary. |
| `organization_id` | `str` | no — default `"default"` | Organization boundary. |
| `as_of_event_id` | `int` | no | Replay through this event id (inclusive). |
| `as_of_position` | `int` | no | Alias for event-position cutoff. |
| `as_of_time` | `datetime` | no | Replay through this event_time. |
| `projection` | `str` | no — default `"all"` | One of: `execution`, `frame`, `loop`, `business_object`, `all`. |
| `limit` | `int` | no — default `10000`, range `[1, 100000]` | Max events to fold. |
| `resolve_payloads` | `bool` | no — default `false` | When `true`, hydrate `payload_ref` IDs to bounded verification summaries. |

Exactly one of `as_of_event_id` / `as_of_position` / `as_of_time` may be
set. Passing more than one returns HTTP 400.

### Response

```json
{
  "execution_id": 12345,
  "tenant_id": "default",
  "organization_id": "default",
  "projection": "all",
  "version": 42,
  "checksum": "<sha256 over canonical fold>",
  "state": { /* projection-specific shape */ },
  "projection_checksums": {
    "execution": "...",
    "stages": "...",
    "frames": "...",
    "commands": "...",
    "business_objects": "...",
    "loops": "..."
  },
  "upcaster_registry_digest": "...",
  "events_read": 387
}
```

The checksum is computed over a canonical JSON serialization of the
folded state, so replay is deterministic — two calls with the same
inputs return the same checksum.

## Building blocks

### `ReplayCutoff` ([types.py](https://github.com/noetl/noetl/blob/main/noetl/server/api/replay/types.py))

```python
@dataclass(frozen=True)
class ReplayCutoff:
    as_of_event_id: Optional[int] = None
    as_of_position: Optional[int] = None
    as_of_time: Optional[datetime] = None
```

Exactly one field is normally set. Service-layer code that calls
`fold_replay_state` directly can pass any combination, but the HTTP
endpoint rejects multiple cutoffs.

### `ReplaySnapshotSeed`

```python
@dataclass(frozen=True)
class ReplaySnapshotSeed:
    aggregate_id: str
    aggregate_type: str
    version: int
    checksum: str
    state: dict[str, Any]
    meta: dict[str, Any]
```

A snapshot used as a replay starting point. Snapshots are accelerators,
not authoritative state — the replay service ignores snapshots whose
`upcaster_registry_digest` (recorded in `state` or `meta`) doesn't
match the current registry. See
`replay_snapshot_is_compatible(snapshot_seed, upcaster_registry_digest=...)`.

### Event reader

[`ReplayEventReader`](https://github.com/noetl/noetl/blob/main/noetl/server/api/replay/event_reader.py)
abstracts how events are pulled for a given cutoff. The default
`PostgresReplayEventReader` reads from `noetl.event` ordered by
`(stream_version, event_id)`. Custom readers can be plugged for tests.

### Payload resolver

[`ReplayPayloadResolver`](https://github.com/noetl/noetl/blob/main/noetl/server/api/replay/payload_resolver.py)
optionally hydrates `payload_ref` IDs into bounded summaries when the
endpoint is called with `resolve_payloads=true`. The default
`TempStoreReplayPayloadResolver` calls back into the
[storage layer](storage); the `replay_payload_ref_locator` helper
extracts ref IDs from event envelopes.

This is bounded by design — Phase 0 surfaces lineage and small
verification summaries, not full payloads. The intent is to keep
replay cheap; callers that need the actual payload should fetch it via
the result-store API.

### Upcaster registry

[`noetl.core.replay.EventUpcasterRegistry`](https://github.com/noetl/noetl/blob/main/noetl/core/replay)
maps `(schema_name, schema_version)` to upcaster functions that lift
older event shapes into the current shape before folding. The registry
exposes a digest hash so projections and snapshots can be invalidated
when the registry changes.

### `fold_replay_state(events, *, tenant_id, organization_id, execution_id, projection)`

The folding kernel. Iterates events in `stream_version` order, applies
upcasters, accumulates per-surface state (execution / stages / frames /
commands / business_objects / loops), and emits a final dict containing
all six surfaces. Each surface gets its own checksum; the top-level
checksum is over the canonical serialization of the whole projection.

Surfaces tracked (`PROJECTION_CHECKSUM_SURFACES`):

```python
("execution", "stages", "frames", "commands", "business_objects", "loops")
```

The `projection` parameter selects which surface is the *focus* — e.g.,
`projection="frame"` keeps the frames surface as the primary state and
drops the others from the response body. `projection="all"` returns
every surface.

## Relationship to the projector

The out-of-process [projector worker](projector) does **not** call this
HTTP endpoint. It imports `fold_replay_state` directly and writes the
result into `noetl.projection` via the
[projection store](projection_store), so projections produced offline
match what `/api/replay/state` produces on demand.

That keeps two important invariants:

1. **Determinism.** Both paths fold the same events with the same
   upcaster registry → same checksum. A regression test can compare
   `noetl.projection.checksum` against
   `GET /api/replay/state?execution_id=...&projection=all` → checksum.
2. **Single source of truth for the fold logic.** New event types or
   schema upcasters land in one place and immediately apply to both
   replay and projector.

## Related

- [Projector](projector) — reuses `fold_replay_state` for out-of-process
  projection writes
- [Projection Store](projection_store) — durable home of folded state
- [Event Store](event_store) — canonical source of events
- [Storage](storage) — payload-ref hydration backend
- Spec: [noetl_distributed_runtime_spec.md](https://github.com/noetl/docs/blob/main/docs/features/noetl_distributed_runtime_spec.md)
