# Worker

> **Legacy / reference.** Production runs the Rust stack —
> [noetl-worker](https://github.com/noetl/worker) v5.81+ (off-server state
> builder; since 2026-07-27 it also hosts the EHDB command-bus writer).
> The Python `python -m noetl.worker` process described here is no longer
> the production runtime and is retained for reference. The `noetl` PyPI
> package (v5+) is the **CLI**, not this service. See
> [ai-meta#201](https://github.com/noetl/ai-meta/issues/201).
>
> **Why it is still in the tree.** It cannot simply be deleted: the DSL
> engine `noetl/core` — which has no Rust equivalent and is under active
> development — imports these service modules. Untangling those import
> edges is tracked as
> [ai-meta#207](https://github.com/noetl/ai-meta/issues/207).

The **NoETL worker** — a long-running process that subscribes to
NATS JetStream for command notifications, fetches command details
from the server, runs the appropriate [tool](tools), and reports
result events back. Launched via `python -m noetl.worker` or
`noetl worker start`.

**Source:** [`noetl/worker/`](https://github.com/noetl/noetl/tree/main/noetl/worker)
- [`__main__.py`](https://github.com/noetl/noetl/blob/main/noetl/worker/__main__.py) — CLI entry (argparse + `run_worker_sync`)
- [`nats_worker.py`](https://github.com/noetl/noetl/blob/main/noetl/worker/nats_worker.py) — core worker loop
- [`adaptive_concurrency.py`](https://github.com/noetl/noetl/blob/main/noetl/worker/adaptive_concurrency.py) — dynamic in-flight cap
- 20+ smaller modules — auth, secrets, retry compat, transient-error policy, etc.

## Lifecycle overview

```
$ noetl worker start --nats-url nats://localhost:4222
              │
              ▼
   noetl/worker/__main__.py:main()
   - argparse (--nats-url, --server-url)
   - run_worker_sync(...)
              │
              ▼
   noetl/worker/nats_worker.py:run_worker()
              │
   ┌──────────┴───────────┬─────────────────┬──────────────────────┐
   │                      │                 │                      │
   ▼                      ▼                 ▼                      ▼
heartbeat task    NATS subscribe    adaptive concurrency    handle_message loop
(register in      to command         (semaphore on            (per notification):
 noetl.runtime,   subject, pull       max in-flight)           1. claim command
 update every     batches)                                     2. fetch full event
 N seconds)                                                    3. execute tool
                                                               4. emit result events
                                                               5. ack NATS message
```

The worker is event-driven and stateless. State that needs to
survive worker restarts lives in `noetl.command` /
`noetl.execution` / NATS K/V. A worker that crashes mid-step has
its claim reclaimed by the [Command Reaper](command_reaper) +
[Claim Policy](claim_policy).

## Public API

```python
from noetl.worker import run_worker, run_worker_sync
```

Both exist:

- `run_worker(nats_url, server_url)` — async coroutine, for callers
  inside an event loop.
- `run_worker_sync(nats_url, server_url)` — `asyncio.run(run_worker(...))`,
  used by the CLI entry.

## `__main__.py` — CLI entry

```python
def main():
    parser = argparse.ArgumentParser(description="NoETL Worker")
    parser.add_argument("--nats-url", default="nats://noetl:noetl@nats.nats.svc.cluster.local:4222")
    parser.add_argument("--server-url", default=None)   # falls back to env / cluster service
    args = parser.parse_args()
    try:
        run_worker_sync(nats_url=args.nats_url, server_url=args.server_url)
    except KeyboardInterrupt:
        sys.exit(0)
```

CLI flags:

| Flag | Default | Effect |
|---|---|---|
| `--nats-url` | cluster service URL | NATS endpoint for the JetStream consumer. |
| `--server-url` | from `NOETL_SERVER_URL` or cluster service | NoETL server HTTP endpoint. |

For the **full** worker configuration surface (concurrency,
heartbeat, timeouts, ack waits, …), see the env-var reference
below.

## Inbound: NATS JetStream subscription

The worker uses [`NATSCommandSubscriber`](messaging#natscommandsubscriber)
to pull command notifications from JetStream. Subscription shape:

| Setting | Source | Default |
|---|---|---|
| `nats_url` | `WorkerSettings.nats_url` / CLI flag | cluster service URL |
| `subject` | `WorkerSettings.nats_subject` | `noetl.commands.>` |
| `stream_name` | `WorkerSettings.nats_stream` | `NOETL_COMMANDS` |
| `consumer_name` | `WorkerSettings.nats_consumer` | derived from worker id |
| `max_inflight` | adaptive (see below) | starts at `NOETL_WORKER_MAX_INFLIGHT_COMMANDS` |
| `max_ack_pending` | `WorkerSettings.nats_max_ack_pending` | `64` |

Each fetched message is a small **notification** — typically just
the `event_id` and `execution_id` — not the full command. The
worker calls `GET /api/commands/{event_id}` to get the full task
configuration (avoids stuffing large args into NATS messages,
since NATS K/V and message-size limits would constrain it).

## Per-message handling

```
NATS msg → decode → check claim race → fetch command → render → execute → emit events → ack
```

1. **Decode the notification** — JSON or Arrow Feather (the latter
   when the server's outbox-driven path is enabled).
2. **Claim the command** — `POST /api/commands/{event_id}/claim`.
   The [Claim Policy](claim_policy) decides whether this worker
   gets it. If reclaimed away (typically: a stale claim from a
   crashed worker), abandon and ACK.
3. **Fetch the full event** — `GET /api/events/{event_id}` returns
   the full task config including args, retry policy, auth refs.
4. **Resolve auth** — call into [auth resolver](auth) for any
   `auth:` blocks. Secret values are cached per-execution in the
   credential cache (`credential_cache.py`).
5. **Render templates** — late-render any remaining Jinja in the
   task config against the merged context.
6. **Dispatch** — [`execute_task`](execution_runtime) routes to the
   tool executor by `kind:`.
7. **Emit events** — `task_start` / `task_complete` /
   `task_error` events via [`report_event_async`](runtime_events)
   POST to the server's `/api/events/batch` endpoint.
8. **ACK the NATS message** — only after the result event is
   accepted, so a worker crash mid-execution leaves the message
   re-deliverable. Combined with the [claim policy](claim_policy),
   this gives effectively-once execution despite at-least-once
   NATS delivery.

## Adaptive concurrency

[`adaptive_concurrency.py`](https://github.com/noetl/noetl/blob/main/noetl/worker/adaptive_concurrency.py)
runs an in-process feedback loop that adjusts the max-inflight
cap based on observed signals:

- **CPU saturation** → reduce inflight cap.
- **Sustained idle (no command for a while)** → increase cap
  modestly to soak up backlog faster on the next burst.
- **High error rate / timeouts** → reduce cap to bound blast
  radius.

The controller's bounds are configurable via env (`MIN_INFLIGHT`,
`MAX_INFLIGHT`, `TARGET_CPU_PERCENT`), so operators can hard-cap
in either direction. The semaphore around `handle_message` is the
backpressure mechanism — when full, new fetches block until a slot
opens.

## Worker registry — `noetl.runtime`

The worker reports itself in the `noetl.runtime` table on startup
and heartbeats periodically:

```
INSERT INTO noetl.runtime (kind, name, status, heartbeat, locality, ...)
VALUES ('worker_pool', '<worker_id>', 'ready', NOW(), ...)
ON CONFLICT (kind, name) DO UPDATE SET status=..., heartbeat=NOW();
```

| Status | Meaning |
|---|---|
| `ready` | Accepting commands. |
| `draining` | No new claims; finish in-flight; will exit. |
| `offline` | Sweeper marked as offline (heartbeat stale). |

The heartbeat interval is configured by `NOETL_RUNTIME_HEARTBEAT_INTERVAL_SECONDS`.
The server's runtime sweeper watches for stale heartbeats and
marks workers `offline`; the [command reaper](command_reaper) then
republishes commands those workers had claimed.

## Module map

| Module | Purpose |
|---|---|
| `nats_worker.py` | Top-level subscribe + dispatch loop. |
| `adaptive_concurrency.py` | Dynamic inflight cap. |
| `api_client.py` | HTTP client for `GET /api/commands/{id}`, `POST /api/events/batch`, etc. |
| `auth_resolver.py` / `auth_compatibility.py` / `auth_validation.py` | Worker-side auth orchestration; wraps the core [auth](auth) layer. |
| `case_evaluator.py` | Conditional / `when:` evaluation. |
| `credential_cache.py` | Per-execution credential cache (avoids re-resolution within one execution). |
| `cursor_worker.py` | Driver for `loop.cursor` workloads. Uses [Cursor Drivers](cursor_drivers). |
| `errors.py` / `transient.py` | Error classification: retryable / transient / terminal. |
| `execution_variables.py` | Workload-context construction. |
| `executors.py` | Per-tool executor selection helpers. |
| `keychain_resolver.py` | Wraps the keychain credential API for tool consumption. |
| `metrics.py` | Prometheus metrics for the worker. |
| `pipeline_executor.py` | Multi-step "pipeline" executor for some tool kinds. |
| `registry.py` | Worker-side tool registry hooks. |
| `result_handler.py` | Builds the event payload from a tool result. |
| `script_loader.py` | Convenience wrapper around [script resolver](script). |
| `secrets.py` | Worker-side helpers for the [Secrets](secrets) tool's `SecretManager` interface. |
| `task_sequence_executor.py` | Sequence helpers for legacy task chains. |
| `transient.py` | Retry classifier for transient errors. |
| `utils.py` | Small shared helpers. |

This is a deep package; each module is short-and-focused. The
top-level entry (`nats_worker.run_worker`) is what an operator
should know about. Most internal modules are implementation detail
for the dispatch loop above.

## Outbound: HTTP to the server

The worker is a **client** of the NoETL server. All state changes
go through the server's HTTP API:

| Path | Purpose |
|---|---|
| `GET /api/commands/{event_id}` | Fetch full task config. |
| `POST /api/commands/{event_id}/claim` | Claim a command for this worker. |
| `POST /api/events/batch` | Submit `task_start`, `task_complete`, `task_error` events. See [Batch Events API](batch_events_async). |
| `POST /api/runtime/heartbeat` | Heartbeat for the runtime registry. |
| `GET /api/keychain/...` | Resolve credential references. See [Credential API](credential). |

The worker never connects directly to Postgres — everything is
HTTP through the server. This separation is what lets workers run
in any network that can reach the server (different VPC, different
cluster, even WAN-distant) without DB credentials.

## Multi-pool sharding

A deployment can run multiple worker pools, each subscribing to a
different NATS subject filter:

```
- worker-cpu-01:   subject "noetl.commands.cpu.>"      runtime: cpu
- worker-gpu-01:   subject "noetl.commands.gpu.>"      runtime: gpu
- worker-spot-01:  subject "noetl.commands.spot.>"     runtime: cpu, locality: spot
```

The [scheduler](scheduler) (when wired) emits commands onto the
subject matching the step's resource demands. Today, the routing
is driven by the playbook's `workload.target_pool` field — the
server publishes to that subject when present, falling back to
`noetl.commands.>` for the default pool.

## Configuration

The worker reads `noetl.core.config.get_worker_settings()` —
backed by env vars. The headline knobs:

| Env var | Default | Effect |
|---|---|---|
| `NATS_URL` | cluster service URL | NATS endpoint (overridden by `--nats-url`). |
| `NOETL_SERVER_URL` | cluster service URL | Server HTTP endpoint (overridden by `--server-url`). |
| `NOETL_WORKER_ID` | `<hostname>-<pid>` | Stable worker identifier. |
| `NOETL_WORKER_POOL_NAME` | `worker-cpu-01` | Logical pool name. |
| `NOETL_WORKER_POOL_RUNTIME` | `cpu` | Runtime hint (`cpu` / `gpu` / `tpu` / `quantum`). |
| `NOETL_WORKER_MAX_INFLIGHT_COMMANDS` | `8` | Initial concurrency cap (adaptive controller may adjust). |
| `NOETL_WORKER_MIN_INFLIGHT` | `1` | Lower bound for adaptive. |
| `NOETL_WORKER_MAX_INFLIGHT` | `32` | Upper bound for adaptive. |
| `NOETL_WORKER_COMMAND_TIMEOUT_SECONDS` | `180` | Per-command wall-clock budget. |
| `NOETL_WORKER_ACK_WAIT_SECONDS` | `300` | JetStream ack-wait (NATS will redeliver if not ACKed in this window). |
| `NOETL_RUNTIME_HEARTBEAT_INTERVAL_SECONDS` | `15` | Heartbeat frequency. |
| `NOETL_NATS_FETCH_TIMEOUT_SECONDS` | `30` | Pull fetch timeout. |
| `NOETL_NATS_FETCH_HEARTBEAT_SECONDS` | `5` | Pull heartbeat. |
| `NOETL_HOT_PATH_INITIAL_EVENT_TIMEOUT_SECONDS` | `0.25` | Fast-path timeout for the initial `task_start` event. |
| `NOETL_HOT_PATH_INITIAL_EVENT_MAX_RETRIES` | `1` | Retries for the same. |

Plus per-tool env vars documented on each [Tool](tools) page.

## Operations

### "How do I run a worker locally?"

```bash
# against a local kind cluster
noetl worker start \
    --nats-url nats://localhost:30422 \
    --server-url http://localhost:8082
```

For pod-based runs:

```bash
kubectl exec -n noetl deploy/noetl-worker -- python -m noetl.worker
```

### "Workers are picking up commands but doing nothing"

Check (in order):
1. NATS subject filter — the worker may be subscribed to a subject
   the server isn't publishing on.
2. Claim race — another worker is winning every claim. Look for
   `409` responses on `/api/commands/.../claim` in the worker's
   logs.
3. Tool dispatch errors — `kind:` not recognized by this worker
   (the worker may be missing optional deps like the kubernetes
   client).

### "Worker isn't acknowledging messages"

ACK happens after the result event is accepted by the server. If
the worker is processing commands but messages stay in flight in
JetStream:

- Check the worker's outbound HTTP. Is `report_event_async` failing
  silently? The 120-second timeout on the server's batch-events
  endpoint will eventually fail loudly.
- Check NATS itself — message in-flight count via `nats consumer
  info NOETL_COMMANDS <consumer>`.

### "I want to drain a worker before redeploying"

There's no first-class drain CLI today. Operationally:

1. Update the worker's `noetl.runtime` row to status `draining`.
2. Wait for in-flight commands to complete (watch the worker's
   `noetl_worker_inflight_commands` metric).
3. Then `kubectl delete pod` — the runtime row stays as `draining`
   until the heartbeat times out, when the sweeper marks it
   `offline`.

Future versions will add a SIGTERM-driven graceful drain.

## Related

- [Server App](server_app) — the HTTP server workers talk to
- [Messaging](messaging) — the NATS subscriber the worker uses
- [Runtime Execution](execution_runtime) — the tool dispatcher
- [Tools](tools) — what the worker actually runs
- [Claim Policy](claim_policy) — arbitration for command claims
- [Command Reaper](command_reaper) — cleans up after dead workers
- [Auth](auth) — credential resolution
- [Frames](frames) / [Cursor Drivers](cursor_drivers) — the
  row-window claim path workers also exercise
