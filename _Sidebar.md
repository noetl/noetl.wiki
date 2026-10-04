**[Home](Home)**

**Entry points**
- [PyPI wrapper + release](pypi-wrapper-release)
- [CLI](cli)
- [Server App](server_app)
- [Worker](worker)

**Core (`noetl/core/`)**
- [Event Store](event_store)
- [Projection Store](projection_store)
- [Payload Store](payload_store)
- [Storage](storage)
- [Messaging](messaging)
- [Cursor Drivers](cursor_drivers)
- [Resource Locator](resource_locator)
- [Runtime Topology](topology)
- [KEDA Scaler](keda)
- [Pool Routing](pool_routing)
- [NATS Supercluster](nats_supercluster)
- [Retry](retry)
- [Workflow](workflow)
- [Inline Execution Detector](inline_execution)
- [Inline Runner](inline_runner)
- [DSL](dsl)
- [DSL Render](render)
- [DSL Engine](dsl_engine)
- [DSL Parser](dsl_parser)
- [DSL Models](dsl_models)
- [DSL Planner](dsl_planner)
- [handle_event timing](handle_event_timing)
- [Runtime](runtime)
- [Runtime Execution](execution_runtime)
- [Runtime Events](runtime_events)
- [Script Resolver](script)
- [DB Pool](db)
- [Session Store](session)
- [Cache](cache)
- [Scheduler](scheduler)
- [Utils](utils)

**Workers (`noetl/`)**
- [Outbox](outbox)
- [Projector](projector)

**Server API (`noetl/server/api/`)**
- [Replay](replay)
- [Frames](frames)
- [Batch Events API](batch_events_async)
- [Arrow Flight Result Fetch](arrow_flight_result_fetch)
- [Catalog](catalog)
- [Execution](execution)
- [Credential API](credential)

**Server runtime (`noetl/server/`)**
- [Command Reaper](command_reaper)
- [Recovery: Auto-Resume](recovery_autoresume)

**Policy (`noetl/`)**
- [Claim Policy](claim_policy)

**Security**
- [Auth](auth)
- [Secrets](secrets)
- [Secrets and Response Redaction](secrets-and-redaction)
- [Credential Resolution Flow](credential-resolution-flow)

**Tools (`noetl/tools/`)**
- [Tools (dispatch)](tools)
- [HTTP](http)
- [Postgres](postgres)
- [Python](python)
- [Shell](shell)
- [DuckDB](duckdb)
- [DuckLake](ducklake)
- [GCS](gcs)
- [Container](container)
- [NATS](nats)
- [MCP](mcp)
- [Snowflake](snowflake)
- [Transfer](transfer)
- [Agent](agent)
- [Artifact](artifact)

**External**
- [noetl.dev](https://noetl.dev)
- [Distributed runtime spec](https://github.com/noetl/docs/blob/main/docs/features/noetl_distributed_runtime_spec.md)
- [Source: noetl/noetl](https://github.com/noetl/noetl)
