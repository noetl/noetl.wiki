# NATS Supercluster

Multi-cluster NATS topology generator. **This page documents the
Python generator** — `ClusterTopology`, `SuperclusterTopology`,
`build_nats_conf`, `build_cluster_manifests`, `dump_manifests_yaml`
— that produces the `nats.conf` config bodies and Kubernetes
manifests (ConfigMap + StatefulSet + headless Service) for a
gateway-meshed JetStream supercluster.

> **Operations** (apply, verify, tuning, the three live-validation
> caveats — server_name, /healthz split, publishNotReadyAddresses)
> live in the `noetl/ops` wiki:
> **[NATS Supercluster — ops/wiki/manifests-nats-supercluster](https://github.com/noetl/ops/wiki/manifests-nats-supercluster)**.

**Source:** [`noetl/core/runtime/nats_topology.py`](https://github.com/noetl/noetl/blob/main/noetl/core/runtime/nats_topology.py)

v2 spec Phase 4 round 3 closes Phase 4 + the v2
distributed-runtime spec.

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

Falling back further: when both `cluster_urn` and
`jetstream_domain` are unset, the domain is
`cluster_id.replace("-", "_")`.

## Generated `nats.conf` (cluster `a`)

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

accounts { ... }   # preserved verbatim from the existing
                   # ci/manifests/nats/nats.yaml — $SYS + NOETL
```

The accounts block is preserved verbatim from the existing
single-node
[`ci/manifests/nats/nats.yaml`](https://github.com/noetl/noetl/blob/main/ci/manifests/nats/nats.yaml)
so the `noetl` user — and every client + worker that currently
authenticates against it — keeps working against the
supercluster without re-issuing credentials. Per-tenant
accounts are out-of-phase follow-up work.

## Generated Kubernetes manifests

`build_cluster_manifests(cluster, supercluster=topo)` returns a
3-element list of dicts (`ConfigMap`, `StatefulSet`, `Service`)
that you can serialize via `dump_manifests_yaml` or apply
directly via the Kubernetes Python client.

The committed canonical 2-cluster sample lives in the
`noetl/ops` repo at
[`ci/manifests/nats-supercluster/`](https://github.com/noetl/ops/tree/main/ci/manifests/nats-supercluster).
Apply / verify / tuning + the three operational caveats
(`server_name` required, split `/healthz` endpoints,
`publishNotReadyAddresses: true`) are documented on the
[ops/wiki NATS Supercluster page](https://github.com/noetl/ops/wiki/manifests-nats-supercluster).

`noetl/ops` also hosts a sibling parameterized renderer
playbook at
[`automation/infrastructure/nats_supercluster.yaml`](https://github.com/noetl/ops/blob/main/automation/infrastructure/nats_supercluster.yaml)
that deploys one cluster member at a time with overrideable
parameters — complementary to the opinionated 2-cluster static
sample above.

## What this generator does NOT do

- **No client-side rewiring.** [NATS publishers / subscribers](messaging)
  and the worker ConfigMap keep pointing at
  `nats.nats.svc.cluster.local`. Cluster-aware client routing
  arrives once the catalog can pick the right cluster per
  request.
- **No per-tenant NATS accounts.** Future round.
- **No cross-cluster stream mirror / source.** The gateway
  topology enables it; nothing in this round configures a
  stream to mirror.
- **No edits to the existing
  [`ci/manifests/nats/nats.yaml`](https://github.com/noetl/noetl/blob/main/ci/manifests/nats/nats.yaml).**
  The existing single-node deployment is the default
  `noetl k8s deploy` target.
- **No live install.** See the
  [ops/wiki page](https://github.com/noetl/ops/wiki/manifests-nats-supercluster)
  for the manual apply recipe.

## Related

- [Resource Locator](resource_locator) — URN scheme + NATS
  subject derivation. JetStream domains come from this.
- [KEDA Scaler](keda) — worker autoscaling. Round 2 of Phase 4.
  Uses the `NOETL` account; per-tenant accounts +
  account-aware scalers are out-of-phase work.
- [Runtime Topology](topology) — worker identity, locality
  metadata.
- [Messaging](messaging) — Python client config; not yet
  cluster-aware.
- [ops/wiki manifests-nats-supercluster](https://github.com/noetl/ops/wiki/manifests-nats-supercluster)
  — apply, verify, tuning, the three live-validation
  operational caveats.
