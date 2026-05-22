# DSL Planner

`build_fanout_reduce_plan(playbook) -> FanoutReducePlan` — a small,
**side-effect-free** planner that extracts a static fan-out/reduce
topology from a parsed playbook. Used by validation, replay
tooling, and (eventually) the runtime stage opener. Today it lives
as a single 138-line file; a contributor-friendly walkthrough fits
on one page.

**Source:** [`noetl/core/dsl/engine/planner.py`](https://github.com/noetl/noetl/blob/main/noetl/core/dsl/engine/planner.py)

## Why pre-plan fan-out/reduce

NoETL's [DSL](dsl) supports both linear flows and fan-out via
`next.spec.mode: inclusive` routers. The runtime *could* discover
fan-out boundaries on the fly (every time a step terminates,
re-evaluate the arcs)—but pre-extracting them once gives:

- **Cheaper validation.** Tools that lint a playbook for cycles,
  unreachable steps, or missing reduce handlers operate on the
  static graph.
- **Predictable replay.** The same playbook gives the same plan,
  every time. Replay tooling can pre-stage [Frames](frames) for
  each fan-out without re-parsing routing on every event.
- **Future stage opener.** Phase 4 of the v2 distributed-runtime
  spec uses this plan to open stages with the right shape; the
  planner is already in place so that integration is a wiring
  exercise, not a design exercise.

## Public types

```python
@dataclass(frozen=True)
class PlannedFanout:
    """A step whose inclusive-mode router has 2+ targets."""
    step: str
    arcs: tuple[str, ...]                     # target step names
    reduce_steps: tuple[str, ...] = ()        # the downstream reducers

@dataclass(frozen=True)
class PlannedReduce:
    """A step that has 2+ upstream steps converging on it."""
    step: str
    upstream_steps: tuple[str, ...]

@dataclass(frozen=True)
class FanoutReducePlan:
    fanouts: tuple[PlannedFanout, ...] = ()
    reduces: tuple[PlannedReduce, ...] = ()

    def is_empty(self) -> bool:
        return not self.fanouts and not self.reduces

def build_fanout_reduce_plan(playbook: Playbook) -> FanoutReducePlan:
    ...
```

All three types are `frozen=True` — once a plan is built, it's
immutable. This makes it safe to cache, share across threads, and
hash for deduplication.

## What counts as a fan-out

A step is a **fan-out boundary** when:

1. Its `step.next` is non-empty AND
2. `step.next.spec.mode == "inclusive"` AND
3. It has at least 2 targets (after filtering arcs whose target
   doesn't actually exist in the workflow — defensive).

```yaml
- step: dispatch_facilities
  next:
    spec:
      mode: inclusive            # ← this makes it a fan-out
    arcs:
      - step: process_facility_a
      - step: process_facility_b
      - step: process_facility_c
```

`exclusive`-mode routers — even with multiple arcs — are **not**
fan-outs; the runtime picks one match. So an `exclusive` router
with multiple targets is a *conditional branch*, not a fan-out.

## What counts as a reduce

A step is a **reduce boundary** when:

- More than one step in the workflow lists it as a target via
  `next.arcs`.

```yaml
- step: process_facility_a
  next:
    arcs:
      - step: aggregate           # ← target

- step: process_facility_b
  next:
    arcs:
      - step: aggregate           # ← target

- step: aggregate                 # ← reduce: has 2 upstream
  ...
```

The planner walks the whole workflow to build the `incoming`
adjacency, then any step with `|incoming| > 1` is a reduce.

## Algorithm

The function is ~100 lines once you strip away the helpers:

```python
def build_fanout_reduce_plan(playbook):
    steps_by_name   = {s.step: s for s in playbook.workflow}
    workflow_order  = {s.step: i for i, s in enumerate(playbook.workflow)}
    graph: dict[str, tuple[str, ...]] = {}
    incoming: dict[str, set[str]] = {s.step: set() for s in playbook.workflow}

    # Pass 1: build graph + incoming
    for step in playbook.workflow:
        targets = tuple(_arc_targets(step, steps_by_name))
        graph[step.step] = targets
        for target in targets:
            incoming.setdefault(target, set()).add(step.step)

    # Pass 2: identify reduce boundaries
    reduce_names = {
        s for s, up in incoming.items()
        if s in steps_by_name and len(up) > 1
    }

    # Pass 3: identify fan-out boundaries (inclusive-mode, ≥2 targets)
    fanouts = []
    for step in playbook.workflow:
        router = step.next
        if not router or not router.spec or router.spec.mode != "inclusive":
            continue
        targets = tuple(_arc_targets(step, steps_by_name))
        if len(targets) < 2:
            continue
        fanouts.append(PlannedFanout(
            step=step.step,
            arcs=targets,
            reduce_steps=_reachable_reduces_sorted(graph, reduce_names, targets, workflow_order),
        ))

    # Pass 4: build PlannedReduce list, ordered by workflow position
    reduces = tuple(
        PlannedReduce(step=name, upstream_steps=_sorted_by_workflow(upstream, workflow_order))
        for name, upstream in sorted(incoming.items(), key=lambda kv: workflow_order.get(kv[0], len(workflow_order)))
        if name in reduce_names
    )

    return FanoutReducePlan(fanouts=tuple(fanouts), reduces=reduces)
```

Three deterministic passes:

1. **Build the graph** — for each step, follow `step.next.arcs[]`,
   collect target names that exist in the workflow.
2. **Identify reduces** — steps with multiple incoming edges.
3. **Identify fan-outs** — steps whose router is `inclusive` and
   has ≥2 targets.

## Pairing fan-out with downstream reduces

Each `PlannedFanout` carries a `reduce_steps` tuple — the set of
reduce boundaries reachable from any of the fan-out's targets.
Computed by `_reachable_reduces`:

```python
def _reachable_reduces(graph, reduce_names, roots):
    """Walk forward from each fan-out root; collect reduce-named steps."""
    found = set()
    stack = list(reversed(roots))
    visited = set()
    while stack:
        name = stack.pop()
        if name in visited:
            continue
        visited.add(name)
        if name in reduce_names:
            found.add(name)
            continue                     # don't descend through a reduce
        for target in reversed(graph.get(name, ())):
            if target not in visited:
                stack.append(target)
    return found
```

Two key behaviors:

1. **Stops at the first reduce.** A reduce within a fan-out's
   subtree is reported, but the walk doesn't continue past it.
   That's the natural "stage" boundary — work after the reduce is
   a downstream stage.
2. **Iterative DFS with `visited`** — handles diamonds (the same
   step reachable via multiple paths) without exponential
   blow-up.

## Deterministic ordering

Both `fanouts` and `reduces` come back sorted by the original
workflow-order index of each step. This means:

- The first step declared in `workflow:` that's a fan-out becomes
  `fanouts[0]`.
- A fan-out's `reduce_steps` are sorted by the reducer's workflow
  position.
- A reducer's `upstream_steps` are sorted by each upstream's
  workflow position.

Determinism matters because the plan is sometimes cached or
fingerprinted — two equivalent playbooks must produce identical
plan tuples, not just equivalent sets.

## Empty plan

```python
plan = build_fanout_reduce_plan(playbook)
if plan.is_empty():
    # No fan-outs, no reduces. Pure linear / conditional flow.
    ...
```

A linear playbook (each step has zero or one target, no convergence)
returns `FanoutReducePlan()` with empty tuples. The
`is_empty()` helper is a fast skip-path for callers that only do
extra work when a plan has content.

## Where the plan is used

Today (v2 spec Phase 6):

- **Engine transition layer** caches the plan on `ExecutionState`
  via the `state.fanout_reduce_plan` lazy property and uses it to
  annotate emitted commands. See [Engine integration](#engine-integration)
  below.
- **Register-time validation** runs `validate_fanout_reduce_plan`
  during `DSLParser.parse` and surfaces advisory warnings via the
  `noetl.core.dsl.engine.planner` logger (no failures — warnings
  only).
- **Replay tooling** uses the plan to checkpoint correctly at
  reduce boundaries.

Planned:

- **Reducer-wait semantics** — defer scheduling a reducer step
  until all upstream commands terminate. Behavior change, deserves
  its own round.
- **Runtime stage opener** ([v2 spec Phase 4](https://github.com/noetl/docs/blob/main/docs/features/noetl_distributed_runtime_spec.md))
  will pre-open [Frame](frames) stages at planned boundaries using
  the same plan as the static skeleton.
- **Scheduler integration** — the [Scheduler](scheduler) will use
  the plan's stage boundaries as the natural break points for
  resource-bound planning.

## Engine integration

The [DSL Engine](dsl_engine)'s transition layer wires the plan into
command emission in two places:

### `state.fanout_reduce_plan` — cached accessor

```python
class ExecutionState:
    @property
    def fanout_reduce_plan(self) -> FanoutReducePlan:
        """Cached static fan-out/reduce plan."""
        if self._fanout_reduce_plan is None:
            self._fanout_reduce_plan = build_fanout_reduce_plan(self.playbook)
        return self._fanout_reduce_plan
```

The plan is a pure function of `state.playbook`, so it's computed
**once** per execution and reused across every fan-out transition.
Saves measurable work on high-throughput PFT-style workloads where
the engine evaluates many fan-outs per execution.

### Command metadata

When the engine emits commands for a step's successors, two
annotation passes run:

| Path | When it fires | Metadata key | Shape |
|---|---|---|---|
| `_annotate_fanout_reduce_commands` | `next.spec.mode == "inclusive"` with ≥2 targets matching a planned fan-out | `metadata["fanout_reduce"]` | `{planner_version: 1, fanout_step, fanout_targets, target_step, target_index, reduce_steps}` |
| `_annotate_reducer_commands` | Any issued command whose `target_step` is a planned reducer | `metadata["planner_reducer"]` | `{planner_version: 1, reducer_step, upstream_steps, source_step}` |

Both annotations are **static plan information** — they describe
what the planner already knew about the playbook shape. They don't
change runtime control flow; they let replay tooling, dashboards,
and (later) the scheduler reason about commands without re-running
the planner.

### `validate_fanout_reduce_plan(playbook) -> list[str]`

Advisory linter that surfaces structural anomalies:

| Warning code | Trigger |
|---|---|
| `[fanout_no_reducer]` | Inclusive-mode fan-out with no reachable reducer. Often intentional, but worth flagging. |
| `[reducer_orphan]` | Reducer with fewer than 2 upstream — defensive guard for callers that synthesize plans by hand. |

Called from `DSLParser.parse` after Pydantic construction.
Warnings are logged at WARNING level on the
`noetl.core.dsl.engine.planner` logger; **never raises**. To
inspect warnings programmatically:

```python
from noetl.core.dsl.engine.planner import validate_fanout_reduce_plan
warnings = validate_fanout_reduce_plan(playbook)  # → list[str]
```

## Side-effect-free guarantee

```python
plan = build_fanout_reduce_plan(playbook)
plan = build_fanout_reduce_plan(playbook)
# both calls produce identical plans, no DB hits, no NATS calls
```

The function reads from the in-memory `Playbook` model only. No
I/O, no global state mutation, no logging. Safe to call from
tests, from CLI lint tools, from the catalog register endpoint —
anywhere a `Playbook` is in scope.

## Operations

### "I want to see my playbook's plan"

```python
from noetl.core.dsl.engine.parser import parse_playbook_file
from noetl.core.dsl.engine import build_fanout_reduce_plan

playbook = parse_playbook_file("foo.yaml")
plan = build_fanout_reduce_plan(playbook)

for fo in plan.fanouts:
    print(f"FANOUT {fo.step} → {fo.arcs}")
    print(f"  reduces at: {fo.reduce_steps}")

for r in plan.reduces:
    print(f"REDUCE {r.step} ← {r.upstream_steps}")
```

Useful when reasoning about a complex playbook's stage structure
without running it.

### "I want to validate that every fan-out has a reduce"

```python
for fo in plan.fanouts:
    if not fo.reduce_steps:
        print(f"WARNING: fan-out '{fo.step}' has no downstream reducer")
```

The runtime doesn't *require* a reducer — fan-out without join is
a legitimate "do this work and forget" pattern. But for
result-aggregation workflows ([Workflow](workflow) loop
aggregation), the reducer is the join point and missing reducers
mean lost results.

### "A reducer is failing because not all upstreams completed"

The reducer's `PlannedReduce.upstream_steps` tells you exactly
which steps should have finished before the reducer runs. Cross-
reference against the [Event Store](event_store) — for each upstream,
look for a terminal event (`step.done` / `step.failed`). The
missing one is where you start.

## Related

- [DSL Engine](dsl_engine) — the executor consumes the plan (when
  wired) to open stages
- [DSL](dsl) — `next.spec.mode: inclusive` is the language surface
  that creates fan-outs
- [Models](dsl_models) — `Arc`, `NextRouter`, `NextSpec`, `Step`
  are the inputs to this function
- [Frames](frames) — the runtime stage type the planner's output
  ultimately becomes
- [Workflow](workflow) — loop result aggregation, which is one
  flavor of fan-out/reduce
- [v2 distributed-runtime spec, Phase 6](https://github.com/noetl/docs/blob/main/docs/features/noetl_distributed_runtime_spec.md)
  — the future stage planner that supersedes
  `distributed_fanout_mode_spec.md` builds on top of this
  function
