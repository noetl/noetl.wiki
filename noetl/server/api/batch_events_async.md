# Batch Events API — Async Acceptance

`POST /api/events/batch` uses an **async acceptance flow**: incoming
worker events land in `noetl.event` immediately with a
`batch.accepted` marker, background workers handle engine routing and
`command.issued` emission, and the API returns `202 Accepted` with a
request ID before the heavy work runs.

**Source:** [`noetl/server/api/events/`](https://github.com/noetl/noetl/tree/main/noetl/server/api/events)
(routes assembled under [`noetl/server/api/`](https://github.com/noetl/noetl/tree/main/noetl/server/api))

## Flow

1. Persist the incoming worker events plus a `batch.accepted` marker in
   `noetl.event`.
2. Enqueue background processing for engine routing + `command.issued`
   emission.
3. Return `202 Accepted` immediately with a `request_id`.

## Request headers

- `Idempotency-Key` (recommended): deduplicates retry submissions for
  the same `execution_id`.

## Response

```json
{
  "status": "accepted",
  "request_id": "5749...",
  "event_ids": [5749, 5750],
  "commands_generated": 0,
  "queue_depth": 3,
  "duplicate": false,
  "idempotency_key": "worker-1:..."
}
```

## Status tracking

- Polling: `GET /api/events/batch/{request_id}/status`
- SSE stream: `GET /api/events/batch/{request_id}/stream`

State transitions:

- `accepted` → `processing` → `completed`
- `accepted` → `processing` → `failed`

## Failure classes (in error payloads)

| Code | Meaning |
|---|---|
| `ack_timeout` | Enqueue acknowledgement timed out |
| `enqueue_error` | Enqueue failed unexpectedly |
| `queue_unavailable` | Accept queue not available |
| `worker_unavailable` | No background accept workers available |
| `processing_timeout` | Background processing exceeded timeout |
| `processing_error` | Background processing failed |

## Configuration

| Env var | Default | Effect |
|---|---|---|
| `NOETL_BATCH_ACCEPT_ENQUEUE_TIMEOUT_SECONDS` | `0.25` | Max time to wait for the accept queue to ack the enqueue. |
| `NOETL_BATCH_ACCEPT_QUEUE_MAXSIZE` | `1024` | Bounded queue size for in-flight batch jobs. |
| `NOETL_BATCH_ACCEPT_WORKERS` | `1` | Number of background accept workers. |
| `NOETL_BATCH_PROCESSING_TIMEOUT_SECONDS` | `15.0` | Background processing per-batch timeout. |
| `NOETL_BATCH_STATUS_STREAM_POLL_SECONDS` | `0.5` | SSE poll interval for the status stream. |

## Metrics (`/metrics`)

- `noetl_batch_enqueue_latency_seconds_*`
- `noetl_batch_ack_timeout_total`
- `noetl_batch_queue_depth`
- `noetl_batch_first_worker_claim_latency_seconds_*`

## Per-phase timings in `batch.completed.context`

Every `batch.completed` event carries a sub-phase timing breakdown
in its `context` JSONB.  Operators can attribute tail latency to a
specific code path (state load, save_state UPDATE, event-log
INSERT, command issuance, lock acquire, etc.) directly from SQL —
no extra metrics exporter needed.

The full field catalogue, the contextvar plumbing that fills it,
the terminal-event fast path, the cascade event-log batching, and
the save_state coalescing buffer are documented separately on
[handle_event timing](handle_event_timing).

## Related

- [handle_event timing](handle_event_timing) — per-phase timing
  fields in `batch.completed.context` + the three write-elision
  optimisations (terminal-event fast path, cascade batching,
  save_state coalescing).
- [Event Store](event_store) — where the persisted events land.
- [Recovery: Auto-Resume](recovery_autoresume) — what rebuilds the
  projection if a save_state flush is missed.
