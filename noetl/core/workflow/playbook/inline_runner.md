# Inline Runner

## Scope

`noetl/core/workflow/playbook/inline_runner.py` is the Round B worker-side
runner that executes a detector-approved child playbook in-process, skipping
the `/api/execute` HTTP round-trip and the NATS dispatch round-trip.

Source:
[`inline_runner.py`](https://github.com/noetl/noetl/blob/main/noetl/core/workflow/playbook/inline_runner.py)

Detector contract (prerequisite):
[`inline_execution.md`](inline_execution)

Architecture background:
[`ephemeral_blueprints.md`](https://github.com/noetl/docs/blob/main/docs/architecture/ephemeral_blueprints.md)

Round B design:
[`round-03-result.md`](https://github.com/noetl/ai-meta/blob/main/handoffs/active/2026-05-26-noetl-inline-trivial-children/round-03-result.md)

## Public surface

```python
async def run_inline(
    *,
    parent_execution_id: str,
    parent_command_id: Optional[str],
    parent_step: str,
    child_playbook: Dict[str, Any],
    child_input: Dict[str, Any],
    inline_decision: InlineDecision,
    jinja_env: Any,
    cancellation_probe: Callable[[str], Any],
    batch_event_emitter: Callable[[str, List[Dict[str, Any]]], Any],
    depth: int,
) -> InlineResult: ...
```

### Parameters

| Parameter | Type | Description |
|---|---|---|
| `parent_execution_id` | `str` | Parent execution id. The child is correlated to it in lifecycle events. |
| `parent_command_id` | `Optional[str]` | Parent command id, attached to inline metadata. |
| `parent_step` | `str` | Parent step name that triggered the inline execution. |
| `child_playbook` | `Dict[str, Any]` | Parsed playbook dict, already approved by the detector. |
| `child_input` | `Dict[str, Any]` | Input payload merged into the child render context as `workload`. |
| `inline_decision` | `InlineDecision` | Decision object from the Round A detector. `inline` must be `True`. |
| `jinja_env` | `Environment` | Jinja2 environment reused from the parent worker slot. |
| `cancellation_probe` | `Callable[[str], bool]` | Async or sync callable returning `True` when the given execution id is cancelled. |
| `batch_event_emitter` | `Callable[[str, List[dict]], bool]` | Async or sync callable that posts an event list to `/api/events/batch`. |
| `depth` | `int` | Current inline depth (0-based, bounded by `DEFAULT_MAX_DEPTH`). |

### Return value: `InlineResult`

`InlineResult` mirrors the agent envelope shape so the caller in
`executor.py` can substitute it for the HTTP/NATS path via
`result.to_envelope(entrypoint=...)`:

```python
@dataclass
class InlineResult:
    status: str                          # "ok" | "error"
    data: Any                            # terminal step result, or None
    error: Optional[Dict[str, Any]]      # error dict when status == "error"
    meta: Dict[str, Any]                 # inline_decision + inlined_* keys
    execution_id: Optional[str]          # child's allocated execution id
```

## Design constraints

The runner operates inside the worker process that already holds the parent
step's slot. Key invariants:

1. **Detector is the gate.** The runner never inlines a child the detector
   blocked. Caller must pass `inline_decision.inline == True`.
2. **Child `execution_id` is a process-local UUID-based snowflake.** The
   server-side allocator is async and DB-bound; the runner stays
   process-local and collision-proof.
3. **Event emission uses the existing `/api/events/batch` endpoint** via
   the `batch_event_emitter` callable. No direct table writes.
4. **Scrub + externalization** passes through `ResultHandler.process_result`
   on the same code path as the dispatched worker.
5. **No new persistent process.** The runner runs inside the parent worker
   slot. The gateway/worker boundary from the execution model is preserved.
6. **Recursion-depth guard.** `depth > DEFAULT_MAX_DEPTH` is refused at
   entry with `INLINE_DEPTH_EXCEEDED`.

## Event sequence

For a one-step child the runner emits (in order) under the child `execution_id`:

```
playbook.initialized
workflow.initialized
command.started        ← step boundary
step.enter
call.done
step.exit
command.completed
workflow.completed
playbook.completed
```

Each event's payload carries the inline metadata block (see
[`meta.inlined_*` keys](inline_execution#added-metainlined_-keys)).

## Cancellation contract

Before each step the runner calls `cancellation_probe(parent_execution_id)`.
If the probe returns `True`:

1. The runner emits `execution.cancelled` for the child execution.
2. The runner emits `workflow.failed` + `playbook.failed` with
   `status: "cancelled"`.
3. `run_inline` returns `InlineResult(status="error", error.code="PLAYBOOK_CANCELLED")`.

The child's `parent_execution_id` field is set exactly like the dispatched
path, so the existing parent/child cancellation query chain stays intact.

### Cancellation seam

The probe constructed by `_make_cancellation_probe` in
`noetl/tools/agent/executor.py` hits
`/api/executions/{execution_id}/cancellation-check`. The dispatched worker
path uses the same endpoint at
[`nats_worker.py:1108`](https://github.com/noetl/noetl/blob/main/noetl/worker/nats_worker.py).
Server-side handler at
[`endpoint.py:1163`](https://github.com/noetl/noetl/blob/main/noetl/server/api/execution/endpoint.py)
returns `{"cancelled": true|false, "status": "RUNNING" | "CANCELLED" | …}`.

The probe trusts the explicit `cancelled` boolean rather than parsing
`status` so a future status-vocabulary tweak does not silently regress
the cascade.

> **Historical note.** PR #616 fixed a Round B defect where the probe
> was wired to `/api/executions/{id}/status` (the variables/progress
> endpoint, which carries no cancellation field) and returned `False`
> on every call — silently breaking the cascade on the live cluster.
> Phase D regression coverage in
> [`test_agent_executor.py`](https://github.com/noetl/noetl/blob/main/tests/tools/test_agent_executor.py)
> asserts the URL ends with `/cancellation-check`.

## Step execution

Only `python`, `mcp`, and `noop` tool kinds are reachable. The detector
blocks all other kinds before `run_inline` is ever called.

| Kind | Execution surface |
|---|---|
| `noop` | Returns `{"status": "ok"}` immediately. |
| `python` | Calls `noetl.tools.python.execute_python_task_async` with the same interface as the dispatched worker. |
| `mcp` | Calls `noetl.tools.mcp.execute_mcp_task` with the same interface as the dispatched worker. |

After each step the result passes through
`ResultHandler.process_result(..., scrub_context=...)` for scrub and
`$noetl_ref` externalization.

## Inline failure behavior

When the inline runner raises an unhandled exception the caller in
`executor.py` returns an error envelope with `error.kind: "agent.runtime"`
and `error.code: "INLINE_RUNNER_FAILED"`. The inline failure is a real
failure — the dispatched path is **not** tried as a fallback. This prevents
a broken inline path from silently degrading to the slower dispatched path
while hiding the error.

## id allocation seam

The server-side snowflake allocator (`get_snowflake_id`) requires the server
process context and an async DB round-trip. The worker process cannot call it
directly.

The runner uses `uuid.uuid4().int % 10**18` formatted as an 18-character
zero-padded string. The 18-digit ceiling is load-bearing: every
`execution_id` column in the NoETL schema is PostgreSQL `bigint` (signed
64-bit, max ~9.22e18). An id past that ceiling cannot be persisted and
breaks every downstream lookup keyed on the child id.

The 18-digit space keeps 60 bits of entropy (~1.15e18 distinct values).
Collision probability across one billion sibling ids is on the order of
4e-37; across a single worker process lifetime it is indistinguishable
from zero. Cross-process collisions with server-allocated snowflakes are
also astronomically improbable — snowflakes encode time + worker id +
sequence and do not collide with uniformly-random ids in a 60-bit space.

> **Historical note.** PR #614 narrowed the modulus from `10 ** 20`
> (20-digit ids up to ~9.99e19, about 11x the bigint ceiling) to
> `10 ** 18` after Phase D on GKE captured the live overflow:
> `value "69474466565741823165" is out of range for type bigint`.
> Pre-fix, every event under the inline child id was silently
> unretrievable and downstream extraction returned a degenerate
> envelope. Regression coverage in
> [`test_inline_runner.py`](https://github.com/noetl/noetl/blob/main/tests/core/workflow/test_inline_runner.py)
> samples 500 ids per call and asserts each fits bigint.

## Phase D evidence

Round B was validated end-to-end on GKE in late May 2026 (`noetl-demo`
cluster, helm rev 170, image `inline-runner-v5-20260526090617` from
v2.102.4, `NOETL_INLINE_TRIVIAL_CHILDREN=enforce`).

**Success path** — 5 turns through a 2-step
`automation/agents/mcp/vertex-ai-stub` child playbook:

| Turn | Duration | Notes |
|---|---|---|
| 1 (cold) | 0.944s | First call; module + jinja env warm-up |
| 2 | 0.788s | |
| 3 | 0.717s | |
| 4 | 0.703s | |
| 5 | 0.803s | |

Steady-state warm latency ~0.75s vs Round A `dry_run` baseline ~4s — about
**5x speedup** from skipping `/api/execute` + NATS dispatch.

The parent's `call.done.result.context.data` carries the child playbook's
real terminal-step result (the `canned_chat_completion` step's structured
diagnosis), not the noop terminator's sentinel — see [terminal
result envelope](#return-value-inlineresult). Keychain values in
`_meta.usage.{prompt,completion,total}_tokens` are masked to `[REDACTED]`
by the same `ResultHandler` scrub the dispatched path uses.

**Cancel cascade** — parent runs a 3-step `[sleep 3s, sleep 3s, end-noop]`
child; `noetl cancel` issued at t=1.5s during the first sleep:

- Probe at `/api/executions/<parent>/cancellation-check` returns
  `{"cancelled": true, "status": "CANCELLED"}` after the cancel lands.
- Runner observes the probe between step 1 and step 2 and aborts.
- Parent's `call.done` carries `status: error`,
  `error.code: PLAYBOOK_CANCELLED`, `error.kind: agent.execution`,
  `data: None`.
- `execution.cancelled` event present on the parent's stream.
- All three inline-tagged terminal events carry `meta.inline_mode = "worker"`
  and `meta.inlined_in_parent`.

**Phase D cascade.** Round B Phase D surfaced three runner-side defects
that pre-merge tests didn't catch; each fix landed in a follow-up PR:

| PR | Surfaced | Fix |
|---|---|---|
| #613 | Detector returned `inline=False` on every cluster child | Catalog HTTP fallback omits `version="latest"` (server returned 404 for the literal string) |
| #614 | Child events stream 500'd with bigint overflow | `_allocate_child_execution_id` modulus narrowed `10**20` → `10**18` |
| #615 | Parent envelope `data` was `{"status": "ok"}` instead of the real child step's payload | Runner mirrors the dispatched path's `_BOUNDARY_NODE_NAMES` filter when picking the terminal result |
| #616 | Cancel cascade silently broken | Probe URL changed from `/status` to `/cancellation-check` |

## Operational notes

- The runner does not hold the child's worker slot — there is no slot to
  hold. The parent slot is the execution context.
- Event emission is best-effort. A batch-emit failure is logged at `DEBUG`
  and the runner continues; the step result is not discarded.
- All runner step boundaries log at `DEBUG`. No `INFO` logs on the hot path.

## Related

- [Inline Execution Detector](inline_execution) — Round A detector, eligibility predicates, `NOETL_INLINE_TRIVIAL_CHILDREN` flag
- [Worker](worker) — the parent worker process that calls `run_inline` via the agent executor
- [Agent Executor](agent_executor) — `executor.py` wiring for `enforce` mode
