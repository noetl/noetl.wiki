# Script Resolver

`noetl.core.script` — the **external script loader** the [Python](python)
and [Container](container) tools use to materialize step code from
sources outside the playbook YAML. Aligns with Azure Data Factory's
linked-service pattern: a single `script:` block in YAML, source
type picks the backend.

**Source:** [`noetl/core/script/`](https://github.com/noetl/noetl/tree/main/noetl/core/script)
([`resolver.py`](https://github.com/noetl/noetl/blob/main/noetl/core/script/resolver.py),
[`validation.py`](https://github.com/noetl/noetl/blob/main/noetl/core/script/validation.py),
[`sources/`](https://github.com/noetl/noetl/tree/main/noetl/core/script/sources))

## Public API

```python
from noetl.core.script import resolve_script, validate_script_config

# Resolve script content from any supported source
content = resolve_script(script_config, context, jinja_env)

# Validate config without fetching (used at playbook parse time)
validate_script_config(script_config)
```

## YAML surface

The script block lives inside a step config:

```yaml
- name: prep_ligand
  kind: python
  script:
    source:
      type: gcs                                        # file | gcs | s3 | http | inline
      bucket: my-playbook-scripts
      path: ligand_prep/main.py
    cache_seconds: 3600                                # optional: cache locally for N seconds
  args:
    smiles: "{{ workload.smiles }}"
```

Inline source for one-off code stays in the YAML body:

```yaml
script:
  source:
    type: inline
    content: |
      #!/usr/bin/env python
      print(args.message)
```

## Supported sources

| `source.type` | Backend | Required fields |
|---|---|---|
| `inline` | YAML embed | `content` (the literal script). No fetch. |
| `file` | Local filesystem | `path`. |
| `gcs` | Google Cloud Storage | `bucket` + `path`, or `uri: gs://bucket/path`. Credentials via the GCS adapter. |
| `s3` | AWS S3 | `bucket` + `path`, or `uri: s3://bucket/path`. Credentials via the S3 adapter. |
| `http` / `https` | HTTP(S) endpoint | `url`. Optional `headers`, `auth`. |

Per-source handlers live in
[`noetl/core/script/sources/`](https://github.com/noetl/noetl/tree/main/noetl/core/script/sources):
[`file.py`](https://github.com/noetl/noetl/blob/main/noetl/core/script/sources/file.py),
[`gcs.py`](https://github.com/noetl/noetl/blob/main/noetl/core/script/sources/gcs.py),
[`s3.py`](https://github.com/noetl/noetl/blob/main/noetl/core/script/sources/s3.py),
[`http.py`](https://github.com/noetl/noetl/blob/main/noetl/core/script/sources/http.py).

## URI parsing

[`_parse_uri(uri, source_type)`](https://github.com/noetl/noetl/blob/main/noetl/core/script/resolver.py#L21)
splits `gs://` and `s3://` URIs into `(bucket, path)` pairs:

```
gs://chemistry-playbook-scripts/dock/main.py
   → bucket="chemistry-playbook-scripts", path="dock/main.py"
```

Invalid URI prefixes raise `ValueError` with the expected format.
Both `uri:` shortcuts and explicit `bucket:` + `path:` fields are
supported — `uri:` wins when both are set.

## `resolve_script(script_config, context, jinja_env)`

The single entry point. Does **not** Jinja-render the returned
content — that's the caller's job (e.g., the Python tool renders
the script body against its own context after fetch). What
`resolve_script` does Jinja-render is the `source.path` / `source.url` /
`source.bucket` fields themselves, so the playbook can templatize
the source:

```yaml
script:
  source:
    type: gcs
    uri: "gs://playbook-scripts/{{ workload.tenant }}/{{ workload.script_name }}.py"
```

Pipeline:

1. [`validate_script_config(script_config)`](https://github.com/noetl/noetl/blob/main/noetl/core/script/validation.py)
   — schema check; raises early on missing fields.
2. Render source fields against the context.
3. Dispatch to the per-type handler based on `source.type`.
4. The handler fetches bytes, decodes UTF-8, and returns the script string.
5. Caller's job: render the **content** through the tool's own
   Jinja environment.

## Caching

`script.cache_seconds` (when set) tells the per-source handler to
cache the fetched content locally. The cache key is the rendered
source descriptor (bucket + path / URL). Subsequent fetches inside
the window return the cached content without hitting the backend.

Local-filesystem (`type: file`) is never cached — read-from-disk is
already fast and any caching would mask file changes.

## Auth

GCS / S3 / HTTP sources resolve credentials the same way their
host tools do:

- [GCS](gcs): `credential:` references a `google_service_account` /
  `gcp` credential in the [keychain](credential).
- [S3](http): per-source `auth: { aws_access_key_id, aws_secret_access_key }`
  or via env vars (`AWS_ACCESS_KEY_ID`, `AWS_SECRET_ACCESS_KEY`).
- HTTP(S): the `auth:` block uses the same scheme set as the
  [HTTP tool](http) (`bearer`, `basic`, `header`, etc.).

The handler picks credentials out of `script.source.auth` (or
`source.credential`) when set; otherwise it falls back to env-var
default credentials for the backend.

## Validation

`validate_script_config(script_config)` is the parse-time check
that runs **before** the playbook ever executes. It's called from
the [catalog](catalog) register endpoint and the container tool's
loader so structurally-invalid scripts fail fast at registration
rather than at run-time:

- `script` must be a dict.
- `script.source` must be a dict with a `type` field.
- `type` must be one of the supported values.
- Type-specific required fields must be present (`bucket`+`path`
  for cloud, `url` for http, `path` for file, `content` for
  inline).
- Optional fields have the right type (e.g., `cache_seconds: int`).

Raises `ValueError` with a path-prefixed message on any miss. The
caller turns this into a structured error.

## Operations

### "I want to swap a script without redeploying"

Use a `gcs` or `s3` source pointing at a versioned object. Update
the object → next playbook run picks up the new content (after the
`cache_seconds` window). For atomic swaps, name the object by
content hash and template the path on workload metadata.

### "My script is taking too long to fetch"

Set `cache_seconds:` to a reasonable window. Workers cache per
process — a 60s cache means the first invocation per pod-lifetime
pays the fetch cost. For very hot scripts, also consider mounting
them as ConfigMaps on the worker pod (`type: file` with the
ConfigMap mount path).

### "The script needs secrets"

Don't bake them in. Read them via the tool's `auth:` block after
the script loads — the Python tool injects credentials into
`os.environ` per the [Python tool's auth model](python#auth--credentials-as-env-vars).

## Related

- [Python](python) — the primary consumer; `kind: python` with a
  `script:` block uses this resolver
- [Container](container) — uses the resolver to fetch the
  `script.sh` body that gets mounted into the Job's ConfigMap
- [Catalog](catalog) — calls `validate_script_config` at register
  time
- [DSL Render](render) — the renderer the **content** flows
  through (after resolution); `resolve_script` only renders the
  source descriptor itself
- [GCS](gcs) / [HTTP](http) — adjacent tools whose auth shapes
  mirror what this resolver accepts
