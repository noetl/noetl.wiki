# HTTP Tool

`kind: http` — make HTTP requests from a playbook step. Supports
GET / POST / PUT / DELETE / PATCH / HEAD, multiple auth schemes,
templated URLs / params / bodies / headers, and structured response
handling with optional file extraction.

**Source:** [`noetl/tools/http/`](https://github.com/noetl/noetl/tree/main/noetl/tools/http)
([`executor.py`](https://github.com/noetl/noetl/blob/main/noetl/tools/http/executor.py),
[`request.py`](https://github.com/noetl/noetl/blob/main/noetl/tools/http/request.py),
[`response.py`](https://github.com/noetl/noetl/blob/main/noetl/tools/http/response.py),
[`auth.py`](https://github.com/noetl/noetl/blob/main/noetl/tools/http/auth.py))

## YAML surface

```yaml
- name: fetch_widget
  kind: http
  method: GET                         # GET | POST | PUT | DELETE | PATCH | HEAD
  endpoint: "https://api.example.com/widgets/{{ workload.widget_id }}"
  params:
    include: "details"
  headers:
    Accept: "application/json"
  auth: openai_api_key                # see Auth below
  timeout_seconds: 30
  follow_redirects: true
  verify_ssl: true
  retry:
    - when: "{{ error.status >= 500 }}"
      then:
        max_attempts: 3
        backoff_multiplier: 2.0
```

POST / PUT / PATCH bodies are passed as `json:`, `data:`, or `files:`:

```yaml
- name: upload_metadata
  kind: http
  method: POST
  endpoint: "https://api.example.com/upload"
  json:
    object_name: "{{ step.ligand_id }}"
    metadata: "{{ step.metadata }}"
  auth: gcp_oauth_token
```

## Executor signature

```python
async def execute_http_task(
    task_config: dict[str, Any],
    context: dict[str, Any],
    jinja_env: Environment,
    task_with: dict[str, Any] | None = None,
    log_event_callback: Optional[Callable] = None,
) -> dict[str, Any]: ...
```

Sync and async paths exist; the async path is the canonical one and
the sync path is a thin `asyncio.run` wrapper. Workers always call the
async path directly.

## Request building

[`build_request_args`](https://github.com/noetl/noetl/blob/main/noetl/tools/http/request.py)
walks the task config and produces the kwargs `httpx.AsyncClient`
expects:

| Task field | httpx arg | Notes |
|---|---|---|
| `endpoint` / `url` | `url` | Required. Jinja-rendered against `context`. |
| `method` | passed to `client.request(...)` | Default `GET`. |
| `params` | `params` | Dict, Jinja-rendered values. |
| `headers` | `headers` | Dict, Jinja-rendered values. Sensitive keys masked in logs (see `redact_sensitive_headers`). |
| `json` | `json` | Object body, serialized as JSON. |
| `data` | `data` | Form-encoded body. |
| `files` | `files` | Multipart upload. |
| `cookies` | `cookies` | Dict. |
| `timeout_seconds` | `timeout` | Default 30s. |
| `follow_redirects` | `follow_redirects` | Default `true`. |
| `verify_ssl` | `verify` | Default `true`. |

The endpoint URL is normalized for logging via `_safe_endpoint()`
(strips query/fragment) and the request shape is summarized for the
event log via `_request_shape_summary()` so secrets and large bodies
never end up in the structured event metadata.

## Auth

`task_config["auth"]` accepts:

- **Single credential name** — `auth: my_api_key`. The keychain is
  looked up by name; the resolved credential drives the header
  injection via [`build_auth_headers`](https://github.com/noetl/noetl/blob/main/noetl/tools/http/auth.py).
- **Dict map** — `auth: {bearer: my_token, header: X-API-Key}` —
  bind a credential to a specific scheme.
- **List** — multiple credentials resolved in order.

Supported schemes (see `build_auth_headers`):

| Scheme | Header | Notes |
|---|---|---|
| Bearer token | `Authorization: Bearer <token>` | Most common. |
| Basic | `Authorization: Basic <base64(user:pass)>` | |
| Custom header | `<configured-header>: <value>` | For API-key-style auth (`X-API-Key`, etc.). |
| Query param | url `?key=<value>` | When the API expects auth as a query string. |
| GCP OAuth | `Authorization: Bearer <gcloud-resolved token>` | Resolves a short-lived access token via the Google provider. |

Sensitive header values are redacted in event metadata and access logs
via `redact_sensitive_headers()`.

## Response handling

[`process_response`](https://github.com/noetl/noetl/blob/main/noetl/tools/http/response.py)
turns the `httpx.Response` into the canonical tool envelope:

```python
{
    "status": "ok",                # or "error" for 4xx/5xx (configurable)
    "data": {
        "status_code": 200,
        "headers": { ... },
        "body": <parsed JSON | text | bytes>,
        "url": "https://...",
        "elapsed_ms": 123,
        "content_type": "application/json",
    },
    "text": "GET https://… → 200 (123ms)",
}
```

Body parsing:

- `application/json` → parsed JSON object (dict or list).
- `text/*` → string.
- Anything else with a body → bytes, with a sample preview in `data.body_preview`
  for the GUI's run dialog. Use `extract_to:` (see below) to spill
  the bytes to the result store instead of carrying them inline.

`task_config["expected_status"]` can override the default ok-class
(default: 2xx is `ok`, everything else is `error`). Pass an int, list,
or callable name to widen / narrow.

### File extraction

Large response bodies should be extracted out of the event envelope
into the [storage](storage) tier:

```yaml
- name: download_pdb
  kind: http
  endpoint: "https://files.rcsb.org/download/{{ workload.pdb_id }}.pdb"
  extract_to:
    storage:
      tier: disk                # memory | kv | disk | s3 | gcs
      scope: execution
      content_type: chemical/x-pdb
```

The response body is written to the chosen storage tier and the tool
result carries a `ResultRef` instead of the body itself. Downstream
steps reference it as `{{ step.fetch_widget.data.ref }}`.

## Mock responses (for tests)

`task_config["mock_response"]` (typically only set in unit tests)
short-circuits the HTTP call and returns a stubbed response via
[`create_mock_response`](https://github.com/noetl/noetl/blob/main/noetl/tools/http/response.py).
Useful for testing playbooks without standing up the upstream API.

## Error taxonomy

| Failure | `status` | `error` contents |
|---|---|---|
| 4xx / 5xx (and not in `expected_status`) | `"error"` | `"HTTP <code>: <body or reason>"`. `data.status_code` still set. |
| Connect / DNS / TLS failure | `"error"` | `"<httpx error class>: <msg>"`. `data` minimal. |
| Timeout | `"error"` | `"timeout: <httpx.TimeoutException>"`. |
| Auth resolve failure | `"error"` | `"auth resolution failed: <reason>"`. Happens before the request is built. |

These shapes plug directly into [retry](retry) `when` policies, e.g.,
`when: "{{ error.status_code == 429 }}"` works because the structured
error contains the status code.

## Configuration

| Env var | Default | Effect |
|---|---|---|
| `NOETL_HTTP_DEFAULT_TIMEOUT_SECONDS` | `30` | Default timeout when `timeout_seconds` is unset. |
| `NOETL_HTTP_MAX_REDIRECTS` | httpx default | Cap on follow-redirects chain. |
| `NOETL_HTTP_VERIFY_SSL` | `true` | Global override for `verify_ssl` (intended for testing). |

## Related

- [Tools](tools) — dispatch contract and registry
- [Storage](storage) — `extract_to` target tiers
- [Retry](retry) — `when` policies typically inspect `error.status_code`
- [Catalog](catalog) — `auth:` keys point at keychain credentials
  registered through the credential API
