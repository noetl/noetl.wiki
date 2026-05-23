# Runtime Topology

Worker identity, locality metadata, and **placement evaluation** —
the "where does this worker live, and how close is it to that source?"
layer that powers topology-aware scheduling. The [Frames API](frames)
calls into this module on every claim to record a placement decision
with each frame event.

**Source:** [`noetl/core/runtime/topology.py`](https://github.com/noetl/noetl/blob/main/noetl/core/runtime/topology.py)

## Unified resource locator: worker identity

Every worker has a canonical [`noetl://…`](https://github.com/noetl/noetl/blob/main/noetl/core/resource_locator.py)
locator built from tenant / org / cluster / node / pool. The schema is
strict alternating `key/value` segments:

```
noetl://tenant/<tenant_id>/org/<organization_id>[/region/<region>][/zone/<zone>][/cluster/<cluster_id>][/node/<node_id>]/worker/<worker_pool>
```

Locality segments emit in **coarse-to-fine** order so URN
prefixes sort naturally by geographic scope. Unset segments are
omitted entirely (not emitted as empty pairs).

| Segment | Required | Source |
|---|---|---|
| `tenant` | yes | call site |
| `org` | yes | call site |
| `region` | no | env `NOETL_REGION` |
| `zone` | no | env `NOETL_ZONE` |
| `cluster` | no | env `NOETL_CLUSTER_ID` / `NOETL_CLUSTER_NAME` |
| `node` | no | env `NOETL_NODE_ID` / `NODE_NAME` |
| `worker` | yes | env `NOETL_WORKER_POOL_NAME` (default `worker-cpu-01`) or `worker_id` |

See [Resource Locator](resource_locator) for the underlying URN
scheme + locality extraction + NATS-subject derivation.

### Build a locator

```python
from noetl.core.runtime.topology import worker_locator

locator = worker_locator(
    tenant_id="acme",
    organization_id="research",
    worker_id="worker-cpu-7",
    locality={"region": "us-central1",
              "zone": "us-central1-a",
              "cluster_id": "us-central1-prod",
              "node_id": "gke-pool-3-x9k2",
              "worker_pool": "worker-cpu-7"},
)
# → noetl://tenant/acme/org/research/region/us-central1/zone/us-central1-a/cluster/us-central1-prod/node/gke-pool-3-x9k2/worker/worker-cpu-7
```

Returns `None` on any validation failure (`ResourceLocatorError`,
`TypeError`, `ValueError`) so callers can degrade gracefully.

### Parse a locator

```python
from noetl.core.runtime.topology import parse_worker_locator, WorkerLocatorParts

parts: WorkerLocatorParts = parse_worker_locator(
    "noetl://tenant/acme/org/research/region/us-central1/zone/us-central1-a"
    "/cluster/us-central1-prod/worker/worker-cpu-7"
)
# parts.tenant_id == "acme"
# parts.organization_id == "research"
# parts.region == "us-central1"
# parts.zone == "us-central1-a"
# parts.cluster_id == "us-central1-prod"
# parts.node_id is None
# parts.worker_pool == "worker-cpu-7"

parts.as_locality()
# {
#   "worker_pool": "worker-cpu-7",
#   "region": "us-central1",
#   "zone": "us-central1-a",
#   "cluster_id": "us-central1-prod",
# }
```

Validation:
- Must start with `tenant`.
- Must use alternating `key/value` segments.
- Unknown segment names raise `ResourceLocatorError`.
- `tenant` / `org` / `worker` are required; others optional.

### Bootstrap locality from environment

```python
from noetl.core.runtime.topology import worker_locality_from_env

locality = worker_locality_from_env()
# {"node_id": "gke-pool-3-x9k2",
#  "cluster_id": "us-central1-prod",
#  "region": "us-central1",
#  "zone": "us-central1-a",
#  "worker_pool": "worker-cpu-01",
#  "runtime": "cpu"}
```

Env vars consulted (first non-empty wins):

| Field | Env vars |
|---|---|
| `node_id` | `NOETL_NODE_ID` / `NODE_NAME` |
| `cluster_id` | `NOETL_CLUSTER_ID` / `NOETL_CLUSTER_NAME` |
| `region` | `NOETL_REGION` |
| `zone` | `NOETL_ZONE` |
| `worker_pool` | `NOETL_WORKER_POOL_NAME` (default `worker-cpu-01`) |
| `runtime` | `NOETL_WORKER_POOL_RUNTIME` (default `cpu`) |

Empty values are stripped from the returned dict.

## Locality distance

Two topology hints get reduced to a single **distance level** drawn
from this ordered scale:

```python
LOCALITY_DISTANCES = ("node", "zone", "region", "cluster", "any")
```

`locality_distance(source, target)` returns the **closest shared
level**:

| Match | Returns |
|---|---|
| Both have the same non-empty `node_id` | `"node"` |
| Both have the same non-empty `zone` | `"zone"` |
| Both have the same non-empty `region` | `"region"` |
| Both have the same non-empty `cluster_id` | `"cluster"` |
| Otherwise | `"any"` |

```python
from noetl.core.runtime.topology import locality_distance

locality_distance(
    {"node_id": "gke-pool-3-x9k2", "zone": "us-central1-a"},
    {"node_id": "gke-pool-3-x9k2", "zone": "us-central1-a"},
)
# "node"

locality_distance(
    {"region": "us-central1"},
    {"region": "us-east1"},
)
# "any"
```

The "closest" semantics mean `node` wins over `zone` even if both
match — co-location at the closer scale is always preferred.

## Placement evaluation

`placement_evaluation(source, target, max_distance="any")` returns a
**replayable** placement record suitable for embedding in event
metadata:

```python
from noetl.core.runtime.topology import placement_evaluation

placement_evaluation(
    source={"node_id": "gke-pool-3-x9k2", "zone": "us-central1-a"},
    target={"zone": "us-central1-a"},
    max_distance="zone",
)
# {"distance": "zone",
#  "max_distance": "zone",
#  "within_max_distance": True}
```

| Field | Meaning |
|---|---|
| `distance` | Result of `locality_distance(source, target)`. |
| `max_distance` | The constraint the caller wanted to enforce. |
| `within_max_distance` | `True` iff `distance` ≤ `max_distance` in the `LOCALITY_DISTANCES` order. |

This record is what the [Frames API](frames) stores in the frame event
`meta.placement` field — so the [projector](projector) can fold
placement decisions and dashboards can show cross-zone vs. local frame
ratios.

`locality_within(source, target, max_distance=…)` returns just the
`within_max_distance` boolean for callers that don't need the audit
fields.

## Worker pools and autoscaling

Worker pools are scaled by KEDA based on NATS JetStream consumer
lag — see the dedicated [KEDA Scaler](keda) page. The autoscaler's
`ScaledObject` name and the NATS consumer it watches both derive
from the pool's URN (via [Resource Locator](resource_locator)'s
`to_nats_subject()`), so a multi-pool deployment can spin up
scalers programmatically without name collisions.

## Worker pool taxonomy (informational)

Beyond the locator, worker pools also carry a `runtime` hint
(`cpu`, `gpu`, `tpu`, `quantum`, …) seeded from
`NOETL_WORKER_POOL_RUNTIME`. The scheduler can match a workload's
backend hint (see the [glut-probe-design compute backends table](https://github.com/kadyapam/glut-probe-design/blob/main/README.md#compute-backends))
to a worker pool with the matching `runtime`. The topology module
only **carries** this hint — selection lives in scheduler code that
imports it.

## Related

- [Frames](frames) — calls `placement_evaluation()` per frame claim and
  embeds the result in event metadata
- [Event Store](event_store) — replay relies on placement metadata
  being deterministic, which is why `placement_evaluation` is a pure
  function
- [Projector](projector) — folds placement records into projection
  state so dashboards can read them back
- Spec: [noetl_distributed_runtime_spec.md](https://github.com/noetl/docs/blob/main/docs/features/noetl_distributed_runtime_spec.md)
  Phase 4 — Unified Resource Locator + KEDA autoscaling +
  topology-aware scheduling
