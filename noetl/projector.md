# Projector

> **Legacy / reference.** Production runs the Rust stack
> ([noetl-worker](https://github.com/noetl/worker) v5.81+); projection is owned
> by the Rust off-server state builder. The Python `python -m noetl.projector`
> worker described here is no longer the production runtime and is retained for
> reference. The `noetl` PyPI package (v5+) is the CLI, not this service. See
> [ai-meta#201](https://github.com/noetl/ai-meta/issues/201).
>
> **Why it is still in the tree.** It cannot simply be deleted: the DSL
> engine `noetl/core` — which has no Rust equivalent and is under active
> development — imports these service modules. Untangling those import
> edges is tracked as
> [ai-meta#207](https://github.com/noetl/ai-meta/issues/207).

Out-of-process NATS JetStream consumer that decodes event envelopes,
folds them into replay-state projections, and writes the result to the
[projection store](projection_store). Runs as a StatefulSet of
horizontally-shardable workers — one worker per shard, shard ownership
keyed off `execution_id`.

**Sources:**
- Entry point: [`noetl/projector/`](https://github.com/noetl/noetl/tree/main/noetl/projector)
  ([__main__.py](https://github.com/noetl/noetl/blob/main/noetl/projector/__main__.py))
- Worker primitives: [`noetl/core/projector/nats_worker.py`](https://github.com/noetl/noetl/blob/main/noetl/core/projector/nats_worker.py)
- Replay-state folding service: [`noetl/core/projector/service.py`](https://github.com/noetl/noetl/blob/main/noetl/core/projector/service.py)
  (reuses `noetl.server.api.replay.service.fold_replay_state` so in-process
  and out-of-process projection produce identical state)
- Metrics surface: [`noetl/core/projector/metrics.py`](https://github.com/noetl/noetl/blob/main/noetl/core/projector/metrics.py)

## Status

- **Worker:** `python -m noetl.projector`
- **Phase:** v2 distributed-runtime spec phase 2 (projector StatefulSet
  behind NATS durable consumers).

## Architecture

```
                    NATS JetStream stream NOETL_EVENTS
                          subject "noetl.events.>"
                                  │
                ┌─────────────────┼─────────────────┐
                │ pull, durable   │ pull, durable   │ pull, durable
                │ consumer        │ consumer        │ consumer
                ▼                 ▼                 ▼
        ┌─────────────┐   ┌─────────────┐   ┌─────────────┐
        │ projector-0 │   │ projector-1 │   │ projector-N │   StatefulSet
        │ shard 0/N   │   │ shard 1/N   │   │ shard N/N   │
        └──────┬──────┘   └──────┬──────┘   └──────┬──────┘
               │ owns events where execution_id %  │
               │ shard_count == shard_index        │
               ▼                                   ▼
          ReplayStateProjector.project()  ──►  noetl.projection
                                                noetl.projection_snapshot
```

Per notification:

1. `NATSCommandSubscriber` pulls a batch; payload is decoded via
   `decode_projector_notification()`. Accepted formats: JSON, or Arrow
   Feather (used by the [outbox](outbox) publisher path). Decode
   failures bump `decode_errors_total` and NAK.
2. `_extract_events()` normalizes the notification to a list of event
   dicts. The notification may carry one event, an `events: [...]`
   batch, or be a single event-shaped envelope at the top level.
3. Each event is classified by `_shard_decision`: `owned` if
   `int(execution_id) % shard_count == shard_index`, `unowned` if
   assigned to another shard, `unshardable` if `execution_id` is missing
   or non-integer. Unshardable events are counted but ACKed (dropping
   them on the floor would block the consumer; reprocessing them is
   harmless given idempotent writes).
4. `ReplayStateProjector.project()` groups events by
   `(tenant_id, organization_id, execution_id)`, sorts by
   `(stream_version, event_id)`, calls `fold_replay_state(...)`, builds
   a `ProjectionRecord(projection_id="execution/<id>/<projection>",
   projection_type="replay_state:<projection>", version=...)`, and
   calls `save_projection()`. Returns the list of records that
   actually changed (the projection store's version-monotonic upsert
   drops stale replays).
5. Successful batches are ACKed. Failures bump `errors_total` and bubble
   up to the subscriber, which NAKs with backoff per its own policy.

## Running

```bash
# Defaults: stream=NOETL_EVENTS, subject="noetl.events.>", shard 0 of 1.
python -m noetl.projector

# Local dev — single shard, metrics on :9100.
python -m noetl.projector \
    --nats-url nats://localhost:30422 \
    --shard-id noetl-projector-0 \
    --shard-count 1 \
    --metrics-port 9100

# Production — pick up shard_id from $HOSTNAME (StatefulSet convention).
HOSTNAME=noetl-projector-3 \
NOETL_PROJECTOR_SHARD_COUNT=8 \
NOETL_PROJECTOR_NATS_URL=nats://noetl:noetl@nats.nats.svc.cluster.local:4222 \
NOETL_PROJECTOR_METRICS_PORT=9100 \
    python -m noetl.projector
```

The worker calls `PostgresProjectionStore.ensure_schema()` at startup. If
the database role lacks DDL privilege the call is logged and skipped —
production deployments should pre-apply the
[projection schema](projection_store) via a migration.

## Configuration

All settings can be supplied via env var, CLI flag, or both — CLI wins.

| Env var | CLI | Default | Effect |
|---|---|---|---|
| `NOETL_PROJECTOR_NATS_URL` / `NATS_URL` | `--nats-url` | `nats://noetl:noetl@nats.nats.svc.cluster.local:4222` | NATS endpoint. |
| `NOETL_PROJECTOR_NATS_STREAM` | `--stream` | `NOETL_EVENTS` | JetStream stream name. |
| `NOETL_PROJECTOR_NATS_SUBJECT` | `--subject` | `noetl.events.>` | Subject filter. |
| `NOETL_PROJECTOR_NATS_CONSUMER` | `--consumer` | = `shard_id` | Durable consumer name. Must be stable across restarts. |
| `NOETL_PROJECTOR_SHARD_ID` / `NOETL_SHARD_ID` / `HOSTNAME` | `--shard-id` | `noetl-projector-0` | Stable shard identity. The trailing integer in the id determines the shard index. |
| `NOETL_PROJECTOR_SHARD_COUNT` | `--shard-count` | `1` | Total shard count. Strict invariant: `shard_index < shard_count`. |
| `NOETL_PROJECTOR_MAX_INFLIGHT` | — | `8` | Max events being folded concurrently. |
| `NOETL_PROJECTOR_NATS_MAX_ACK_PENDING` | — | `64` | JetStream max-ack-pending on the consumer. |
| `NOETL_PROJECTOR_NATS_FETCH_TIMEOUT_SECONDS` | — | `30.0` | Pull fetch timeout. |
| `NOETL_PROJECTOR_NATS_FETCH_HEARTBEAT_SECONDS` | — | `5.0` | Pull heartbeat interval. |
| `NOETL_PROJECTOR_METRICS_HOST` | `--metrics-host` | `0.0.0.0` | Metrics HTTP bind host. |
| `NOETL_PROJECTOR_METRICS_PORT` | `--metrics-port` | unset | When set, exposes `/metrics`, `/summary`, `/health`. When unset, no HTTP server is started. |

`__post_init__` on `ProjectorWorkerSettings` enforces the invariants — bad
config fails fast at startup, not at first message.

## Sharding model

- `shard_id` is a free-form string but must end in a non-negative integer.
  `noetl-projector-3` → shard_index `3`. Anything without a trailing digit
  resolves to `0`.
- Every projector replica receives every event in its consumer's subject
  filter; the replica decides ownership locally by
  `execution_id % shard_count == shard_index`. This means rebalancing on
  `shard_count` change requires every replica to use the new count
  simultaneously — otherwise the same execution gets folded twice (still
  safe thanks to version-monotonic upserts) or zero times (projection
  goes stale).
- Events with no `execution_id` are tagged `unshardable`, counted in
  metrics, and ACKed without folding. They never produce projection rows.

## Frame projections

When the folded state contains a non-empty `frames` surface (i.e.,
the batch carries `frame.*` events or events with `meta.frame_id`),
the projector also writes **per-frame** projection records in
addition to the per-execution one. Lets the GUI, ops dashboards,
and the [Frames API](frames) tooling read individual frame state
directly without fanning out from the execution record.

### Record shape

| Field | Value |
|---|---|
| `projection_id` | `frame/<frame_id>/<projection>` (e.g., `frame/4242/all`). |
| `projection_type` | `replay_state:frame:<projection>`. |
| `tenant_id` / `organization_id` / `execution_id` | Carried from the originating events. |
| `version` | Max `stream_version` (or `event_id` fallback) across this frame's events in the batch. |
| `source_event_id` | Last `event_id` for the frame. |
| `state` | `{frame_id, stage_id, parent_frame_id, frame: <fold slice>, projection_checksums, upcaster_registry_digest}`. The `frame` block is the per-frame slice from `fold_replay_state`'s `state["frames"][frame_id]`. |
| `meta` | `event_count`, `event_time_watermark`, `projected_at`, `projection_lag_ms`, `frame_id`, `stage_id`, `command_id`, `parent_frame_id`, `frame_status`, plus the standard `projector` / `projection_checksums` / `source_event_id` keys. |

The fold itself runs **once** per execution — frame slices are
extracted from `state["frames"]` after the fold completes, so per-frame
checksums stay consistent with the per-execution checksum bundle and
double folding is avoided.

### Monotonic upserts

The [projection store's](projection_store) version check applies
per-frame too: a stale `frame.dispatched` event that arrives *after*
a `frame.committed` write doesn't overwrite the row. Late writes are
counted in `noetl_projector_frame_projection_stale_records_total`.

### Additive behavior

Per-frame writes are **additive** — the per-execution record is
unchanged and always written when the batch has any execution events.
Operators don't need a second projector worker for the frame surface.

If a deployment specifically doesn't want frame projections (e.g.,
storage-bound) it can set the projector's `projection` configuration
to `execution`, which causes the fold to return an empty
`state["frames"]` and skips per-frame writes entirely.

## Metrics

When `--metrics-port` / `NOETL_PROJECTOR_METRICS_PORT` is set, an HTTP
server runs in a daemon thread exposing:

- `GET /metrics` — Prometheus text exposition, with labels
  `shard_id`, `shard_index`, `shard_count`, `consumer`, `stream`,
  `subject`.
- `GET /summary` — JSON snapshot with action/batch/error sub-summaries,
  useful for `curl | jq` debugging.
- `GET /health` — `200 ok\n` once the server is up.

### Key metrics

| Metric | Type | Meaning |
|---|---|---|
| `noetl_projector_notifications_total` | counter | NATS notifications handled. |
| `noetl_projector_events_owned_total` / `_unowned_total` / `_unshardable_total` | counter | Shard-routing breakdown. |
| `noetl_projector_projection_records_total` | counter | Per-execution projections actually written (stale replays excluded). |
| `noetl_projector_projection_stale_records_total` | counter | Per-execution groups whose write was dropped because a newer version exists. |
| `noetl_projector_frame_projection_records_total` | counter | Per-frame projections actually written. |
| `noetl_projector_frame_projection_stale_records_total` | counter | Per-frame writes dropped by the monotonic upsert. |
| `noetl_projector_errors_total` / `_decode_errors_total` / `_projection_errors_total` | counter | Failure classes. |
| `noetl_ipc_admit_attempts_total` / `_admit_success_total` / `_admit_failures_total` | counter | Tier 1.5 producer-side admits — see [Storage § Tier 1.5](storage#tier-15--ipc-shared-memory-cache). |
| `noetl_ipc_read_attempts_total` / `_read_hits_total` / `_read_misses_total` / `_fallback_reads_total` | counter | Tier 1.5 consumer-side reads. The `/summary` JSON also exposes `summary["ipc"]["read_hit_ratio"]` and `["fallback_ratio"]`. |
| `noetl_projector_acknowledged_notifications_total` / `_redelivery_requests_total` / `_terminated_notifications_total` | counter | Subscriber terminal actions. |
| `noetl_projector_last_projection_lag_milliseconds` | gauge | Latest fold's lag from event-time watermark to write time. |
| `noetl_projector_max_projection_lag_milliseconds` | gauge | Max observed lag since process start. |
| `noetl_projector_last_success_unixtime` / `_last_error_unixtime` | gauge | Liveness hints. |

The `/summary` payload aggregates these into `actions`, `batch`, and
`errors` sub-objects with derived ratios (e.g., `ack_ratio`,
`stale_projection_ratio`) suitable for one-shot operator checks.

## Operations

### "Is the projector keeping up?"

```bash
curl -s :9100/summary | jq '.summary | {
  notifications_total,
  lag_ms: .last_projection_lag_milliseconds,
  max_lag_ms: .max_projection_lag_milliseconds,
  stale_ratio: .batch.stale_projection_ratio,
  ack_ratio: .actions.ack_ratio,
  errors: .errors.errors_total
}'
```

Healthy: `lag_ms` under a few seconds, `ack_ratio ≈ 1.0`,
`stale_ratio ≈ 0`. Sustained nonzero `errors_total` warrants checking
logs.

### "I changed shard_count; what now?"

1. Update `NOETL_PROJECTOR_SHARD_COUNT` on every replica simultaneously
   (rolling restart of the StatefulSet).
2. Existing projections remain valid — the version-monotonic upsert means
   any double-fold during the rollout is a no-op for stale writes.
3. Watch `noetl_projector_max_projection_lag_milliseconds` to confirm
   each shard catches up.

### "A shard is stuck."

- Check `last_success_unixtime` vs `last_error_unixtime` on `/summary`.
- Check NATS for the consumer's `num_pending` — if it's flat at zero,
  the issue is upstream (outbox not publishing). If growing, the shard
  is the bottleneck.
- Restart the pod. JetStream durable consumers resume from their last
  acked position; nothing is lost.

### "Decode errors are climbing."

`decode_errors_total` only goes up when neither JSON nor Arrow Feather
decode succeeds. Inspect the recent NATS message bytes — usually a
producer is publishing a new payload codec the projector doesn't know.

## Related

- [Event Store](event_store) — durable log the projector ultimately
  sources from
- [Outbox](outbox) — typical publisher that puts events on the NATS
  subject the projector consumes
- [Projection Store](projection_store) — destination of folded state
- [`noetl.server.api.replay.service.fold_replay_state`](https://github.com/noetl/noetl/blob/main/noetl/server/api/replay/service.py)
  — folding kernel shared with the in-process replay API
- Spec: [noetl_distributed_runtime_spec.md](https://github.com/noetl/docs/blob/main/docs/features/noetl_distributed_runtime_spec.md)
