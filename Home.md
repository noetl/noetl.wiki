# NoETL Wiki

Operator and developer reference for the NoETL platform.

> ⚠⚠ **`noetl/noetl` is now a thin wrapper around the Rust `noetl` CLI.** The Python
> package tree these pages were written against — `noetl/{core,server,worker,tools,
> outbox,projector}` — **no longer exists.** It was retired in
> [noetl/ai-meta#201](https://github.com/noetl/ai-meta/issues/201), and the residue
> (77 Python files) was removed under
> [noetl/ai-meta#382](https://github.com/noetl/ai-meta/issues/382) /
> [noetl/noetl#701](https://github.com/noetl/noetl/pull/701).
>
> What the repository holds now:
>
> | path | what |
> | :-- | :-- |
> | `packaging/pypi/` | the wrapper — maturin/PyO3 build of the Rust CLI, published as the PyPI `noetl` package (`noetl`, `ntl`; no runtime dependencies) |
> | `noetl/database/ddl/postgres/schema_ddl.sql` | the platform DDL. **SQL, not Python** — `noetl/` holds nothing else, and CI enforces that |
> | `tests/database/` | the guard on that DDL contract |
>
>
> The wrapper and its release path have their own page:
> **[The PyPI wrapper and its release path](pypi-wrapper-release)** — the two
> `pyproject.toml` files, why a green publish job proves nothing, and how a
> shipped artifact is actually verified.
>
> **Read the rest of these pages as history, not as a map of the current tree.** The living
> references are the per-component wikis:
> [server](https://github.com/noetl/server/wiki) ·
> [worker](https://github.com/noetl/worker/wiki) ·
> [tools](https://github.com/noetl/tools/wiki) ·
> [cli](https://github.com/noetl/cli/wiki) ·
> [gateway](https://github.com/noetl/gateway/wiki).
> The DDL contract itself is live and is described by the schema file above.

Historically, pages mirrored the code package layout in
[`noetl/noetl`](https://github.com/noetl/noetl/tree/main/noetl) so a topic could be
found by walking the same tree as the source.

The published user-facing docs live at **https://noetl.dev**. This wiki
is the internal-style reference: deeper detail on internal contracts,
operational runbooks, and decisions that don't belong in the polished
site.

## Distributed runtime components

Reference docs for the event-sourced, projection-backed runtime
(v2 distributed-runtime spec phases 0–2). The authoritative design
document lives at
[`docs/features/noetl_distributed_runtime_spec.md`](https://github.com/noetl/docs/blob/main/docs/features/noetl_distributed_runtime_spec.md)
in [`noetl/docs`](https://github.com/noetl/docs).

### Core (`noetl/core/`)

| Page | Mirrors | What it covers |
|---|---|---|
| [Event Store](event_store) | [`noetl/core/event_store/`](https://github.com/noetl/noetl/tree/main/noetl/core/event_store) | `EventStore` Protocol, `EventRecord` envelope, checksum rules, Postgres adapter behavior |
| [Projection Store](projection_store) | [`noetl/core/projection_store/`](https://github.com/noetl/noetl/tree/main/noetl/core/projection_store) | `ProjectionStore` Protocol, DDL, version-monotonic upsert invariant, query API |
| [Payload Store](payload_store) | [`noetl/core/payload_store/`](https://github.com/noetl/noetl/tree/main/noetl/core/payload_store) | `PayloadStore` Protocol + filesystem reference adapter (content-addressed, sharded, atomic writes). Cloud adapters land in follow-up rounds. |
| [Storage](storage) | [`noetl/core/storage/`](https://github.com/noetl/noetl/tree/main/noetl/core/storage) | Tiered result store (memory/kv/disk/s3/gcs/db), `ResultRef`, backend registry, Arrow IPC helpers, Tier 1.5 cache |
| [Messaging](messaging) | [`noetl/core/messaging/`](https://github.com/noetl/noetl/tree/main/noetl/core/messaging) | NATS JetStream primitives: `NATSCommandPublisher`, `NATSEventPublisher`, `NATSCommandSubscriber` |
| [Cursor Drivers](cursor_drivers) | [`noetl/core/cursor_drivers/`](https://github.com/noetl/noetl/tree/main/noetl/core/cursor_drivers) | Pull-model `claim → process → release` registry + Postgres reference adapter (shared pool, `FOR UPDATE SKIP LOCKED`) |
| [Resource Locator](resource_locator) | [`noetl/core/resource_locator.py`](https://github.com/noetl/noetl/blob/main/noetl/core/resource_locator.py) | `noetl://` URN scheme, known-kind taxonomy, NATS subject derivation, dataset / stream / partition builders |
| [Runtime Topology](topology) | [`noetl/core/runtime/topology.py`](https://github.com/noetl/noetl/blob/main/noetl/core/runtime/topology.py) | Worker locator URN scheme (region / zone / cluster / node), locality distance, `placement_evaluation` |
| [KEDA Scaler](keda) | [`noetl/core/runtime/keda.py`](https://github.com/noetl/noetl/blob/main/noetl/core/runtime/keda.py) | `ScaledObject` generator for NATS JetStream consumer-lag-driven worker-pool autoscaling; URN-derived names + consumer identity |
| [Pool Routing](pool_routing) | [`noetl/core/runtime/pool_routing.py`](https://github.com/noetl/noetl/blob/main/noetl/core/runtime/pool_routing.py) | Subject derivation for command publishes — kind-based (`agent` → python) + path-based (`system/*` → system); `catalog_path_for` LRU cache; `NOETL_COMMAND_ROUTING_ENABLED` gate |
| [NATS Supercluster](nats_supercluster) | [`noetl/core/runtime/nats_topology.py`](https://github.com/noetl/noetl/blob/main/noetl/core/runtime/nats_topology.py) | Multi-cluster NATS topology generator + sample manifests for meshed JetStream supercluster; gateway URLs + cluster routes from URN |
| [Retry](retry) | [`noetl/core/runtime/retry.py`](https://github.com/noetl/noetl/blob/main/noetl/core/runtime/retry.py) | Unified `when` / `then` retry + pagination policy (tool-agnostic, first-match) |
| [Workflow](workflow) | [`noetl/core/workflow/`](https://github.com/noetl/noetl/tree/main/noetl/core/workflow) | `kind: playbook` (sub-playbooks), `kind: workbook` (reusable action catalog), loop result aggregation |
| [Inline Execution Detector](inline_execution) | [`noetl/core/workflow/playbook/inline_execution.py`](https://github.com/noetl/noetl/blob/main/noetl/core/workflow/playbook/inline_execution.py) | Round A inline-child eligibility detector and `kind: agent` dry-run + enforce observability |
| [Inline Runner](inline_runner) | [`noetl/core/workflow/playbook/inline_runner.py`](https://github.com/noetl/noetl/blob/main/noetl/core/workflow/playbook/inline_runner.py) | Round B worker inline execution runner: skips HTTP+NATS for detector-approved children |
| [DSL](dsl) | [`noetl/core/dsl/`](https://github.com/noetl/noetl/tree/main/noetl/core/dsl) | v10 playbook format: top-level shape, models, arcs, policies, engine pipeline |
| [DSL Render](render) | [`noetl/core/dsl/render.py`](https://github.com/noetl/noetl/blob/main/noetl/core/dsl/render.py) | `render_template`, `TaskResultProxy` for lazy result-store resolution, SQL-comment-aware rendering, filters |
| [DSL Engine](dsl_engine) | [`noetl/core/dsl/engine/`](https://github.com/noetl/noetl/tree/main/noetl/core/dsl/engine) | Engine package overview, full pipeline (parse → models → plan → execute), executor submodule map (12 modules, 8.5k lines) |
| [DSL Parser](dsl_parser) | [`noetl/core/dsl/engine/parser/`](https://github.com/noetl/noetl/tree/main/noetl/core/dsl/engine/parser) | `DSLParser`, YAML → Pydantic, v10 validation (rejects deprecated patterns), caching |
| [DSL Models](dsl_models) | [`noetl/core/dsl/engine/models/`](https://github.com/noetl/noetl/tree/main/noetl/core/dsl/engine/models) | Pydantic v10 types: Playbook, Step, ToolSpec, Arc, NextRouter, AdmitPolicy, Event, Command, TaskSpec |
| [DSL Planner](dsl_planner) | [`noetl/core/dsl/engine/planner.py`](https://github.com/noetl/noetl/blob/main/noetl/core/dsl/engine/planner.py) | `build_fanout_reduce_plan` — extracts static fan-out/reduce topology for stage opener + replay |
| [handle_event timing](handle_event_timing) | [`noetl/core/dsl/engine/executor/`](https://github.com/noetl/noetl/tree/main/noetl/core/dsl/engine/executor) (events.py + lifecycle.py + store.py + common.py) | Per-phase timing fields in `batch.completed.context`, terminal-event fast path, cascade event-log batching, save_state coalescing. Operator query recipes. |
| [Runtime](runtime) | [`noetl/core/runtime/`](https://github.com/noetl/noetl/tree/main/noetl/core/runtime) | Side-effect-free runtime utilities: `sql_split`, package overview, skeleton module map |
| [Runtime Execution](execution_runtime) | [`noetl/core/runtime/execution.py`](https://github.com/noetl/noetl/blob/main/noetl/core/runtime/execution.py) | `execute_task` dispatcher: tool-type resolution, dispatch table, sync↔async bridge, `ResultWrapper` |
| [Runtime Events](runtime_events) | [`noetl/core/runtime/events.py`](https://github.com/noetl/noetl/blob/main/noetl/core/runtime/events.py) | `report_event` / `report_event_async`: worker→server batch-events POST, metadata enrichment, locator/locality auto-fill |
| [Script Resolver](script) | [`noetl/core/script/`](https://github.com/noetl/noetl/tree/main/noetl/core/script) | External script loading (file / gcs / s3 / http / inline); used by Python + Container tools |
| [DB Pool](db) | [`noetl/core/db/`](https://github.com/noetl/noetl/tree/main/noetl/core/db) | Server-side Postgres pools — main + background; **don't import from worker step code** |
| [Session Store](session) | [`noetl/core/session/`](https://github.com/noetl/noetl/tree/main/noetl/core/session) | NATS K/V session cache with Postgres fallback, optimistic concurrency, TTL-aligned expiry |
| [Cache](cache) | [`noetl/core/cache/`](https://github.com/noetl/noetl/tree/main/noetl/core/cache) | NATS K/V cache for **execution-state metadata only** (1MB limit; never result data) |
| [Scheduler](scheduler) | [`noetl/core/scheduler/`](https://github.com/noetl/noetl/tree/main/noetl/core/scheduler) | CP-SAT-based step scheduler: DAG + resource caps → start/end times. Planner live; dispatcher stub |
| [Utils](utils) | [`noetl/core/utils/`](https://github.com/noetl/noetl/tree/main/noetl/core/utils) | Shared helpers (currently auth-normalize re-exports); dependency-free utilities only |

### Entry points

| Page | Mirrors | What it covers |
|---|---|---|
| [CLI](cli) | — (no Python wrapper ships today) | ⚠ The `cli_wrapper.py` / `install.py` console-script chain was removed in `9bf82fc4`; `pip install noetl` puts **no** `noetl` command on PATH. Install the Rust CLI from [noetl/cli](https://github.com/noetl/cli). |
| [Server App](server_app) | [`noetl/server/__main__.py`](https://github.com/noetl/noetl/blob/main/noetl/server/__main__.py) + [`noetl/server/app.py`](https://github.com/noetl/noetl/blob/main/noetl/server/app.py) | FastAPI server: `create_app`, lifespan hooks (DB pool, command reaper, auto-resume, batch acceptor), uvicorn config, access-log filtering, `RuntimeLease` |
| [Worker](worker) | [`noetl/worker/`](https://github.com/noetl/noetl/tree/main/noetl/worker) | Long-running NATS-driven worker: per-message handling pipeline, adaptive concurrency, runtime registry heartbeat, full module map, multi-pool sharding |

### Workers (`noetl/`)

| Page | Mirrors | What it covers |
|---|---|---|
| [Outbox](outbox) | [`noetl/outbox/`](https://github.com/noetl/noetl/tree/main/noetl/outbox) + [`noetl/core/outbox.py`](https://github.com/noetl/noetl/blob/main/noetl/core/outbox.py) | Transactional outbox publisher, retry/backoff, env vars, runbook |
| [Projector](projector) | [`noetl/projector/`](https://github.com/noetl/noetl/tree/main/noetl/projector) + [`noetl/core/projector/`](https://github.com/noetl/noetl/tree/main/noetl/core/projector) | Out-of-process projection worker, sharding, metrics, runbook |

### Server API (`noetl/server/api/`)

| Page | Mirrors | What it covers |
|---|---|---|
| [Replay](replay) | [`noetl/server/api/replay/`](https://github.com/noetl/noetl/tree/main/noetl/server/api/replay) | `GET /api/replay/state`, `ReplayCutoff`, `fold_replay_state` kernel (shared with the projector) |
| [Frames](frames) | [`noetl/server/api/frames/`](https://github.com/noetl/noetl/tree/main/noetl/server/api/frames) | Frame claim / heartbeat / commit endpoints; lease-based row-window processing (Phase 1) |
| [Batch Events API](batch_events_async) | [`noetl/server/api/events/`](https://github.com/noetl/noetl/tree/main/noetl/server/api/events) | Async acceptance flow for `POST /api/events/batch`, status polling, SSE stream |
| [Arrow Flight Result Fetch](arrow_flight_result_fetch) | [`noetl/server/api/result/flight_server.py`](https://github.com/noetl/noetl/blob/main/noetl/server/api/result/flight_server.py) | Arrow IPC stream of tabular result-store reads over gRPC (`grpc://localhost:8083`) — R-2.3 Phase A |
| [Catalog](catalog) | [`noetl/server/api/catalog/`](https://github.com/noetl/noetl/tree/main/noetl/server/api/catalog) | Versioned registry of playbooks / agents / MCP / memory / credential; AI explain + generate |
| [Execution](execution) | [`noetl/server/api/execution/`](https://github.com/noetl/noetl/tree/main/noetl/server/api/execution) | Execution lifecycle: list / detail / events / cancel / finalize / cleanup / analyze |

### Server runtime (`noetl/server/`)

| Page | Mirrors | What it covers |
|---|---|---|
| [Command Reaper](command_reaper) | [`noetl/server/command_reaper.py`](https://github.com/noetl/noetl/blob/main/noetl/server/command_reaper.py) | Periodic re-publish of orphaned / stranded `noetl.command` rows via RuntimeLease |
| [Recovery: Auto-Resume](recovery_autoresume) | server startup hooks | Readiness-gated automatic restart of interrupted parent executions |

### Policy (`noetl/`)

| Page | Mirrors | What it covers |
|---|---|---|
| [Claim Policy](claim_policy) | [`noetl/claim_policy.py`](https://github.com/noetl/noetl/blob/main/noetl/claim_policy.py) | `decide_reclaim_for_existing_claim` — pure arbitration function with full reason / retry_reason taxonomy |

### Security (`noetl/core/auth/`, `noetl/core/secrets/`, `noetl/server/api/credential/`)

| Page | Mirrors | What it covers |
|---|---|---|
| [Auth](auth) | [`noetl/core/auth/`](https://github.com/noetl/noetl/tree/main/noetl/core/auth) | Unified `auth:` map, types + providers, `resolve_auth_map`, token providers (Google / IB), normalization, redaction |
| [Secrets](secrets) | [`noetl/core/secrets/`](https://github.com/noetl/noetl/tree/main/noetl/core/secrets) | `kind: secrets` adapter, `SecretManager` protocol, event-log wrapper |
| [Credential API](credential) | [`noetl/server/api/credential/`](https://github.com/noetl/noetl/tree/main/noetl/server/api/credential) | Keychain CRUD, credential types, `POST /gcp/token` |
| [Secrets and Response Redaction](secrets-and-redaction) | [`noetl/core/sanitize.py`](https://github.com/noetl/noetl/blob/main/noetl/core/sanitize.py) + response endpoints | Response-boundary masking for keychain values, bearer tokens, and secret-shaped payloads |
| [Credential Resolution Flow](credential-resolution-flow) | [`noetl/core/credential_refs.py`](https://github.com/noetl/noetl/blob/main/noetl/core/credential_refs.py) + [`noetl/server/keychain_processor.py`](https://github.com/noetl/noetl/blob/main/noetl/server/keychain_processor.py) + [`noetl/worker/keychain_resolver.py`](https://github.com/noetl/noetl/blob/main/noetl/worker/keychain_resolver.py) | End-to-end lifecycle of a credential reference: playbook `keychain:` block → server processing → `$noetl_ref` placeholder → producer scrub preservation → worker scan + resolve + python injection |

### Tools (`noetl/tools/`)

The plugin surface playbook authors write against. All tools share one
executor calling convention and result envelope — see
[Tools](tools) for the dispatch contract.

| Page | Mirrors | What it covers |
|---|---|---|
| [Tools](tools) | [`noetl/tools/__init__.py`](https://github.com/noetl/noetl/blob/main/noetl/tools/__init__.py) | Registry, dispatch contract, return shape, how to add a tool |
| [HTTP](http) | [`noetl/tools/http/`](https://github.com/noetl/noetl/tree/main/noetl/tools/http) | `kind: http` — methods, auth schemes, response handling, file extraction |
| [Postgres](postgres) | [`noetl/tools/postgres/`](https://github.com/noetl/noetl/tree/main/noetl/tools/postgres) | `kind: postgres` — credential resolution, multi-statement SQL, shared pool, pg_code-aware retry |
| [Python](python) | [`noetl/tools/python/`](https://github.com/noetl/noetl/tree/main/noetl/tools/python) | `kind: python` — inline / base64 / script code, hot-pluggable deps (sys_path / venv_path / packages), credential-as-env auth |
| [Shell](shell) | [`noetl/tools/shell/`](https://github.com/noetl/noetl/tree/main/noetl/tools/shell) | `kind: shell` — `/bin/sh -c`, env hygiene, per-command timeout, failure-aware aggregation |
| [DuckDB](duckdb) | [`noetl/tools/duckdb/`](https://github.com/noetl/noetl/tree/main/noetl/tools/duckdb) | `kind: duckdb` — embedded analytics, ATTACH PG/MySQL/SQLite, GCS/S3 via httpfs, auto extension install |
| [DuckLake](ducklake) | [`noetl/tools/ducklake/`](https://github.com/noetl/noetl/tree/main/noetl/tools/ducklake) | `kind: ducklake` — distributed DuckDB with PG metastore, ACID + snapshots + time travel |
| [GCS](gcs) | [`noetl/tools/gcs/`](https://github.com/noetl/noetl/tree/main/noetl/tools/gcs) | `kind: gcs` — focused single-file upload to Google Cloud Storage |
| [Container](container) | [`noetl/tools/container/`](https://github.com/noetl/noetl/tree/main/noetl/tools/container) | `kind: container` — Kubernetes Job execution with GPU/resource specs, ConfigMap-mounted scripts |
| [NATS](nats) | [`noetl/tools/nats/`](https://github.com/noetl/noetl/tree/main/noetl/tools/nats) | `kind: nats` — K/V, Object Store, JetStream non-blocking operations |
| [MCP](mcp) | [`noetl/tools/mcp/`](https://github.com/noetl/noetl/tree/main/noetl/tools/mcp) | `kind: mcp` — JSON-RPC client for MCP servers (health / tools/list / tools/call) |
| [Snowflake](snowflake) | [`noetl/tools/snowflake/`](https://github.com/noetl/noetl/tree/main/noetl/tools/snowflake) | `kind: snowflake` — Snowflake SQL with warehouse / database / schema scoping; `kind: snowflake_transfer` for chunked SF↔PG |
| [Transfer](transfer) | [`noetl/tools/transfer/`](https://github.com/noetl/noetl/tree/main/noetl/tools/transfer) | `kind: transfer` — generic source/target data movement (SF↔PG, HTTP→PG) with chunked append/truncate/upsert |
| [Agent](agent) | [`noetl/tools/agent/`](https://github.com/noetl/noetl/tree/main/noetl/tools/agent) | `kind: agent` — bridge for ADK / LangChain / custom callables; factory or callable entrypoints, on-failure self-troubleshoot |
| [Artifact](artifact) | [`noetl/tools/artifact/`](https://github.com/noetl/noetl/tree/main/noetl/tools/artifact) | `kind: artifact` — explicit get/put for externalized results via artifact://, gs://, s3://, file:// |

## Conventions

- **Page filenames mirror code paths.** A page at `noetl/core/event_store.md`
  documents the code package at `noetl/core/event_store/`. GitHub wiki
  URLs surface only the page basename, so the page above resolves to
  `wiki/event_store`.
- **Source links use full GitHub URLs** to `noetl/noetl@main`, since the
  wiki is a separate repository from the code.
- **Inter-wiki links use page basenames**, e.g. `[Outbox](outbox)`. They
  resolve regardless of which subdirectory the target page lives in.

## Contributing

The wiki is a normal Git repository at
`git@github.com:noetl/noetl.wiki.git`. Clone it next to the main repo,
add or edit pages, commit, and push. Changes appear immediately on
`https://github.com/noetl/noetl/wiki`.

```bash
git clone git@github.com:noetl/noetl.wiki.git
cd noetl.wiki
# edit pages
git add . && git commit -m "wiki: update event_store page"
git push
```

Keep code documentation **out** of the code package folders (no
`README.md` under `noetl/core/*/`). Documentation lives here so the
code tree stays focused on code.
