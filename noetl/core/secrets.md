# Secrets

`kind: secrets` — pull one named secret from an external secret
manager (Google Cloud Secret Manager, AWS Secrets Manager, …) into
a playbook step's result. Thin adapter; the actual retrieval logic
lives in a `SecretManager` instance the worker provides at runtime.

**Source:** [`noetl/core/secrets/`](https://github.com/noetl/noetl/tree/main/noetl/core/secrets)
([`executor.py`](https://github.com/noetl/noetl/blob/main/noetl/core/secrets/executor.py),
[`wrapper.py`](https://github.com/noetl/noetl/blob/main/noetl/core/secrets/wrapper.py))

## When to use this vs. `auth:`

This is the **explicit-step** path for pulling a secret. Most of the
time you don't need it — the [auth](auth) layer's `provider:
secret_manager` resolves secrets *transparently* as part of credential
resolution. Use `kind: secrets` only when:

- The secret is the **subject** of the step (you want to log
  retrieval as a discrete event), or
- You want to **rebind** a fetched secret into the workload context
  for later steps (`{{ step.fetch_token.data.value }}`), or
- The retrieved value goes somewhere other than a tool's `auth:`
  field — e.g., gets passed as a body field, a script arg, or a
  generated config file.

For most credentials, prefer the [auth](auth) layer.

## YAML surface

```yaml
- name: fetch_openai_key
  kind: secrets
  provider: google                              # google | aws | …
  project_id: my-prj
  secret_name: openai-api-key
  version: latest                               # or a numeric version

- name: use_key
  kind: http
  endpoint: https://api.openai.com/v1/models
  headers:
    Authorization: "Bearer {{ step.fetch_openai_key.data.value }}"
```

## Executor signature

```python
def execute_secrets_task(
    task_config: dict,
    context: dict,
    secret_manager,                  # SecretManager instance, provided by worker
    task_with: dict,
    log_event_callback: Optional[Callable] = None,
) -> dict: ...
```

Synchronous. Note the **extra `secret_manager` arg** — this is the
runtime-provided plugin instance, not a class import. The worker's
tool dispatcher (`noetl.core.runtime.execution.execute_task`) supplies
it. Tests stub it with a fake.

The instance must implement:

```python
class SecretManager(Protocol):
    def get_secret(
        self,
        task_config: dict,
        context: dict,
        log_callback: Optional[Callable],
    ) -> dict[str, Any]:
        """Fetch one secret; return a dict with 'value' (the secret) plus
        any provider-specific metadata. Logs retrieval via log_callback."""
```

`get_secret` is responsible for:

- Resolving the configured provider (GCP / AWS / …) — the executor
  just hands it the `task_config`.
- Hitting the provider's API with the right auth (GCP service
  account, AWS IAM role, etc.).
- Returning `{"value": <secret>, ...metadata}`.

## Event-log wrapper

[`create_log_event_wrapper(log_event_callback, task_with)`](https://github.com/noetl/noetl/blob/main/noetl/core/secrets/wrapper.py)
wraps the executor's optional `log_event_callback` so every event
emitted from inside `get_secret` includes the step's rendered `with:`
params in metadata. Useful for distinguishing two secrets-task
invocations of the same playbook step that target different
`secret_name`s by `with:` arg.

The wrapper has the signature the rest of NoETL's event-log surface
expects:

```python
def log_event_wrapper(
    event_type: str,         # "task_start", "task_complete", "task_error"
    task_id: str,
    task_name: str,
    node_type: str,          # "secrets"
    status: str,             # "in_progress" | "success" | "error"
    duration: float,
    context: dict,
    result: Any,
    metadata: Optional[dict],
    parent_event_id: Optional[str],
) -> Optional[str]: ...
```

`metadata["with_params"]` is added by the wrapper before delegating
to the real callback. Returns the event ID (if a callback was
provided) so the secret-manager implementation can chain follow-up
events.

## Return shape

The `get_secret` implementation returns whatever shape the provider
exposes; the executor wraps it in the standard tool envelope:

```python
{
    "status": "ok",
    "data": {
        "value": "<the secret>",       # always present on success
        "version": "1",                 # provider-specific
        "name": "projects/.../secrets/openai-api-key/versions/1",
        # ... other provider metadata
    },
    "text": "secrets: <provider>:<secret_name> ok",
    "error": None,
}
```

On failure the provider raises; the executor catches and emits
`{"status": "error", "error": str(exc), ...}` consistent with every
other tool.

## Caching

Caching lives in the `SecretManager` implementation, not in the
executor. The Google provider in particular keys its cache on
`(execution_id, secret_name)` so repeated reads inside one playbook
execution don't re-hit the API. See [`fetch_secret_manager_value`](https://github.com/noetl/noetl/blob/main/noetl/core/auth/utils.py)
for the parallel cache path used by the auth resolver — they share
the same per-execution cache.

## Configuration

| Env var | Default | Effect |
|---|---|---|
| `NOETL_SECRET_MANAGER_PROVIDER` | none | Default provider (`google`, `aws`, …) when the playbook doesn't set one. |
| `GOOGLE_APPLICATION_CREDENTIALS` | unset | GCP service-account JSON path used by the Google secret-manager backend (when no explicit auth is configured). |
| Provider-specific creds (e.g., `AWS_ROLE_ARN`) | — | Per-provider auth. |

The credential the secret manager uses to authenticate against the
provider can also be passed explicitly via
`task_config["oauth_credential"]` or `task_config["auth_credential"]`
— the manager implementation resolves it through the keychain.

## Related

- [Auth](auth) — the transparent path: `provider: secret_manager`
  inside an `auth:` spec pulls secrets via the same backend without
  needing a `kind: secrets` step
- [Credential API](credential) — the keychain that stores the
  OAuth/service-account credential used to authenticate against the
  secret manager
- [Tools](tools) — `kind: secrets` plugs into the same dispatcher as
  every other tool kind
- [Event Store](event_store) — `task_start` / `task_complete` /
  `task_error` events emitted via the wrapper end up in the canonical
  event log
