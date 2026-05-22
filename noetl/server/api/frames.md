# Frames API

Lease-based frame claim, heartbeat, and commit endpoints for the
event-sourced distributed runtime. Workers claim N frames from a stage,
heartbeat to extend their lease, and commit terminal output with a
durable reference. Powers the **frame-shaped cursor loops** of v2
distributed-runtime spec phase 1 — workers process row windows
(N=50 typical) instead of single rows, dropping command-event
amplification ~10×.

**Source:** [`noetl/server/api/frames/`](https://github.com/noetl/noetl/tree/main/noetl/server/api/frames)
([endpoint.py](https://github.com/noetl/noetl/blob/main/noetl/server/api/frames/endpoint.py),
[schema.py](https://github.com/noetl/noetl/blob/main/noetl/server/api/frames/schema.py))

## Status

- **Phase:** v2 distributed-runtime spec phase 1 (frame-shaped cursor
  loops). The `noetl.stage` / `noetl.frame` tables are owned by the
  server schema migrations; this API operates on them.

## Endpoints

| Method + path | Body | Purpose |
|---|---|---|
| `POST /stages/{stage_id}/frames/claim` | `FrameClaimRequest` | Claim or lazily mint frame leases for a stage. |
| `POST /frames/{frame_id}/heartbeat` | `FrameHeartbeatRequest` | Extend the lease on a claimed / running frame. |
| `POST /frames/{frame_id}/commit` | `FrameCommitRequest` | Commit terminal frame output (success or failure). |

All three are mounted under the `frames` tag.

## Schemas ([schema.py](https://github.com/noetl/noetl/blob/main/noetl/server/api/frames/schema.py))

### `FrameClaimRequest`

```python
class FrameClaimRequest(BaseModel):
    worker_id: str                                # required, non-empty
    command_id: Optional[int] = None              # claim arrived from a specific command
    requested_count: int = 1                      # 1..100
    lease_seconds: int = 60                       # 5..3600
    cursor: dict[str, Any] = {}                   # producer/source locality + paging cursor
    frame_policy: dict[str, Any] = {}             # recovery policy + frame sizing knobs
    locality: dict[str, Any] = {}                 # target locality (region, zone, …)
```

### `FrameHeartbeatRequest`

```python
class FrameHeartbeatRequest(BaseModel):
    worker_id: str                                # must match the claiming worker
    lease_seconds: int = 60                       # 5..3600 — new lease window
    status: str = "RUNNING"                       # CLAIMED → RUNNING is typical
```

### `FrameCommitRequest`

```python
class FrameCommitRequest(BaseModel):
    worker_id: str
    status: str = "COMPLETED"                     # COMPLETED | FAILED
    cursor: dict[str, Any] = {}                   # advanced cursor for downstream stages
    row_count: int = 0                            # rows processed inside the frame (≥0)
    output_ref: Optional[dict[str, Any]] = None   # durable + optional IPC reference
    events_emitted: int = 0
    error: Optional[str] = None                   # only when status=FAILED
```

#### IPC hints require a durable ref

`FrameCommitRequest` validates that if `output_ref` carries an IPC hint
(same-node shared-memory pointer), it must **also** include a durable
`ref` / `uri` / `locator`. IPC is a cache hint only — replay and
projectors must be able to reproduce state after cache GC. The
validation lives in
[`schema._has_ipc_hint`](https://github.com/noetl/noetl/blob/main/noetl/server/api/frames/schema.py#L13-L20) /
[`_has_durable_reference`](https://github.com/noetl/noetl/blob/main/noetl/server/api/frames/schema.py#L23-L31).

Valid durable locators are either non-`noetl://` URIs (delegated to the
caller) or parseable `noetl://…` Unified Resource Locators. Invalid
`noetl://` strings raise `ResourceLocatorError`.

## Lifecycle

```
   worker                            server
     │                                 │
     │ POST claim ────────────────────►│
     │                                 │  load stage (must be OPEN/RUNNING)
     │                                 │  resolve / mint frame_id
     │                                 │  insert frame.claimed event
     │                                 │  enqueue outbox (if mirror enabled)
     │◄──── frame_id + lease_ends_at ──│
     │                                 │
     │ ─── work the frame ───          │
     │                                 │
     │ POST heartbeat ────────────────►│  bump lease_ends_at
     │◄──── new lease_ends_at ─────────│
     │                                 │
     │ POST commit ──────────────────►│  status=COMPLETED/FAILED
     │                                 │  validate output_ref durability
     │                                 │  insert frame.committed event
     │                                 │  enqueue outbox
     │◄──── final frame snapshot ──────│
```

Each terminal frame transition emits an event via
[`canonical_event_checksum`](event_store#eventrecord-envelope) so the
[projector](projector) can fold frame state and the
[replay API](replay) can reconstruct it. Outbox enqueue is gated by
the same `NOETL_EVENT_MIRROR_ENABLED` flag used by the
[event store](event_store).

## Locality and topology

Frames carry a **source locality** (producer's region/zone) inferred
from the cursor and a **target locality** in the claim request. The
server computes a `placement_evaluation(source, target, max_distance)`
via
[`noetl.core.runtime.topology`](https://github.com/noetl/noetl/blob/main/noetl/core/runtime/topology.py)
and stores the result in the frame event metadata. This is the substrate
for Phase 4 topology-aware scheduling — today's events carry the
placement decision so projectors and dashboards can see which frames
ran cross-zone vs. local.

## Idempotency

The endpoint resolves claim idempotency via:

1. `(stage_id, worker_id, cursor)` claim-key lookup
   (`_load_frame_by_claim_key`).
2. If a frame is already CLAIMED by this `worker_id`, return it
   verbatim — duplicate claims are not minted.
3. If a frame is CLAIMED by a different worker, return HTTP 409 with
   `_frame_conflict_detail`.

Heartbeat and commit refuse to operate on frames not owned by the
calling `worker_id` (HTTP 409). The reasoning matches the
[command reaper](command_reaper) pattern: the server, not the worker,
arbitrates ownership.

## Configuration

Frames-specific configuration is minimal because most knobs live in the
stage's `frame_policy` JSON. The notable env var:

| Env var | Default | Effect |
|---|---|---|
| `NOETL_EVENT_MIRROR_ENABLED` | `false` | Same flag as the [event store](event_store) — when on, every frame event is enqueued in the outbox for projector consumption. |

`frame_policy` (per-stage) controls recovery semantics:
- `recovery_policy` (`requeue` / `cancel` / `abort` on lease expiry)
- Frame sizing hints used when minting new frames

## Related

- [Event Store](event_store) — emits the `frame.claimed`,
  `frame.heartbeat`, `frame.committed` events
- [Outbox](outbox) — mirrors frame events to NATS for the projector
- [Projector](projector) — folds frame events into projection state
- [Replay](replay) — `projection="frame"` returns the folded frame
  surface
- [Storage](storage) — `output_ref` IPC hints map to the Tier 1.5
  shared-memory cache
- [Command Reaper](command_reaper) — same self-healing pattern, applied
  to the command lifecycle one level above frames
- Spec: [noetl_distributed_runtime_spec.md](https://github.com/noetl/docs/blob/main/docs/features/noetl_distributed_runtime_spec.md)
  Phase 1 (frame-shaped cursor loops)
