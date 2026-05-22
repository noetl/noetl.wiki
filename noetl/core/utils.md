# Utils

`noetl.core.utils` — small **shared helpers** that don't fit
anywhere else. Currently just `auth_normalize` (credential field
canonicalization). Reserved for future cross-package utilities that
shouldn't depend on either the runtime layer or the tools layer.

**Source:** [`noetl/core/utils/`](https://github.com/noetl/noetl/tree/main/noetl/core/utils)
([`auth_normalize.py`](https://github.com/noetl/noetl/blob/main/noetl/core/utils/auth_normalize.py))

## Public API

```python
from noetl.core.utils.auth_normalize import (
    normalize_postgres_fields,
    normalize_hmac_fields,
)
```

These mirror the type-specific normalizers in the [Auth](auth) layer
but are exposed here for utilities that need to canonicalize a
credential record outside the full auth-resolution pipeline.

## `normalize_postgres_fields(record_data) -> dict`

Coerces a credential's `data` dict into the canonical Postgres
field set the tools expect:

| Input variant | Canonical |
|---|---|
| `host` | `db_host` |
| `port` | `db_port` |
| `user` / `username` | `db_user` |
| `password` / `pass` | `db_password` |
| `database` / `dbname` / `db` | `db_name` |
| `sslmode` | `db_sslmode` |
| Anything else | passed through |

The canonical form is what the [Postgres tool](postgres), the
[DuckDB tool](duckdb)'s `ATTACH` builder, and the
[Cursor Drivers](cursor_drivers) all expect. Stored credentials may
have been registered with either the short or the canonical form
(legacy data); the normalizer accepts both and emits the canonical
shape.

## `normalize_hmac_fields(record_data, service) -> dict`

Coerces an HMAC credential record into the GCS/S3 fields the
relevant adapters expect.

For `service="gcs"`:
- `access_key` / `access_id` / `key` → `key_id`
- `secret_key` / `secret` → `secret`

For `service="s3"`:
- `aws_access_key_id` / `access_key` → `aws_access_key_id`
- `aws_secret_access_key` / `secret_key` → `aws_secret_access_key`
- `region` → `region`

Same accept-multiple, emit-one shape — the [DuckDB tool's `CREATE
SECRET` builder](duckdb#auth-model) drives the choice of which
field names the resolved credential needs to land on.

## Why a separate module

Auth normalization is referenced from two distinct call sites:

1. **Inside the [Auth](auth) resolver** — `resolve_auth_map` pulls
   from `noetl.core.auth.normalize` (re-exports from this utils
   module). This is the standard playbook-step path.
2. **Outside the resolver** — utilities, migrations, tests that
   need to normalize a record without running the full async
   resolution pipeline. These import from
   `noetl.core.utils.auth_normalize` directly.

Keeping the normalization logic in a dependency-free utils module
(no jinja, no resolver state, no async) lets the second category
work without dragging in the rest of the auth stack.

## When to extend

The package is intentionally near-empty. Add a module here when
something:

- Is needed by two or more packages that otherwise have no shared
  dependency.
- Has no I/O, no async, no framework-specific dependencies.
- Is small (a single function or a small group of related
  functions).

Examples of what **would** belong here: ID generators, time
helpers, simple dict/list utilities, string cleaners.

Examples of what **would not**: anything that needs a DB pool, a
NATS client, or the catalog. Those belong under their respective
packages.

## Related

- [Auth](auth) — the primary consumer; re-exports from this module
  as the user-facing normalization API
- [Postgres](postgres), [DuckDB](duckdb), [Cursor Drivers](cursor_drivers)
  — final consumers of the canonical Postgres-credential shape
- [GCS](gcs) — consumes the canonical HMAC shape
