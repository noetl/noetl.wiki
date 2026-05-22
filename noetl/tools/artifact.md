# Artifact Tool

`kind: artifact` — **load and store externalized results** from /
to artifact storage (S3 / GCS / local filesystem). The
playbook-facing escape hatch when you need explicit control over
result externalization — most flows go through the
[Storage](storage) tier automatically, but `kind: artifact` exposes
the get / put primitives directly.

**Source:** [`noetl/tools/artifact/`](https://github.com/noetl/noetl/tree/main/noetl/tools/artifact)
([`executor.py`](https://github.com/noetl/noetl/blob/main/noetl/tools/artifact/executor.py))

## YAML surface

```yaml
- name: load_previous_result
  kind: artifact
  action: get
  result_ref: "{{ previous_step.output_ref }}"

- name: load_by_uri
  kind: artifact
  action: get
  uri: "artifact://my-bucket/results/exec_123/step_abc.json.gz"

- name: store_large_payload
  kind: artifact
  action: put
  data: "{{ large_payload }}"
  uri: "artifact://my-bucket/manual/data.json"
  credential: gcs_chemistry_sa            # optional, for cloud URIs
```

## Two actions

| `action` | Effect |
|---|---|
| `get` | Resolve a `result_ref` (via the result_index table) or a direct `uri`, then load + deserialize the data. Returns the materialized value. |
| `put` | Serialize the `data` value, write it to the given `uri`, return the resulting artifact reference. |

## Executor signature

```python
def execute_artifact_task(
    task_config: dict[str, Any],
    context: dict[str, Any],
    jinja_env: Any,
    task_with: dict[str, Any],
    log_event_callback: Optional[Callable] = None,
) -> dict[str, Any]: ...

def execute_artifact_get(task_config, context, jinja_env, task_with, log_event_callback=None) -> dict: ...
def execute_artifact_put(task_config, context, jinja_env, task_with, log_event_callback=None) -> dict: ...
```

`execute_artifact_task` dispatches by `action`; the per-action
functions are also exported for direct use.

## URI schemes

| Scheme | Backend |
|---|---|
| `artifact://<bucket>/<path>` | Logical URI — resolved via the result_index table to a physical backend (typically GCS / S3 / filesystem depending on deployment policy). |
| `s3://<bucket>/<path>` | Direct S3 access. |
| `gs://<bucket>/<path>` | Direct GCS access. |
| `file:///<path>` or filesystem path | Local filesystem. |

`artifact://` is the recommended form when the playbook doesn't
care about the underlying backend — the result_index maps logical
URIs to physical storage per deployment, so the same playbook works
locally (filesystem) and in production (GCS).

## `get` — load externalized result

```yaml
- name: load_metrics_from_previous_run
  kind: artifact
  action: get
  result_ref: "exec_123_step_widgets_summary"
```

Resolution chain for `get`:

1. If `result_ref:` is set → look it up in the `noetl.result_index`
   table to get the physical `logical_uri`. The result_index is
   maintained by the [storage](storage) tier when results are
   externalized.
2. Otherwise use `uri:` directly.
3. Open the physical URI (cloud SDK / open file) and read the bytes.
4. **Decompress** if the URI ends in `.gz` (gzip transparently).
5. **Deserialize** based on the path extension: `.json` → JSON,
   `.parquet` → parquet rows, `.pickle` → pickled object, otherwise
   raw bytes / text.

### Result

```python
{
    "status": "ok",
    "data": {
        "value": <deserialized result>,
        "uri": "gs://...",                      # physical URI resolved
        "size_bytes": 12345,                    # bytes read
        "format": "json.gz",                    # detected format
    },
}
```

If the result was stored by the storage tier with a compact
envelope (`{rows: [...], row_count: N}`), that's what `value`
contains. Otherwise it's whatever raw value was put.

## `put` — store an artifact

```yaml
- name: stash_intermediate
  kind: artifact
  action: put
  data:
    rows: "{{ load_widgets.data.rows }}"
    captured_at: "{{ now() }}"
  uri: "artifact://my-bucket/staging/{{ workload.execution_id }}/widgets.json.gz"
  credential: gcs_chemistry_sa
```

Pipeline:

1. **Render** `data` against the context (the value can be any
   JSON-serializable shape).
2. **Serialize** per the path extension (JSON / parquet / pickle).
3. **Compress** if the path ends in `.gz`.
4. **Resolve credential** for cloud URIs (S3 / GCS) — pulled from
   the keychain like the [GCS](gcs) tool.
5. **Upload / write** the bytes.
6. **Register in result_index** if `result_ref:` is set — so a
   later `get` with the same `result_ref` resolves to this URI.

### Result

```python
{
    "status": "ok",
    "data": {
        "uri": "gs://my-bucket/staging/exec_123/widgets.json.gz",
        "size_bytes": 8421,
        "format": "json.gz",
        "result_ref": "exec_123_widgets",        # if registered
    },
}
```

## When to use vs. the storage tier

Most NoETL flows externalize results **automatically** through the
[storage](storage) tier — the tool dispatcher attaches an
`extract_to:` block or the storage router decides to spill based on
size. You rarely need `kind: artifact` for that path.

Use `kind: artifact` when you want:

- **Cross-execution data**. Store an artifact in one playbook
  execution, load it from a completely different execution later.
  The result_index makes this lookup easy.
- **Explicit format control**. Force parquet (smaller, faster
  re-load) instead of the default JSON.
- **Manual upload of a step's output**. The output is small enough
  to ride the event stream but you want it durable anyway.
- **Loading a known artifact from outside NoETL**. Read a parquet
  someone else produced, no `result_ref` involved.

## Credential handling

For `gs://` and `s3://` URIs, `credential:` references a
[keychain](credential) credential of the appropriate type
(`google_service_account` / `gcp` for GCS; `s3` / `generic` with
AWS keys for S3). Local `file://` and `artifact://` URIs don't need
a credential (or use the worker pod's service account / mounted
secrets).

## Error taxonomy

| Failure | `status` | `error` |
|---|---|---|
| Unknown `action` | `"error"` | `"Unknown artifact action: <name>. Supported: get, put"`. |
| `get` with neither `uri` nor `result_ref` | `"error"` | `"artifact.get requires uri or result_ref"`. |
| `result_ref` not in result_index | `"error"` | `"result_ref <name> not found in result_index"`. |
| `put` with no `data` | `"error"` | `"artifact.put requires data"`. |
| URI scheme unsupported | `"error"` | `"unsupported URI scheme: <scheme>"`. |
| Cloud SDK error (auth, quota, missing bucket) | `"error"` | Bubbles from the SDK with the artifact tool's prefix. |
| Decompress / deserialize failure | `"error"` | `"failed to deserialize <format>: <details>"`. |

## Configuration

| Env var | Default | Effect |
|---|---|---|
| `NOETL_ARTIFACT_DEFAULT_BACKEND` | unset | Backend the `artifact://` logical scheme resolves to (`gcs` / `s3` / `filesystem`) when result_index lookup fails. |
| `NOETL_ARTIFACT_DEFAULT_BUCKET` | unset | Default bucket for `artifact://` URIs that don't include one. |

## Related

- [Tools](tools) — dispatch contract
- [Storage](storage) — the *transparent* result externalization
  path that `kind: artifact` exposes manually
- [GCS](gcs) — for raw single-file uploads when neither
  serialization nor result-index registration is needed
- [Catalog](catalog) — catalog-managed resources are a different
  concept from artifacts; catalog stores YAML, artifacts store data
- [Event Store](event_store) — events carry `payload_ref` IDs that
  resolve through the same result_index `kind: artifact` uses
