# Payload Store

Backend-neutral **payload-store port** with a reference filesystem
adapter. Third leg of the v2 distributed-runtime spec's three-port
shape, parallel to:

- [Event Store](event_store) — durable append-only log.
- [Projection Store](projection_store) — queryable read models.
- **Payload Store** — content-addressed immutable byte blobs.

## Status

- **Port:** `PayloadStore` Protocol with `store` / `fetch` /
  `exists` / `delete` ([ports.py](https://github.com/noetl/noetl/blob/main/noetl/core/payload_store/ports.py)).
- **Reference adapter:** `FilesystemPayloadStore` —
  content-addressed sharded layout, atomic writes, optional
  metadata sidecar ([filesystem.py](https://github.com/noetl/noetl/blob/main/noetl/core/payload_store/filesystem.py)).
- **Cloud adapters:** `S3PayloadStore` (v2 spec phase 5 round 2 —
  AWS S3 + MinIO / SeaweedFS / LocalStack via `endpoint_url`),
  `GCSPayloadStore` (v2 spec phase 5 round 3 — Google Cloud
  Storage via `google-cloud-storage`),
  `AzureBlobPayloadStore` (v2 spec phase 5 round 4 — Azure Blob
  Storage via `azure-storage-blob`).
- **Envelope binding:** `EventRecord.payload_ref` accepts a
  `PayloadReference` directly and serializes it to a canonical
  dict with a `kind: "payload_store"` discriminator (v2 spec
  phase 5 round 5). See [`EventRecord.payload_ref` binding](#eventrecordpayload_ref-binding)
  below.
- **Phase:** v2 distributed-runtime spec phase 5 **complete**.
  Rounds 1–5 done (port + filesystem + S3 + GCS + Azure +
  envelope binding). SeaweedFS is covered by `S3PayloadStore`
  in S3-mode (see the [SeaweedFS](#seaweedfs) section).
  Storage-tier rewiring (actually routing the
  [storage](storage) tier's spill path through a registered
  `PayloadStore`) and resolver-routing on the replay side are
  out-of-phase future work, not part of the Phase 5 close-out.

## Why a port, given Storage already exists

[`Storage`](storage) is NoETL's **tiered result store** —
memory / kv / disk / s3 / gcs / db with automatic tier selection,
scope tracking, GC, and Tier 1.5 IPC fast-path. It's rich and
opinionated.

The payload-store port is **deliberately minimal**: four async
methods, content-addressed, no tiering, no scope, no GC. It's the
right shape when:

- A caller wants a single blob backend with no decisions
  (test fixtures, single-node edge, batch tools that don't care
  about tiering).
- A new backend (S3, SeaweedFS) needs an obvious interface to
  implement without inheriting Storage's tier-selection logic.
- The architecture diagram needs symmetry with `event_store` and
  `projection_store` (three ports, three reference adapters).

Both layers will coexist long-term. Storage is the high-level
orchestrator; PayloadStore is the low-level port a Storage tier
*could* delegate to.

## Interface contract

```python
class PayloadStore(Protocol):
    async def store(
        self,
        payload: bytes,
        *,
        content_type: str = "application/octet-stream",
        metadata: Optional[dict[str, str]] = None,
    ) -> PayloadReference: ...

    async def fetch(self, reference: PayloadReference) -> bytes: ...
    async def exists(self, reference: PayloadReference) -> bool: ...
    async def delete(self, reference: PayloadReference) -> bool: ...
```

- `store(payload)` is **content-addressed**: storing the same
  bytes twice returns references with the same `sha256`. Adapters
  MAY skip the physical write on the second call (the filesystem
  reference does).
- `fetch(ref)` raises `PayloadNotFound` (a `KeyError` subclass)
  when the payload is missing.
- `delete(ref)` returns `True` if a payload was removed, `False`
  if already absent. Never raises for missing-payload — mirrors
  `os.unlink` after a `missing_ok=True` pass.

## `PayloadReference`

```python
@dataclass(frozen=True)
class PayloadReference:
    sha256: str                          # lowercase hex, canonical id
    byte_length: int
    content_type: str = "application/octet-stream"
    uri: Optional[str] = None            # backend-specific locator
    metadata: dict[str, str] = {}        # opaque small annotations
```

| Field | Notes |
|---|---|
| `sha256` | Canonical id. Two adapters that hash to the same value are storing identical bytes. |
| `byte_length` | Bytes stored. Set by `store(...)`; consumers can trust it. |
| `content_type` | MIME. Defaults to `application/octet-stream`. |
| `uri` | Backend-specific: filesystem absolute path, `s3://bucket/key`, `gs://bucket/key`. Optional — consumers that only need hash verification can ignore it. |
| `metadata` | Opaque debug annotations (originating step, schema digest, etc.). Adapters MAY persist this in a sidecar; consumers MUST NOT depend on it for correctness. |

`content_hash(payload: bytes) -> str` is the canonical SHA-256
helper for any caller that wants to verify or pre-compute the id.

## `FilesystemPayloadStore`

Reference adapter. Content-addressed under a sharded directory
layout. Default layout (with `shard_depth=2`, `shard_width=2`):

```
<root>/<sha[0:2]>/<sha[2:4]>/<sha>                  ← the blob
<root>/<sha[0:2]>/<sha[2:4]>/<sha>.meta.json        ← optional metadata sidecar
```

Two shard levels keep any single directory under ~10k entries even
at billions of blobs.

### Construction

```python
from noetl.core.payload_store import FilesystemPayloadStore

store = FilesystemPayloadStore(
    "/var/lib/noetl/payloads",
    shard_depth=2,
    shard_width=2,
    default_content_type="application/octet-stream",
)
```

Constructor rejects invalid sharding (`shard_depth < 0`,
`shard_width <= 0`, or `shard_depth * shard_width > 32` since
SHA-256 hex is 64 chars).

### Atomic write

`store(payload)` writes via
`tempfile.NamedTemporaryFile(delete=False, dir=parent) + os.replace`,
preceded by `fsync`. A crash mid-write leaves no partial blob
visible — the temp file under `.tmp-*.blob` is cleaned up on
exception.

### Dedup behavior

The second `store(payload)` call for the same bytes is a no-op for
the blob file (mtime stays put). The metadata sidecar IS rewritten
on every call where non-empty metadata is supplied, so callers
that need fresh metadata reflected can pass it.

### Delete

`delete(ref)` removes both the blob and the sidecar (if present).
Returns `True` if the blob was removed, `False` if it was already
absent.

## `S3PayloadStore`

S3 / S3-compatible adapter implementing the same Protocol. Works
against AWS S3 and any S3-compatible endpoint (MinIO, SeaweedFS in
S3 mode, LocalStack) via the optional `endpoint_url` constructor
arg.

### Construction

```python
import boto3
from noetl.core.payload_store import S3PayloadStore

store = S3PayloadStore(
    "my-bucket",
    prefix="payloads/",          # optional namespace inside the bucket
    region_name="us-east-1",
    # endpoint_url="http://localhost:9000",   # for MinIO / SeaweedFS / LocalStack
    # client=boto3.client("s3", ...),          # inject a pre-configured client
)
```

Credentials come from the standard boto3 chain — env vars, IAM
roles, instance profiles, AWS config files — unless an explicit
client is injected. The adapter doesn't ship its own auth layer;
NoETL's [Auth](auth) layer can mint the boto3 client out of band.

### Key layout

`<prefix>/<sha[0:2]>/<sha[2:4]>/<sha>` — same sharding shape as
the filesystem reference. Leading and trailing slashes on the
prefix are normalized away. A bucket with no prefix gets keys
like `ab/cd/abcdef…`.

### Metadata

S3 native object metadata via the `Metadata=...` header on
PutObject. No sidecar object — keeps the bucket layout flat.
S3 metadata keys and values must be **ASCII**; the adapter
validates and raises `ValueError` on non-ASCII input. Returned
keys are lowercased by S3 — compare case-insensitively when
verifying round-trips.

### Dedup

`store(payload)` calls `HeadObject` first. On 200 (object already
present), the PutObject is skipped — content-addressing makes
the byte sequence identical anyway. On 404, the PutObject runs.

### Atomicity

S3 PUT is intrinsically atomic at the object level; the adapter
doesn't need temp + rename ceremony like the filesystem reference.

### Delete semantics

S3 `DeleteObject` is idempotent — returns success regardless of
prior existence. The adapter calls `HeadObject` first to
determine if a payload was actually present, then `DeleteObject`.
Returns `True` if a payload was removed, `False` if already
absent.

### Async surface, sync backend

The Protocol is async; internally the adapter calls sync
boto3 + `asyncio.to_thread`. Same pattern as the filesystem
reference. This trade buys testability (`moto.mock_aws` only
intercepts sync boto3) and operational consistency. Each call
consumes one thread from the default pool for the duration of
the network round-trip.

### S3-compatible endpoints

- **MinIO**: `endpoint_url="http://minio:9000"`, set AWS
  credentials to MinIO's access/secret in env or via injected
  client.
- **SeaweedFS in S3 mode**: same pattern, point at the
  filer/gateway port.
- **LocalStack**: `endpoint_url="http://localhost:4566"`.

The adapter has no knowledge of the endpoint flavor — anything
S3-API-compatible works.

### Configuration table

| Setting | Default | Effect |
|---|---|---|
| `bucket` | — (required) | Target S3 bucket. |
| `prefix` | `""` | Namespace prefix. Leading/trailing `/` normalized away. |
| `endpoint_url` | unset | Override for MinIO / SeaweedFS / LocalStack. |
| `region_name` | unset | Used when constructing the default boto3 client. |
| `default_content_type` | `application/octet-stream` | Used when `store(content_type=...)` is omitted or empty. |
| `client` | unset | Pre-configured boto3 client; if `None`, one is built from the above. |

## `GCSPayloadStore`

Google Cloud Storage adapter implementing the same Protocol.
Wraps `google-cloud-storage` (sync SDK) through
`asyncio.to_thread` — the canonical cloud-adapter pattern in
NoETL.

### Construction

```python
from google.cloud import storage
from noetl.core.payload_store import GCSPayloadStore

store = GCSPayloadStore(
    "my-bucket",
    prefix="payloads/",       # optional namespace inside the bucket
    project="my-gcp-project", # optional; otherwise picked up from ADC
    # credentials=service_account.Credentials.from_service_account_file(...),
    # client=storage.Client(...),  # inject a pre-configured client
)
```

Credentials come from the standard Google auth chain
(Application Default Credentials — env vars, gcloud login,
metadata server, workload identity) unless `credentials=` or
`client=` is provided. The adapter doesn't ship its own auth
layer; NoETL's [Auth](auth) layer can mint the `Credentials`
object out of band.

### Key layout

`<prefix>/<sha[0:2]>/<sha[2:4]>/<sha>` — same sharding shape as
the filesystem reference and the S3 adapter. Leading and trailing
slashes on the prefix are normalized away.

### Metadata

GCS custom blob metadata via `Blob.metadata` (a dict of
string → string), persisted by the upload itself. No sidecar
object. GCS technically tolerates UTF-8 in custom metadata, but
the adapter rejects non-ASCII keys / values at the boundary to
keep the cross-backend contract uniform with the S3 adapter.

### Dedup

`store(payload)` calls `Blob.exists()` first. On `True`, the
upload is skipped — content-addressing makes the byte sequence
identical anyway. On `False`, `Blob.upload_from_string` runs.

### Atomicity

GCS uploads are intrinsically atomic at the object level; the
adapter doesn't need temp + rename ceremony.

### Delete semantics

`Blob.delete()` raises `google.api_core.exceptions.NotFound` on
missing keys instead of returning a boolean. The adapter calls
`Blob.exists()` first to determine if a payload was actually
present, then `Blob.delete()`. Returns `True` if a payload was
removed, `False` if already absent.

### Async surface, sync backend

The Protocol is async; internally the adapter calls sync
`google-cloud-storage` + `asyncio.to_thread`. The SDK has no
native async client today, so this is the canonical pattern for
cloud adapters in NoETL (same shape as the S3 adapter). Each
call consumes one thread from the default pool for the
duration of the network round-trip.

### Configuration table

| Setting | Default | Effect |
|---|---|---|
| `bucket` | — (required) | Target GCS bucket. |
| `prefix` | `""` | Namespace prefix. Leading/trailing `/` normalized away. |
| `project` | unset | Used when constructing the default `storage.Client`. |
| `credentials` | unset | `google.oauth2` Credentials object passed through to `storage.Client`. |
| `default_content_type` | `application/octet-stream` | Used when `store(content_type=...)` is omitted or empty. |
| `client` | unset | Pre-configured `google.cloud.storage.Client`; if `None`, one is built from the above. |

## `AzureBlobPayloadStore`

Azure Blob Storage adapter implementing the same Protocol. Wraps
`azure-storage-blob` (sync SDK) through `asyncio.to_thread` —
same canonical cloud-adapter pattern as the S3 and GCS adapters.

### Construction

```python
from azure.identity import DefaultAzureCredential
from noetl.core.payload_store import AzureBlobPayloadStore

# Standard Azure AD auth (managed identity / workload identity / az login)
store = AzureBlobPayloadStore(
    "my-container",
    prefix="payloads/",                                       # optional namespace
    account_url="https://myaccount.blob.core.windows.net",
    credential=DefaultAzureCredential(),
)

# Or via a full connection string (handy for local Azurite work)
store = AzureBlobPayloadStore(
    "my-container",
    connection_string="DefaultEndpointsProtocol=...;AccountKey=...",
)

# Or with a pre-built BlobServiceClient
# store = AzureBlobPayloadStore("my-container", client=BlobServiceClient(...))
```

Exactly one of `client`, `connection_string`, or `account_url`
(typically paired with a `credential`) must be provided —
otherwise the constructor raises `ValueError`. Credentials come
from the standard Azure auth chain via `azure-identity` unless
an explicit credential or connection string is passed.

### Key layout

`<prefix>/<sha[0:2]>/<sha[2:4]>/<sha>` — same sharding shape as
the filesystem, S3, and GCS adapters. Leading and trailing
slashes on the prefix are normalized away.

### URI shape

`azure://<account>/<container>/<key>` when the account name is
derivable from the `BlobServiceClient` (typical case), else
`azure://<container>/<key>`. The scheme is fixed; parsers
should split on the first two `/` after the scheme.

### Metadata

Azure Blob custom metadata via the `metadata=` kwarg on
`upload_blob`, surfaced through `x-ms-meta-*` headers. **Keys
must be valid C# identifiers** (ASCII letters / digits /
underscore, must start with a letter or underscore). Values
must be ASCII. The adapter validates at the boundary and
raises `ValueError` on either constraint.

### Content type

Sent as `ContentSettings(content_type=...)` on the `upload_blob`
call. The adapter wraps the requested content type internally;
callers pass a plain string.

### Dedup

`store(payload)` calls `BlobClient.exists()` first. On `True`,
`upload_blob` is skipped — content-addressing makes the byte
sequence identical anyway. On `False`, `upload_blob` runs.

### Atomicity

Azure Blob `upload_blob` is intrinsically atomic at the blob
level for payloads up to the single-shot upload size limit; the
adapter doesn't need temp + rename ceremony.

### Delete semantics

`BlobClient.delete_blob()` raises `ResourceNotFoundError` on
missing keys instead of returning a boolean. The adapter calls
`BlobClient.exists()` first to determine if a payload was
actually present, then `delete_blob()`. Returns `True` if a
payload was removed, `False` if already absent.

### Async surface, sync backend

The Protocol is async; internally the adapter calls sync
`azure-storage-blob` + `asyncio.to_thread`. The SDK ships an
`aio` submodule but using it would force aio-aware testing
infrastructure and risk a repeat of the round-2 aioboto3/moto
trap. Sync + thread bridging is the canonical cloud-adapter
pattern in NoETL — same shape as the S3 and GCS adapters.

### Configuration table

| Setting | Default | Effect |
|---|---|---|
| `container` | — (required) | Target Azure Blob container. |
| `prefix` | `""` | Namespace prefix. Leading/trailing `/` normalized away. |
| `account_url` | unset | e.g. `https://<account>.blob.core.windows.net`. Used with `credential` to build the default client. |
| `credential` | unset | `TokenCredential` (typically `DefaultAzureCredential`), account key, or SAS token. |
| `connection_string` | unset | Full Azure storage connection string. Takes precedence over `account_url` + `credential` when both are set. |
| `default_content_type` | `application/octet-stream` | Used when `store(content_type=...)` is omitted or empty. |
| `client` | unset | Pre-configured `BlobServiceClient`; if `None`, one is built from the above. |

## SeaweedFS

[SeaweedFS](https://github.com/seaweedfs/seaweedfs) exposes an
S3-compatible API on its filer / S3 gateway port (default
`8333`). NoETL covers SeaweedFS via `S3PayloadStore` with
`endpoint_url` — **no dedicated adapter is needed**.

### Recipe

```python
import boto3
from noetl.core.payload_store import S3PayloadStore

store = S3PayloadStore(
    "my-bucket",
    endpoint_url="http://seaweedfs:8333",
    region_name="us-east-1",                # SeaweedFS ignores the region but boto3 expects one
    # client=boto3.client("s3", aws_access_key_id=..., aws_secret_access_key=..., endpoint_url=..., region_name=...),
)
```

### Credentials

SeaweedFS validates credentials against whatever access/secret
pair the S3 gateway is configured for (`-s3.config` flag on
`weed s3`). Pass them through the standard boto3 chain
(env vars `AWS_ACCESS_KEY_ID` / `AWS_SECRET_ACCESS_KEY`) or
inject a fully-configured `boto3.client("s3", ...)`. If the
gateway runs in dev mode without IAM, any non-empty pair will
do.

### Native HTTP API

SeaweedFS also exposes a native HTTP API on its filer port
(default `8888`) with its own GET / PUT / DELETE semantics.
The S3-mode path covers the common case; a dedicated
`SeaweedFSPayloadStore` would only be worth building if the
S3-mode integration falls short of something specific (e.g.
the native API exposes per-file replication factor controls
that the S3 API doesn't surface). **Not implemented at this
time.**

## Compliance suite

`tests/core/payload_store/test_compliance.py` exercises both
the filesystem reference and the S3 adapter against the same
Protocol contract via pytest parametrization. Every contract-level
behavior (round-trip, dedup, missing-fetch, exists/delete toggle,
metadata round-trip, default content type) runs once per adapter.
Adding a new adapter means appending one fixture branch — the
compliance suite is the long-term contract gate.

S3-specific tests live in `tests/core/payload_store/test_s3.py`
(key layout, prefix handling, dedup-skipping the PUT,
non-ASCII metadata rejection, missing bucket propagation,
object-metadata round-trip via raw boto3).

GCS-specific tests live in `tests/core/payload_store/test_gcs.py`
and Azure-specific tests in
`tests/core/payload_store/test_azure.py`. Both use
`unittest.mock` to stub the SDK client → container → blob chain.
Neither adapter is **yet wired into the parametrized compliance
fixture** because there is no in-process equivalent of
`moto.mock_aws` for either backend (`fake-gcs-server` and
Azurite are both process-based emulator binaries, not Python
decorators). Once an emulator fixture lands (deferred to a
future test-infra round), both legs can join the parametrized
run with shared harness code.

`moto[s3]>=5.0` is a dev extra (`pyproject.toml`
`[project.optional-dependencies].dev`). The S3 leg of the
compliance suite skips cleanly when moto is absent.

## Usage

```python
import asyncio
from noetl.core.payload_store import FilesystemPayloadStore

async def demo():
    store = FilesystemPayloadStore("/tmp/noetl-payloads")
    ref = await store.store(
        b'{"hello": "world"}',
        content_type="application/json",
        metadata={"origin": "demo", "tool": "python"},
    )
    print(ref.sha256, ref.byte_length, ref.uri)

    payload = await store.fetch(ref)
    assert payload == b'{"hello": "world"}'

    assert await store.exists(ref)
    assert await store.delete(ref) is True
    assert not await store.exists(ref)

asyncio.run(demo())
```

## Where this fits

```
event_store        projection_store     payload_store          ← three ports
  │                  │                    │
  ▼                  ▼                    ▼
Postgres ref     Postgres ref      Filesystem ref               ← reference adapters
                                  + S3PayloadStore             ← cloud adapters (round 2)
                                  + GCSPayloadStore            ← cloud adapters (round 3)
                                  + AzureBlobPayloadStore      ← cloud adapters (round 4)
                                  (SeaweedFS → S3 mode;
                                   native HTTP API future)

                       │
                       ▼
Storage tier (memory/kv/disk/s3/gcs/db)                          ← higher-level orchestrator
  - sits *above* PayloadStore conceptually
  - uses richer per-tier rules (size, scope, GC)
  - may delegate to a PayloadStore in the future
```

For the **immediate** consumer story: callers that want the port
shape use `FilesystemPayloadStore` directly. Callers that want
tiered behavior keep using [TempStore](storage). The two coexist.

## `EventRecord.payload_ref` binding

[Round 5](https://github.com/noetl/noetl/pull/) closed Phase 5
by adding a typed binding between `PayloadReference` and the
[Event Store](event_store)'s envelope:
[`EventRecord.payload_ref`](event_store#payload_ref-typed-binding)
now accepts a `PayloadReference` instance directly and
serializes it to a canonical, JSON-column-compatible dict.

### Why

Every adapter's `store()` returns a `PayloadReference`. Without
the binding, a caller that wants to record that reference on an
event has to hand-roll the dict shape — fragile and
uninspectable. With the binding, the caller passes the
dataclass straight through.

### Accept shapes

```python
from noetl.core.event_store import EventRecord
from noetl.core.payload_store import GCSPayloadStore

store = GCSPayloadStore("my-bucket")
ref = await store.store(b"...")           # PayloadReference

# Pass the reference directly — no manual serialization needed
record = EventRecord(
    event_type="frame.committed",
    stream_id="execution/1/stage/2",
    payload_ref=ref,                       # ← typed binding
)
envelope = record.envelope(stream_version=1)
```

`EventRecord.payload_ref` accepts:

| Input shape | Envelope output |
|---|---|
| `None` | `null` |
| [`PayloadReference`](https://github.com/noetl/noetl/blob/main/noetl/core/payload_store/ports.py) | Canonical dict (see below). |
| `dict` | Returned unchanged. Used for legacy TempStore shapes and for dicts read off the postgres `payload_ref` column. |
| anything else | `TypeError` at envelope-construction time. |

### Canonical dict shape

```json
{
  "kind": "payload_store",
  "sha256": "abcd…",
  "byte_length": 1234,
  "content_type": "application/json",
  "uri": "gs://bucket/aa/bb/abcd…",
  "metadata": {"origin": "frame-row-spill"}
}
```

The `kind: "payload_store"` discriminator (exported as the
`PAYLOAD_REF_KIND_PAYLOAD_STORE` constant from
`noetl.core.event_store`) is the stable contract that lets
consumers recognize payload-store-backed references without
inspecting field names. Future adapter shapes — URN
references in Phase 4, for example — can pick their own `kind`
values without colliding.

### Replay locator extraction

[`replay_payload_ref_locator`](https://github.com/noetl/noetl/blob/main/noetl/server/api/replay/payload_resolver.py)
recognizes the new discriminator: for a
`kind: "payload_store"` mapping it prefers the `uri` field
(so a `gs://`/`s3://`/`azure://` URI is the locator), falling
back to the `sha256` digest when no URI is set. Legacy
mappings (`{"ref": ...}`, `{"uri": ...}`, nested `rows_ref`,
bare strings) keep working unchanged.

The actual **resolution** of payload-store-backed locators —
fetching the bytes through the right `PayloadStore` adapter —
is **not yet wired**. The replay path today still uses
[`TempStoreReplayPayloadResolver`](https://github.com/noetl/noetl/blob/main/noetl/server/api/replay/payload_resolver.py),
which can't resolve cloud URIs. The locator-side recognition
is the boundary; resolver-routing through a PayloadStore
registry is future work.

## Configuration

The filesystem adapter has no env vars — the root path is
explicit at construction. Deployments typically wire it from
their own config layer.

| Setting | Default | Effect |
|---|---|---|
| `shard_depth` | `2` | Number of directory levels of sharding. |
| `shard_width` | `2` | Characters of `sha256` per level. |
| `default_content_type` | `application/octet-stream` | Used when `store(content_type=...)` is omitted or empty. |

## Operations

### "I want to verify a payload without fetching"

```python
ref = PayloadReference(sha256=known_hash, byte_length=expected_len)
if await store.exists(ref):
    ...
```

### "Sidecar JSON is missing for an old blob"

Sidecars are only written when `metadata` is non-empty. Older
blobs stored without metadata have no sidecar — that's expected.
Re-storing the same payload with metadata adds the sidecar
without rewriting the blob.

### "I need to migrate from filesystem to S3"

The cloud adapters (S3 / GCS / Azure Blob / SeaweedFS) land in
follow-up rounds. The Protocol shape stays the same, so a future
migration is a configuration change at construction time, not a
caller change.

## Error taxonomy

| Failure | Behavior |
|---|---|
| `fetch(ref)` for missing payload | `PayloadNotFound` (`KeyError` subclass). |
| `delete(ref)` for missing payload | Returns `False`. Never raises. |
| Invalid `sha256` prefix (shorter than sharding requires) | `ValueError` from `_path_for`. |
| `store(payload)` with non-bytes payload | `TypeError`. |
| Mid-write crash | Temp file remains under `.tmp-*.blob`, never visible as a valid blob. |

## Related

- [Event Store](event_store) — companion port; events carry
  `payload_ref` (today an opaque dict, future rounds bind it to
  `PayloadReference`).
- [Projection Store](projection_store) — companion port; same
  Protocol + reference shape.
- [Storage](storage) — tiered result store; higher-level
  consumer-facing layer that may delegate to PayloadStore in
  future rounds.
- [Distributed runtime spec](https://github.com/noetl/docs/blob/main/docs/features/noetl_distributed_runtime_spec.md)
  — Phase 5 specifies the port + cloud adapter set.
