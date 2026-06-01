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
| `NOETL_FLIGHT_LOCATION` | `grpc://0.0.0.0:8083` | Bind address.  Auto-upgrades to `grpc+tls://...` when `NOETL_FLIGHT_TLS_CERT` + `NOETL_FLIGHT_TLS_KEY` are set. |
| `NOETL_FLIGHT_DISABLED` | unset | Set to `1` / `true` to suppress the Flight thread (hosts where `pyarrow.flight` is unavailable or the port conflicts). |
| `NOETL_FLIGHT_TLS_CERT` | unset | Path to the server's PEM-encoded TLS certificate. **Must be set together with `NOETL_FLIGHT_TLS_KEY`** — partial pair raises `ValueError` at startup so a misconfigured pod fails fast rather than silently serving plaintext. |
| `NOETL_FLIGHT_TLS_KEY` | unset | Path to the server's PEM-encoded private key.  Same fail-fast rule as `NOETL_FLIGHT_TLS_CERT`. |
| `NOETL_FLIGHT_BEARER_TOKENS` | unset | Comma-separated set of accepted bearer tokens (R-2.3 Phase C2.3).  Unset → no auth.  Use a set rather than a single value to rotate without downtime: deploy `{v1, v2}`, rotate clients, drop v1. |
| `NOETL_FLIGHT_CLIENT_CA` | unset | Path to a PEM-encoded **client-CA bundle** (R-2.3 Phase C2.4).  When set, the server requires + validates a client certificate on every Flight call (mutual TLS).  Requires server TLS to be active (`NOETL_FLIGHT_TLS_CERT` + `_KEY`); mTLS-without-TLS raises `ValueError` at startup. |

### Plaintext / TLS / mTLS modes (R-2.3 Phase C2.1 + C2.4)

The server logs `tls=<mode> auth=<mode>` at startup so an operator
reading `kubectl logs` can confirm both are active.  `<tls>` is
one of `plaintext`, `tls`, `mtls`; `<auth>` is `none` or
`bearer(N)` (count of configured tokens).

- **Plaintext h2c** (no TLS env vars) — the kind default;
  consumers connect with `grpc://...:8083`.  Same trust boundary as
  the HTTP `/api/result/resolve` endpoint (cluster-internal).
- **TLS** (`NOETL_FLIGHT_TLS_CERT` + `NOETL_FLIGHT_TLS_KEY` set) —
  listener wrapped in OpenSSL; consumers connect with
  `grpc+tls://...:8083` and must trust the server cert.  The wire
  shape inside the encrypted tunnel is identical to plaintext.
- **mTLS** (`NOETL_FLIGHT_CLIENT_CA` set on top of TLS) — server
  also requires + validates a **client** certificate chaining to
  the configured CA bundle.  The typical externally-exposed shape.
  mTLS-without-TLS raises `ValueError` at startup so a
  misconfigured pod fails fast.

### Bearer-token auth (R-2.3 Phase C2.3)

When `NOETL_FLIGHT_BEARER_TOKENS` is set, the server requires
`Authorization: Bearer <token>` on every Flight call.  A
`BearerTokenMiddlewareFactory` (subclass of
`pyarrow.flight.ServerMiddlewareFactory`) validates the header
against the configured set; mismatch raises
`FlightUnauthenticatedError` → gRPC `UNAUTHENTICATED` on the wire.

Auth is independent of TLS — `bearer-on + plaintext` is a valid
combo for in-cluster deployments behind a separate TLS terminator;
`bearer-on + TLS` is the typical externally-exposed shape.

Per [`agents/rules/execution-model.md`][exec], the **server-side
set of valid tokens** is policy data (env / configmap / k8s Secret);
the **token a client sends** is a business-logic credential and
belongs in the NoETL keychain referenced by alias from the playbook
step.

[exec]: https://github.com/noetl/ai-meta/blob/main/agents/rules/execution-model.md

Client-cert validation (mTLS) ships as a follow-up
(Phase C2.4); see the [Phase C2 umbrella issue](https://github.com/noetl/ai-meta/issues/33).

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
| `get_flight_info` on a tabular ref | Return `FlightInfo` carrying the Arrow schema + `total_records` + a single endpoint pointing back at this server (Phase C1). |
| `get_flight_info` on a non-tabular ref | Raise `FlightUnavailableError` (same signal as `do_get`). |
| `get_flight_info` with a Path-shaped descriptor | Raise `FlightServerError` — Phase C1 only supports Cmd-shaped descriptors. |
| `list_flights` / `list_actions` | Empty iterators. |

## Protocol surface

Two standard Arrow Flight RPCs are implemented:

### `DoGet(ticket)` — fetch row data

The ticket's bytes are the `noetl://execution/<eid>/result/<step>/<id>` URI.

```python
import pyarrow.flight as flight

client = flight.connect("grpc://localhost:8083")
ticket = flight.Ticket(b"noetl://execution/12345/result/big_select/abcd1234")
reader = client.do_get(ticket)
table = reader.read_all()  # zero-copy Arrow Table
rows = table.to_pylist()    # if you need Python row dicts
```

### `GetFlightInfo(descriptor)` — fetch metadata only (Phase C1)

Use a `Cmd`-shaped descriptor whose command bytes are the same `noetl://...`
URI.  Server returns the Arrow schema + row count + endpoint without
materialising the full payload.  Useful for sizing buffers, picking a
backend based on row count, or skipping the fetch entirely for non-tabular
refs.

```python
import pyarrow.flight as flight

client = flight.connect("grpc://localhost:8083")
descriptor = flight.FlightDescriptor.for_command(
    b"noetl://execution/12345/result/big_select/abcd1234"
)
info = client.get_flight_info(descriptor)
print(info.total_records)   # 6000
print(info.schema)          # Arrow schema
print(info.endpoints[0].ticket.ticket)  # b"noetl://..." (same URI)
```

The endpoint ticket is exactly the bytes a client would submit to `do_get`
directly — consumers with a known ref URI can skip `get_flight_info`
entirely and call `do_get` straight.

## Source ref URIs

The `ref` URI comes from the matching `call.done` event:

```python
ref = event["payload"]["result"]["reference"]["ref"]
```

## Rust client

Phase B (R-2.3) shipped `noetl-arrow-flight-client` on crates.io:

```rust
use noetl_arrow_flight_client::{FlightResolver, FlightError};

let resolver = FlightResolver::connect("grpc://noetl.noetl.svc.cluster.local:8083").await?;

// Materialise rows directly (DoGet):
let batches = resolver.resolve(ref_uri).await?;            // Vec<RecordBatch>
let rows = resolver.resolve_rows(ref_uri).await?;          // Vec<serde_json::Value>

// Or fetch metadata first (Phase C1, version 0.2.0+):
let info = resolver.get_flight_info(ref_uri).await?;
// info.schema, info.total_records, info.total_bytes, info.endpoints
```

`FlightError::NonTabular` is the signal to fall back to HTTP `/api/result/resolve`.

## Playbook surface

Playbook authors don't call the Flight protocol directly.  The
[`result_fetch` tool kind](https://github.com/noetl/tools/blob/main/src/tools/result_fetch.rs)
in `noetl-tools` is the policy-bearing surface:

```yaml
- step: fetch_prior_rows
  tool:
    kind: result_fetch
    ref: "{{ steps.big_select.result.reference.ref }}"
    prefer: flight   # default; falls back to HTTP on non-tabular / transport errors
```

The tool internally uses `noetl-arrow-flight-client::FlightResolver` for
the Flight path and HTTP `/api/result/resolve` for the fallback.  Per
[`agents/rules/execution-model.md`](https://github.com/noetl/ai-meta/blob/main/agents/rules/execution-model.md),
fetch *policy* (when, retry, fallback) lives in the playbook layer; the
Flight server endpoint here is data-plane infrastructure that the tool
consumes.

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

## R-2.3 phase scorecard

| Phase | Status | Scope |
|-------|--------|-------|
| **A** | ✅ | Python server `do_get` endpoint, daemon-thread spawn, K8s ports, kind extraPortMappings. |
| **B** | ✅ ([noetl-arrow-flight-client](https://crates.io/crates/noetl-arrow-flight-client) `0.1.0+`) | Rust client crate published to crates.io with `FlightResolver::resolve` / `resolve_rows`. |
| **C1** | ✅ ([noetl-arrow-flight-client](https://crates.io/crates/noetl-arrow-flight-client) `0.2.0+`) | `get_flight_info` on both server + Rust client.  Standard Arrow Flight protocol completion; not policy. |
| **Playbook surface** | ✅ (`result_fetch` tool in [noetl-tools](https://github.com/noetl/tools)) | The policy layer where authors declare *when/whether* to fetch + which backend.  Consumes this server's `do_get` + `get_flight_info`. |
| C2 — mTLS + token auth | Deferred | Will fire when external-exposure deployment surfaces. |
| Multi-endpoint sharding | Deferred | Fires when the result-store grows beyond one Python pod. |

## Related

- [Result Store HTTP API](https://github.com/noetl/noetl/blob/main/noetl/server/api/result/endpoint.py) — `PUT /api/result/{execution_id}`, `GET /api/result/resolve`, etc.
- [`noetl/core/storage/arrow_ipc.py`](https://github.com/noetl/noetl/blob/main/noetl/core/storage/arrow_ipc.py) — the encode/decode helpers Flight reuses.
- [`noetl/core/storage/result_store.py`](https://github.com/noetl/noetl/blob/main/noetl/core/storage/result_store.py) — the `default_store` Flight calls into.
- [`result_fetch` tool kind](https://github.com/noetl/tools/blob/main/src/tools/result_fetch.rs) — playbook-facing surface that consumes this endpoint.
- [§ H.4 — data plane (Arrow + object_store)](https://noetl.dev/docs/architecture/noetl_global_hybrid_cloud_grid_distributed_architecture_blueprint#h4-data-plane).
- noetl-worker R-2.x adoption: [worker wiki landing-history](https://github.com/noetl/worker/wiki/noetl-executor-adoption#r-12-sub-pr-landing-history-worker-side).
