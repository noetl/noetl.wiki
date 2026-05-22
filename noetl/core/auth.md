# Auth

The **unified authentication layer** for NoETL plugins. One `auth:`
dict per step maps **aliases** to typed credential specifications;
the resolver fetches credentials from the configured provider,
normalizes per-type fields, renders Jinja templates, and returns a
ready-to-use auth map. Replaces the older split between `auth:` /
`credentials:` / `secret:` step attributes.

**Source:** [`noetl/core/auth/`](https://github.com/noetl/noetl/tree/main/noetl/core/auth)
([`resolver.py`](https://github.com/noetl/noetl/blob/main/noetl/core/auth/resolver.py),
[`providers.py`](https://github.com/noetl/noetl/blob/main/noetl/core/auth/providers.py),
[`google_provider.py`](https://github.com/noetl/noetl/blob/main/noetl/core/auth/google_provider.py),
[`ib_provider.py`](https://github.com/noetl/noetl/blob/main/noetl/core/auth/ib_provider.py),
[`normalize.py`](https://github.com/noetl/noetl/blob/main/noetl/core/auth/normalize.py),
[`utils.py`](https://github.com/noetl/noetl/blob/main/noetl/core/auth/utils.py),
[`constants.py`](https://github.com/noetl/noetl/blob/main/noetl/core/auth/constants.py))

## Public surface

```python
from noetl.core.auth import (
    AUTH_TYPES,                # set of supported auth types
    AUTH_PROVIDERS,            # set of supported providers
    REDACTED_FIELDS,           # field names redacted in logs
    resolve_auth_map,          # async — main entry point
    get_postgres_auth,         # type-specific resolver helpers
    build_http_headers,
    get_duckdb_secrets,
    get_required_extensions,
)
```

## Auth types

`AUTH_TYPES` ([`constants.py`](https://github.com/noetl/noetl/blob/main/noetl/core/auth/constants.py)):

| Type | Used by | Notes |
|---|---|---|
| `postgres` | Postgres tool, cursor drivers | `db_host` / `db_port` / `db_user` / `db_password` / `db_name`. |
| `hmac` | GCS HMAC signing | Has a `service` field (`gcs` by default). |
| `s3` | S3 backend | AWS-style key/secret. |
| `bearer` | HTTP `Authorization: Bearer <token>` | `token` field. |
| `basic` | HTTP `Authorization: Basic …` | `username` + `password`. |
| `header` | HTTP custom-header auth | `header` + `value`. |
| `api_key` | HTTP API-key auth | `value` (header or query position decided by tool). |
| `oauth2_client_credentials` | OAuth2 client_credentials flow | `client_id` + `client_secret` (often pulled from a secret manager). |

The auth type drives field normalization (see
[`normalize.py`](https://github.com/noetl/noetl/blob/main/noetl/core/auth/normalize.py))
so a credential record stored as `{user: …, password: …}` gets
remapped to `{db_user: …, db_password: …}` for the Postgres tool.

## Providers

`AUTH_PROVIDERS`:

| Provider | What it does |
|---|---|
| `credential_store` (default) | Fetch from NoETL's [credential API](credential) (`noetl.keychain` table). |
| `secret_manager` | Fetch a scalar value from an external secret manager (Google Cloud Secret Manager today, AWS / Azure planned). Uses an OAuth credential to authenticate. |
| `inline` | Values live inline in the playbook YAML. Not recommended for real secrets — exists for tests and dev. |

The provider is selected per-alias via `spec["provider"]` (default
`credential_store`).

## Step YAML — the `auth:` map

```yaml
- name: load_widgets
  kind: postgres
  auth:
    pg:
      type: postgres
      key: warehouse_pg              # name of credential in keychain
    gcs:
      type: hmac
      service: gcs
      key: gcs_hmac_acct
    openai:
      type: bearer
      provider: secret_manager
      key: projects/my-prj/secrets/openai-key
      oauth_credential: gcp_service_account_for_secrets
```

Each alias resolves to a flat dict (for example `{db_host: …, db_user:
…, …}` for `postgres`). Tools index into the map by alias —
`task_config["auth"]["pg"]` in user code, or the alias string when
the playbook only needs one.

Legacy single-string form is still accepted with a deprecation
warning:

```yaml
auth: warehouse_pg   # becomes {default: {type: postgres, key: warehouse_pg}}
```

## `resolve_auth_map(step_config, task_with, jinja_env, context)`

Async. The entry point all tool executors call (directly or via
[`worker/auth_resolver.py`](https://github.com/noetl/noetl/blob/main/noetl/worker/auth_resolver.py)).
Pipeline:

1. **Legacy conversion** — `convert_legacy_auth` rewrites old-format
   `credentials:` maps into the unified `auth:` shape.
2. **Merge** — step `auth:` + per-call `task_with.auth` (the call
   wins for shared aliases).
3. **Deep-render** — `deep_render_template(jinja_env, context, …)`
   walks every string value and runs it through Jinja. Templated
   values like `key: "{{ workload.pg_key }}"` resolve here.
4. **Per-alias resolution** — for each alias:
   - Validate `type` (must be in `AUTH_TYPES`).
   - If `provider == "credential_store"`: call
     `fetch_credential_by_key_async(key)` from
     `noetl.worker.secrets`, extract the `data` payload, normalize
     fields for the type.
   - If `provider == "secret_manager"`: call
     `fetch_secret_manager_value(key, auth_type, oauth_credential,
     execution_id)`. The returned scalar is mapped into the right
     field (`token` for bearer, `value` for api_key/header, etc.).
   - For `oauth2_client_credentials`: fetch `client_id_key` and
     `client_secret_key` separately and bind them into `client_id` /
     `client_secret`.
5. **Set `secret_name`** — defaults to the alias (used by the DuckDB
   tool's secret-binding).
6. **Return** — `dict[alias, dict]`. Tools that need it call
   `redact_dict(resolved_spec)` (see `REDACTED_FIELDS`) before
   logging.

The async path is the canonical one; sync callers go through
`asyncio.run` wrappers.

## Type-specific helpers

Each tool calls the helper for its type rather than reading the raw
resolved spec:

| Helper | What it returns |
|---|---|
| [`get_postgres_auth(auth_map, alias)`](https://github.com/noetl/noetl/blob/main/noetl/core/auth/postgres.py) | `(dsn_string, render_params)` — psycopg-compatible DSN for the named alias. |
| [`build_http_headers(auth_map, alias)`](https://github.com/noetl/noetl/blob/main/noetl/core/auth/http.py) | Dict of headers to add to the request (`Authorization`, custom headers, etc.). |
| [`get_duckdb_secrets(auth_map)`](https://github.com/noetl/noetl/blob/main/noetl/core/auth/duckdb.py) | List of `CREATE SECRET …` statements for DuckDB's secret manager — one per alias. |
| [`get_required_extensions(auth_map)`](https://github.com/noetl/noetl/blob/main/noetl/core/auth/duckdb.py) | DuckDB extensions needed by the resolved auth (`httpfs`, `gcs`, etc.). |

## Token providers (OAuth + service accounts)

[`TokenProvider`](https://github.com/noetl/noetl/blob/main/noetl/core/auth/providers.py)
is an abstract base for credentials that mint short-lived access
tokens. Caching is built in: `fetch_token(audience=None)` returns the
cached token if `is_token_valid()` says it's still good (60-second
expiry buffer), otherwise refreshes.

Two concrete providers ship today:

| Provider | Credential type values | Source |
|---|---|---|
| [`GoogleTokenProvider`](https://github.com/noetl/noetl/blob/main/noetl/core/auth/google_provider.py) | `google_service_account`, `google_oauth`, `gcp` | Mints GCP OAuth tokens from a service-account JSON (or via the GCE metadata server). |
| [`IBTokenProvider`](https://github.com/noetl/noetl/blob/main/noetl/core/auth/ib_provider.py) | `ib_oauth`, `ibkr_oauth`, `interactive_brokers_oauth` | Interactive Brokers OAuth flow. |

Get one via the factory:

```python
from noetl.core.auth.providers import get_token_provider

provider = get_token_provider(credential_type, credential_data)
access_token = provider.fetch_token(audience="https://oauth2.googleapis.com/token")
```

The credential record's `type` field decides the provider class.
Unknown types raise `ValueError`.

The HTTP credential API exposes `POST /gcp/token` (see
[Credential API](credential#post-gcptoken)) so playbooks can request a
fresh GCP access token directly without round-tripping through the
provider abstraction.

## `token_resolver.py`

[`token_resolver.py`](https://github.com/noetl/noetl/blob/main/noetl/core/auth/token_resolver.py)
is the playbook-side helper: when a step references a credential
that's a token-issuing credential (`google_service_account`, etc.),
it resolves a short-lived access token at step time and binds it
into the auth map as a `bearer` token. Keeps long-lived service
account JSONs from circulating in tool memory longer than needed.

## Redaction

`REDACTED_FIELDS = {"db_password", "password", "secret_key", "token",
"value", "access_token", "refresh_token", "client_secret"}`. The
`redact_dict(d)` helper in
[`utils.py`](https://github.com/noetl/noetl/blob/main/noetl/core/auth/utils.py)
walks any dict and replaces matching keys with `"***"` before
logging. **Every tool that logs auth state must run it through
`redact_dict` first.** The resolver does this for its own debug
logs.

## Configuration

Auth resolution itself has minimal env-var config; per-provider
settings live in the credential record's `data`. Relevant globals:

| Env var | Default | Effect |
|---|---|---|
| `NOETL_AUTH_TEMPLATE_CACHE_SIZE` | implicit | Bound on the rendered-template cache (deep-render reuses prior renders). |
| `NOETL_SECRET_MANAGER_CACHE_TTL_SECONDS` | execution-scoped | Time a secret-manager scalar stays in the per-execution cache. |
| `GOOGLE_APPLICATION_CREDENTIALS` | unset | Standard GCP service-account JSON path. Used by `GoogleTokenProvider` when no explicit credential is configured. |

## Related

- [Credential API](credential) — REST surface that stores credential
  records in `noetl.keychain` and issues GCP tokens
- [Secrets](secrets) — adapter for `kind: secrets` steps that pull
  one named secret from an external secret manager
- [Tools](tools) — every tool gets its resolved auth map through
  `resolve_auth_map` (or the worker's wrapper)
- [Storage](storage) — backends use `get_*_auth` helpers to bind
  credentials at backend-init time
