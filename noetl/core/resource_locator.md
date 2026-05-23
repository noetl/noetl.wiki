# Resource Locator

Canonical **NoETL Uniform Resource Names (URNs)** — the portable
identity scheme that ties together the event store, the payload
store, the storage tier, the runtime topology, and (in Phase 4)
the NATS supercluster + catalog routing layers.

A NoETL locator is **not** a transport URL. It is a content-free
identity string that callers can serialize, log, route on, and
parse back into structured form without ever dereferencing a
network endpoint.

**Source:** [`noetl/core/resource_locator.py`](https://github.com/noetl/noetl/blob/main/noetl/core/resource_locator.py)

## Scheme

```
noetl://<segment-1>/<segment-2>/.../<segment-N>
```

- Scheme: `noetl://` (constant; never overridden).
- Segments: slash-separated, URL-quoted, per-segment encoded.
- Convention: **alternating `key/value` segments** for everything
  except the legacy execution-result shape
  (`noetl://execution/<id>/result/<step>/<id>`), which is treated
  as positional.
- Forbidden in segments: `/`, query, fragment, params.

## API

| Symbol | Purpose |
|---|---|
| [`NoetlResourceLocator`](https://github.com/noetl/noetl/blob/main/noetl/core/resource_locator.py) | Parsed locator. Frozen dataclass over a tuple of segments. |
| `.parse(value)` | Parse a `noetl://…` string. |
| `.from_segments(seq)` | Build from a flat sequence of segments. |
| `.from_pairs(mapping)` | Build from alternating `key/value` pairs; empty values drop out. |
| `.from_nats_subject(subject)` | Reverse of `to_nats_subject` — see [NATS subject derivation](#nats-subject-derivation). |
| `.kind` (property) | First segment — the locator's top-level kind. |
| `.identity` (property) | Second segment — the kind's identity, when present. |
| `.is_known_kind` (property) | `True` iff `.kind` is in [`KNOWN_RESOURCE_KINDS`](#known-kind-taxonomy). |
| `.value_after(key)` | First segment immediately following `key`. |
| `.pairs()` | Alternating segments as a `{key: value}` dict. Raises on odd-length segments. |
| `.locality()` | `{region?, zone?, cluster?, node?}` extracted from the segments. |
| `.to_nats_subject()` | Canonical NATS subject derived from the locator. |
| `.child(*segments)` | New locator with `*segments` appended. |
| `parse_noetl_locator(value)` | Functional alias for `.parse`. |
| `build_noetl_locator(*segments)` | Build + serialize in one call. |
| `dataset_locator(tenant, org, dataset_id, *, region=, zone=, cluster_id=)` | Canonical dataset URN builder. |
| `stream_locator(tenant, org, stream_id, *, region=, zone=, cluster_id=)` | Canonical stream URN builder. |
| `partition_locator(tenant, org, stream_id, partition_index, *, region=, zone=, cluster_id=)` | Canonical partition URN builder. |

## Known-kind taxonomy

```python
KNOWN_RESOURCE_KINDS = frozenset({
    "tenant",     # worker / runtime identity (paired with topology helpers)
    "execution",  # playbook execution (legacy positional shape)
    "dataset",    # logical dataset for catalog routing
    "stream",     # event / data stream
    "partition",  # physical partition of a stream
    "payload",    # content-addressed payload (PayloadStore URIs)
})
```

The taxonomy is **advisory**, not enforced. Parsing an unknown
kind never raises:

```python
>>> from noetl.core.resource_locator import NoetlResourceLocator
>>> loc = NoetlResourceLocator.from_segments(["spaceship", "enterprise-d"])
>>> loc.is_known_kind
False
>>> str(loc)
'noetl://spaceship/enterprise-d'
```

This mirrors the [payload_ref typed binding](event_store#payload_ref-typed-binding)'s
`kind` discriminator: future shapes coexist with older readers
without breaking them. Catalog / router code branches on
`is_known_kind` and decides its own policy (log, warn, route to a
default, etc.).

## Locality segments

The locator carries four optional locality segments in
**coarse-to-fine** order:

```
noetl://tenant/<t>/org/<o>/region/<r>/zone/<z>/cluster/<c>/node/<n>/...
```

| Segment | Source | Used by |
|---|---|---|
| `region` | env `NOETL_REGION` | Phase 4 catalog routing (planned) |
| `zone` | env `NOETL_ZONE` | Locality-aware scheduling |
| `cluster` | env `NOETL_CLUSTER_ID` / `NOETL_CLUSTER_NAME` | Multi-cluster routing (Phase 4 round 3) |
| `node` | env `NOETL_NODE_ID` / `NODE_NAME` | Node-local IPC fast paths |

`NoetlResourceLocator.locality()` extracts whichever of these
are present into a plain dict with the keys preserved in
coarse-to-fine order. Segments that aren't set are omitted
entirely from the URN (not emitted as empty pairs).

See [topology](runtime/topology) for the worker-identity wrapper
that builds these URNs from the runtime environment.

## NATS subject derivation

Phase 4 round 3 (NATS supercluster) keys subjects off URNs. The
locator exposes a deterministic mapping:

```
noetl://tenant/acme/org/research/cluster/us-east-1/worker/cpu-01
     ↓ to_nats_subject()
noetl.tenant.acme.org.research.cluster.us-east-1.worker.cpu-01
```

### Mapping rules

- Strip the `noetl://` scheme.
- For each segment: keep `[a-zA-Z0-9_-]`; replace anything else
  with `_`. NATS doesn't allow `/`, `?`, whitespace, or the
  wildcard chars `*` / `>` in concrete subjects — the lossy
  collapse keeps subjects valid.
- Prefix with `noetl.` (exported as `NATS_SUBJECT_ROOT`) so NATS
  subject-permission rules can match `noetl.>`.
- Join segments with `.`.

### Lossiness caveat

The mapping is **lossy** for segments containing non-NATS-safe
characters. URL-quoted segments (e.g. `r%26d` from `r&d`)
collapse to underscores:

```python
>>> NoetlResourceLocator.from_segments(["tenant", "r&d"]).to_nats_subject()
'noetl.tenant.r_d'
```

Round-trip identity through `from_nats_subject()` is only
guaranteed when every original segment is already NATS-safe.

### Round-trip parser

```python
>>> subject = "noetl.tenant.acme.org.research.cluster.us-east-1"
>>> NoetlResourceLocator.from_nats_subject(subject)
NoetlResourceLocator(segments=('tenant', 'acme', 'org', 'research', 'cluster', 'us-east-1'))
```

Raises `ResourceLocatorError` if the subject doesn't start with
`noetl.` or has no segments after the prefix.

## Data-resource builders

Future catalog routing keys off three new URN shapes. Builders
are provided so call-sites don't hand-roll the segment order:

```python
from noetl.core.resource_locator import (
    dataset_locator,
    stream_locator,
    partition_locator,
)

dataset_locator("acme", "research", "sales-2026", region="us-east1")
# noetl://tenant/acme/org/research/region/us-east1/dataset/sales-2026

stream_locator("acme", "research", "orders-v1")
# noetl://tenant/acme/org/research/stream/orders-v1

partition_locator("acme", "research", "orders-v1", 7, cluster_id="prod-1")
# noetl://tenant/acme/org/research/cluster/prod-1/stream/orders-v1/partition/7
```

Locality fields (`region` / `zone` / `cluster_id`) are
keyword-only and entirely optional. The builders go through
`NoetlResourceLocator.from_pairs`, so empty values drop out
without emitting empty `region/` or `zone/` segments.

## Related

- [Runtime Topology](runtime/topology) — worker identity wrapper
  that builds URNs from the runtime environment, plus locality-
  distance helpers.
- [Frames](frames) — frame events carry worker locator + placement
  evaluation on every claim / commit.
- [Payload Store](payload_store) — `PayloadReference.uri` and the
  `payload_ref` typed binding both live in this URN family.
- [Event Store](event_store) — `EventRecord.payload_ref`
  serializes typed references through a canonical dict shape.
