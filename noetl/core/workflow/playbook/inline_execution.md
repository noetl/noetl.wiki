# Inline Execution Detector

## Scope

`noetl/core/workflow/playbook/inline_execution.py` is a pure Round A
detector for deciding whether a child playbook is a safe candidate for
future inline execution.

Round A does not execute inline. It does not change worker dispatch, event
logging, replay, cancellation, or sub-playbook semantics. The only runtime
hook is dry-run observability in the `kind: agent` NoETL bridge.

Source:
[`inline_execution.py`](https://github.com/noetl/noetl/blob/main/noetl/core/workflow/playbook/inline_execution.py)

Architecture background:
[`ephemeral_blueprints.md`](https://github.com/noetl/docs/blob/main/docs/architecture/ephemeral_blueprints.md)

Design background:
[`round-01-result.md`](https://github.com/noetl/ai-meta/blob/main/handoffs/active/2026-05-26-noetl-inline-trivial-children/round-01-result.md)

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

## Agent Bridge Dry Run

The NoETL agent bridge reads `NOETL_INLINE_TRIVIAL_CHILDREN`:

| Value | Behavior |
|---|---|
| `off` or unset | no detector call |
| `dry_run` | inspect the child playbook, log the decision at `DEBUG`, and attach it to the agent envelope under `meta.inline_decision` |
| `enforce` | return an `agent.configuration` error; Round B is not implemented |
| any other value | return an `agent.configuration` error |

Dry-run keeps the normal sub-playbook dispatch path unchanged. It exists so
operators can collect decisions and reason strings before any execution
behavior changes.

Example envelope metadata:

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

## Logging

Dry-run observability uses only `DEBUG` logging:

```text
AGENT.INLINE dry-run decision entrypoint=<path> inline=<bool> mode=<mode> reasons=<list>
```

Do not add high-frequency `INFO` logs for this feature. Decision data is also
available in the returned agent envelope when `dry_run` is enabled.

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

## Follow-up Boundary

Round B may add execution behavior, but that work must preserve replay parity,
event-log immutability, cancellation behavior, and the gateway/worker boundary
described in the execution model. Until then, `enforce` is intentionally an
error state.
