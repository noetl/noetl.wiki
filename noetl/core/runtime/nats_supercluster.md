# NATS Supercluster

Multi-cluster NATS topology generator for NoETL — produces
`nats.conf` config blocks and Kubernetes manifests (ConfigMap +
StatefulSet + headless Service) for a meshed JetStream
supercluster. v2 spec Phase 4 round 3 closes Phase 4 + the v2
distributed-runtime spec.

**Source:** [`noetl/core/runtime/nats_topology.py`](https://github.com/noetl/noetl/blob/main/noetl/core/runtime/nats_topology.py)

## Cluster vs. supercluster

NATS exposes two related topologies:

- **Cluster** — 3+ NATS servers connected via a `cluster {}`
  block; share JetStream state via Raft consensus. Single
  account namespace, mutual `route` URLs between members.
- **Supercluster** — multiple clusters connected via NATS
  **gateway** connections (`gateway {}` block). Each cluster
  has its own JetStream state; gateways enable cross-cluster
  subject routing without shared Raft.

A degenerate single-cluster supercluster (one cluster, no
peers) emits a valid cluster-only config — the generator
handles both shapes.

## Inputs — `ClusterTopology` + `SuperclusterTopology`

```python
from noetl.core.runtime.nats_topology import (
    ClusterTopology, SuperclusterTopology,
)

a = ClusterTopology(
    cluster_id="a",
    cluster_size=3,
    region="us-east-1",
    cluster_urn="noetl://tenant/default/org/default/region/us-east-1/cluster/a",
)
b = ClusterTopology(
    cluster_id="b",
    cluster_size=3,
    region="us-west-2",
    cluster_urn="noetl://tenant/default/org/default/region/us-west-2/cluster/b",
)
topo = SuperclusterTopology(clusters=(a, b))
```

### `ClusterTopology` fields

| Field | Type | Default | Effect |
|---|---|---|---|
| `cluster_id` | `str` | — (required) | Short identifier. Becomes the StatefulSet name suffix (`nats-cluster-<id>`), gateway/cluster `name`. |
| `cluster_size` | `int` | `3` | StatefulSet replicas. JetStream's Raft minimum for HA is 3. |
| `region` | `str?` | `None` | Locality hint; copied into pod labels. |
| `zone` | `str?` | `None` | Locality hint; copied into pod labels. |
| `cluster_urn` | `str?` | `None` | Canonical `noetl://` URN (see [Resource Locator](resource_locator)) that drives the JetStream `domain` derivation. |
| `jetstream_domain` | `str?` | `None` | Explicit override; wins over the URN derivation when set. |

### `SuperclusterTopology` fields

| Field | Type | Default | Effect |
|---|---|---|---|
| `clusters` | `tuple[ClusterTopology, ...]` | — (required) | All clusters in the supercluster. |
| `namespace` | `str` | `"nats-supercluster"` | Kubernetes namespace for every cluster. |
| `image` | `str` | `"nats:latest"` | NATS server image. Pin a digest in production. |

`SuperclusterTopology.__post_init__` validates the inputs:
duplicate `cluster_id`s, `cluster_size < 1`, and empty cluster
lists all raise `ValueError` at construction time.

### JetStream domain derivation

When `jetstream_domain` is unset and `cluster_urn` is set, the
domain comes from the URN's NATS subject form (round 1's
`to_nats_subject()`) with `noetl.` stripped and `.`/`-` collapsed
to `_`. Example:

```
URN:    noetl://tenant/acme/org/research/region/us-east1/cluster/a
domain: tenant_acme_org_research_region_us_east1_cluster_a
```

Falling back further: when both `cluster_urn` and `jetstream_domain`
are unset, the domain is `cluster_id.replace("-", "_")`.

## Generated `nats.conf`

```python
from noetl.core.runtime.nats_topology import build_nats_conf
print(build_nats_conf(a, supercluster=topo))
```

```hocon
port: 4222
http_port: 8222

jetstream {
  store_dir: /data/jetstream
  domain: "tenant_default_org_default_region_us_east_1_cluster_a"
  max_memory_store: 1GB
  max_file_store: 5GB
}

cluster {
  name: "a"
  port: 6222
  routes: [
    nats-route://nats-cluster-a-0.nats-cluster-a.nats-supercluster.svc.cluster.local:6222
    nats-route://nats-cluster-a-1.nats-cluster-a.nats-supercluster.svc.cluster.local:6222
    nats-route://nats-cluster-a-2.nats-cluster-a.nats-supercluster.svc.cluster.local:6222
  ]
}

gateway {
  name: "a"
  port: 7222
  gateways: [
    { name: "b", urls: ["nats://nats-cluster-b.nats-supercluster.svc.cluster.local:7222"] }
  ]
}

accounts {
  $SYS {
    users: [
      { user: sys, password: sys }
    ]
  }
  NOETL {
    jetstream: enabled
    users: [
      { user: noetl, password: noetl }
    ]
  }
}
```

The accounts block is preserved verbatim from the existing
single-node [`ci/manifests/nats/nats.yaml`](https://github.com/noetl/noetl/blob/main/ci/manifests/nats/nats.yaml)
so the `noetl` user — and every client + worker that currently
authenticates against it — keeps working against the
supercluster without re-issuing credentials. Per-tenant accounts
are out-of-phase follow-up work.

## Sample manifests

Two canonical clusters live committed in the `noetl/ops` repo at
[`ci/manifests/nats-supercluster/`](https://github.com/noetl/ops/tree/main/ci/manifests/nats-supercluster):

- `namespace.yaml` — the `nats-supercluster` namespace.
- `cluster-a.yaml` — full ConfigMap + StatefulSet + Service for
  cluster `a` in `us-east-1`.
- `cluster-b.yaml` — symmetric for cluster `b` in `us-west-2`.

Both files are generated by `build_cluster_manifests` +
`dump_manifests_yaml` and committed verbatim. (Earlier rounds
shipped drift-guard tests that compared the committed YAML
against generator output; those tests were dropped when the
manifests moved to `noetl/ops`. The structural assertions in
`test_build_nats_conf_*` and `test_build_cluster_manifests_*`
already cover the wire shape.) Regen recipe lives in the
manifest README.

`noetl/ops` also hosts a sibling parameterized renderer playbook
at
[`automation/infrastructure/nats_supercluster.yaml`](https://github.com/noetl/ops/blob/main/automation/infrastructure/nats_supercluster.yaml)
that deploys one cluster member at a time with overrideable
parameters — complementary to the opinionated 2-cluster static
sample above.

## Install + verify

KEDA-style: **manual one-off cluster setup**. Not yet bundled
into `noetl k8s deploy`. The existing single-node deployment in
the `nats` namespace stays untouched; the supercluster is a
separate, opt-in topology.

### Apply

```bash
# From the noetl/ops repo root
kubectl apply -f ci/manifests/nats-supercluster/namespace.yaml
kubectl apply -f ci/manifests/nats-supercluster/cluster-a.yaml
kubectl apply -f ci/manifests/nats-supercluster/cluster-b.yaml

kubectl rollout status statefulset/nats-cluster-a -n nats-supercluster
kubectl rollout status statefulset/nats-cluster-b -n nats-supercluster
```

### Verify

```bash
# Pods Running / Ready
kubectl get pods -n nats-supercluster -o wide

# Inspect routes and gateways via the monitoring port
kubectl exec -n nats-supercluster nats-cluster-a-0 -- \
  /bin/sh -c 'curl -s http://localhost:8222/routez'
kubectl exec -n nats-supercluster nats-cluster-a-0 -- \
  /bin/sh -c 'curl -s http://localhost:8222/gatewayz'

# Or via the nats CLI with a port-forward
kubectl port-forward -n nats-supercluster nats-cluster-a-0 8222:8222
nats server gateway list
nats stream cluster-info <stream-name>
```

## Tuning

| Knob | Default | Rule of thumb |
|---|---|---|
| `cluster_size` | `3` | JetStream Raft requires 3 minimum for HA. Bump to 5 for higher fault tolerance; odd sizes only. |
| `cluster_urn` / locality | `None` | Set per-cluster `region` + `zone` so pod labels carry placement metadata for the scheduler. |
| Gateway TLS | not configured | Production deployments should add `tls { ... }` inside the `gateway` block. Out-of-phase follow-up. |
| `max_file_store` / `max_memory_store` | `5GB` / `1GB` | Match the existing single-node values; per-cluster JetStream storage. |
| PVC size | `5Gi` | `volumeClaimTemplates` matches `max_file_store`; bump together. |
| Per-tenant accounts | single `NOETL` | Out-of-phase. Phase 4 round 3 preserves the existing `NOETL` account; per-tenant accounts wait for the catalog era. |

## What this round does NOT do

- **No client-side rewiring.** [NATS publishers / subscribers](messaging)
  and the worker ConfigMap keep pointing at
  `nats.nats.svc.cluster.local`. Cluster-aware client routing
  arrives once the catalog can pick the right cluster per
  request.
- **No per-tenant NATS accounts.** Future round.
- **No cross-cluster stream mirror / source.** The gateway
  topology enables it; nothing in this round configures a
  stream to mirror.
- **No edits to `ci/manifests/nats/nats.yaml`.** The existing
  single-node deployment is the default `noetl k8s deploy`
  target.
- **No live install.** Documented as a manual one-off above.

## Related

- [Resource Locator](resource_locator) — URN scheme + NATS
  subject derivation. JetStream domains come from this.
- [KEDA Scaler](keda) — worker autoscaling. Round 2 of Phase 4.
  Currently uses the global `$G` account; per-tenant accounts +
  account-aware scalers are out-of-phase work.
- [Runtime Topology](topology) — worker identity, locality
  metadata.
- [Messaging](messaging) — Python client config; not yet
  cluster-aware.
