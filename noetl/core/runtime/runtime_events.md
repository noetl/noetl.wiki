# Runtime Events

`report_event` / `report_event_async` — the **worker → server event
reporting** path. Every event emitted from a worker process (step
started, completed, failed, custom progress events) goes through
one of these. Auto-enriches with worker locator, locality, and
tenant metadata before POSTing to the NoETL server's batch-events
endpoint.

**Source:** [`noetl/core/runtime/events.py`](https://github.com/noetl/noetl/blob/main/noetl/core/runtime/events.py)

## Entry points

```python
from noetl.core.runtime import report_event, report_event_async

# Sync — used by sync tools
result = report_event(event_data, server_url)

# Async — preferred path
result = await report_event_async(event_data, server_url)
```

Both:

1. Run [`_enrich_event_metadata`](#_enrich_event_metadata) on the
   payload (in place).
2. Run [`_enrich_trace_component`](https://github.com/noetl/noetl/blob/main/noetl/core/runtime/events.py)
   for OTel-style trace propagation.
3. Build the target URL via `_build_event_url(server_url)` —
   normally `<server_url>/api/events/batch`.
4. Serialize to JSON with `_decimal_serializer` for `Decimal` /
   `UUID` types.
5. POST with `httpx` (timeout 120s for long-running DB ops).
6. On 200 → return the server's parsed JSON response.
7. On non-200 → raise `RuntimeError(...)` with the status code and
   (for 422) log a payload-shape summary for debugging.

The 120-second timeout is generous because the batch-events
endpoint's [async-acceptance flow](batch_events_async) defers heavy
work to a background queue and returns 202 quickly — but DB
pressure can push the acceptance commit into the 30-60s range, so
the budget is intentionally large.

## Event payload shape

The dispatcher and tool executors construct events of the form:

```python
{
    "event_type": "step.started",            # required
    "execution_id": 12345,
    "step_name": "load_widgets",
    "tenant_id": "default",
    "organization_id": "default",
    "worker_id": "noetl-worker-cpu-3",       # often filled by enrichment
    "context": {...},                         # current workload + bindings
    "result": {...},                          # for terminal events
    "meta": {                                 # filled / extended by enrichment
        "worker_pool": "...",
        "worker_runtime": "cpu",
        "worker_locator": "noetl://tenant/.../org/.../worker/...",
        "locality": {...},
    },
    "correlation_id": "...",
    "causation_id": "...",
}
```

Required: `event_type` and either `execution_id` or a parent identifier
the server can use to route. Everything else is best-effort context;
the server tolerates omitted fields.

## `_enrich_event_metadata`

```python
def _enrich_event_metadata(event_data: dict) -> None: ...
```

Mutates `event_data["meta"]` in place. Best-effort — exceptions are
caught and logged so a metadata-enrichment failure never blocks the
underlying event report.

Sources (priority order):

1. **`WorkerSettings`** (`noetl.core.config.get_worker_settings()`)
   when available. Cached in
   `_cached_worker_settings` for performance — once resolved, never
   re-fetched in the process lifetime.
2. **Environment variables** as fallback:
   `NOETL_WORKER_POOL_NAME`, `NOETL_WORKER_POOL_RUNTIME`,
   `NOETL_WORKER_ID`, plus the [topology](topology) module's
   `worker_locality_from_env()` for region / zone / node / cluster.
3. **`socket.gethostname()`** as the last-resort worker id.

Enriched fields:

| Field | Source |
|---|---|
| `meta.worker_pool` | Worker settings or `NOETL_WORKER_POOL_NAME`. Set only if missing. |
| `meta.worker_runtime` | Worker settings or `NOETL_WORKER_POOL_RUNTIME`. Set only if missing. |
| `meta.locality` | Combined env-derived locality + worker_pool / runtime. Set only if missing. |
| `meta.worker_locator` | Computed via `worker_locator(tenant_id, organization_id, worker_id, locality)`. Canonical [`noetl://tenant/.../worker/...` URN](topology#unified-resource-locator-worker-identity). Set only if missing. |

`tenant_id` / `organization_id` default to `"default"` when neither
the event nor the meta block specifies them — matching the
[Event Store](event_store#eventrecord-envelope) defaults.

## `_decimal_serializer`

The `json.dumps(..., default=_decimal_serializer)` hook:

| Type | Serialized as |
|---|---|
| `Decimal` | `float` (with an error log — usually a sign that the upstream layer should have coerced earlier). |
| `uuid.UUID` | `str(uuid)`. |
| Anything else | `TypeError` raised — caller's responsibility to coerce. |

Datetimes are already handled by the upstream `default=str` paths
in most callers (event store envelope, render filters, etc.), so
this serializer focuses on the cases the JSON encoder doesn't
natively cover.

## Where it's called from

| Caller | Why |
|---|---|
| Tool executors (`step.started`, `step.completed`, `step.failed`) | Standard step lifecycle. |
| The [retry](retry) engine (`step.retry_attempted`, `step.retry_succeeded`) | Per-attempt progress visibility. |
| Loop iterators (`step.iteration`) | Per-iteration progress for loop steps. |
| Custom playbook progress events emitted via `event_callback` | User-facing progress reporting. |
| The [Secrets](secrets) tool's `create_log_event_wrapper` | Wrapped in the secret-manager adapter so the wrapped callback eventually reaches here. |

Tool executors that already have their own report path (e.g., the
[Outbox](outbox) publisher) write directly to `noetl.event` via the
DB pool instead — they're already inside the server / control
plane. `report_event` is the **worker-side** path that hits the
server over HTTP.

## Timeout, retry, and failure handling

The function itself does **not** retry the HTTP POST — it raises
on the first non-200. Callers wrap this in either:

- The runtime's [retry](retry) engine (`execute_with_retry`) for
  step-level retry policies.
- A higher-level worker-supervision loop that catches the raised
  `RuntimeError` and re-attempts on transient failures.

The server-side [Command Reaper](command_reaper) cleans up the
worst case: if a worker emits `step.started` but dies before
emitting a terminal event, the reaper republishes the command and
the [Claim Policy](claim_policy) decides what to do.

## Operations

### "I want to see the event payload before it's POSTed"

```bash
NOETL_LOG_LEVEL=DEBUG
```

`logger.debug(f"Reporting event to {url}: ...")` fires for every
call. The 422 handler also logs a payload-shape summary
(`keys=[...] len=N`) without the values.

### "Reports are timing out"

The 120-second timeout assumes the server's batch-events endpoint
is healthy. If it's saturated, the [Batch Events API](batch_events_async)
will return `502 ack_timeout` quickly rather than letting the
worker hold the connection. Either:

- The server is genuinely overloaded — scale `NOETL_BATCH_ACCEPT_WORKERS`.
- The network path is broken — investigate before tuning timeouts.

Don't bump the 120s ceiling without an upstream investigation; longer
client timeouts hide real backpressure problems.

### "I see Decimal types in events"

The serializer accepts them (with a warning log) but they should
have been coerced upstream. The most common source is unhandled
Postgres `NUMERIC` columns in raw `result.rows`. Force a cast in
the source query (`::float8`) or have the tool's response
processor coerce.

## Configuration

| Env var | Default | Effect |
|---|---|---|
| `NOETL_WORKER_POOL_NAME` | unset | Used by enrichment when worker settings aren't available. |
| `NOETL_WORKER_POOL_RUNTIME` | unset | Same as above for runtime. |
| `NOETL_WORKER_ID` | unset (falls back to `socket.gethostname()`) | Worker identity. |
| `NOETL_NODE_ID`, `NOETL_CLUSTER_ID`, `NOETL_REGION`, `NOETL_ZONE` | unset | Forwarded via `worker_locality_from_env()` for locality metadata. |

## Related

- [Batch Events API](batch_events_async) — the server endpoint
  these reports POST to (`/api/events/batch`)
- [Event Store](event_store) — where the events ultimately land
- [Runtime Topology](topology) — `worker_locator` / locality used
  in enrichment
- [Execution](execution_runtime) — the dispatcher that triggers
  most of the reportable events
- [Retry](retry) — engine that wraps `report_event` in retry
  policies when configured
