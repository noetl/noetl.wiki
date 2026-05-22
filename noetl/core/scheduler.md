# Scheduler

`noetl.core.scheduler` — **constraint-programming-based step
scheduler**. Builds an execution plan from a DAG of steps, resource
capacities, and per-step durations using **Google's CP-SAT solver**.
Today it's a planning utility (compute a schedule, emit start/end
times); the dispatcher integration that actually enqueues to workers
is stubbed for future work.

**Source:** [`noetl/core/scheduler/`](https://github.com/noetl/noetl/tree/main/noetl/core/scheduler)
([`cp_sat_scheduler.py`](https://github.com/noetl/noetl/blob/main/noetl/core/scheduler/cp_sat_scheduler.py),
[`plan_types.py`](https://github.com/noetl/noetl/blob/main/noetl/core/scheduler/plan_types.py),
[`plan_builder.py`](https://github.com/noetl/noetl/blob/main/noetl/core/scheduler/plan_builder.py),
[`dispatcher.py`](https://github.com/noetl/noetl/blob/main/noetl/core/scheduler/dispatcher.py),
[`duration_model.py`](https://github.com/noetl/noetl/blob/main/noetl/core/scheduler/duration_model.py))

## Status

- **Planner:** complete and working. Given a step DAG, returns a
  schedule honoring precedence + cumulative resource caps.
- **Duration model:** simple defaults per `kind:` + optional
  filesystem cache from prior observations.
- **Dispatcher:** stub. The integration that submits the planned
  schedule to the worker fleet is out of scope today; the planner
  alone is useful for what-if analysis and capacity reasoning.

The scheduler complements — doesn't replace — the event-driven
[runtime](runtime) dispatch. Today, steps run as soon as their
DAG predecessors complete; the scheduler answers a different
question: **given known resource caps, what's the optimal
shape of an execution?**

## Public API

```python
from noetl.core.scheduler import (
    StepSpec, Edge, ResourceCap, Schedule,
    CpSatScheduler,
    build_plan,
    estimate_duration_ms,
)
```

### Types ([`plan_types.py`](https://github.com/noetl/noetl/blob/main/noetl/core/scheduler/plan_types.py))

```python
@dataclass
class StepSpec:
    id: str
    type: str                          # "http" / "postgres" / ... — drives duration estimate
    resources: dict[str, int]          # e.g. {"cpu": 1, "memory_gb": 4}
    duration_ms: int                   # required for the solver; usually from estimate_duration_ms
    tags: dict[str, str]               # arbitrary metadata (cost center, owner, …)

@dataclass
class Edge:
    u: str  # predecessor step id
    v: str  # successor step id

@dataclass
class ResourceCap:
    name: str                          # "cpu" / "memory_gb" / "nvidia.com/gpu" / …
    capacity: int                      # cluster-wide cumulative cap

@dataclass
class Schedule:
    starts_ms: dict[str, int]          # step_id → start time (ms from t=0)
    ends_ms: dict[str, int]
    durations_ms: dict[str, int]
```

## `CpSatScheduler.solve(steps, edges, capacities, horizon_ms=None) -> Schedule`

The core solver. Wraps Google OR-Tools' CP-SAT model:

1. **Build interval variables** per step:
   `interval = NewIntervalVar(start, duration, end, name)`.
2. **Add precedence constraints** for each edge `u → v`:
   `S[v] >= E[u]`.
3. **Add cumulative resource constraints** per resource name:
   the sum of demands of all intervals overlapping at any time
   point ≤ `capacity`.
4. **Objective:** minimize makespan (max of all end times).
5. **Solve** with a time budget (`max_seconds`, default 5.0).
6. **Materialize** the solution as a `Schedule` dict.

```python
from noetl.core.scheduler import CpSatScheduler, StepSpec, Edge, ResourceCap

scheduler = CpSatScheduler(max_seconds=5.0)

schedule = scheduler.solve(
    steps=[
        StepSpec(id="fetch",   type="http",     resources={"cpu": 1}, duration_ms=1200, tags={}),
        StepSpec(id="process", type="python",   resources={"cpu": 4}, duration_ms=8000, tags={}),
        StepSpec(id="store",   type="postgres", resources={"cpu": 1}, duration_ms=800,  tags={}),
    ],
    edges=[Edge("fetch", "process"), Edge("process", "store")],
    capacities=[ResourceCap("cpu", capacity=8)],
)

# schedule.starts_ms = {"fetch": 0, "process": 1200, "store": 9200}
# schedule.ends_ms   = {"fetch": 1200, "process": 9200, "store": 10000}
```

## `build_plan` ([`plan_builder.py`](https://github.com/noetl/noetl/blob/main/noetl/core/scheduler/plan_builder.py))

Higher-level helper that turns a playbook's step shape into the
(steps, edges, capacities) tuple `CpSatScheduler.solve` expects.
Walks the [DSL models](dsl) — pulls `kind:` for the step type,
infers resource demands from policy hints (`resources:` block on a
step or stage), and computes the edge list from `next:` / `arcs:`
declarations.

```python
from noetl.core.scheduler import build_plan, CpSatScheduler

steps, edges, capacities = build_plan(playbook)
schedule = CpSatScheduler().solve(steps, edges, capacities)
```

## Duration model ([`duration_model.py`](https://github.com/noetl/noetl/blob/main/noetl/core/scheduler/duration_model.py))

`estimate_duration_ms(step_id_or_type) -> int`. Two-tier lookup:

1. **Cache** — `NOETL_DURATION_CACHE` env (or the default file in
   the package) holds learned durations from prior runs. Keyed by
   either step_id or step_type.
2. **Defaults** — static fallbacks:

```python
_DEFAULTS_MS = {
    "http":     1200,
    "postgres":  800,
    "duckdb":   8000,
    "iterator":    0,
}
```

The cache is just a JSON file today — there's no learning loop
that automatically updates it. Operations workflows can populate it
from observed event-log durations periodically.

For a step type the cache doesn't know, the model returns the
default if available, else `1000` ms. This is **not** a precise
estimate — it's enough for the solver to compute a relative
schedule shape, and operators can override per-step via the
`StepSpec.duration_ms` field directly.

## Dispatcher ([`dispatcher.py`](https://github.com/noetl/noetl/blob/main/noetl/core/scheduler/dispatcher.py))

```python
class Dispatcher:
    """Stub dispatcher that would enqueue jobs to workers respecting
    earliest starts.

    For minimal scope in this change, we only keep the interface.
    Server integration is out of scope.
    """

    def dispatch(self, schedule: Schedule, steps: list[StepSpec]):
        return {
            "enqueued": [s.id for s in steps],
            "plan": {"starts_ms": schedule.starts_ms,
                     "ends_ms":   schedule.ends_ms},
        }
```

Currently returns the plan unchanged — no actual enqueueing.
Future integration: emit `command.scheduled` events that hold the
planned start time; the [Command Reaper](command_reaper) /
broker side waits until the scheduled time before publishing
command notifications. The hook lands in two paths:

- Capacity-bounded execution — limit cumulative GPU usage across
  concurrent playbooks.
- Cost optimization — prefer cheap workers when the schedule
  permits, e.g., schedule batch work for off-peak hours when
  capacity is otherwise idle.

## When the scheduler is useful today

Even with the stub dispatcher, the planner has utility:

- **What-if analysis.** "If I add 4 more GPU workers, what does my
  pipeline look like?" Bump the capacity, re-solve, compare
  makespans.
- **Critical path identification.** The longest dependency chain
  in the solved schedule is the lower bound on makespan — useful
  for prioritizing optimization work.
- **Resource sizing.** Given a target makespan, find the minimum
  cap that achieves it (binary-search on the capacity).
- **Pre-deployment validation.** Run the planner against a known
  workload to catch obvious capacity mismatches before the
  workload runs.

## Why CP-SAT

Versus alternative approaches:

- **Topological sort + greedy.** Doesn't honor cumulative resource
  caps. Fine for unconstrained DAGs; loses to CP-SAT when caps
  matter.
- **List scheduling.** Heuristic; gives reasonable schedules fast
  but doesn't prove optimality. CP-SAT does both: fast on small
  inputs, provably optimal up to the time budget.
- **LP/MILP.** Mature solvers exist but the modeling effort is
  higher and OR-Tools' CP-SAT specifically wins on scheduling
  problems thanks to its decomposition-aware backend.

Configurable solver time budget (`max_seconds=5.0` default) means
the planner returns a feasible schedule even when proving
optimality would take too long.

## Configuration

| Env var | Default | Effect |
|---|---|---|
| `NOETL_DURATION_CACHE` | `<package>/duration_cache.json` | Path to the per-type/per-step duration cache. JSON object mapping str → int (ms). |
| (per-call) `max_seconds` on `CpSatScheduler(__init__)` | `5.0` | CP-SAT time budget. |

## Operations

### "The solver returns infeasible"

Most common: the resource demand of a single step exceeds the
capacity. E.g., a `kind: container` step asking for 16 GPUs in a
cluster with 8. CP-SAT can't slice across the resource ceiling.

Either:

- Bump the capacity.
- Split the step.
- Mark the step as unschedulable and route it to a different
  cluster.

### "The schedule looks ugly"

Tighten the time budget (`max_seconds`) and accept a feasible-but-
not-optimal answer; or relax it (give the solver more time). The
default 5s is calibrated for small to medium DAGs — large
playbooks may need 30s+ to find truly optimal solutions.

### "I want to use observed durations"

Periodically (e.g., daily) run a maintenance playbook that:

1. Queries `noetl.event` for `step.completed` events with
   durations.
2. Aggregates per step type (or per step id for very stable steps).
3. Writes the medians to the JSON cache file pointed at by
   `NOETL_DURATION_CACHE`.

Next solve picks them up automatically.

## Related

- [DSL](dsl) — the step model the scheduler builds plans from
- [Execution](execution) — the lifecycle endpoints the dispatcher
  would integrate with
- [Runtime Topology](topology) — the locality / capacity surface
  that maps `resources:` demands to cluster reality
- [Command Reaper](command_reaper) — adjacent runtime self-healing;
  unrelated to scheduling but part of the same scheduling story
  (republished commands re-flow through the planner)
- [Frames](frames) — frame-shaped row-window claims; an alternative
  to traditional step scheduling for high-cardinality batch work
