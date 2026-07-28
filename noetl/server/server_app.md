# Server App

> **Legacy / reference.** Production runs the Rust control plane —
> [noetl-server](https://github.com/noetl/server) v3.58+ (per-shard command
> publish; since 2026-07-27 it publishes commands to the EHDB feed rather
> than NATS). The FastAPI server described here is no longer the production
> runtime and is retained for reference. The `noetl` PyPI package (v5+) is
> the **CLI**, not this service. See
> [ai-meta#201](https://github.com/noetl/ai-meta/issues/201).
>
> **Why it is still in the tree.** It cannot simply be deleted: the DSL
> engine `noetl/core` — which has no Rust equivalent and is under active
> development — imports these service modules. Untangling those import
> edges is tracked as
> [ai-meta#207](https://github.com/noetl/ai-meta/issues/207).

The **FastAPI server** that hosts the NoETL HTTP API surface,
lifecycle hooks for the runtime self-healing services, and the
batch-events acceptor. Launched via `python -m noetl.server` or
`noetl server start`. Bootstraps the [DB pool](db), the
[command reaper](command_reaper), [auto-resume](recovery_autoresume),
and the [batch-events](batch_events_async) acceptor at startup.

**Source:** [`noetl/server/`](https://github.com/noetl/noetl/tree/main/noetl/server)
- [`__main__.py`](https://github.com/noetl/noetl/blob/main/noetl/server/__main__.py) — CLI argparse + uvicorn launcher
- [`app.py`](https://github.com/noetl/noetl/blob/main/noetl/server/app.py) — `create_app()` factory + lifespan hooks
- [`wiring.py`](https://github.com/noetl/noetl/blob/main/noetl/server/wiring.py) — minimal app skeleton (used by tests)
- [`middleware.py`](https://github.com/noetl/noetl/blob/main/noetl/server/middleware.py) — exception-catching middleware
- [`runtime_leases.py`](https://github.com/noetl/noetl/blob/main/noetl/server/runtime_leases.py) — leader-election leases for singleton tasks
- [`metrics.py`](https://github.com/noetl/noetl/blob/main/noetl/server/metrics.py) — Prometheus metrics snapshotting

## Entry chain

```
$ noetl server start --port 8082
              │
              ▼
   Rust CLI    →    python -m noetl.server --port 8082
              │
              ▼
   noetl/server/__main__.py:main()
   - argparse (--host, --port, --init-db)
   - optional asyncio.run(initialize_db()) if --init-db
   - configure uvicorn access-log filtering
              │
              ▼
   uvicorn.run(create_app(), host=, port=, workers=)
              │
              ▼
   noetl/server/app.py:create_app() → FastAPI()
   - reload settings
   - configure logging
   - mount routers (core_router, api_router)
   - install lifespan hooks
```

## `create_app()` — the canonical factory

```python
def create_app() -> FastAPI:
    import noetl.core.config as core_config
    core_config._settings = None        # force a fresh load
    core_config._ENV_LOADED = False

    settings = get_settings(reload=True)

    logging.basicConfig(
        format='[%(levelname)s] %(asctime)s,%(msecs)03d ...',
        level=logging.INFO,
    )

    return _create_app(settings=settings)
```

The settings reload at the top is deliberate: when uvicorn runs
with multiple workers, each worker process imports fresh and reads
env vars at its own startup. Forcing the reload here makes the
behavior explicit (and matches what tests need).

`_create_app(settings)` does the heavy lifting:

1. **Construct the FastAPI instance** with title, lifespan, and CORS
   configured from `settings`.
2. **Mount routers** — `core_router` (event-driven primary API) +
   `api_router` (catalog, execution, replay, frames, credential).
3. **Install middleware** — `catch_exceptions_middleware` (turns
   unhandled exceptions into structured 500 responses).
4. **Register lifespan hooks** — see below.
5. **Add `/health` + `/metrics`** routes.
6. **Static file serving** for the GUI (when a built UI bundle is
   present).

## Lifespan hooks (startup / shutdown)

The app uses FastAPI's `@asynccontextmanager` lifespan pattern. The
order of operations matters because some hooks depend on others.

### Startup

```
1. init_pool(get_pgdb_connection())                ← DB pool
2. ensure_batch_acceptor_started()                  ← batch-events queue + workers
3. await resume_interrupted_executions()            ← auto-resume (readiness-gated)
4. start_command_reaper_task()                      ← if NOETL_COMMAND_REAPER_ENABLED
5. start_metrics_snapshot_task()                    ← Prometheus snapshots
```

Each hook is wrapped in try/except so a single failure doesn't
prevent the server from coming up — the failing service logs the
error and the app continues. The intent: a server that's up and
serving HTTP is more valuable than a server that refuses to start
because (say) the command reaper can't acquire its lease.

### Shutdown

Reverse order. Each task gets a chance to clean up:

```
1. cancel command_reaper task → await its finally (releases lease)
2. cancel metrics-snapshot task
3. shutdown_publish_recovery_tasks() → outbox publisher cancellation
4. shutdown_batch_acceptor() → batch-events queue drain + worker stop
5. close_pool() → close the DB pool cleanly
```

## Runtime leases

[`RuntimeLease`](https://github.com/noetl/noetl/blob/main/noetl/server/runtime_leases.py)
backs the **singleton-service** pattern. Multiple API replicas can
run, but only one should run the command reaper / auto-resume /
projection rebuilder at a time. The lease is a `noetl.runtime` row
with a TTL; replicas try to acquire / renew on a poll interval and
the winner runs the work.

```python
lease = RuntimeLease(name="command_reaper", ttl_seconds=load_control_lease_seconds())
state = await lease.try_acquire_or_renew()
if state.acquired:
    await reap_orphaned_commands_once(server_url)
```

`load_control_lease_seconds()` reads `NOETL_CONTROL_LEASE_SECONDS`
(default `60`). The lease auto-expires if the holder dies without
explicit release.

## `__main__.py` — CLI launcher

`python -m noetl.server` or `noetl server start` lands here.

### Arguments

| Flag | Default | Effect |
|---|---|---|
| `--host` | `0.0.0.0` | Bind address. |
| `--port` | `8082` | Bind port. |
| `--init-db` | off | Run `noetl.database.manager.initialize_db()` before starting (creates schema if missing). |

### Uvicorn config

```python
uvicorn_kwargs = {
    "host": args.host,
    "port": args.port,
    "timeout_keep_alive": _load_timeout_keep_alive(),
    "workers": _load_uvicorn_workers(),
}
uvicorn.run(create_app(), **uvicorn_kwargs)
```

Per-process worker count comes from `NOETL_SERVER_WORKERS`
(default `1`). Each worker gets its own DB pool, batch acceptor,
and reaper task — the RuntimeLease ensures only one of them
actively runs the reaper at any time. Multi-worker is mostly
useful for read-heavy traffic (GUI requests, status polls) and
doesn't help with command dispatch latency.

### Access-log filtering

```python
_DEFAULT_SUPPRESSED_ACCESS_PATHS = (
    "/api/worker/pool/register",
    "/api/health",
    "/health",
    "/api/pool/status",
    "/metrics",
)
```

`AccessLogFilter` drops uvicorn access-log lines that contain any
of these substrings. Worker pool heartbeats and `/metrics` polls
fire every few seconds — at info-level access logs they'd flood
the log stream with no diagnostic value. Override the list via
`NOETL_ACCESS_LOG_SUPPRESS_PATHS` (comma-separated fragments).

This is the **logging hygiene** rule from the
[agents/rules/logging.md](https://github.com/noetl/ai-meta/blob/main/agents/rules/logging.md)
in action — any new health/poll endpoint should land on this list.

## `wiring.py` — minimal alternative app

```python
def create_app() -> FastAPI:
    app = FastAPI(title="NoETL API")
    app.include_router(api_router, prefix="/api")

    @app.get("/health", include_in_schema=False)
    async def health():
        return {"status": "ok"}

    return app
```

A **bare** FastAPI app with just the API router mounted. Used by
tests that want to exercise the API endpoints without bootstrapping
the full lifespan (DB pool, batch acceptor, reapers). Don't use this
in production — it has no lifecycle services and no middleware.

## Middleware

[`catch_exceptions_middleware`](https://github.com/noetl/noetl/blob/main/noetl/server/middleware.py)
wraps every request. Unhandled exceptions become structured 500
responses with:

```json
{
  "detail": "Internal server error",
  "request_id": "...",
  "error_type": "<ExceptionClass>"
}
```

The full traceback is logged at ERROR level. Client-visible
responses never include the traceback (security: avoid leaking
internal paths or stack-frame data over the API).

## Metrics

[`metrics.py`](https://github.com/noetl/noetl/blob/main/noetl/server/metrics.py)
exposes Prometheus metrics at `/metrics`. The snapshot task runs
on a poll loop and appends:

- Frame backlog (`append_frame_backlog_metrics`)
- Storage IPC cache stats (`append_storage_ipc_metrics`)
- Auto-resume counters (`get_auto_resume_metrics_snapshot`)
- Command reaper counters
- Batch acceptor counters (`get_batch_metrics_snapshot`)
- Basic process metrics (`noetl_request_total`, request latencies)

Format: Prometheus text exposition. Scrape interval should be ≥10s
to avoid flooding the snapshot machinery.

## Configuration

| Env var | Default | Effect |
|---|---|---|
| `NOETL_PGDB` | `postgresql://noetl:noetl@localhost:5432/noetl` | DSN for the main DB pool. |
| `NOETL_SERVER_WORKERS` | `1` | Uvicorn worker process count. |
| `NOETL_SERVER_INSTANCE_NAME` | `<hostname>` | Logical name reported in events and metrics. |
| `NOETL_ACCESS_LOG_SUPPRESS_PATHS` | (defaults above) | Override the access-log suppression list. |
| `NOETL_CONTROL_LEASE_SECONDS` | `60` | Default TTL for `RuntimeLease`. |
| `NOETL_COMMAND_REAPER_ENABLED` | `true` | Toggle the command reaper task. See [Command Reaper](command_reaper). |
| `NOETL_AUTO_RESUME_ENABLED` | `true` | Toggle auto-resume on startup. See [Recovery: Auto-Resume](recovery_autoresume). |
| `NOETL_TIMEOUT_KEEP_ALIVE_SECONDS` | uvicorn default | Connection keep-alive timeout. |

## Operations

### "How do I run the server locally?"

```bash
# init the schema once
noetl db init

# start the server
noetl server start --host 0.0.0.0 --port 8082

# or, with a fresh DB init:
noetl server start --init-db
```

For development against kind, see the
[ops repo's automation playbook](https://github.com/noetl/ops/blob/main/automation/development/noetl.yaml):

```bash
cd ops
noetl run automation/development/noetl.yaml --runtime local --set action=redeploy --set noetl_repo_dir=../noetl
```

This is the canonical local-dev path documented in
[the ai-meta ops-deploy rule](https://github.com/noetl/ai-meta/blob/main/agents/rules/ops-deploy.md).

### "Lifespan hook X failed at startup"

Each hook is independently wrapped. Look for the failing hook's
ERROR-level log entry. Common causes:

- DB pool init → check `NOETL_PGDB` DSN + Postgres reachability.
- Auto-resume → readiness gate not satisfied (no ready workers in
  `noetl.runtime`); not fatal, just deferred.
- Command reaper → another replica holds the lease (normal — only
  one should win).
- Batch acceptor → port collision or downstream Postgres busy.

### "Server is up but workers can't reach it"

Check:
1. `NOETL_SERVER_URL` on the workers matches the server's external
   address.
2. The server is bound to `0.0.0.0` (not `127.0.0.1` — that's
   pod-local only).
3. Kubernetes Service or Ingress is routing to the pod.

The `/api/health` endpoint is cheap and exempt from access logs —
curl it from the worker pod to verify reachability:

```bash
kubectl exec -n noetl deploy/noetl-worker -- curl -s noetl-server:8082/api/health
```

## Related

- [CLI](cli) — what invokes this entry point
- [Worker](worker) — companion long-running process
- [Catalog](catalog) / [Execution](execution) / [Replay](replay) /
  [Frames](frames) / [Credential API](credential) —
  the HTTP endpoints this server hosts
- [Command Reaper](command_reaper) / [Recovery: Auto-Resume](recovery_autoresume) —
  background services this app boots
- [DB Pool](db) — initialized by the startup hook
- [Batch Events API](batch_events_async) — the async-acceptance
  endpoint this server hosts; the acceptor task is owned by the
  server's lifespan
