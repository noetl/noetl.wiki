# Arrow Flight Result Fetch (R-2.3)

A `pyarrow.flight.FlightServerBase` subclass serves the same data
as `GET /api/result/resolve?ref=...` but as an Arrow IPC stream over
gRPC.  Consumers that know they want tabular data fetch with
zero JSON serialisation overhead — the wire format matches what the
Rust worker stages in shared memory on the R-2.2 colocated fast path,
so cross-node + same-node consumers share a single decoder.

**Source:** [`noetl/server/api/result/flight_server.py`](https://github.com/noetl/noetl/blob/main/noetl/server/api/result/flight_server.py)

## Endpoint

| Service | Cluster URL | Kind host URL |
|---------|-------------|---------------|
| Flight gRPC | `grpc://noetl.noetl.svc.cluster.local:8083` | `grpc://localhost:8083` |

Spawned in the FastAPI lifespan's startup phase by
[`noetl/server/app.py`][app] as a daemon thread alongside the HTTP
process.  Same trust boundary as the HTTP `/api/result/resolve`
endpoint — both serve the underlying `default_store` directly.

[app]: https://github.com/noetl/noetl/blob/main/noetl/server/app.py

## Environment knobs

| Variable | Default | Purpose |
|----------|---------|---------|
| `NOETL_FLIGHT_LOCATION` | `grpc://0.0.0.0:8083` | Bind address.  Use `grpc+tls://` to enable TLS once cert wiring lands in Phase C. |
| `NOETL_FLIGHT_DISABLED` | unset | Set to `1` / `true` to suppress the Flight thread (hosts where `pyarrow.flight` is unavailable or the port conflicts). |

## Wire shape

- **Ticket** = the `noetl://execution/<eid>/result/<step>/<id>` URI as
  raw bytes.  Consumers already have it from the
  `result.reference.ref` field on the `call.done` event — no separate
  lookup needed.
- **DoGet response** = Arrow IPC stream of the materialized
  RecordBatch.  Same encoding as
  [`rows_to_arrow_ipc`](https://github.com/noetl/noetl/blob/main/noetl/core/storage/arrow_ipc.py)
  uses elsewhere; consumers read with `RecordBatchStreamReader`.
- **`ARROW_STREAM_MEDIA_TYPE`** = `application/vnd.apache.arrow.stream`
  — matches the constant the Rust `noetl-arrow-cache::IpcHint` uses
  so cross-stack media-type checks line up.

## Fallback semantics

| Situation | Behavior |
|-----------|----------|
| Tabular result (wrapped `{columns, rows}` or nested `{data: {columns, rows}}`) | Stream the Arrow IPC bytes. |
| Non-tabular result (shell stdout, HTTP JSON, ...) | Raise `FlightUnavailableError`; client falls back to HTTP `/api/result/resolve`. |
| `get_flight_info` lookup | Raise `FlightServerError` (Phase A doesn't expose discovery; consumers submit Tickets directly). |
| `list_flights` / `list_actions` | Empty iterators. |

## Python client recipe

```python
import pyarrow.flight as flight

client = flight.connect("grpc://localhost:8083")
ticket = flight.Ticket(b"noetl://execution/12345/result/big_select/abcd1234")
reader = client.do_get(ticket)
table = reader.read_all()  # zero-copy Arrow Table
rows = table.to_pylist()    # if you need Python row dicts
```

The `ref` URI comes from the matching `call.done` event:

```python
ref = event["payload"]["result"]["reference"]["ref"]
```

## Rust client (Phase B, not yet shipped)

Once `noetl-worker` Phase B lands, the Rust side will fetch via the
`arrow-flight` crate.  Wire-format-compatible with the Python client
above; the worker can use Flight for cross-node tabular reads while
keeping the existing HTTP path for non-tabular fallbacks.

## Boundary discipline

Per [`agents/rules/execution-model.md`](https://github.com/noetl/ai-meta/blob/main/agents/rules/execution-model.md)
this endpoint is a thin Flight wrapper around `default_store.resolve`.
All scrubbing + tier dispatch + auth happen in the underlying store;
the Flight server adds no new trust boundary.  Cluster-internal gRPC
port (default 8083) is not exposed publicly — same trust model as
`/api/result/resolve`.

## Why R-2.3

The R-2.1 cross-node durable path round-trips tabular results
through JSON via `/api/result/resolve`:

```
rows ── server.put_result ── JSON serialize ── store.put
     ── server.resolve     ── JSON deserialize ── consumer JSON parse
```

Each leg is O(rows × columns) and re-allocates.  For 6000-row
DuckDB outputs (~700 KB JSON in the kind validation rig) that's
measurable serialisation overhead on every read.  Arrow Flight
short-circuits the consumer leg into a single zero-copy columnar
stream — same wire format the worker's R-2.2 shm fast path uses.

## R-2.3 follow-up phases

| Phase | Status | Scope |
|-------|--------|-------|
| **A** | ✅ (this page) | Python server `do_get` endpoint, daemon-thread spawn, K8s ports, kind extraPortMappings. |
| **B** | Planned | Rust worker consumer via the `arrow-flight` crate, with a benchmark vs HTTP. |
| **C** | Planned | Multi-endpoint `FlightInfo` for sharded result tiers; mTLS + token auth for non-cluster-internal callers. |

## Related

- [Result Store HTTP API](https://github.com/noetl/noetl/blob/main/noetl/server/api/result/endpoint.py) — `PUT /api/result/{execution_id}`, `GET /api/result/resolve`, etc.
- [`noetl/core/storage/arrow_ipc.py`](https://github.com/noetl/noetl/blob/main/noetl/core/storage/arrow_ipc.py) — the encode/decode helpers Flight reuses.
- [`noetl/core/storage/result_store.py`](https://github.com/noetl/noetl/blob/main/noetl/core/storage/result_store.py) — the `default_store` Flight calls into.
- [§ H.4 — data plane (Arrow + object_store)](https://noetl.dev/docs/architecture/noetl_global_hybrid_cloud_grid_distributed_architecture_blueprint#h4-data-plane).
- noetl-worker R-2.x adoption: [worker wiki landing-history](https://github.com/noetl/worker/wiki/noetl-executor-adoption#r-12-sub-pr-landing-history-worker-side).
