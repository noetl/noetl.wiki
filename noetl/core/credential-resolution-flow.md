# Credential Resolution Flow

End-to-end mechanics of how a credential reference travels from a
playbook's `keychain:` block to the place where a worker tool actually
uses the resolved value.

This page is the **flow / mechanics** view. For the storage-and-
boundary policy view, see [Secrets and Response Redaction](secrets-and-redaction).
For the explicit `kind: secrets` step variant, see [Secrets](secrets).
For the `auth:` layer that consumes these resolved values, see
[Auth](auth).

**Source:**
[`noetl/core/credential_refs.py`](https://github.com/noetl/noetl/blob/main/noetl/core/credential_refs.py),
[`noetl/core/sanitize.py`](https://github.com/noetl/noetl/blob/main/noetl/core/sanitize.py),
[`noetl/server/keychain_processor.py`](https://github.com/noetl/noetl/blob/main/noetl/server/keychain_processor.py),
[`noetl/server/api/keychain/service.py`](https://github.com/noetl/noetl/blob/main/noetl/server/api/keychain/service.py),
[`noetl/worker/keychain_resolver.py`](https://github.com/noetl/noetl/blob/main/noetl/worker/keychain_resolver.py),
[`noetl/worker/nats_worker.py`](https://github.com/noetl/noetl/blob/main/noetl/worker/nats_worker.py).

## Why the flow exists

Three constraints shape every credential touch in NoETL:

1. **Producer-side scrub.** No resolved secret value may be written
   to NATS KV, the event log, the result store, or any HTTP response
   surface. Workers send command results through
   `producer_scrub_payload` before storage.
2. **Worker-side resolution.** The Python tool that calls the
   third-party API needs the actual secret value at exec time. The
   resolved value lives only in memory inside the worker process for
   the duration of that tool execution.
3. **Single source of truth.** The encrypted secret lives in the
   `noetl.credential` table. The `noetl.keychain` table is a
   per-catalog short-TTL cache; the credential row is the durable
   record.

The flow below threads the placeholder shape `$noetl_ref` through
producer scrub + serialization + dispatch + worker scan so that the
worker, and only the worker, sees the resolved value.

## Playbook surface

A playbook declares a keychain block at the top, listing credential
entries the workflow needs:

```yaml
keychain:
  - name: duffel_token
    kind: credential_ref
  - name: amadeus_token
    kind: oauth2
    scope: global
    auto_renew: true
    endpoint: https://test.api.amadeus.com/v1/security/oauth2/token
    method: POST
    headers:
      Content-Type: application/x-www-form-urlencoded
    data:
      grant_type: client_credentials
      client_id: "{{ keychain.amadeus_credentials.client_id }}"
      client_secret: "{{ keychain.amadeus_credentials.client_secret }}"
```

Each entry **must carry a `kind`** (or the legacy `type` synonym).
Bare `- name: duffel_token` without `kind` is logged as
`KEYCHAIN_PROCESSOR: Skipping invalid entry` and silently dropped —
this was the root cause of one production Duffel failure (see
[noetl/ai-meta#21](https://github.com/noetl/ai-meta/issues/21) /
[noetl/ai-meta#24](https://github.com/noetl/ai-meta/issues/24)).

### Supported kinds

| `kind` | Resolver | Behavior |
|---|---|---|
| `credential_ref` (alias `credential`) | [`_process_credential_ref`](https://github.com/noetl/noetl/blob/main/noetl/server/keychain_processor.py#L542) | Looks up a credential by name from `noetl.credential` via `GET /api/credentials/{name}?include_data=true`. Returns the credential's `data` field verbatim. The most common kind for static-token credentials (Duffel, OpenAI, Anthropic, …). |
| `secret_manager` | [`_process_secret_manager`](https://github.com/noetl/noetl/blob/main/noetl/server/keychain_processor.py#L135) | Fetches a secret from a cloud secret manager (GCP / AWS / Azure) by path. Returns the decrypted secret payload. Use when the upstream lives in a managed-secret-store rather than the noetl-credential table. |
| `oauth2` | [`_process_oauth2`](https://github.com/noetl/noetl/blob/main/noetl/server/keychain_processor.py#L227) | Makes an OAuth2 client-credentials POST against an `endpoint` and stores the returned `{access_token, expires_in, …}` shape. Combined with `auto_renew: true` the server refreshes the token in place when it expires. |
| `google_id_token` | (`_process_google_id_token`) | Mints a Google ID token for the given audience using the worker's application-default credentials. |
| `bearer` | (`_process_bearer`) | Stores a static bearer-token shape provided inline. |
| `static` | (`_process_static`) | Stores arbitrary static key-value data. |
| `google_oauth` / `google_service_account` / `gcp` | Reuses `_process_credential_ref` + then mints an access (or ID) token from the resolved service-account JSON. The Google variant has `target_audience` handling. |

The dispatch lives at lines 95–109 of [`keychain_processor.py`](https://github.com/noetl/noetl/blob/main/noetl/server/keychain_processor.py).

## Stage 1 — server side: `process_keychain_section`

[`process_keychain_section`](https://github.com/noetl/noetl/blob/main/noetl/server/keychain_processor.py#L37)
runs at execution start (in `core/dsl/engine/executor/lifecycle.py`).
For each entry:

1. Dispatches to the kind-specific resolver function (see table above).
2. On success, calls
   [`_store_keychain_entry`](https://github.com/noetl/noetl/blob/main/noetl/server/keychain_processor.py#L598)
   which POSTs to `POST /api/keychain/{catalog_id}/{name}` to encrypt
   and cache the resolved value in the `noetl.keychain` table.
3. Builds the **manifest** via
   [`build_keychain_manifest`](https://github.com/noetl/noetl/blob/main/noetl/core/credential_refs.py#L55).
   The manifest is metadata only — name + kind + field hints — and
   gets attached to the execution's render context under the key
   `_keychain_manifest`
   ([`KEYCHAIN_MANIFEST_KEY`](https://github.com/noetl/noetl/blob/main/noetl/core/credential_refs.py#L14)).

The cache row's `cache_key` shape is
**`{name}:{catalog_id}:{scope}`**. Each playbook catalog version gets
its own cache rows; cache hits never cross between catalog versions.
Default TTL is 24h for `global` scope, 1h for `local` scope.

The resolved values are **NOT** written into `noetl.workflow_state` or
the event log. They live only in encrypted form in `noetl.keychain`,
plus in the worker's process memory at tool-execution time.

## Stage 2 — server side: render with placeholders

When the server builds a command for a tool step, it runs
[`render_preserving_keychain_refs`](https://github.com/noetl/noetl/blob/main/noetl/core/credential_refs.py#L132)
over the `tool_config` and merged `step_args`:

```python
rendered = render_preserving_keychain_refs(
    self.jinja_env, tool_config, context, recursive_render
)
```

For every string value the function:

1. Checks
   [`parse_pure_keychain_expression`](https://github.com/noetl/noetl/blob/main/noetl/core/credential_refs.py#L88):
   does the string match the *pure* shape `{{ keychain.X.field }}`
   (optionally with bracket syntax `keychain["X"]["field"]`)?
   - **Yes** → return the `$noetl_ref` placeholder dict:
     ```json
     {"$noetl_ref": {"kind": "keychain", "name": "X", "field": "field"}}
     ```
   - **No** → fall through.
2. Checks `is_mixed_keychain_expression`: does the string mix keychain
   references with other text (e.g. `"Bearer {{ keychain.X.token }}"`)?
   - **Yes** → leave as-is; the resolved render happens worker-side
     after the resolver populates context. The mixed-expression case
     is rarer than the pure case.
3. Otherwise → render as a normal Jinja template against the context.

The output is a tree where every pure keychain template has been
collapsed to a placeholder dict. Crucially, the encoded placeholder
carries the credential's **name + field**, not its value. It's safe
to store, scrub, and serialize.

After rendering the server calls
[`strip_keychain_namespaces`](https://github.com/noetl/noetl/blob/main/noetl/core/credential_refs.py#L170)
on the context that goes into the command's `render_context`. This
prevents the resolved values that were briefly in context during
rendering from being written to the result store.

## Stage 3 — producer scrub (the place that broke)

When the server (or worker, in the result-write path) writes a
rendered tool_config or a result payload to the result store, it
runs the payload through
[`producer_scrub_payload`](https://github.com/noetl/noetl/blob/main/noetl/core/credential_refs.py#L283)
→
[`redact_keychain_values`](https://github.com/noetl/noetl/blob/main/noetl/core/sanitize.py#L243)
→
[`_redact_response_recursive`](https://github.com/noetl/noetl/blob/main/noetl/core/sanitize.py#L375).

The scrubber walks the tree. For each `(key, value)` pair it picks
one of three branches:

| Branch | Trigger | Behavior |
|---|---|---|
| **Blind redact** | `key` is in the caller-supplied `additional_keys` (header names like `Authorization` / `cookie`, plus every keychain-name in the manifest). | Replace value with `[REDACTED]` — **unless** the value is a `$noetl_ref` keychain placeholder, in which case pass through. |
| **Partial-match sensitive** | Key partial-matches a sensitive-key list (`token`, `secret`, `auth`, …) but is not in `additional_keys`. | Conservative: strings only redact when they match a [secret-shape pattern](https://github.com/noetl/noetl/blob/main/noetl/core/sanitize.py#L108) or a caller-supplied secret value; nested dicts / lists / tuples redact wholesale — **unless** the dict is a `$noetl_ref` placeholder, which passes through; other scalars pass through. |
| **Recurse** | Neither blind nor partial. | Walk into nested structures. |

The two `unless`-the-value-is-a-`$noetl_ref` carve-outs are the
[`_is_noetl_keychain_placeholder`](https://github.com/noetl/noetl/blob/main/noetl/core/sanitize.py#L349)
check. Without them, the placeholder a Stage 2 render produced gets
silently replaced with `"[REDACTED]"` and the worker receives a
string sentinel where it expected the placeholder dict.

For string values the scrubber also calls
[`_is_response_secret_value`](https://github.com/noetl/noetl/blob/main/noetl/core/sanitize.py#L310).
That function applies URL-credential + structural-secret patterns —
but bypasses them when the string
[`_looks_like_template_or_code`](https://github.com/noetl/noetl/blob/main/noetl/core/sanitize.py#L260):
contains Jinja markers, f-string substitution markers (`={`), or
code keywords (`def`, `import`, `return`, `class`, `async def`).
Without this carve-out, python-tool `code` blocks that contain
URL-builder f-strings like `f"...?key={urllib.parse.quote(key)}"`
get replaced with `"[REDACTED]"` wholesale, producing
`NameError: name 'REDACTED' is not defined` at exec time. See the
diagnostic write-up at
[noetl/ai-meta#20](https://github.com/noetl/ai-meta/issues/20).

| Carve-out | Added in | Diagnostic |
|---|---|---|
| `_is_noetl_keychain_placeholder` | [noetl/noetl#625](https://github.com/noetl/noetl/pull/625) | [noetl/ai-meta#24](https://github.com/noetl/ai-meta/issues/24) — Duffel `access_token_not_found` 401 |
| `_looks_like_template_or_code` | [noetl/noetl#628](https://github.com/noetl/noetl/pull/628) | [noetl/ai-meta#20](https://github.com/noetl/ai-meta/issues/20) — google-places `NameError: name 'REDACTED' is not defined` |

## Stage 4 — worker side: scan for placeholders

The worker pulls the command, fetches the offloaded `tool_config`
from NATS KV (server may externalize large rendered configs as
`{"kind": "result_ref", "ref": "noetl://..."}`), and assembles
`task_config_combined = {**config, **args}`.

Before tool execution
[`populate_keychain_context`](https://github.com/noetl/noetl/blob/main/noetl/worker/keychain_resolver.py#L390)
scans `task_config_combined` for keychain references via two helpers:

- [`has_keychain_ref`](https://github.com/noetl/noetl/blob/main/noetl/worker/keychain_resolver.py#L405)
  — fast early-exit short-circuit. Returns `True` if any string
  contains `keychain.` OR any dict carries `{"$noetl_ref":
  {"kind": "keychain", ...}}` at the top.
- [`extract_keychain_references_from_dict`](https://github.com/noetl/noetl/blob/main/noetl/worker/keychain_resolver.py#L183)
  — full scan returning the set of keychain names to resolve. Detects
  both Jinja-template strings (via regex) and `$noetl_ref` placeholder
  dicts (by shape).

Both helpers got the `$noetl_ref`-dict branch from
[noetl/noetl#624](https://github.com/noetl/noetl/pull/624). Before
that PR the scanner only recognised the Jinja-string shape, so post-
Stage-2 placeholders short-circuited out of resolution entirely.

If `has_keychain_ref` returns `True`, the worker calls
[`resolve_keychain_entries`](https://github.com/noetl/noetl/blob/main/noetl/worker/keychain_resolver.py#L219)
which issues `GET /api/keychain/{catalog_id}/{name}?scope_type=global`
for each referenced name. The endpoint reads the
`noetl.keychain` cache, decrypts, returns the `token_data` payload,
and increments `access_count` on the row. The worker installs the
resolved values under `context["keychain"]`.

## Stage 5 — worker side: render + inject

With `context["keychain"]` populated, the worker calls
`resolve_credential_references` over the combined payload. That
function walks the tree and for every `$noetl_ref` keychain
placeholder dereferences against `context["keychain"][name][field]`.
The output is a fully resolved `config` + `args` ready for the tool.

For the **python tool** specifically,
[`tools/python/executor.py`](https://github.com/noetl/noetl/blob/main/noetl/tools/python/executor.py)
takes each `(name, value)` from `args` and:

- if `value` is a dict / list, injects directly as a Python local
- if `value` is a string with a pure `{{ var }}` reference, looks up
  `var` in context
- otherwise renders as a Jinja template

The final python `exec()` runs with the credential variable
populated as a local. `f"Bearer {duffel_token}"` works because
`duffel_token` is the real string.

## Stage 6 — result write

The python tool's result goes back through the result_handler →
result_store. Before the payload lands in NATS KV the result_store
runs `producer_scrub_payload` again — same scrubber rules as Stage 3,
so any resolved values that leaked into the tool's output get
redacted before storage. The placeholder preservation carve-out
applies symmetrically: a result payload that still carries a
`$noetl_ref` (e.g. echoed from input) passes through unchanged.

## The `$noetl_ref` shape

Defined at
[`credential_refs.py:12-45`](https://github.com/noetl/noetl/blob/main/noetl/core/credential_refs.py#L12):

```python
NOETL_REF_KEY = "$noetl_ref"
KEYCHAIN_REF_KIND = "keychain"

def keychain_ref(name: str, field: Optional[str] = None) -> dict[str, Any]:
    return {
        NOETL_REF_KEY: {
            "kind": KEYCHAIN_REF_KIND,
            "name": name,
            "field": field,
        }
    }
```

So a pure `{{ keychain.duffel_token.token }}` Jinja template encodes
to:

```json
{
  "$noetl_ref": {
    "kind": "keychain",
    "name": "duffel_token",
    "field": "token"
  }
}
```

The `kind` is what differentiates it from any other `$noetl_ref`
shape NoETL may introduce later (e.g. payload refs already use
`kind: "result_ref"` / `kind: "temp_ref"` with a separate `ref:` URL).
The scrubber preservation rules check `kind == "keychain"`
specifically — other ref kinds get the default treatment.

## Operator diagnostics

### Symptom → root cause table

| Symptom | Likely cause | Fix |
|---|---|---|
| `KEYCHAIN_PROCESSOR: Skipping invalid entry: {'name': 'X'}` in server logs | Playbook keychain entry missing `kind`. | Add `kind: credential_ref` (or another supported kind). |
| Worker dispatches but third-party API returns 401 / `access_token_not_found` with no `KEYCHAIN: Found N references` INFO line in worker logs. | The placeholder was scrubbed before reaching the worker. Pre-noetl/noetl#625, the scrubber blind-redacted `$noetl_ref` dicts under sensitive keys. | Confirm the deployed noetl image is post-#625 (`_is_noetl_keychain_placeholder` present in `sanitize.py`). |
| Tool fails with `NameError: name 'REDACTED' is not defined`. | The python `code` block contained a URL with `?key=…` and the scrubber treated the whole code string as a secret. | Confirm the deployed noetl image is post-noetl/noetl#628 (`_looks_like_template_or_code` present in `sanitize.py`). |
| `noetl.keychain.access_count` for the cache row stays at 0 after worker dispatch. | Worker `populate_keychain_context` early-exited because the placeholder shape wasn't recognised. | Confirm the deployed noetl image is post-noetl/noetl#624 (`$noetl_ref` detection in `keychain_resolver.py`). |
| Worker logs say `Cache miss for key: X:CATALOG_ID:global`. | Catalog version changed; the cache is per-catalog. | Either re-register the playbook so the server warms the new cache row (`process_keychain_section` runs at execution start), or wait for the next execution to populate it. |

### Useful queries

Cache row state for a single credential, latest first:

```sql
SELECT cache_key, scope_type, access_count, accessed_at, expires_at
FROM noetl.keychain
WHERE keychain_name = 'duffel_token'
ORDER BY accessed_at DESC
LIMIT 5;
```

(Run via `noetl --context gke-prod query "..."` or
`POST /noetl/postgres/execute` through the gateway.)

Worker-pod presence-check for the resolver fix (post-#624):

```bash
kubectl exec $POD -c worker -- grep -A4 'noetl_ref' /opt/noetl/noetl/worker/keychain_resolver.py
```

Worker-pod presence-check for the scrub preservation (post-#625 + #628):

```bash
kubectl exec $POD -c worker -- grep -E 'def _is_noetl_keychain_placeholder|def _looks_like_template_or_code' /opt/noetl/noetl/core/sanitize.py
```

## Related

- [Secrets and Response Redaction](secrets-and-redaction) — the
  policy view: what scrub rules apply at which boundaries.
- [Secrets](secrets) — the explicit `kind: secrets` step variant
  for pulling a single named secret directly into a step's result.
- [Auth](auth) — the layer that consumes resolved credentials
  to authenticate downstream tool calls.
- [Credential API](credential) — `noetl.credential` table and the
  `/api/credentials/{name}` endpoint that `_process_credential_ref`
  calls.
- [Python tool](python) — how the worker injects resolved values
  as Python locals for `code` blocks.
- [Worker](worker) — the dispatch lifecycle in which Stages 4–6
  run.
