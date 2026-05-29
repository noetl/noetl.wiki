# handle_event — per-phase timing and write coalescing

`Engine.handle_event` is the single entry point that the batch
pipeline calls for every accepted event. Each call walks the DSL
state machine, persists side-effect events, and updates the
`noetl.execution` projection. Because every batch run goes through
this path, its cost shows up directly as `batch.completed`
processing time.

This page documents three pieces that ride together on the same
contextvar plumbing:

1. **Per-phase timing fields** that land in
   `batch.completed.context` so operators can attribute tail latency
   to a specific sub-phase.
2. **Two write-elision optimisations** (terminal-event fast path,
   cascade event-log batching) that reduce DB round-trips when the
   cascading completion chain emits multiple events.
3. **A save_state coalescing buffer** that flushes the projection
   ONCE per `handle_event` call instead of after every cascade
   member.

Source:
[`noetl/core/dsl/engine/executor/events.py`](https://github.com/noetl/noetl/blob/main/noetl/core/dsl/engine/executor/events.py)
+
[`noetl/core/dsl/engine/executor/lifecycle.py`](https://github.com/noetl/noetl/blob/main/noetl/core/dsl/engine/executor/lifecycle.py)
+
[`noetl/core/dsl/engine/executor/store.py`](https://github.com/noetl/noetl/blob/main/noetl/core/dsl/engine/executor/store.py)
+
[`noetl/core/dsl/engine/executor/common.py`](https://github.com/noetl/noetl/blob/main/noetl/core/dsl/engine/executor/common.py)

## How the timing dict flows

The batch pipeline allocates a `timing_capture: dict` per accepted
batch and threads it through three layers:

```
_process_batch_job(job)
  timing_capture = {}
  _process_accepted_batch(job, timing_capture=timing_capture)
    pool_checkout_ms / lock_acquire_ms / commit_ms / transaction_ms
    issue_commands_ms / actionable_event
    engine.handle_event(event, conn, timing_capture=timing_capture)
      state_load_ms / engine_total_ms
      bind_engine_timing_capture(timing_capture)       <-- contextvar
        save_state(state, conn)        --> accumulate save_state_ms
        save_state_terminal_lightweight --> accumulate s_s_t_l_ms
        _persist_event_compat(...)     --> accumulate persist_event_compat_ms
      unbind_engine_timing_capture()
  completed_context.update(timing_capture)
  persist batch.completed event
```

The batch pipeline directly fills the outer fields (pool checkout,
lock acquire, commit, transaction, issue_commands). `handle_event`
binds the dict to a contextvar so deeply nested helpers can
accumulate their wall-clock without threading the dict through ~25
call sites. See
[`bind_engine_timing_capture`](https://github.com/noetl/noetl/blob/main/noetl/core/dsl/engine/executor/common.py)
and `accumulate_engine_phase_ms`.

## Fields in `batch.completed.context`

### Outer (batch pipeline)

| field | meaning |
|---|---|
| `pool_checkout_ms` | wall-clock to acquire the DB connection from the pool for this batch |
| `lock_acquire_ms` | wall-clock to acquire `pg_advisory_xact_lock` for this `execution_id` |
| `commit_ms` | wall-clock for the final `conn.commit()` |
| `transaction_ms` | total wall-clock for the engine-call-plus-commit block (`engine_total_ms + commit_ms` plus minor overhead) |
| `issue_commands_ms` | wall-clock for `_issue_commands_for_batch` after the engine returns |
| `actionable_event` | `true` when the event reached `engine.handle_event`; `false` for noop dispatches that never went through orchestration |
| `processing_ms` | end-to-end wall-clock for the batch job — includes everything above |
| `commands_generated` | number of `noetl.command` rows emitted as a result of this batch |

### `handle_event` direct

| field | meaning |
|---|---|
| `state_load_ms` | wall-clock for the initial state read (`load_state_for_update` for the batch path, `load_state` for the unlocked path, plus any cache-refresh re-read) |
| `engine_total_ms` | wall-clock for the entire `handle_event` invocation, captured at function exit |

### Sub-phase accumulators (round-3 instrumentation)

Each row sums wall-clock across all call sites inside one
`handle_event` invocation. The matching `*_calls` counter reports
the **logical** number of times the sub-phase was invoked
(buffered intercepts also bump the counter — see the coalescing
section below).

| field | accumulates |
|---|---|
| `save_state_ms` + `save_state_ms_calls` | total time in `StateStore.save_state`, including buffered intercepts (near-zero) and the final flush UPDATE |
| `save_state_terminal_lightweight_ms` + `save_state_terminal_lightweight_ms_calls` | time spent in the terminal-event fast path's lightweight `last_event_id` UPDATE |
| `persist_event_compat_ms` + `persist_event_compat_ms_calls` | time spent in `_persist_event_compat` (single-event path) PLUS `_persist_cascade_events` (batched path). The counter is bumped by cascade length on the batched path so the avg-calls metric reflects the LOGICAL number of events persisted. |

### Round-5 coalescing field

| field | meaning |
|---|---|
| `save_state_coalesced_count` | number of intermediate `save_state` calls that were stashed in the buffer rather than issuing the heavy JSONB UPDATE. Final value of 2.0/event for cg=0 events means two intermediate writes were elided and only one final flush UPDATE ran. |

### Deriving `orchestrate_ms`

The residual — the time the DSL state-machine walk spends doing
non-IO work (evaluator, router, arc evaluation, `set:` mutations,
etc.) — is not directly captured. Operators infer it client-side:

```
orchestrate_ms = engine_total_ms - state_load_ms - save_state_ms
                 - save_state_terminal_lightweight_ms
                 - persist_event_compat_ms
```

When `orchestrate_ms` dominates, the next mitigation target is the
state-machine walk itself (likely playbook-cache / arc-evaluation
hot zone), not the IO sub-phases.

## Three write-elision optimisations

### 1. Terminal-event fast path

When `state.completed` is already `True` on entry to
`_handle_event_inner` (late-arriving event against an
already-completed execution), the engine takes a fast-path branch
that:

- Persists the late event via `_persist_event_compat` (event log is
  append-only — late events still go in).
- Skips the heavy `save_state` UPDATE. The state JSONB hasn't
  changed since completion was first recorded.
- Calls `state_store.save_state_terminal_lightweight(execution_id,
  last_event_id, conn=conn)` which only advances `last_event_id` +
  `updated_at`. No `to_dict()`, no `json.dumps`, no TOAST rewrite.

Wall-clock for this fast path lands in
`save_state_terminal_lightweight_ms` (separate field from the heavy
`save_state_ms` so operators can see both surfaces independently).

### 2. Cascade event-log batching

When a completing execution emits a cascading chain
(`workflow.completed` → `playbook.completed` or
`workflow.failed` → `playbook.failed`), each event historically did
its own snowflake SELECT + duration SELECT + INSERT + outbox INSERT
— roughly 4 DB round-trips per event, x2 for the cascade = 8
round-trips. `LifecycleMixin._persist_cascade_events` collapses
this to:

- One `SELECT noetl.snowflake_id() FROM generate_series(1, N)` to
  allocate all event_ids at once.
- One cached `workflow_initialized` / `playbook_initialized`
  timestamp lookup per init kind (not per event).
- One `executemany INSERT INTO noetl.event` for all events.
- N outbox enqueues sharing the cursor.
- `state.last_event_id` and `state.step_event_ids` updated to the
  final event's id.

When the helper is called with `conn=None` (test-environment
shape — tests monkeypatch `_persist_event` and drive the engine
without a real DB), it falls through to per-event
`_persist_event_compat` so existing tests that assert on
`engine._persist_event.call_args_list` continue to see every
cascade member. The batched path only activates when production
passes the batch-pipeline connection.

Three call sites in `events.py` emit cascading completion pairs:

- Inline-task success cascade.
- Main success path (the `completion_events` list).
- Failure cascade.

All three call `self._persist_cascade_events(events, state, conn)`
instead of looping `_persist_event_compat`.

### 3. save_state coalescing

Each `save_state` call rewrites the full state JSONB in
`noetl.execution`. For a cascading completion chain the
intermediate write is **immediately overwritten** by the next
`save_state` call. The intermediate UPDATEs are wasted work — the
event log (`noetl.event`) is the source of truth, and
`noetl.execution` is a projection rebuildable by replay.

`Engine.handle_event` binds a coalescing buffer in a contextvar for
the duration of the call:

- `StateStore.save_state` consults the buffer. When bound, it
  stashes the latest `(state, conn)` tuple and returns immediately.
  When unbound (the default — outside `handle_event`), it executes
  the UPDATE.
- At `handle_event` exit, the buffer is unbound (so the flush won't
  recurse) and then flushed with ONE final
  `save_state(latest_state, conn)` call.
- Flush failures are logged but do not shadow the original handler
  exception; the projection will be rebuilt from the event log on
  next replay.

`save_state_coalesced_count` (in `batch.completed.context`) reports
how many intermediate UPDATEs were elided. In production this
sits at exactly 2.0 on every cg=0 event (two cascade saves
coalesced, one final flush).

#### Ordering invariant — projection flush is LAST

Pre-coalescing the engine could save state mid-flow, then persist
events. Post-coalescing the projection flush is the LAST operation
in `handle_event`, after all events have been persisted. This is
the textbook event-sourcing order:

1. Append the event to the log.
2. Update the projection.

If a crash falls between (1) and (2), recovery rebuilds the
projection from the event log. The architectural guarantee that
makes this safe is documented in
[`docs/architecture/ephemeral_blueprints.md`](https://github.com/noetl/docs/blob/main/docs/architecture/ephemeral_blueprints.md):
the event log is the source of truth; `noetl.execution.state` is a
rebuildable cache.

The relevant test
`test_task_sequence_loop_persists_event_before_early_return_when_needed`
asserts the new ordering: both side effects (event-persist +
state-save) happen during one `handle_event`, and the final
operation is the projection flush.

## Concurrency model

`handle_event` is async and the same engine instance handles
concurrent events. The timing dict and the save_state buffer are
both stored in `contextvars.ContextVar` instances, which give every
asyncio task an independent value. Concurrent calls do not
cross-contaminate each other's captures.

When no `timing_capture` dict is passed (or when the engine is
called from outside a `handle_event` boundary — e.g. test
fixtures, ad-hoc state writes), the contextvar returns `None` and
the accumulators are a silent no-op. No overhead, no allocation.

## Operator query recipes

### Per-batch breakdown over the last 30 minutes

```sql
SELECT (result->'context'->>'commands_generated')::int AS cg,
       COUNT(*) AS n,
       ROUND((PERCENTILE_CONT(0.5) WITHIN GROUP (ORDER BY
         (result->'context'->>'processing_ms')::double precision))::numeric, 2) AS pms_p50,
       ROUND((PERCENTILE_CONT(0.9) WITHIN GROUP (ORDER BY
         (result->'context'->>'processing_ms')::double precision))::numeric, 2) AS pms_p90,
       ROUND(MAX((result->'context'->>'processing_ms')::double precision)::numeric, 2) AS pms_max,
       ROUND((PERCENTILE_CONT(0.9) WITHIN GROUP (ORDER BY
         (result->'context'->>'engine_total_ms')::double precision))::numeric, 2) AS et_p90,
       ROUND((PERCENTILE_CONT(0.9) WITHIN GROUP (ORDER BY
         (result->'context'->>'save_state_ms')::double precision))::numeric, 2) AS ss_p90,
       ROUND((PERCENTILE_CONT(0.9) WITHIN GROUP (ORDER BY
         (result->'context'->>'persist_event_compat_ms')::double precision))::numeric, 2) AS pec_p90
FROM noetl.event
WHERE event_type = 'batch.completed'
  AND created_at > NOW() - INTERVAL '30 minutes'
  AND (result->'context'->>'save_state_ms') IS NOT NULL
GROUP BY 1 ORDER BY 1;
```

### Pick the next mitigation from data

After a deploy, the dominant `*_ms` column out of the first ~100
batches tells you which sub-phase is the new headline cost:

| Dominant column | Mitigation surface |
|---|---|
| `save_state_ms` | Single-execution state JSONB is large; consider trimming `step_results` payloads or moving large blobs to the result store (`noetl/core/storage`). |
| `persist_event_compat_ms` | Outbox write or `noetl.event` INSERT bandwidth. Check NATS pressure and Postgres write IOPS. |
| `orchestrate_ms` (residual) | DSL state-machine walk. Profile arc evaluation, `set:` rendering, or playbook-cache misses. |

### Verify the round-5 coalescing is on

```sql
SELECT COUNT(*) FILTER (WHERE (result->'context'->>'save_state_coalesced_count') IS NOT NULL) AS coalesced_present,
       COUNT(*) FILTER (WHERE (result->'context'->>'save_state_coalesced_count') IS NULL) AS coalesced_absent,
       ROUND(AVG((result->'context'->>'save_state_coalesced_count')::double precision)::numeric, 2) AS coalesced_avg
FROM noetl.event
WHERE event_type = 'batch.completed'
  AND created_at > NOW() - INTERVAL '30 minutes';
```

`coalesced_present` should equal the total batch count post-rollout.

## Related

- [Batch Events API](batch_events_async) — the async-acceptance flow
  that fills the outer timing fields (`pool_checkout_ms`,
  `lock_acquire_ms`, `commit_ms`, etc.).
- [DSL Engine](dsl_engine) — the executor sub-package map; this page
  documents the `events.py` / `lifecycle.py` / `store.py` glue.
- [Event Store](event_store) — `noetl.event` is the source of truth
  the projection-flush ordering invariant relies on.
- [Recovery: Auto-Resume](recovery_autoresume) — what rebuilds the
  projection from the event log if a flush is missed.
