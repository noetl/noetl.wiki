# Inline Execution Detector

## Scope

`noetl/core/workflow/playbook/inline_execution.py` is a pure Round A
detector for deciding whether a child playbook is a safe candidate for
inline execution.

Source:
[`inline_execution.py`](https://github.com/noetl/noetl/blob/main/noetl/core/workflow/playbook/inline_execution.py)

Architecture background:
[`ephemeral_blueprints.md`](https://github.com/noetl/docs/blob/main/docs/architecture/ephemeral_blueprints.md)

Design background:
[`round-01-result.md`](https://github.com/noetl/ai-meta/blob/main/handoffs/active/2026-05-26-noetl-inline-trivial-children/round-01-result.md)

Round B implementation:
[`inline_runner.md`](inline_runner)

## Contract

The detector exports `detect_inline_child(...)` and returns an
`InlineDecision` with:

| Field | Meaning |
|---|---|
| `inline` | `true` only when all Round A predicates pass |
| `reasons` | Ordered allow/block notes for audit and dry-run logs |
| `depth` | Inline depth considered for the decision |
| `mode` | `metadata_opt_in`, `allow_list`, or `null` |

The module has no database, HTTP, or event-log dependency. It accepts a child
playbook object plus parent context and produces only a decision object.

## Eligibility Predicates

A child playbook must satisfy all of these checks:

| Predicate | Requirement |
|---|---|
| Framework | `framework` is `noetl` |
| Depth | current inline depth is at or below `DEFAULT_MAX_DEPTH` (`3`) |
| Opt-in | `metadata.inline_when_safe: true` or child path matches allow-list |
| Workflow length | `1..DEFAULT_MAX_STEPS` steps (`3`) |
| Finalizer | no `executor.spec.final_step` |
| Callback | no truthy `callback_subject` anywhere in the child playbook |
| Async | no truthy `async` marker anywhere in the child playbook |
| Output reference | no non-empty `output_ref` |
| Loops | no parallel, cursor, or distributed loop mode |
| Tool kinds | only `python`, `mcp`, or `noop`; nested `agent` and `playbook` are blocked |
| Tenant/org | child `tenant_id` or `organization_id` metadata must match the parent context when present |

Default path allow-list:

```text
automation/agents/mcp/*
```

Operators may override the list with
`NOETL_INLINE_TRIVIAL_CHILDREN_ALLOW_LIST` as a comma-separated set of
`fnmatch` patterns.

## Agent Bridge Mode

The NoETL agent bridge reads `NOETL_INLINE_TRIVIAL_CHILDREN`:

| Value | Behavior |
|---|---|
| `off` or unset | no detector call |
| `dry_run` | inspect the child playbook, log the decision at `DEBUG`, and attach it to the agent envelope under `meta.inline_decision`; then run the normal HTTP/NATS dispatch unchanged |
| `enforce` | run the inline runner when the detector approves; fall back to HTTP/NATS dispatch when the detector declines; see [Round B](#round-b--worker-inline-execution) |
| any other value | return an `agent.configuration` error |

Dry-run keeps the normal sub-playbook dispatch path unchanged. It exists so
operators can collect decisions and reason strings before any execution
behavior changes.

Example envelope metadata (dry_run or enforce+inline):

```json
{
  "meta": {
    "inline_decision": {
      "inline": true,
      "reasons": ["framework:ok:noetl"],
      "depth": 0,
      "mode": "metadata_opt_in"
    }
  }
}
```

## Round B — worker inline execution

Round B (PR #612) implements the actual inline runner that skips
`/api/execute` + NATS for children the detector approves.

When `NOETL_INLINE_TRIVIAL_CHILDREN=enforce` and the detector returns
`inline: true`, the agent executor calls
`noetl.core.workflow.playbook.inline_runner.run_inline` instead of
`execute_playbook_task`. The runner:

1. Allocates a fresh child `execution_id` (process-local UUID-based snowflake).
2. Emits `playbook.initialized` and `workflow.initialized` lifecycle events
   to `POST /api/events/batch` under the child id.
3. Iterates the child's steps. Before each step it probes the parent
   execution's cancellation state.
4. Executes each step using the same tool surfaces as the dispatched path
   (`execute_python_task_async`, `execute_mcp_task`).
5. Passes results through `ResultHandler.process_result` for scrub and
   `$noetl_ref` storage-side externalization (same path as the dispatched
   worker).
6. Emits `command.started`, `step.enter`, `call.done`, `step.exit`,
   `command.completed` for each step.
7. Emits `workflow.completed` + `playbook.completed` on success, or the
   failure equivalents on error.

### Added `meta.inlined_*` keys

Every event the inline runner emits carries these extra keys in its payload
`meta` dict:

| Key | Value |
|---|---|
| `meta.inlined_in_parent` | parent execution id string |
| `meta.inlined_in_command` | parent command id, or `null` |
| `meta.inline_depth` | current inline depth (integer, 0-based) |
| `meta.inline_mode` | `"worker"` (always, for inline runner events) |

These keys are appended to the new rows the inline runner produces. They are
never written to rows the dispatched path produced earlier (event-log
immutability stays intact).

### Cancellation contract

The inline runner calls the cancellation probe before each step. If the probe
returns `True` (parent execution is cancelled):

1. The runner appends `execution.cancelled` for the child.
2. The runner emits `workflow.failed` + `playbook.failed` with
   `status: "cancelled"`.
3. `run_inline` returns an `InlineResult` with `status: "error"` and
   `error.code: "PLAYBOOK_CANCELLED"`.

The child still has `parent_execution_id` set exactly like the dispatched
path, so the existing parent/child cancellation query chain works without
changes.

### Recursion-depth boundary and dispatch fallback

`DEFAULT_MAX_DEPTH` is `3`. The detector blocks `inline: true` for any child
reached at depth > `DEFAULT_MAX_DEPTH`. The `run_inline` function also
guards at entry and returns `INLINE_DEPTH_EXCEEDED` if somehow called with
depth > `DEFAULT_MAX_DEPTH` (defence in depth).

When `enforce` mode is active but the detector declines a child (for any
reason — wrong tool kind, depth exceeded, non-opt-in path, etc.), the agent
executor falls back to the normal HTTP/NATS dispatch path. This is the safety
net; no error is raised.

### `enforce` mode migration guide

| Stage | `NOETL_INLINE_TRIVIAL_CHILDREN` value | Effect |
|---|---|---|
| Baseline | `off` or unset | no detector, no inline |
| Observation | `dry_run` | detector runs, decisions in event log, no behavior change |
| Production | `enforce` | detector + inline runner active; non-approved children fall back to dispatch |

The `dry_run` mode remains available for staged rollouts and regression
investigation. Switch to `enforce` only after reviewing the `meta.inline_decision`
log entries from a `dry_run` window to confirm the expected children are
being approved.

### Dispatched-vs-inline parity contract

The inline runner and the dispatched path must produce the same logical
event sequence for the same child playbook. The only permitted differences
are:

- Event timestamps (different clock readings).
- Event ids and command ids (different allocation sequences).
- The `meta.inlined_*` keys (present only on inline events).

All other event names, step names, and payload shapes must match. The
parity test in `tests/core/workflow/test_inline_runner_parity.py` enforces
this.

## Logging

Both dry-run and enforce observability use only `DEBUG` logging:

```text
AGENT.INLINE decision entrypoint=<path> inline=<bool> mode=<mode> reasons=<list>
INLINE.RUNNER start child_execution_id=<id> parent=<id> depth=<n> steps=<n>
INLINE.RUNNER step[n]=<name> kind=<kind> child=<id>
INLINE.RUNNER complete child=<id> status=ok
```

Do not add high-frequency `INFO` logs for this feature. Decision data is also
available in the returned agent envelope when `dry_run` or `enforce` is set.

### Event-log persistence

The decision rides through the worker's event-emit path and lands in the
event log under
`result.context.meta.inline_decision` on the `call.done` and `step.exit`
rows of the parent agent step. Query it via
`GET /api/executions/{id}/events`:

```jsonc
{
  "event_type": "call.done",
  "node_name": "load_slot_state",
  "result": {
    "status": "COMPLETED",
    "context": {
      "framework": "noetl",
      "entrypoint": "automation/agents/mcp/firestore",
      "data": { /* agent envelope data */ },
      "meta": {
        "inline_decision": {
          "inline": false,
          "reasons": ["framework:ok:noetl", "..."],
          "depth": 0,
          "mode": "allow_list"
        }
      }
    }
  }
}
```

`Worker._extract_control_context` in `noetl/worker/nats_worker.py` has an
explicit carve-out for `meta.inline_decision`. Without it, the
nested-scalars-only projection rule would strip the decision dict before
it reached the event log. Same pattern as the existing
`error.diagnosis` and `render.args` carve-outs.

Operators can aggregate inline decisions across a window by reading
`result.context.meta.inline_decision` rows from `noetl.event` directly,
or via the executions API.
