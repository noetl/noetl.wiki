# Command Reaper

Periodic background task that scans `noetl.command` for non-terminal
rows whose execution is still live, and re-publishes the original NATS
command notification so the existing claim policy can take over. The
reaper never forces command completion and never duplicates the claim
policy — it only nudges work that has been stranded by a worker death
or a transient NATS publish failure.

**Source:** [`noetl/server/command_reaper.py`](https://github.com/noetl/noetl/blob/main/noetl/server/command_reaper.py)

## Background

`noetl.command` is the source of truth for command lifecycle. Commands
move through `PENDING → CLAIMED → RUNNING → COMPLETED / FAILED /
CANCELLED`. Workers heartbeat through `noetl.runtime`.

When a worker dies hard (OOMKill, node eviction, network partition with
no graceful drain), it cannot emit `command.completed` /
`command.failed`. Because NATS JetStream messages are ACKed at claim
time, **no automatic redelivery happens**. Similarly, the API may
successfully insert a `PENDING` `noetl.command` row but fail to publish
the NATS notification (publisher outage, brief disconnect). In both
cases the command sits non-terminal forever and the playbook stalls.

## Two recovery categories

### 1. Orphaned active commands

`CLAIMED` / `RUNNING` rows whose `worker_id` is:

- missing from `noetl.runtime` entirely, **or**
- marked non-ready, **or**
- has a stale heartbeat (older than `NOETL_COMMAND_REAPER_WORKER_STALE_SECONDS`), **or**
- has held the claim past `NOETL_COMMAND_REAPER_HEALTHY_HARD_TIMEOUT_SECONDS`

Healthy workers that have held a claim past the hard timeout are
surfaced too so the claim policy can take it back.

### 2. Stranded pending commands

`PENDING` rows that have aged past the retry window
(`NOETL_COMMAND_REAPER_PENDING_RETRY_SECONDS`) without ever being
claimed. These typically result from a transient NATS publish failure
right after the command row was committed.

In both cases, executions that have already concluded
(`playbook.completed`, `playbook.failed`, `workflow.completed`,
`workflow.failed`, `execution.cancelled`) are excluded — the reaper
never re-publishes work the playbook has moved past.

## Loop lifecycle

`run_command_reaper(stop_event, server_url, lease)` is the main loop:

1. Acquire or renew a [`RuntimeLease`](https://github.com/noetl/noetl/blob/main/noetl/server/runtime_leases.py)
   so exactly one server instance reaps, even when multiple API replicas
   are running.
2. Call `reap_orphaned_commands_once(server_url)`:
   - Scan for orphaned active commands (up to `_MAX_PER_RUN`).
   - Scan for stranded pending commands with remaining capacity.
   - For each recovered row, call
     `NATSCommandPublisher.publish_command(execution_id, event_id,
     command_id, step, server_url)`.
3. Sleep `NOETL_COMMAND_REAPER_INTERVAL_SECONDS`.
4. Exit cleanly when `stop_event` is set or the task is cancelled.
   Release the lease in `finally`.

The republished notification flows through the normal claim endpoint;
[`noetl.claim_policy.decide_reclaim_for_existing_claim`](https://github.com/noetl/noetl/blob/main/noetl/claim_policy.py)
decides whether each notification translates into a fresh claim or is
ACKed as a duplicate. This keeps reaper logic minimal and avoids any
double-execution risk.

## Configuration

| Env var | Default | Min | Effect |
|---|---|---|---|
| `NOETL_COMMAND_REAPER_ENABLED` | `true` | — | Toggle the reaper entirely. Must be `1` / `true` / `yes` / `on`. |
| `NOETL_COMMAND_REAPER_INTERVAL_SECONDS` | `60` | `10` | Scan frequency. |
| `NOETL_COMMAND_REAPER_WORKER_STALE_SECONDS` | `60` | `30` | Heartbeat age (s) above which a CLAIMED/RUNNING command is orphaned. Should be ≥ `NOETL_RUNTIME_SWEEP_INTERVAL` so the runtime sweeper marks the worker offline first. |
| `NOETL_COMMAND_REAPER_HEALTHY_HARD_TIMEOUT_SECONDS` | `1800` | `60` | Max lifetime (s) of a CLAIMED/RUNNING command on a still-healthy worker before the reaper re-publishes anyway. |
| `NOETL_COMMAND_REAPER_PENDING_RETRY_SECONDS` | `60` | `15` | Min age (s) of a PENDING row before re-publishing as stranded. |
| `NOETL_COMMAND_REAPER_MAX_PER_RUN` | `100` | `1` | Cap on commands re-published per cycle (orphaned + stranded combined). |

`get_reaper_interval_seconds()` and `is_reaper_enabled()` expose the
post-parsing values for callers that need to coordinate scheduling.

## Operations

### "Is the reaper running?"

Log lines tagged `[COMMAND-REAPER]`. On startup:

```
[COMMAND-REAPER] Started (interval=60s, worker_stale=60s,
                  hard_timeout=1800s, pending_retry=60s, max_per_run=100)
```

When work is done:

```
[COMMAND-REAPER] Found N orphaned active command(s); re-publishing
[COMMAND-REAPER] Re-published execution_id=... command_id=... step=...
[COMMAND-REAPER] Re-published K/N recovered commands
```

When nothing is needed:

```
[COMMAND-REAPER] No orphaned or stranded commands found   (DEBUG)
```

### "I see lots of redeliveries"

Healthy workloads should redeliver rarely. Sustained reaper output is a
signal that workers are dying or NATS publish is flaky. Check:

- `noetl.runtime` for offline workers
- NATS connectivity from the server
- Server log `[NATS-PUBLISHER]` lines for publish failures

### "I want to disable it temporarily"

Set `NOETL_COMMAND_REAPER_ENABLED=false` and restart the server. The
RuntimeLease will be released gracefully on shutdown.

## Related

- [Recovery: Auto-Resume](recovery_autoresume) — the **startup** sibling:
  restarts whole parent executions after a server outage. Reaper handles
  in-flight commands on a live server; auto-resume handles whole
  executions on server startup.
- [Messaging](messaging) — uses `NATSCommandPublisher.publish_command()`
  for the actual republish
- [Event Store](event_store) — checks `noetl.event` for terminal
  execution markers
- [Frames](frames) — same self-healing problem at the frame layer
  (Phase 1 v2 spec)
