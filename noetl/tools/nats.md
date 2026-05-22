# NATS Tool

`kind: nats` — read and write **NATS K/V**, **Object Store**, and
**JetStream** from a playbook step. Strictly **non-blocking
operations only** — no subscriptions, no pulls (those would block
playbook execution and don't fit the request/response step model).

**Source:** [`noetl/tools/nats/`](https://github.com/noetl/noetl/tree/main/noetl/tools/nats)
([`executor.py`](https://github.com/noetl/noetl/blob/main/noetl/tools/nats/executor.py),
[`auth.py`](https://github.com/noetl/noetl/blob/main/noetl/tools/nats/auth.py))

## YAML surface

```yaml
- name: cache_lookup
  kind: nats
  auth: nats_credential
  operation: kv_get
  bucket: my_bucket
  key: my_key

- name: cache_store
  kind: nats
  auth: nats_credential
  operation: kv_put
  bucket: my_bucket
  key: my_key
  value: '{"hits": 42, "last_seen": "{{ now() }}"}'
  ttl: 3600
```

## Executor signature

```python
async def execute_nats_task(
    task_config: dict[str, Any],
    context: dict[str, Any],
    jinja_env: Environment,
    task_with: Optional[dict[str, Any]] = None,
    log_event_callback: Optional[Callable] = None,
) -> dict[str, Any]: ...
```

Async. Opens a NATS client per call, runs the operation, closes the
client in `finally`. No client pooling — each task is a discrete
connect/operate/close cycle.

## Supported operations

The `operation` field selects the function. All operations are
**non-blocking** — they hit NATS once and return. There is
deliberately no `subscribe` / `pull_consume` operation.

### K/V store

| `operation` | Effect |
|---|---|
| `kv_get` | Get a value by key from a K/V bucket. |
| `kv_put` | Put a value (string / bytes / JSON). Optional `ttl`. |
| `kv_delete` | Delete a key. |
| `kv_keys` | List keys in a bucket. Optional `pattern`. |
| `kv_purge` | Purge a key's history (irreversible). |

### Object store

| `operation` | Effect |
|---|---|
| `object_get` | Get an object by name from an Object Store bucket. |
| `object_put` | Put an object (bytes / file). Optional `description` + `headers`. |
| `object_delete` | Delete an object. |
| `object_list` | List objects in a bucket. |
| `object_info` | Get metadata for an object without fetching the bytes. |

### JetStream

| `operation` | Effect |
|---|---|
| `js_publish` | Publish a message to a JetStream-backed subject. |
| `js_get_msg` | Fetch one message from a stream by sequence number. |
| `js_stream_info` | Get stream metadata (subjects, retention, message count, …). |

## Operation arguments

The executor passes all common fields to the operation function. Per
operation, only the relevant ones are used:

| Field | Used by |
|---|---|
| `bucket` | `kv_*`, `object_*`. |
| `key` | `kv_*`. |
| `name` | `object_*`. |
| `value` | `kv_put`. Strings, bytes, or pre-serialized JSON. |
| `data` | `object_put` (alternative to `value`). |
| `ttl` | `kv_put`. |
| `pattern` | `kv_keys`. |
| `encoding` | `object_get` (`utf-8` for text, omit for bytes). |
| `description` | `object_put`. |
| `headers` | `object_put`, `js_publish`. |
| `stream` / `subject` | `js_*`. |
| `seq` | `js_get_msg`. |
| `last` | `js_get_msg` (`last: true` to fetch the latest message on the subject). |

All string values go through `render_template` if they contain
`{{ ... }}`.

## Auth

Auth shapes are inherited from the NATS protocol; the unified
[Auth](auth) layer is delegated to via
[`resolve_nats_auth`](https://github.com/noetl/noetl/blob/main/noetl/tools/nats/auth.py):

| Scheme | Fields in credential `data` |
|---|---|
| User/password | `user`, `password`, `url`. |
| Token | `token`, `url`. |
| Anonymous | `url` only — non-auth NATS. |

The `auth:` block in the playbook references a [keychain](credential)
credential name; the resolved credential's `data` is mapped to NATS
connection params by `get_nats_connection_params`.

```yaml
auth:
  nats:
    type: postgres                  # legacy: any keychain credential type works
    key: prod_nats
operation: kv_get
```

`auth` can also be a bare string (the credential name) for backward
compatibility — the unified layer normalizes it.

## Result shape

K/V get:

```python
{
    "status": "ok",
    "data": {
        "value": "...",             # decoded string or raw bytes (base64 in JSON)
        "key": "my_key",
        "revision": 42,
        "created_at": "2026-05-22T...",
    },
}
```

K/V put:

```python
{
    "status": "ok",
    "data": {"revision": 43, "key": "my_key", "bucket": "my_bucket"},
}
```

Object get:

```python
{
    "status": "ok",
    "data": {
        "name": "myfile.parquet",
        "size": 12345,
        "digest": "SHA-256=...",
        "value": <bytes or base64>,
    },
}
```

JetStream publish:

```python
{
    "status": "ok",
    "data": {"stream": "MY_STREAM", "seq": 42, "duplicate": false},
}
```

Stream info:

```python
{
    "status": "ok",
    "data": {
        "name": "MY_STREAM",
        "subjects": [...],
        "messages": 1234,
        "first_seq": 1, "last_seq": 1234,
        "retention": "limits",
        ...
    },
}
```

## Error taxonomy

| Failure | `error` |
|---|---|
| Missing `operation` | `"NATS task requires 'operation' field"`. |
| Unknown `operation` | `"Unknown NATS operation: X. Valid operations: kv_get, kv_put, ..."`. |
| Connection refused / TLS fail | `nats.errors.NoServersError` bubbles up. |
| K/V bucket / Object Store bucket missing | NATS returns "bucket not found"; surfaced as the error. |
| Key not found | `kv_get` returns `{"status": "not_found", ...}` rather than raising. |

## Why no subscribe / pull

A playbook step is a discrete request/response unit — subscribing
to a stream would either block forever (no message timeout matches
typical step timeouts) or arbitrarily return a partial set.
JetStream consumption belongs to a long-running worker, not a step.

The [projector](projector) and [outbox](outbox) workers do
JetStream pull-consume the right way: as long-running NATS clients
with explicit ack control, outside the playbook lifecycle.

## When to use this

- **K/V cache for cross-execution state.** TTL on the bucket gives
  free expiry.
- **Object Store for small artifacts** that don't need GCS/S3
  durability or query infrastructure.
- **JetStream publish** to fan out events from a playbook to other
  consumers.
- **Reading the latest message on a topic** (`js_get_msg` with
  `last: true`) when the upstream system publishes a singleton
  status.

For larger artifacts → [Storage](storage) (which routes through
GCS / S3). For event streams as the *backbone* of a workflow →
[Frames](frames) + the projector pattern, not this tool.

## Related

- [Tools](tools) — dispatch contract
- [Messaging](messaging) — the **runtime's** NATS primitives
  (publishers and durable subscribers) used by the projector and
  outbox; orthogonal to this tool
- [Storage](storage) — tiered result store. `tier: kv` routes
  through NATS K/V as the warm tier; the NATS tool is the
  user-facing direct-access path
