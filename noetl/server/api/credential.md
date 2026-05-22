# Credential API

REST surface for managing the **NoETL keychain** — the encrypted
store of credentials referenced by playbook `auth:` blocks. Also
hosts the `POST /gcp/token` endpoint that mints short-lived GCP
access tokens on demand.

**Source:** [`noetl/server/api/credential/`](https://github.com/noetl/noetl/tree/main/noetl/server/api/credential)
([`endpoint.py`](https://github.com/noetl/noetl/blob/main/noetl/server/api/credential/endpoint.py),
[`schema.py`](https://github.com/noetl/noetl/blob/main/noetl/server/api/credential/schema.py),
[`service.py`](https://github.com/noetl/noetl/blob/main/noetl/server/api/credential/service.py))

## Endpoints

| Method | Path | Body / Query | Purpose |
|---|---|---|---|
| `POST` | `/credentials` | `CredentialCreateRequest` | Create or update (upsert by `name`). |
| `GET`  | `/credentials` | query params | List credentials with optional filtering. |
| `GET`  | `/credentials/{identifier}` | — | Fetch one credential by name or ID. |
| `DELETE` | `/credentials/{identifier}` | — | Delete a credential. |
| `POST` | `/gcp/token` | `GCPTokenRequest` | Issue a short-lived GCP OAuth token. |

`identifier` accepts either the credential's `name` (string) or
its numeric `id` — the service layer resolves both.

## Credential types

| Type | Used for | Notes |
|---|---|---|
| `generic` (default) | Anything that doesn't fit below | `data` is whatever the playbook needs. |
| `postgres` | Postgres connection | Expects `db_host`, `db_port`, `db_user`, `db_password`, `db_name`. |
| `snowflake` | Snowflake connection | Expects account / user / role / warehouse / database / password. |
| `http` | HTTP service credential | Free-form `data` shape; tool decides. |
| `google_service_account` | GCP service account | `data` is the service-account JSON (full key object). |
| `google_oauth` | Google OAuth user credentials | client_id / client_secret / refresh_token / token_uri. |
| `gcp` | Alias for `google_service_account` | Same shape. |
| `httpBearerAuth` | HTTP Bearer token | `data.token` is the bearer value. Used as the storage target for `POST /gcp/token`'s `store_as:`. |

Token-based types (`google_*`, `gcp`) enable **dynamic token
resolution** in playbooks — when a step references one of these by
name, the [auth resolver](auth#token-providers-oauth--service-accounts)
mints a fresh access token rather than passing the raw service-account
JSON around.

## Storage

Credentials live in the `noetl.keychain` table. The `data` field is
**encrypted at rest** with the server's keychain encryption key.
`meta`, `tags`, and `description` are stored plain — they're for
discovery, not secrets.

The service layer redacts `data` from any response unless the caller
explicitly opts in (with the right server-side flag). The list
endpoint never returns `data`.

## `POST /credentials` — create or update

```python
class CredentialCreateRequest(BaseModel):
    name: str                           # required, unique
    type: str = "generic"               # alias: credential_type
    data: dict[str, Any]                # encrypted at rest
    meta: Optional[dict[str, Any]]      # plaintext metadata
    tags: Optional[str | list[str]]     # comma-separated or list
    description: Optional[str]
```

The endpoint is upsert: `name` is the unique key. Field validators
strip whitespace from `name`, normalize `type`, and accept tags
either as a comma-separated string or a list (`["a", "b"]` and
`"a, b"` are equivalent).

### Response

```python
class CredentialResponse(BaseModel):
    id: str
    name: str
    type: str                           # alias: credential_type
    # data is NOT returned by default
    meta: Optional[dict[str, Any]]
    tags: Optional[list[str]]
    description: Optional[str]
    created_at: datetime
    updated_at: datetime
```

## `GET /credentials` — list

Query parameters:

| Param | Notes |
|---|---|
| `type` | Filter by credential type. |
| `tag` | Filter by tag (single). |
| `name_prefix` | Prefix match on name. |
| `limit` / `offset` | Pagination. |

```python
class CredentialListResponse(BaseModel):
    items: list[CredentialResponse]
    filter: Optional[dict[str, Any]]    # what filter was applied
```

`data` is **never** returned in list mode.

## `GET /credentials/{identifier}` — fetch one

By name (`/credentials/warehouse_pg`) or by numeric ID
(`/credentials/12345`). Returns `CredentialResponse`. The caller can
request `data` inclusion via a header / query flag the server gates
on operator role.

## `DELETE /credentials/{identifier}` — delete

Soft-delete or hard-delete depending on the server's deployment
policy; the response confirms the action. Active references from
running executions get a warning but the delete proceeds — auth
resolution then fails for those executions on next retry.

## `POST /gcp/token` — mint a GCP OAuth token

The most-used endpoint after the basic CRUD. Resolves a GCP
service-account credential (or uses the GCE metadata server) and
returns a fresh OAuth2 access token. Optionally stores the issued
token as a new keychain credential.

### Request

```python
class GCPTokenRequest(BaseModel):
    scopes: Optional[str | list[str]] = None     # default: cloud-platform
    credentials_path: Optional[str] = None       # path to a JSON file
    use_metadata: bool = False                   # use GCE metadata server
    service_account_secret: Optional[str] = None # GCP Secret Manager path
    credentials_info: Optional[dict | str] = None # JSON inline
    credential: Optional[str | int] = None        # keychain name/ID (alias: credential_name)
    credential_id: Optional[str | int] = None
    store_as: Optional[str] = None                # store the issued token under this name
    store_type: Optional[str] = "httpBearerAuth"
    store_meta: Optional[dict[str, Any]] = None
    store_description: Optional[str] = None
    store_tags: Optional[str | list[str]] = None
```

Resolution priority for the *source* credential:

1. `credential_id` (numeric or string ID in the keychain).
2. `credential` (alias `credential_name`) — keychain name.
3. `credentials_info` (inline JSON object or string).
4. `service_account_secret` — fetch the JSON from GCP Secret Manager.
5. `credentials_path` — path to a service-account JSON on disk.
6. `use_metadata` — call the GCE metadata server (for in-cluster
   service accounts).
7. `GOOGLE_APPLICATION_CREDENTIALS` env var (default).

First non-empty wins. When `store_as` is set, the resulting token is
written back to the keychain as a new credential of type
`store_type` (default `httpBearerAuth`); playbooks can then reference
it like any other bearer credential — without ever re-touching the
service-account JSON.

### Response

```python
class GCPTokenResponse(BaseModel):
    access_token: str
    token_expiry: Optional[str]      # ISO 8601
    scopes: Optional[list[str]]      # granted scopes
    # + the stored credential reference when store_as was used
```

The token is a real GCP OAuth2 access token; downstream HTTP tools
can pass it through their `bearer` auth scheme.

## Service layer

[`CredentialService`](https://github.com/noetl/noetl/blob/main/noetl/server/api/credential/service.py)
owns:

- Symmetric encrypt/decrypt of the `data` field with the server's
  keychain key (key rotation supported).
- Upsert by name with transactional semantics.
- Filtering / pagination of the list endpoint.
- GCP token resolution and the multi-source priority chain above.

DB layer talks to `noetl.keychain` directly; no separate ORM.

## Operations

### Register a Postgres credential

```bash
curl -X POST http://localhost:8082/credentials \
     -H 'Content-Type: application/json' \
     -d '{
       "name": "warehouse_pg",
       "type": "postgres",
       "data": {
         "db_host": "warehouse.example.com",
         "db_port": 5432,
         "db_user": "noetl",
         "db_password": "...",
         "db_name": "main"
       },
       "tags": ["warehouse", "prod"]
     }'
```

### Register a GCP service-account

```bash
curl -X POST http://localhost:8082/credentials \
     -H 'Content-Type: application/json' \
     -d "{
       \"name\": \"gcp_chemistry_sa\",
       \"type\": \"google_service_account\",
       \"data\": $(cat sa-key.json),
       \"description\": \"GCS read/write for chemistry tenant\"
     }"
```

### Mint and store a GCP access token

```bash
curl -X POST http://localhost:8082/gcp/token \
     -H 'Content-Type: application/json' \
     -d '{
       "credential": "gcp_chemistry_sa",
       "scopes": ["https://www.googleapis.com/auth/cloud-platform"],
       "store_as": "gcp_chemistry_token"
     }'
```

The minted `gcp_chemistry_token` is then referenced from playbooks
as a `bearer` credential and refreshed periodically by a maintenance
playbook calling `/gcp/token` again with the same `store_as`.

## Related

- [Auth](auth) — `auth:` blocks in playbooks pull credentials from
  this keychain via `provider: credential_store` (default)
- [Secrets](secrets) — `kind: secrets` step type for explicit secret
  retrieval from external managers (orthogonal to this keychain)
- [Catalog](catalog) — `credential` is one of the catalog resource
  types; the catalog stores the *metadata pointer* while the
  keychain stores the *encrypted data*
- [Tools](tools) — every tool's `auth:` field resolves through this
  keychain
