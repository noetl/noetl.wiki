# KEDA Scaler

KEDA-driven autoscaling for NoETL worker pools, keyed off NATS
JetStream consumer lag. **This page documents the Python
generator** — `ScaledObjectSpec`, `build_worker_scaledobject`,
`dump_scaledobject_yaml` — that produces the `ScaledObject`
manifests.

> **Operations** (Helm install, kubectl apply, verify, tuning,
> smoke test, sample manifest) live in the `noetl/ops` wiki:
> **[KEDA Scaler — ops/wiki/manifests-keda](https://github.com/noetl/ops/wiki/manifests-keda)**.

**Source:** [`noetl/core/runtime/keda.py`](https://github.com/noetl/noetl/blob/main/noetl/core/runtime/keda.py)

## Purpose

Each worker pool consumes a NATS JetStream subject. When pending
messages grow faster than workers can drain them, KEDA scales the
target `Deployment` up; when the backlog clears, KEDA scales back
down to `minReplicaCount`.

The URN-driven derivation of names + consumer identity is the
load-bearing trick: a future multi-pool deployment can call
`build_worker_scaledobject()` for each worker URN and the
resulting `ScaledObject`s don't collide, because both the
metadata name and the NATS consumer name carry the pool's URN
segment.

## Inputs — `ScaledObjectSpec`

```python
from noetl.core.runtime.keda import ScaledObjectSpec

spec = ScaledObjectSpec(
    worker_pool_urn="noetl://tenant/default/org/default/worker/worker-cpu-01",
    deployment="noetl-worker",
)
```

| Field | Type | Default | Effect |
|---|---|---|---|
| `worker_pool_urn` | `str` | — (required) | Canonical worker URN. Must be `tenant`-shaped (see [Runtime Topology](topology)). Drives derivations. |
| `deployment` | `str` | — (required) | Name of the target `Deployment` to scale. |
| `namespace` | `str` | `"noetl"` | Namespace the `ScaledObject` lives in. |
| `scaler_name` | `str?` | derived | `f"{deployment}-scaler-{pool_segment}"` when `None`. |
| `min_replicas` | `int` | `1` | KEDA `minReplicaCount`. `0` enables scale-to-zero (gated by `activationLagThreshold`). |
| `max_replicas` | `int` | `20` | KEDA `maxReplicaCount`. |
| `polling_interval_seconds` | `int` | `10` | How often KEDA queries NATS monitoring. |
| `cooldown_seconds` | `int` | `30` | Time without lag before scaling down. |
| `nats_monitoring_endpoint` | `str` | `nats.nats.svc.cluster.local:8222` | NATS monitoring endpoint inside the cluster. |
| `nats_account` | `str` | `"NOETL"` | NATS account name. Must match the account the `noetl` user lives in (see `ci/manifests/nats/nats.yaml` accounts block). Per-tenant accounts are out-of-phase follow-up. |
| `nats_stream` | `str` | `"NOETL_COMMANDS"` | JetStream stream the consumer reads. |
| `nats_consumer` | `str?` | derived | URN subject body with `.` → `_` when `None`. |
| `lag_threshold` | `int` | `10` | Pending-messages-per-replica threshold for scaling up. |
| `activation_lag_threshold` | `int` | `1` | Minimum pending count to start scaling. Lets `min=0` work as scale-to-zero. |

> Live-kind validation caught the wrong default of `"$G"` and
> the unit suite now pins `DEFAULT_NATS_ACCOUNT == "NOETL"` so
> future edits break loudly. See PR #597.

### URN-derived defaults

When `scaler_name is None`:

```
f"{deployment}-scaler-{worker_pool_segment(urn)}"
```

`worker_pool_segment()` runs the URN through `to_nats_subject()` and
returns the last segment, so `worker-cpu-01` (from a
`worker/worker-cpu-01` URN tail) stays intact while a `worker/cpu pool`
URN with a space collapses to `cpu_pool`.

When `nats_consumer is None`:

```
to_nats_subject(urn).removeprefix("noetl.").replace(".", "_")
```

NATS consumer names disallow `.`, so the URN's subject form
(which uses `.` as the separator) is collapsed to `_`. Example:

```
URN:      noetl://tenant/acme/org/research/region/us-east1/worker/gpu-large
subject:  noetl.tenant.acme.org.research.region.us-east1.worker.gpu-large
consumer: tenant_acme_org_research_region_us-east1_worker_gpu-large
```

## Generated `ScaledObject`

```python
from noetl.core.runtime.keda import build_worker_scaledobject, dump_scaledobject_yaml

scaledobject = build_worker_scaledobject(spec)
print(dump_scaledobject_yaml(scaledobject))
```

```yaml
apiVersion: keda.sh/v1alpha1
kind: ScaledObject
metadata:
  name: noetl-worker-scaler-worker-cpu-01
  namespace: noetl
  labels:
    app: noetl-worker
    worker-pool: worker-cpu-01
    managed-by: noetl
spec:
  scaleTargetRef:
    name: noetl-worker
  minReplicaCount: 1
  maxReplicaCount: 20
  pollingInterval: 10
  cooldownPeriod: 30
  triggers:
  - type: nats-jetstream
    metadata:
      natsServerMonitoringEndpoint: nats.nats.svc.cluster.local:8222
      account: NOETL
      stream: NOETL_COMMANDS
      consumer: noetl_worker_pool
      lagThreshold: '10'
      activationLagThreshold: '1'
      useHttps: 'false'
```

KEDA requires every trigger-metadata value to be a string, even
for numeric fields. The generator stringifies `lagThreshold` and
`activationLagThreshold` for you.

`dump_scaledobject_yaml()` calls `yaml.safe_dump(..., sort_keys=False)`
so the top-level `apiVersion → kind → metadata → spec` order
survives. Diffs against committed manifests stay reviewable.

## Sample manifest

The canonical sample lives in the `noetl/ops` repo at
[`ci/manifests/keda/scaledobject-worker-cpu-01.yaml`](https://github.com/noetl/ops/blob/main/ci/manifests/keda/scaledobject-worker-cpu-01.yaml).
It is generated by the call shown in the file's header comment
and committed verbatim. Apply / verify / tuning instructions
live on the
[ops/wiki KEDA page](https://github.com/noetl/ops/wiki/manifests-keda).

## Related

- [Resource Locator](resource_locator) — URN → NATS subject /
  consumer derivation. Round 1 of Phase 4.
- [Runtime Topology](topology) — worker identity, locality
  metadata, `parse_worker_locator`. The URN this scaler keys off
  comes from there.
- [Messaging](messaging) — NATS client config; the consumer this
  scaler watches is the same one the worker subscribes to.
- [ops/wiki manifests-keda](https://github.com/noetl/ops/wiki/manifests-keda)
  — Helm install, apply, verify, tuning, smoke test.
