# Recovery: Readiness-Gated Auto-Resume

NoETL startup recovery automatically restarts interrupted **parent**
playbook executions — but only after critical dependencies (Postgres,
NATS, at least one ready worker) are healthy. This avoids
"thundering herd" restarts against a still-broken cluster.

**Source:** see the `noetl.server` startup hooks (recovery is wired in
the server's lifespan initialization).

## Dependency gate

Recovery waits for all of:

- PostgreSQL queryability
- NATS connectivity
- at least one ready worker heartbeat in `noetl.runtime`

If dependencies are not healthy yet, startup recovery retries with
polling until timeout.

## Recovery modes

| Mode | Behavior |
|---|---|
| `restart` *(default)* | Start a new execution from the interrupted parent workload, then mark the old execution as `execution.cancelled`. |
| `cancel` | Only mark the interrupted execution as cancelled — no restart. |

## Configuration

| Env var | Default | Effect |
|---|---|---|
| `NOETL_AUTO_RESUME_ENABLED` | `true` | Master switch. |
| `NOETL_AUTO_RESUME_MODE` | `restart` | `restart` or `cancel`. |
| `NOETL_AUTO_RESUME_LOOKBACK_MINUTES` | `15` | How far back to look for interrupted executions. |
| `NOETL_AUTO_RESUME_MAX_CANDIDATES` | `1` | Cap on restarts per startup (latest parent execution). |
| `NOETL_AUTO_RESUME_READINESS_TIMEOUT_SECONDS` | `300` | Total readiness-wait budget. |
| `NOETL_AUTO_RESUME_READINESS_POLL_SECONDS` | `5` | Readiness recheck interval. |
| `NOETL_AUTO_RESUME_STARTUP_DELAY_SECONDS` | `3` | Initial delay before the first readiness check. |
| `NOETL_AUTO_RESUME_WORKER_HEARTBEAT_MAX_AGE_SECONDS` | `60` | Max heartbeat age for a worker to count as "ready". |
| `NOETL_AUTO_RESUME_MIN_READY_WORKERS` | `1` | Minimum ready workers before recovery runs. |

## Metrics (`/metrics`)

- `noetl_auto_resume_attempts_total`
- `noetl_auto_resume_dependency_not_ready_total`
- `noetl_auto_resume_recoveries_started_total`
- `noetl_auto_resume_recoveries_completed_total`
- `noetl_auto_resume_recoveries_failed_total`
- `noetl_auto_resume_recoveries_restarted_total`

## Related

- [Command Reaper](command_reaper) — the at-runtime sibling: handles
  individual stale commands on a live server, not full executions at
  startup
- [Event Store](event_store) — `execution.cancelled` markers are written here
- [Batch Events API](batch_events_async) — the durability story for
  worker → server event flow that auto-resume relies on
