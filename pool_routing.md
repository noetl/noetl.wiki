# Pool Routing

Mirrors [`noetl/core/runtime/pool_routing.py`](https://github.com/noetl/noetl/blob/main/noetl/core/runtime/pool_routing.py)
and the per-call-site threading in
[`noetl/core/messaging/nats_client.py`](https://github.com/noetl/noetl/blob/main/noetl/core/messaging/nats_client.py),
[`noetl/server/api/core/execution.py`](https://github.com/noetl/noetl/blob/main/noetl/server/api/core/execution.py),
[`noetl/server/api/core/batch.py`](https://github.com/noetl/noetl/blob/main/noetl/server/api/core/batch.py),
[`noetl/server/api/core/events.py`](https://github.com/noetl/noetl/blob/main/noetl/server/api/core/events.py),
[`noetl/server/api/core/recovery.py`](https://github.com/noetl/noetl/blob/main/noetl/server/api/core/recovery.py),
[`noetl/server/api/core/catalog_path.py`](https://github.com/noetl/noetl/blob/main/noetl/server/api/core/catalog_path.py),
and [`noetl/server/command_reaper.py`](https://github.com/noetl/noetl/blob/main/noetl/server/command_reaper.py).

## Purpose

When the server publishes a command notification to NATS, the
subject decides which worker pool's consumer claims it.  Pool
routing answers two orthogonal questions for every command:

1. **Tool kind** — is this kind Python-only (e.g. `agent`), or can
   the Rust pool dispatch it?  Source: `POOL_FILTER_MAP`.
2. **Playbook catalog path** — is this a privileged platform
   playbook (e.g. anything under `system/`) that only a privileged
   pool may claim, regardless of tool kind?  Source:
   `POOL_PATH_PREFIX_MAP`.

Path-based routing **wins** over kind-based.  A
`system/outbox_publisher` playbook with `tool: http` steps routes
to the system pool even though `http` would otherwise route to
`shared`.

## Subject shape

When `NOETL_COMMAND_ROUTING_ENABLED` is enabled, the command
notification subject is:

```
noetl.commands.<pool>.<execution_id>
```

`<pool>` is one of:

| Segment   | Consumer                          | Pool                                         | Source |
|-----------|-----------------------------------|----------------------------------------------|--------|
| `python`  | `noetl_worker_pool` (catch-all) + `noetl_worker_pool_python` | Python `noetl-worker`                        | `POOL_FILTER_MAP["agent"]`, `POOL_FILTER_MAP["task_sequence"]` |
| `shared`  | `noetl_worker_pool_shared`        | Rust + Python both subscribe                 | `DEFAULT_POOL_SEGMENT` |
| `system`  | `noetl_worker_pool_system`        | Rust `noetl-worker-system-pool` (privileged) | `POOL_PATH_PREFIX_MAP["system/"]` |

`<execution_id>` is a per-execution token that lets NATS-level
trace consumers subscribe to a single execution's commands without
parsing payloads.  Worker consumers ignore the trailing token
because their `filter_subject` matches the pool segment only.

When the routing flag is off (the default in fresh installs), the
helper returns the bare subject (`noetl.commands`) — no behaviour
change for any caller.

## Routing precedence

`route_subject(base, tool_kind, execution_id, *, playbook_path)`
applies both keys in this order:

1. `pool_segment_for_path(playbook_path)` — if non-`None`, that's
   the pool segment.  Path matching is `lstrip('/')` + prefix check
   against `POOL_PATH_PREFIX_MAP`.  Today the only prefix is
   `system/`.
2. `pool_segment_for_kind(tool_kind)` — falls back to the kind
   map.  Today's Python-only kinds:
   - `agent` — LLM framework bridge that uses
     `importlib.import_module` + `getattr` for dynamic dispatch.
   - `task_sequence` — engine-level pipeline construct (see
     [noetl/ai-meta#47](https://github.com/noetl/ai-meta/issues/47)).
     Implemented by `noetl/worker/task_sequence_executor.py`
     (~1.2k LoC) with pipeline-local `_prev` data threading,
     per-task flow-control rules (continue/retry/break/jump/fail),
     and special-case engine handling at ~11 sites in
     `noetl/core/dsl/engine/executor/{events,commands,state,store,common}.py`
     keyed off the synthetic `<parent>:task_sequence` step name.
     Porting to Rust would be multi-week work with no runtime
     benefit (each task's inner tool already dispatches through
     the existing `_execute_tool` callback).

   Everything else (including unknown kinds and `None`) →
   `shared`.

The privileged-path-wins rule is what lets system playbooks reuse
the generic tool kinds (`tool: http`, `tool: nats`, `tool: python`)
without needing parallel `system_*` kinds.

## How `playbook_path` reaches `route_subject`

Four command-emit call sites need to pass `playbook_path`:

| Call site | Source of `playbook_path` |
|---|---|
| `server/api/core/execution.py` `start_execution` | The catalog lookup at the top of the endpoint already binds `path`; passed directly into the publish tuple. |
| `server/api/core/events.py` (engine.handle_event commands) | Per-command — commands in this batch can span executions, so `cat_id` is captured per command and resolved via `catalog_path_for(cat_id)` after the DB transaction commits. |
| `server/api/core/batch.py` (batch acceptor commands) | Single-execution per batch — one `catalog_path_for(cat_id)` lookup, reused for every command in the publish list. |
| `server/command_reaper.py` (orphaned / stranded republishes) | SQL queries `LEFT JOIN noetl.catalog` so the row carries both `tool_kind` (already on `noetl.command`) and `path`. |

The hop from `cat_id` → `path` goes through `catalog_path_for`
(see below).

## `catalog_path_for(catalog_id)` — LRU cache

Mirrors [`noetl/server/api/core/catalog_path.py`](https://github.com/noetl/noetl/blob/main/noetl/server/api/core/catalog_path.py).

A tiny `OrderedDict`-backed LRU cache keyed by `int(catalog_id)`,
bounded at 1024 entries (`_CACHE_MAX_ENTRIES`).  Cache misses
trigger a single-row `SELECT path FROM noetl.catalog WHERE
catalog_id = %s`; the result is cached (including `None` for
unknown ids — negative caching so a misconfigured caller doesn't
re-hit the DB).  DB errors return `None` and do **not** cache so a
transient blip doesn't pin a stale `None`.

No TTL is needed because catalog rows are immutable per
`(path, version)` tuple — once `catalog_id=42` is assigned, its
`path` never changes.

The cache is process-local; each server pod has its own copy.
Cache miss volume is bounded: every distinct playbook seen since
process start adds at most one DB row.

## `POOL_PATH_PREFIX_MAP` extensibility

Adding a new privileged namespace (e.g. `auth/`, `recovery/`,
`debug/`) is a one-line entry in `pool_routing.py`:

```python
POOL_PATH_PREFIX_MAP: dict[str, str] = {
    "system/": "system",
    # "auth/": "auth",  # future
}
```

Plus a worker pool whose NATS consumer's `filter_subject` matches
`noetl.commands.<segment>.>`.  No Rust-side change needed — the
worker pool learns what it supports by which consumer it subscribes
to.

The trailing slash in the map key is significant: `system` (no
slash) does **not** match — guards against accidental matches like
`systemd_dashboard` or just the literal `system`.  See the test
file for the exact word-boundary cases.

## `NOETL_COMMAND_ROUTING_ENABLED` env flag

Boolean gate.  When unset / "0" / "false" / "no", `route_subject`
returns the base subject and the whole module is a no-op.  When set
to "1" / "true" / "yes" (case-insensitive), the hierarchical subject
is published.

Both worker pools' deployments and the server deployment carry the
same flag value so claim + publish agree on the topology.  The
single-pool legacy stream subject (`noetl.commands` without
segment) stays on the stream's `subjects` list during the
rollout window so publishes work whichever side of the flip the
publisher is on — see `command_stream_subjects`.

## Validation

End-to-end kind validation lives at
[`automation/development/validate-system-pool-routing.sh`](https://github.com/noetl/ops/blob/main/automation/development/validate-system-pool-routing.sh)
in `noetl/ops`.  Registers two minimal fixtures (one under
`system/`, one under `tests/fixtures/`), executes both via
`/api/execute`, and asserts:

- `noetl_worker_pool_system` consumer's `delivered.consumer_seq`
  ticks for the system playbook command.
- `noetl_worker_pool_shared` consumer's same counter ticks for the
  user-namespace command.
- `noetl.event` rows show the resulting `command.issued` events
  reference the correct catalog paths.

Unit coverage is in
[`tests/core/runtime/test_pool_routing.py`](https://github.com/noetl/noetl/blob/main/tests/core/runtime/test_pool_routing.py)
(path/kind/none cases + precedence + routing-flag-off behaviour) and
[`tests/server/api/core/test_catalog_path.py`](https://github.com/noetl/noetl/blob/main/tests/server/api/core/test_catalog_path.py)
(LRU cache hit/miss, negative caching, DB error, eviction at bound).

## Related

- [Messaging](messaging) — the `NATSCommandPublisher` whose
  `subject` field is the base passed to `route_subject`.
- [KEDA Scaler](keda) — the `ScaledObjectSpec.nats_consumer` field
  binds a pool deployment to one of these segmented consumers.
- [Command Reaper](command_reaper) — orphan / stranded republish
  path that now JOINs `noetl.catalog` for routing data.
- ai-meta [System Pool umbrella (`noetl/ai-meta#46`)](https://github.com/noetl/ai-meta/issues/46) — Phase 2.a.2 brief.
- ai-meta wiki [Data-Access-Boundary](https://github.com/noetl/ai-meta/wiki/Data-Access-Boundary) — the privilege rule the system pool implements.
