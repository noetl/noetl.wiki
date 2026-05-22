# GCS Tool

`kind: gcs` — upload a local file to a Google Cloud Storage bucket.
Thin focused tool: one file per task, with content-type and
metadata. For multi-step cloud workflows (read + transform + write),
use [DuckDB](duckdb) instead.

**Source:** [`noetl/tools/gcs/`](https://github.com/noetl/noetl/tree/main/noetl/tools/gcs)
([`executor.py`](https://github.com/noetl/noetl/blob/main/noetl/tools/gcs/executor.py))

## YAML surface

```yaml
- name: upload_artifact
  kind: gcs
  source: "{{ workload.local_path }}"
  destination: "gs://chemistry-artifacts/{{ workload.execution_id }}/ligand.pdbqt"
  credential: gcs_chemistry_sa
  content_type: "chemical/x-pdbqt"
  metadata:
    execution_id: "{{ workload.execution_id }}"
    smiles: "{{ workload.smiles }}"
    workflow_step: "ligand_prep"
```

All fields are Jinja-rendered. `source` is a local filesystem path
on the worker; `destination` is a `gs://bucket/path` URI.

## Executor signature

```python
def execute_gcs_task(
    task_config: dict[str, Any],
    context: dict[str, Any],
    jinja_env: Any,
    task_with: dict[str, Any],
    log_event_callback: Optional[Callable] = None,
) -> dict[str, Any]: ...
```

Synchronous. The Google Cloud Storage Python client is sync.

## Required fields

| Field | Source | Notes |
|---|---|---|
| `source` | `task_config["source"]` or `task_with["source"]` | Local filesystem path. Required. |
| `destination` | `task_config["destination"]` or `task_with["destination"]` | `gs://bucket/path` URI. Required. Must start with `gs://`. |
| `credential` | `task_config["credential"]` or `task_with["credential"]` | Name of a [keychain](credential) credential of type `google_service_account` / `gcp`. Required. |

If `destination` is `gs://bucket` (no path), the source filename is
used as the blob name.

## Optional fields

| Field | Default | Effect |
|---|---|---|
| `content_type` | inferred by GCS | MIME type stamped on the blob. |
| `metadata` | `{}` | Custom metadata dict written alongside the blob. |

## Credential resolution

The tool calls `_fetch_credential(credential_name, catalog_id=context.catalog_id, execution_id=context.execution_id)`
against the NoETL server's credential API to pull the
service-account record. The decrypted `data` must contain
`service_account_json` (the full service-account JSON object).

The client is built with `google.oauth2.service_account.Credentials.from_service_account_info(json.loads(sa_json))`
— credentials live in process memory only for the duration of the
upload.

## Result shape

```python
{
    "status": "success",       # NOTE: "success" not "ok" — older shape
    "uri": "gs://bucket/path/file.pdbqt",
    "size": 12345,             # bytes uploaded
    "content_type": "chemical/x-pdbqt",
}
```

On failure, raises `ValueError` (missing required field, unreadable
source, missing credential) or a `google.cloud.exceptions` subclass
that's caught at the executor boundary and surfaced as
`{"status": "error", ...}`.

## Error taxonomy

| Failure | Error |
|---|---|
| Missing `source` / `destination` / `credential` | `ValueError("GCS upload requires '<field>' parameter ...")`. |
| `destination` not `gs://...` | `ValueError("Destination must be a GCS URI starting with gs://, ...")`. |
| Credential not found in keychain | `ValueError("Credential '<name>' not found")`. |
| Credential missing `service_account_json` field | `ValueError("Credential '<name>' missing 'service_account_json' field")`. |
| GCS API error (auth, quota, bucket missing) | bubbles from `google-cloud-storage`; executor logs and re-raises. |

## When to use this vs. DuckDB

| Scenario | Tool |
|---|---|
| Upload one file from local disk to GCS | **gcs** |
| Stream Postgres rows → Parquet on GCS | **duckdb** (`COPY ... TO 'gs://...'`) |
| Read Parquet from GCS + Postgres → write back to GCS | **duckdb** |
| Upload a small JSON / text artifact from a `kind: python` step's output | **gcs** |
| Bulk upload many small files | **shell** with `gcloud storage cp -r` (more efficient than per-file `gcs` calls) |

## Related

- [Tools](tools) — dispatch contract
- [Credential API](credential) — where the service-account
  credential record lives (type `google_service_account` or `gcp`)
- [DuckDB](duckdb) — for multi-source / multi-step workflows that
  read or write to GCS
- [Auth](auth) — the broader credential resolution machinery; the
  GCS tool calls the credential API directly rather than going
  through the unified auth map (it's a single-purpose tool that
  pre-dates the unified resolver)
