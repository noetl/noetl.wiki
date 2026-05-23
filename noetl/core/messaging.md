# Messaging

NATS JetStream primitives shared by the [event store](event_store),
[outbox publisher](outbox), [projector](projector), and worker runtime.
Three classes; one for command publish, one for event publish, one for
durable consumption.

**Source:** [`noetl/core/messaging/`](https://github.com/noetl/noetl/tree/main/noetl/core/messaging)
([nats_client.py](https://github.com/noetl/noetl/blob/main/noetl/core/messaging/nats_client.py))

## Multi-cluster topology

The classes documented below point at a single NATS endpoint
(typically `nats.nats.svc.cluster.local:4222` inside the cluster).
A multi-cluster topology is available via the
[NATS Supercluster](nats_supercluster) generator + sample
manifests in
[`noetl/ops` `ci/manifests/nats-supercluster/`](https://github.com/noetl/ops/tree/main/ci/manifests/nats-supercluster),
but the Python
client side is **not yet cluster-aware**. Cluster-aware routing
— picking the right cluster per request based on URN locality
— lands in a future round once the catalog can drive the
decision.

## What's exported

```python
from noetl.core.messaging import (
    NATSCommandPublisher,    # publish work to workers
    NATSEventPublisher,      # publish event envelopes to the mirror stream
    NATSCommandSubscriber,   # durable pull consumer (used by projector + workers)
)
```

## `NATSCommandPublisher`

Publishes **command notifications** to the worker subscription subject.
Used by the server-side broker when a new command becomes runnable.

Wraps `nats-py` with reconnect, lazy connect, and minimal connection
lifecycle: `connect()`, `ensure_connected(force=False)`, `close()`,
plus `_is_connected()` for liveness checks.

## `NATSEventPublisher` *(extends `NATSCommandPublisher`)*

Publishes **event envelopes** to the mirror stream consumed by the
[projector](projector).

### Stream / subject lifecycle

On `connect()`:
1. Connect to NATS, open a JetStream context.
2. `stream_info(stream_name)` — if the stream exists, use it.
3. Otherwise create it with `subjects=[f"{subject_prefix}.>"]`,
   `max_age=86400` (24h retention), `storage="file"`.

Defaults:
- `subject_prefix = "noetl.events"`
- `stream_name = "NOETL_EVENTS"`

### Subject derivation — `subject_for_event(event) -> str`

Subjects are sharded by `execution_id` so a downstream projector can
filter to its shard:

```
{subject_prefix}.{tenant_id}.{organization_id}.{execution_id}.{shard}
```

where `shard = int(execution_id) % shard_count`. Non-integer
`execution_id` falls back to `shard=0`. Empty values are replaced with
`"default"` (or `"none"` for missing `execution_id`).

### `publish_event(event)`

1. Compute subject via `subject_for_event(event)`.
2. Encode envelope as canonical JSON (sorted keys, compact separators,
   string default for non-serializable types).
3. Publish to JetStream. On failure, reconnect (`force=True`) and retry
   once.

The [outbox publisher](outbox) bypasses the JSON encode path when it
already has the Arrow Feather bytes in `payload_bytes`, calling
`_publish_event_payload(subject, payload)` directly — both paths go to
the same JetStream subject.

### Configuration

| Env var | Default | Effect |
|---|---|---|
| `NOETL_EVENT_NATS_URL` / `NATS_URL` | client default | NATS endpoint for the event publisher. |
| `NOETL_EVENT_NATS_SUBJECT_PREFIX` | `noetl.events` | Subject prefix. Stream is created with `<prefix>.>`. |
| `NOETL_EVENT_NATS_STREAM` | `NOETL_EVENTS` | JetStream stream name. |
| `NOETL_EVENT_NATS_SHARD_COUNT` | `1` | Total shard count for subject sharding. Must match projector's `NOETL_PROJECTOR_SHARD_COUNT`. |

## `NATSCommandSubscriber`

Durable JetStream **pull** consumer with at-least-once delivery and
per-message ack control. Used by both the projector worker (event
notifications) and the worker runtime (command notifications).

### Design

- **Pull, not push.** Workers explicitly fetch in bounded batches so
  inflight pressure is controllable.
- **Background processing.** Each fetched message is handled in a
  background `asyncio` task so the fetch loop never blocks on slow
  handlers.
- **Ack after callback outcome.** Acknowledgment is decided by the
  callback's return value, so the queue can apply backpressure and
  redeliver on failure.
- **Exactly-once at the application layer.** NATS guarantees
  at-least-once; idempotent handlers (e.g., the projector's
  version-monotonic upsert) close the gap.

### Construction

```python
subscriber = NATSCommandSubscriber(
    nats_url="nats://localhost:4222",
    subject="noetl.events.>",
    consumer_name="noetl-projector-0",
    stream_name="NOETL_EVENTS",
    max_inflight=8,
    max_ack_pending=64,
    fetch_timeout=30.0,
    fetch_heartbeat=5.0,
    message_decoder=my_decoder,           # bytes -> dict
    message_action_observer=my_metrics,   # (action, delay) -> None
)
```

Most parameters default to the values from
`noetl.core.config.get_worker_settings()` (the worker's central
config), so passing `None` is fine for production. Override per-caller
when running side-by-side workers in one process.

### Callback contract

Callbacks return one of:

| Return | Subscriber action | Metric |
|---|---|---|
| `"ack"` | Acknowledge the message | `record_message_action("ack")` |
| `"nak"` or `("nak", delay_seconds)` | Negative-ack for redelivery (optional delay) | `record_message_action("nak", delay)` |
| `"term"` | Terminate (no redelivery — poison message) | `record_message_action("term")` |

The `message_action_observer` callback fires for every terminal action,
which is how the [projector metrics](projector#metrics) track
ack/nak/term ratios.

### Decoders

The default `_decode_json_message` parses UTF-8 JSON. Callers can pass a
custom `message_decoder` — the projector worker passes
`decode_projector_notification` which falls back to Arrow Feather decode
if JSON parsing fails.

### Consumer config

Built via `_consumer_config()` and applied at `connect()`. Notable
fields:

- `durable_name` = `consumer_name` — survives restarts, position tracked
  by JetStream.
- `ack_policy = "explicit"` — application controls ack.
- `ack_wait` = `_effective_ack_wait_seconds()` — derived from
  `callback_timeout_seconds × 4`, with a floor.
- `max_ack_pending` — bound on in-flight unacked messages.
- `max_deliver` — bound on redelivery attempts before a message moves to
  DLQ (configured upstream).

### Health logging

The subscriber tracks fetch error patterns:
- First-seen / last-logged timestamps reduce log spam on transient NATS
  hiccups.
- Recovery is logged once when fetches succeed after errors.
- Type-stable error tracking — repeated identical errors collapse into a
  single log line with a count.

## Related

- [Event Store](event_store) — calls `NATSEventPublisher.subject_for_event`
  to compute the subject for outbox enqueue
- [Outbox](outbox) — runs `NATSEventPublisher._publish_event_payload`
  with Feather bytes
- [Projector](projector) — runs `NATSCommandSubscriber` to pull from
  the event mirror stream
- Spec: [noetl_distributed_runtime_spec.md](https://github.com/noetl/docs/blob/main/docs/features/noetl_distributed_runtime_spec.md)
