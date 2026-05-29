# DSL Engine

The **DSL engine** turns a parsed Playbook model into a running
execution. Four sub-packages: `parser/` (YAML → models),
`models/` (Pydantic v10 canonical types), `planner.py` (fanout/reduce
planning), and `executor/` (the actual step-execution machinery,
~8.5k lines). This page is the contributor-facing overview; deeper
pages cover each sub-package.

**Source:** [`noetl/core/dsl/engine/`](https://github.com/noetl/noetl/tree/main/noetl/core/dsl/engine)
- [`__init__.py`](https://github.com/noetl/noetl/blob/main/noetl/core/dsl/engine/__init__.py) — public model + planner exports
- [`parser/`](https://github.com/noetl/noetl/tree/main/noetl/core/dsl/engine/parser) — see [Parser](dsl_parser)
- [`models/`](https://github.com/noetl/noetl/tree/main/noetl/core/dsl/engine/models) — see [Models](dsl_models)
- [`planner.py`](https://github.com/noetl/noetl/blob/main/noetl/core/dsl/engine/planner.py) — see [Planner](dsl_planner)
- [`executor/`](https://github.com/noetl/noetl/tree/main/noetl/core/dsl/engine/executor) — covered here

For user-facing playbook YAML / language reference see [DSL](dsl);
this page is the **internals**.

## Why a separate engine package

The engine is **side-effect free** at import time and operates over
**Pydantic models** rather than raw YAML dicts. That separation gives:

- **Type safety end-to-end.** Once parsed, every reference is a typed
  field — `step.next.spec.mode` instead of `step["next"]["spec"]["mode"]`.
- **Cheap dry-runs.** Planning + validation run without touching
  Postgres, NATS, or any I/O.
- **Replayability.** The same models run through the same planner
  produce the same plan, regardless of when the playbook was
  registered.
- **Reusability across surfaces.** The [Catalog](catalog) validates
  YAML at register-time using the parser; the worker re-parses on
  command fetch; the server runs the executor — all sharing the
  same model definitions.

## End-to-end pipeline

```
playbook YAML
    │
    ▼  parser/  (DSLParser.parse)
    │  - yaml.safe_load
    │  - _validate_canonical_v10()  ← rejects deprecated patterns
    │  - Playbook(**data)  ← Pydantic construction
    │
Playbook model
    │
    ├──► planner.build_fanout_reduce_plan(playbook)
    │     │
    │     ▼ FanoutReducePlan  (static; used by replay, validation, runtime)
    │
    └──► executor/  (event-driven; reacts to incoming events)
          │
          ├── lifecycle.py  — persist events, manage step lifecycle
          ├── state.py       — ExecutionState in-memory
          ├── commands.py    — emit noetl.command rows
          ├── transitions.py — evaluate arcs / next, schedule successors
          ├── rendering.py   — Jinja late-render task config
          ├── control_flow.py — loop/conditional helpers
          ├── events.py      — event-by-event handler dispatch
          ├── queries.py     — DB lookups
          ├── store.py       — PlaybookRepo + StateStore
          ├── outbox.py      — atomic event-mirror enqueue
          ├── base.py        — engine base class
          └── common.py      — shared utilities
```

## Public exports

```python
from noetl.core.dsl.engine import (
    # Models — see [Models](dsl_models)
    Playbook, Step, StepSpec, ToolSpec, ToolCall, Loop, LoopSpec,
    Event, Command, CommandSpec,
    Arc, NextRouter, NextSpec, PolicyRule, PolicyRuleThen,
    StepPolicy, AdmitPolicy, TaskPolicy, TaskSpec, ToolOutcome,
    # Planner — see [Planner](dsl_planner)
    FanoutReducePlan, PlannedFanout, PlannedReduce,
    build_fanout_reduce_plan,
)
```

`models/__init__.py` re-exports everything from its submodules
(`common`, `events`, `policy`, `tools`, `workflow`, `executor`,
`commands`) via `from … import *` so the import-from-engine surface
stays flat.

## Executor submodule map

The executor sub-package is the heavy lifter. ~12 modules, ~8.5k
lines. Each is intentionally focused on one concern:

| Module | Lines | Purpose |
|---|---:|---|
| [`base.py`](https://github.com/noetl/noetl/blob/main/noetl/core/dsl/engine/executor/base.py) | 80 | Engine base class — composition of all mixins below. |
| [`common.py`](https://github.com/noetl/noetl/blob/main/noetl/core/dsl/engine/executor/common.py) | 939 | Shared types, logging context, time helpers, **per-event timing-capture + save_state coalescing contextvars** ([handle_event timing](handle_event_timing)). |
| [`state.py`](https://github.com/noetl/noetl/blob/main/noetl/core/dsl/engine/executor/state.py) | 542 | `ExecutionState` — in-memory state per execution_id; tracks step events, parent links, current step pointers. |
| [`store.py`](https://github.com/noetl/noetl/blob/main/noetl/core/dsl/engine/executor/store.py) | 685 | `PlaybookRepo` (load playbook + cache) + `StateStore` (resume from event log). Includes `save_state_terminal_lightweight` for terminal-event re-entries and a buffer-aware `save_state` that coalesces intermediate writes ([handle_event timing](handle_event_timing)). |
| [`lifecycle.py`](https://github.com/noetl/noetl/blob/main/noetl/core/dsl/engine/executor/lifecycle.py) | 467 | `_persist_event` (single-event) + `_persist_cascade_events` (batched, one `executemany INSERT` for cascading completion chains; see [handle_event timing](handle_event_timing)). |
| [`events.py`](https://github.com/noetl/noetl/blob/main/noetl/core/dsl/engine/executor/events.py) | 2620 | Event-by-event handler dispatch — the biggest file. Per-event-type method handlers (`_handle_playbook_started`, `_handle_step_done`, `_handle_command_completed`, …). The public `handle_event` wrapper binds the timing-capture + save_state-coalescing contextvars; see [handle_event timing](handle_event_timing). |
| [`commands.py`](https://github.com/noetl/noetl/blob/main/noetl/core/dsl/engine/executor/commands.py) | 1077 | Emit `noetl.command` rows + NATS notifications when a step needs to dispatch work. |
| [`transitions.py`](https://github.com/noetl/noetl/blob/main/noetl/core/dsl/engine/executor/transitions.py) | 1451 | Arc / next-router evaluation. On step terminal events, evaluates `when:` conditions, schedules successor steps, mutates context via `set:` blocks. |
| [`rendering.py`](https://github.com/noetl/noetl/blob/main/noetl/core/dsl/engine/executor/rendering.py) | 596 | Late-render task config against the merged context. Wraps the [DSL Render](render) layer with engine-specific helpers. |
| [`control_flow.py`](https://github.com/noetl/noetl/blob/main/noetl/core/dsl/engine/executor/control_flow.py) | 26 | Loop / conditional helpers. Small because most loop logic lives in [Frames](frames) + [Workflow](workflow) (result aggregation). |
| [`queries.py`](https://github.com/noetl/noetl/blob/main/noetl/core/dsl/engine/executor/queries.py) | 406 | DB SELECT queries for state lookups (catalog_id, parent execution, etc.). |
| [`outbox.py`](https://github.com/noetl/noetl/blob/main/noetl/core/dsl/engine/executor/outbox.py) | 38 | Atomic event-mirror enqueue (calls into the [Outbox](outbox) helpers). |

## Architecture pattern — mixin composition

The executor `base.py` defines an engine class composed of mixins:

```python
class Engine(
    LifecycleMixin,
    EventsMixin,
    CommandsMixin,
    TransitionsMixin,
    RenderingMixin,
    ControlFlowMixin,
    QueriesMixin,
    StateMixin,
    StoreMixin,
):
    ...
```

Each mixin owns the methods it advertises (`_persist_event` on
`LifecycleMixin`, `_handle_step_done` on `EventsMixin`, etc.) and
calls across mixins are done via `self.<method>`. The chain stays
flat — there's no deep inheritance — and the mixins are testable in
isolation.

## Event-driven dispatch

The engine never directly **executes** a step. Instead:

1. A new event arrives (`noetl.event` insert via API, or a
   subscriber pulling from NATS).
2. `events.py` dispatches to the matching `_handle_<event_type>`
   method.
3. The handler reads/updates `ExecutionState`, emits new events
   (commands, lifecycle markers), and/or calls
   `transitions.py` to schedule successors.

This is the **Petri-net transition** pattern: events are tokens,
state is the marking, handlers are transitions. The DSL's `arcs:`
block ([DSL § routing](dsl#routing--arcs-vs-next)) compiles directly
to handler routing rules.

## Where the engine runs

The engine is **server-side**. It's invoked by:

- The HTTP endpoint that accepts new events
  ([Batch Events API](batch_events_async)) — each accepted event
  triggers a handler.
- The [Command Reaper](command_reaper) republishing path —
  republished events flow back through the same handlers.
- The [Recovery: Auto-Resume](recovery_autoresume) restart path —
  builds an `ExecutionState` from the event log and resumes from
  the last terminal event.

Workers don't run the engine. They run [tools](tools); the engine
**tells** workers what to run (by emitting `noetl.command` rows).

## When to read the executor source

You probably don't need to read it for normal NoETL usage. Reach
into the executor when:

- **Adding a new event type.** Add a handler method to `events.py`
  and (if it has state implications) update `ExecutionState`.
- **Adding a new policy.** Extend `transitions.py` to honor it
  during routing.
- **Debugging a stuck execution.** The handler dispatch in
  `events.py` and the transition logic in `transitions.py` are
  where most "why didn't my step run" cases land.

For most other contributor work — new tools, new DSL surfaces —
you'll change the right thing without touching the executor:
[Tools](tools) for new `kind:` values, [Models](dsl_models) for new
declarative fields, [Parser](dsl_parser) for new validation rules.

## What's deliberately not here

- **Tool execution** — that's [Runtime Execution](execution_runtime) and the per-tool pages.
- **Worker dispatch** — that's [Worker](worker) + [Messaging](messaging).
- **DB pool** — engine code uses [DB Pool](db); pool management itself isn't here.
- **NATS subscription** — engine emits commands; [Messaging](messaging) does the actual NATS write.

Keeping these out keeps the engine focused on the **state machine** itself.

## Related

- [DSL](dsl) — user-facing playbook language; this engine
  implements it
- [Parser](dsl_parser) — YAML → Playbook model
- [Models](dsl_models) — the Pydantic types the engine operates on
- [Planner](dsl_planner) — `build_fanout_reduce_plan`
- [DSL Render](render) — the rendering layer the engine's
  `rendering.py` mixin wraps
- [Event Store](event_store) — where engine-emitted events land
- [Catalog](catalog) — validates incoming playbook YAML via the
  parser at register-time
