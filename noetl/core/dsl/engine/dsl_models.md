# DSL Models

The **Pydantic models** that represent a NoETL playbook after parsing.
Eight submodules under `models/` group related types: `common`
(base types), `workflow` (Step / Playbook / Loop / Frame /
LoopPolicy / FramePolicy), `tools` (ToolSpec / ToolCall / ToolOutcome),
`policy` (admission / retry rules), `events` (Event), `commands`
(Command), `executor` (TaskSpec / engine I/O), and `common` (shared
imports).

**Source:** [`noetl/core/dsl/engine/models/`](https://github.com/noetl/noetl/tree/main/noetl/core/dsl/engine/models)
([`__init__.py`](https://github.com/noetl/noetl/blob/main/noetl/core/dsl/engine/models/__init__.py))

## Package import shape

```python
from noetl.core.dsl.engine.models import (
    # Core workflow types
    Playbook, Step, StepSpec, Loop, LoopSpec, LoopPolicy, FramePolicy,
    # Tools
    ToolSpec, ToolCall, ToolOutcome,
    # Routing & policies
    Arc, NextRouter, NextSpec,
    AdmitPolicy, StepPolicy, TaskPolicy, TaskSpec,
    PolicyRule, PolicyRuleThen,
    # Engine I/O
    Event, Command, CommandSpec,
)
```

The `models/__init__.py` does `from .<submod> import *` for each
submodule, so everything is flat once you import `from
noetl.core.dsl.engine.models`. The submodule split is for
file-size hygiene; consumers don't need to know which file a model
lives in.

## Submodule breakdown

| Submodule | Lines | What's in it |
|---|---:|---|
| [`common.py`](https://github.com/noetl/noetl/blob/main/noetl/core/dsl/engine/models/common.py) | 26 | Shared imports (`BaseModel`, `Field`, `Literal`, `Optional`, `Any`, `Union`, …) re-exported for the other model files. |
| [`workflow.py`](https://github.com/noetl/noetl/blob/main/noetl/core/dsl/engine/models/workflow.py) | 550 | `Playbook`, `Step`, `StepSpec`, `Loop`, `LoopSpec`, `LoopPolicy`, `FramePolicy`. The big one — owns the top-level shape. |
| [`tools.py`](https://github.com/noetl/noetl/blob/main/noetl/core/dsl/engine/models/tools.py) | 231 | `ToolSpec`, `ToolCall`, `ToolOutcome`. The tool-binding surface. |
| [`policy.py`](https://github.com/noetl/noetl/blob/main/noetl/core/dsl/engine/models/policy.py) | 133 | `AdmitPolicy`, `PolicyRule`, `PolicyRuleThen`, `Arc`, `NextRouter`, `NextSpec`. Admission + routing rules. |
| [`events.py`](https://github.com/noetl/noetl/blob/main/noetl/core/dsl/engine/models/events.py) | 159 | `Event` — the canonical event envelope shared between the engine and `noetl.event`. |
| [`commands.py`](https://github.com/noetl/noetl/blob/main/noetl/core/dsl/engine/models/commands.py) | 91 | `Command`, `CommandSpec` — the dispatch unit emitted from a scheduled step. |
| [`executor.py`](https://github.com/noetl/noetl/blob/main/noetl/core/dsl/engine/models/executor.py) | 229 | `TaskSpec`, `TaskPolicy`, `StepPolicy`, `ToolOutcome` (re-exported). Engine I/O contracts. |

## Top-level model — `Playbook`

```python
class Playbook(BaseModel):
    apiVersion: str = "noetl.io/v1"
    kind: Literal["Playbook"] = "Playbook"
    metadata: Metadata
    workload: dict[str, Any] = {}        # default workload bindings
    workbook: list[WorkbookEntry] = []   # reusable action catalog
    workflow: list[Step]                  # the step sequence (required)
    arcs: list[Arc] = []                  # top-level routing arcs
    policies: list[StepPolicy] = []       # named policy rules
```

The Pydantic v2 model `model_config` enables `populate_by_name=True`
so both snake_case and YAML-style aliases work, and
`extra="forbid"` rejects unknown fields. The parser's validation
mixin pre-filters those before construction so the Pydantic
failure modes stay focused on value-level issues.

## `Step` and `StepSpec`

```python
class Step(BaseModel):
    step: str                            # step name (required, unique within workflow)
    spec: StepSpec                       # detailed config
    next: Optional[NextRouter] = None    # per-step routing
    on_failure: Optional[OnFailure] = None

class StepSpec(BaseModel):
    tool: ToolSpec | list[ToolSpec]      # single or pipeline
    args: dict[str, Any] = {}
    loop: Optional[Loop] = None
    policy: Optional[StepPolicy] = None
    timeout_seconds: Optional[int] = None
```

`tool` accepts either a single `ToolSpec` (one tool runs) or a list
(pipeline: tool outputs flow into the next). The parser enforces
v10 by rejecting bare-string tool specs.

`Step.spec.policy` is **step-level** — controls admission, retry,
throttling for this one step. The playbook-level `policies` list
is a catalog of **named** policies that a step can reference by
name rather than inline.

## `Loop`, `LoopSpec`, `LoopPolicy`, `FramePolicy`

The loop family models the four levels of loop control:

```python
class LoopSpec(BaseModel):
    items: str | list[Any] | dict[str, Any]   # iterator source
    mode: Literal["local", "distributed"] = "local"
    iterator: str = "item"                     # binding name inside the loop body
    result: ResultAggregation = ...
    policy: Optional[LoopPolicy] = None
    frame: Optional[FramePolicy] = None        # cursor-loop frame sizing
```

| Model | Controls |
|---|---|
| `Loop` / `LoopSpec` | What iterates and how the per-iteration result aggregates. |
| `LoopPolicy` | Scheduling: `exec: distributed` puts iterations on workers; `local` runs them in-process. |
| `FramePolicy` | For cursor loops: `max_rows`, `max_seconds`, `max_bytes`, `lease_seconds`, `heartbeat_seconds`. See [Frames](frames) for the runtime side. |

## `ToolSpec`, `ToolCall`, `ToolOutcome`

```python
class ToolSpec(BaseModel):
    kind: str                            # "http" / "postgres" / ... (v10 required)
    auth: dict[str, AuthSpec] | str = {} # alias map or single credential name
    # kind-specific fields (validated by per-tool Pydantic submodels where they exist)
    model_config = {"extra": "allow"}    # tool-specific fields pass through

class ToolCall(BaseModel):
    """A resolved, ready-to-execute tool invocation."""
    spec: ToolSpec
    rendered_args: dict[str, Any]        # post-Jinja-render args
    auth_resolved: dict[str, Any] = {}

class ToolOutcome(BaseModel):
    """The result of running a ToolCall."""
    status: Literal["ok", "error"]
    data: Any = None
    text: Optional[str] = None
    error: Optional[str] = None
    reference: Optional[ResultRef] = None   # when result was externalized
```

`ToolSpec` uses `extra="allow"` because per-tool fields vary
(`endpoint:` for HTTP, `command:` for Postgres, `code:` for
Python). The per-tool executors validate their own fields at
dispatch time.

## Routing — `Arc`, `NextRouter`, `NextSpec`

```python
class Arc(BaseModel):
    step: str                            # target step name (required)
    when: Optional[str] = None           # Jinja boolean expression
    set: dict[str, Any] = {}             # context mutations on traverse

class NextSpec(BaseModel):
    mode: Literal["exclusive", "inclusive"] = "exclusive"

class NextRouter(BaseModel):
    spec: NextSpec = NextSpec()
    arcs: list[Arc]
```

`mode: exclusive` — first matching arc fires; remaining are
skipped. The default.

`mode: inclusive` — all matching arcs fire simultaneously. This is
how playbook-level fan-out is declared. The [Planner](dsl_planner)
walks the workflow and extracts inclusive multi-target routers as
`PlannedFanout` boundaries.

The top-level `playbook.arcs[]` list (separate from per-step
`Step.next`) is the **Petri-net-style** routing layer — evaluated
by the engine on terminal boundary events like `playbook.completed`
or `step.failed`. Per-step `next.arcs[]` compiles down to top-level
arcs internally; the dual surface exists so authors can keep
linear flows inline while pulling cross-cutting routing
(error handlers, post-hooks) into the playbook-level list.

## Policies — `AdmitPolicy`, `PolicyRule`, `PolicyRuleThen`

```python
class AdmitPolicy(BaseModel):
    mode: Literal["exclusive", "inclusive"] = "exclusive"
    rules: list[PolicyRule]

class PolicyRule(BaseModel):
    when: Optional[str] = None           # Jinja boolean
    then: PolicyRuleThen

class PolicyRuleThen(BaseModel):
    allow: bool = True
    throttle: Optional[str] = None       # e.g. "100/min"
    delay_seconds: Optional[float] = None
    set: dict[str, Any] = {}
```

`AdmitPolicy.mode` is the **rule evaluation strategy**, mirroring
`NextSpec.mode`:

- `exclusive` — first matching rule wins; the rest are skipped.
- `inclusive` — all matching rules combine (allows compose with
  AND; throttles take the strictest; delays sum).

## Engine I/O — `Event`, `Command`, `TaskSpec`

```python
class Event(BaseModel):
    """The canonical event envelope, shared with `noetl.event`."""
    event_id: int
    event_type: str
    execution_id: int
    step: Optional[str] = None
    parent_event_id: Optional[int] = None
    timestamp: Optional[datetime] = None
    catalog_id: Optional[int] = None
    payload: dict[str, Any] = {}
    meta: dict[str, Any] = {}
    name: Optional[str] = None
    error: Optional[str] = None
    result: Optional[Any] = None

class Command(BaseModel):
    """A dispatchable command — what the engine emits to noetl.command."""
    event_id: int                        # the parent event this command came from
    execution_id: int
    command_id: str                       # snowflake
    step_name: str
    spec: CommandSpec
    status: Literal["PENDING", "CLAIMED", "RUNNING", "COMPLETED", "FAILED", "CANCELLED"]
    worker_id: Optional[str] = None
    claimed_at: Optional[datetime] = None
    created_at: datetime

class TaskSpec(BaseModel):
    """The fully-resolved task config the engine hands to the dispatcher."""
    tool: ToolSpec
    args: dict[str, Any]
    auth_resolved: dict[str, Any]
    timeout_seconds: Optional[int]
    retry: Optional[Any] = None
```

`Event` is the shape the engine reads from and writes to
`noetl.event` (via the [Event Store](event_store)). `Command` is
the shape the engine writes to `noetl.command` to dispatch work
(see [Command Reaper](command_reaper) for what happens when a
command goes stale).

`TaskSpec` is the **final** shape — after Jinja rendering, auth
resolution, and policy evaluation — that goes through
[Runtime Execution](execution_runtime) `execute_task`.

## Pydantic v2 idioms used throughout

- **`model_config = {"extra": "forbid"}`** on top-level models —
  reject unknown fields. Catches typos at parse-time.
- **`model_config = {"extra": "allow"}`** on `ToolSpec` — allow
  tool-specific fields to pass through. The per-tool wiki pages
  document each tool's accepted fields.
- **`model_validator`** for cross-field invariants — e.g., "if
  `loop.mode == 'distributed'`, then `loop.policy.exec` must be
  `'distributed'` too."
- **`Literal[...]`** for enums — `Literal["exclusive", "inclusive"]`
  instead of free-form strings. Enables IDE autocompletion and
  strict type checks.
- **`Field(default_factory=...)`** for mutable defaults. The models
  never use `default=[]` (the classic Python footgun).

## Round-tripping

```python
playbook = parse_playbook(yaml_str)               # YAML → Playbook
data = playbook.model_dump(by_alias=True, exclude_none=True)
yaml_again = yaml.dump(data, sort_keys=False)
```

`exclude_none=True` is important — without it, optional fields
serialize as `null` and the YAML becomes noisier than the original.
`by_alias=True` produces the YAML-canonical field names where
the model uses different Python names internally (`step` vs.
`step_name` etc., depending on the field).

## Regenerating the JSON schema

The user-facing [`playbook.schema.json`](https://github.com/noetl/noetl/blob/main/noetl/core/dsl/playbook.schema.json)
is generated from these models via
[`_generate_schema.py`](https://github.com/noetl/noetl/blob/main/noetl/core/dsl/_generate_schema.py):

```bash
python -m noetl.core.dsl._generate_schema > noetl/core/dsl/playbook.schema.json
```

Run this after any model change so the JSON schema stays in sync.
The catalog uses the JSON schema for client-side validation; the
parser uses the Pydantic models for server-side validation. They
must agree.

## Related

- [DSL](dsl) — user-facing surface; references the same models
  but in YAML form
- [DSL Engine](dsl_engine) — what these models flow into
- [Parser](dsl_parser) — turns YAML into these models
- [Planner](dsl_planner) — operates on `Playbook.workflow[].next`
  to extract fan-out boundaries
- [Event Store](event_store) — the `noetl.event` row shape matches
  the `Event` model field-for-field
- [Tools](tools) — `ToolSpec.kind` values map to the per-tool
  executor pages
