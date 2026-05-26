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

The runner uses `uuid.uuid4().int % 10**20` formatted as a 20-character
zero-padded string. This produces an id in the same shape callers expect
while staying process-local. UUID4 has 122 bits of entropy; cross-process
collisions with server-allocated snowflakes are astronomically improbable.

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
