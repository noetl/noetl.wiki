# DSL

The **NoETL DSL** — the YAML language playbooks are written in.
Version 10 is the canonical format, with event-driven execution and
explicit Petri-net-style routing arcs. The DSL package owns the
schema, template rendering, the canonical Pydantic models, and the
execution engine.

**Source:** [`noetl/core/dsl/`](https://github.com/noetl/noetl/tree/main/noetl/core/dsl)
([`render.py`](https://github.com/noetl/noetl/blob/main/noetl/core/dsl/render.py),
[`playbook.schema.json`](https://github.com/noetl/noetl/blob/main/noetl/core/dsl/playbook.schema.json),
[`engine/`](https://github.com/noetl/noetl/tree/main/noetl/core/dsl/engine))

## Package shape

```
noetl/core/dsl/
├── render.py                 ← Jinja2 rendering for templates and SQL
├── playbook.schema.json      ← JSON Schema for playbook validation
├── schema.py                 ← DatabaseSchema bootstrap (server-side; not the YAML schema)
├── _generate_schema.py       ← regenerates playbook.schema.json from Pydantic models
└── engine/
    ├── models/               ← Pydantic models: Playbook, Step, Tool, Arc, Policy, …
    ├── parser/               ← YAML → models (with validation)
    ├── planner.py            ← Fanout/reduce plan builder
    └── executor/             ← The step-execution engine (~8k lines)
```

The page you're reading covers the **language surface and where to
find things**. For the actual user-facing rendering, see
[render](render).

## Top-level playbook shape

```yaml
apiVersion: noetl.io/v1
kind: Playbook
metadata:
  name: my_playbook
  path: tests/fixtures/playbooks/my_playbook

workload:                       # default + caller-supplied execution inputs
  facility_id: 1
  mode: "default"

workbook:                       # reusable action catalog (optional)
  - name: query_widgets
    tool:
      kind: postgres
      auth: warehouse_pg
    args: { ... }

workflow:                       # the step sequence
  - name: load
    kind: postgres
    auth: warehouse_pg
    command: "SELECT * FROM widgets LIMIT 100;"
    next:
      - step: transform
        when: "{{ load.data.rowcount > 0 }}"
      - step: skip
        else: true

  - name: transform
    kind: python
    code: |
      ...

arcs:                           # explicit routing arcs (v10 canonical)
  - step: error_handler
    when: "{{ event.name == 'step.failed' }}"

policies:                       # admission / retry policies (v10)
  - name: rate_limit_external_api
    admit:
      mode: exclusive
      rules:
        - when: "{{ step.kind == 'http' }}"
          then: { allow: true, throttle: "100/min" }
```

The canonical structure is validated against
[`playbook.schema.json`](https://github.com/noetl/noetl/blob/main/noetl/core/dsl/playbook.schema.json)
(1394 lines, auto-generated from the Pydantic models). Register-time
validation happens in the [catalog](catalog) `POST /catalog/register`
endpoint.

## v10 canonical models

Exported from [`noetl.core.dsl.engine`](https://github.com/noetl/noetl/blob/main/noetl/core/dsl/engine/__init__.py):

| Model | Purpose |
|---|---|
| `Playbook` | Top-level container — workload, workbook, workflow, arcs, policies. |
| `Step` / `StepSpec` | One workflow step. |
| `ToolCall` / `ToolSpec` | The tool a step invokes (`{kind: postgres, ...}`). |
| `Loop` / `LoopSpec` | `loop:` block (iterator + result-aggregation strategy). |
| `Command` / `CommandSpec` | Internal command record (the executable unit derived from a step). |
| `Event` | Internal event record. |
| `Arc` | Petri-net routing arc — evaluated on terminal boundary events. |
| `NextRouter` / `NextSpec` | Per-step `next:` block (legacy/inline routing). |
| `AdmitPolicy` | Step admission policy (`mode: exclusive` + `rules`). |
| `TaskPolicy` / `StepPolicy` / `PolicyRule` / `PolicyRuleThen` | Policy machinery — admission, retry, throttling. |
| `TaskSpec` | Resolved task config for executor input. |
| `ToolOutcome` | Resolved tool output (status + data + reference + meta). |
| `FanoutReducePlan` / `PlannedFanout` / `PlannedReduce` | Output of `build_fanout_reduce_plan` — Phase 1 plan for frame-shaped row windows. |

## Routing — arcs vs. `next:`

Two equivalent surfaces for routing between steps:

### `next:` (per-step, inline)

```yaml
- name: load
  ...
  next:
    - step: transform
      when: "{{ load.data.rowcount > 0 }}"
    - step: skip
      else: true
```

Easier to read for linear flows. Each step's `next:` block declares
which step runs next based on a `when:` condition.

### `arcs:` (Petri-net, top-level)

```yaml
arcs:
  - step: error_handler
    when: "{{ event.name == 'step.failed' }}"
    set:
      ctx.last_error: "{{ event.message }}"
  - step: notify_complete
    when: "{{ event.name == 'playbook.completed' }}"
```

Centralized routing over all steps. Arcs are evaluated by the server
on **terminal boundary events** (`step.done`, `step.failed`,
`playbook.completed`, etc.). The `set:` block can mutate the workload
context as part of the transition. This is the canonical v10 model;
`next:` blocks compile down to arcs internally.

## Policies — admission & retry

```yaml
policies:
  - name: rate_limit_external_api
    admit:
      mode: exclusive          # exclusive (first-match) | inclusive
      rules:
        - when: "{{ step.kind == 'http' }}"
          then: { allow: true, throttle: "100/min" }
        - else:
            then: { allow: true }
    retry:
      rules:
        - when: "{{ error.status >= 500 }}"
          then: { max_attempts: 3, backoff_multiplier: 2.0 }
```

Policies are server-side: admission gates whether a step is even
scheduled (rate limiting, exclusivity, feature flags); retry gates
how the step is re-attempted on failure (uses the same engine
documented on the [retry](retry) page).

## Engine pipeline

```
playbook YAML
      │
      ▼
parser/  ───►  validate against playbook.schema.json
      │        + parse to Pydantic models
      ▼
models/  ───►  Playbook, Step, ToolSpec, Arc, …
      │
      ▼
planner  ───►  FanoutReducePlan (frame-shaped windows for Phase 1)
      │
      ▼
executor/  ───────►  for each step:
   ├── rendering.py    Jinja-render args/template fields
   ├── state.py        per-step state machine
   ├── lifecycle.py    emit task_start / task_done / task_error
   ├── commands.py     emit commands to noetl.command + NATS
   ├── transitions.py  evaluate arcs, schedule next step(s)
   ├── outbox.py       atomic event-mirror enqueue
   ├── events.py       structured event emission
   ├── queries.py      DB queries for state/lookups
   ├── store.py        result store integration
   └── control_flow.py loop / conditional / parallel orchestration
```

The executor submodule is large (~8k lines split across 12 files)
because it owns the full step lifecycle: render → admit → claim →
execute → ack → arc → next. It's *not* user-facing — playbook
authors interact with the language, not the engine internals. A
future doc round may give individual executor modules dedicated
pages.

## Regenerating the schema

```bash
python -m noetl.core.dsl._generate_schema > noetl/core/dsl/playbook.schema.json
```

Auto-generates [`playbook.schema.json`](https://github.com/noetl/noetl/blob/main/noetl/core/dsl/playbook.schema.json)
from the Pydantic models in `engine/models/`. Run after any model
change so the schema stays in sync with the Python source of truth.

## Template variables

Every step body is Jinja-rendered against a context that includes:

| Name | Contents |
|---|---|
| `workload` | The execution's workload dict (caller-supplied + defaults). |
| `ctx` | Mutable transition context (mutated by `set:` blocks on arcs). |
| `step` / `<step_name>` | Prior step results — `{{ load.data.rowcount }}` etc. |
| `args` | The step's `args:` block (per-call inputs). |
| `secrets` | Resolved secret-manager values (when used). |
| `auth` | Resolved auth map (rendered late, post-resolution). |
| `event` | Active event being evaluated on an arc (`event.name`, `event.message`, …). |
| `execution_id` / `tenant_id` / `organization_id` | Identifiers. |

See [render](render) for how rendering actually works and the special
proxy that lets `{{ step.data.rows }}` lazy-resolve from the result
store.

## Related

- [Render](render) — the user-facing Jinja rendering API
- [Workflow](workflow) — `kind: playbook` and `kind: workbook`
  step types implemented on top of the DSL
- [Tools](tools) — the `kind:` values steps can use
- [Frames](frames) — fanout/reduce plans the planner produces map
  onto frame leases
- [Retry](retry) — policy `retry.rules` use the same `when`/`then`
  shape as standalone `retry:` blocks
- [Catalog](catalog) — validates incoming playbooks against
  `playbook.schema.json` at register time
