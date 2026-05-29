# Secrets and Response Redaction

Runtime credentials enter NoETL through the keychain, the auth layer,
or explicit `kind: secrets` steps. Those values may be needed while a
worker renders a step or calls a tool, but HTTP responses must not
surface the resolved values back to clients.

**Source:** [`noetl/core/sanitize.py`](https://github.com/noetl/noetl/blob/main/noetl/core/sanitize.py),
[`noetl/core/credential_refs.py`](https://github.com/noetl/noetl/blob/main/noetl/core/credential_refs.py),
[`noetl/core/dsl/engine/executor/`](https://github.com/noetl/noetl/tree/main/noetl/core/dsl/engine/executor),
[`noetl/worker/nats_worker.py`](https://github.com/noetl/noetl/blob/main/noetl/worker/nats_worker.py),
[`noetl/worker/result_handler.py`](https://github.com/noetl/noetl/blob/main/noetl/worker/result_handler.py),
[`noetl/worker/transient.py`](https://github.com/noetl/noetl/blob/main/noetl/worker/transient.py),
[`noetl/core/storage/result_store.py`](https://github.com/noetl/noetl/blob/main/noetl/core/storage/result_store.py),
[`noetl/server/api/execution/`](https://github.com/noetl/noetl/tree/main/noetl/server/api/execution),
[`noetl/server/api/vars/`](https://github.com/noetl/noetl/tree/main/noetl/server/api/vars),
[`noetl/server/api/result/`](https://github.com/noetl/noetl/tree/main/noetl/server/api/result),
[`noetl/server/api/temp/`](https://github.com/noetl/noetl/tree/main/noetl/server/api/temp).

## Runtime policy

- Store credential records in the [Credential API](credential), backed
  by the `noetl.keychain` table.
- Store keychain references, not resolved values, in workflow state,
  command context, and lifecycle event snapshots.
- Resolve credentials at worker dispatch, just before a tool receives
  its in-memory task config.
- Before a response crosses the HTTP boundary, run secret-bearing
  payload fields through `redact_keychain_values()`.
- Before a producer writes result/temp/transient storage, run
  secret-bearing payload fields through `producer_scrub_payload()`.
- Return the shared placeholder `[REDACTED]` instead of the original
  value.

Response redaction remains a safety net for historical rows and
unexpected response payloads. New command/state writes should avoid
persisting resolved keychain values in the first place, and new
result/temp/transient writes should scrub credential-shaped payload
fields before storage.

## Storage-side keychain references

When a playbook declares a `keychain:` section, execution startup writes
the resolved credential material to `noetl.keychain` and keeps only a
manifest in workflow variables. The manifest contains entry names and
field hints, not values.

Server-side command rendering treats keychain expressions specially:

| Expression shape | Stored command/state value |
|---|---|
| Pure expression such as `{{ keychain.openai_token.api_key \| default('') }}` | `{"$noetl_ref": {"kind": "keychain", "name": "openai_token", "field": "api_key"}}` |
| Mixed expression such as `Bearer {{ keychain.openai_token.api_key }}` | Original template string, deferred to worker dispatch |

The `$noetl_ref` object is a storage reference. It is safe to persist
because it names the keychain entry and field but does not include the
resolved credential value.

At worker dispatch, `noetl/core/credential_refs.py` walks the in-memory
tool config and step input, resolves `$noetl_ref` objects and deferred
keychain templates through the keychain API, and then hands the resolved
structure to the tool. The worker strips any `keychain` namespace from a
tool result before result handling and event emission.

This patch covers the command/state path:

- `process_keychain_section()` returns a manifest to the lifecycle
  executor instead of returning resolved values.
- `ExecutionState.to_dict()` and render context creation remove
  resolved keychain namespaces and keep the manifest.
- Command creation encodes pure keychain expressions and defers mixed
  expressions.
- Worker dispatch resolves the references in memory.

## Producer-side result/temp scrub

`producer_scrub_payload(payload, context=None)` is the write-boundary
helper for result, temp, transient, and Arrow IPC producers. It removes
keychain namespaces, applies known keychain field hints from the
manifest, and composes with `redact_keychain_values()` for
credential-shaped headers and provider tokens.

The producer scrub covers these storage surfaces:

| Surface | Write-boundary behavior |
|---|---|
| Worker result handling | Scrubs the tool result before preview generation, `output_select` extraction, and result-store writes. The tool still receives resolved credentials in memory before this boundary. |
| Result/temp store writes | `TempStore.put()` scrubs JSON-like payloads and correlation metadata before serialization and preview creation. Direct `default_store.put(...)` callers use this shared path. |
| Transient variables | `TransientVars.set_cached()` and `set_multiple()` scrub `var_value` before API or database persistence. |
| `PUT /api/result/{execution_id}` | Scrubs caller-provided payloads and correlation metadata before result-store writes. The endpoint remains schema-free. |
| `PUT /api/temp/{execution_id}` | Scrubs caller-provided payloads and correlation metadata before temp-store writes. The endpoint remains schema-free. |
| Arrow IPC payloads | `TempStore.put_ipc_bytes()` decodes valid Arrow stream bytes to row dictionaries, scrubs the rows, then reserializes before durable storage or IPC-cache admission. |

The Arrow policy is producer-side scrub before serialization. If a
payload is not valid Arrow stream bytes, the storage layer preserves the
existing compatibility path and stores it unchanged; producers that
claim Arrow IPC should send valid bytes. Valid Arrow rows that contain
credential-shaped headers, cookies, provider keys, or known keychain
values are rewritten before any durable or same-node IPC copy is
created.

The `/api/result/*` and `/api/temp/*` write endpoints are
defense-in-depth gates for internal worker calls and diagnostic tools.
They do not require callers to declare a schema; they scrub the opaque
payload at the server write boundary.

## What the helper catches

`redact_keychain_values(data, additional_keys=None, secret_values=None)`
accepts any nested Python structure and returns a redacted copy. It does
not mutate the input. `sanitize_sensitive_data(data, additional_keys=None)`
is the write-side sibling used by the broker's event-insert path; it
follows the same two-tier matching rule.

Both helpers split key matching into two tiers, then combine the result
with value-shape and caller-supplied exact-value checks:

| Tier | Trigger | Behavior |
|---|---|---|
| **Caller-supplied** | Key (case- and hyphen-normalized) appears in `additional_keys` passed by the caller. Producer-scrub populates this with `HEADER_CREDENTIAL_KEYS` (`authorization`, `cookie`, `x_api_key`, …) and keychain manifest namespace names. | **Blind redact** the value regardless of shape. HTTP header conventions and explicit keychain namespaces always carry credentials. |
| **Partial-match-only** | Key partial-matches `SENSITIVE_KEYS` / `RESPONSE_SENSITIVE_KEYS` (e.g. `db_credential` contains `credential`, postgres `auth` exact-matches `auth`, `oauth_token` contains `token`) but the caller did NOT name it. | **Combined key+value check** — see below. |

Value rules under the partial-match tier:

- **String value** → redact only when it matches a wire-shape secret
  pattern (`SECRET_VALUE_PATTERNS`: Bearer / Basic / JWT /
  `sk-` / `sk-ant-` / `AIza` / `ya29` / `gh[pousr]_` / `github_pat_` /
  `xox[baprs]-` / PEM headers / URLs with credential-bearing query
  parameters) OR matches a caller-supplied exact `secret_values`
  entry. Short identifier-shaped strings pass through.
- **Nested dict / list / tuple** → blanket redact. Recursion would
  re-encounter the same partial-match trap on every nested level.
- **Other scalars** (`int`, `bool`, `None`) → pass through.

### Credential alias passthrough

The partial-match tier is deliberately conservative because NoETL
workflows use short identifier-shaped strings as **aliases** that the
keychain resolves to actual secrets at tool-execution time. A typical
playbook shape:

```yaml
workload:
  db_credential: pg_auth          # alias name, not a credential value
workflow:
  - step: write_user
    tool:
      kind: postgres
      auth: "{{ db_credential }}" # renders to ``auth: "pg_auth"``
```

If the response sanitizer blindly redacted every value under a
partial-matching sensitive key, both `workload.db_credential` and the
rendered `auth` field would become `[REDACTED]`. The worker would then
fetch `GET /api/credentials/[REDACTED]?include_data=true`, the lookup
would 404, the postgres step would run with no DSN, and any playbook
that routes a credential by alias would silently fail. The two-tier
match preserves alias strings while still redacting any value that
looks like a real secret.

Operators who need to force-redact a specific value can pass it through
`secret_values` (exact-match against the caller-supplied set). HTTP
header keys are already covered by the caller-supplied tier via
producer-scrub's `HEADER_CREDENTIAL_KEYS` set.

The helper is idempotent: running it on an already redacted response
leaves the response unchanged.

## HTTP surfaces

The response sanitizer is applied at endpoints that surface execution
state, event payloads, variables, or resolved result data:

| Endpoint family | Redacted fields |
|---|---|
| `GET /api/executions/{id}/status` | `variables` |
| `GET /api/executions/{id}` | included events, result, error |
| `GET /api/executions/{id}/events` | event `context`, `result`, `error`, and nested payloads |
| `GET /api/vars/{id}` and `GET /api/vars/{id}/{var_name}` | variable values |
| `GET /api/result/*` | resolved result payloads, previews, extracted data, correlation metadata |
| `GET /api/temp/*` | resolved temp payloads, previews, correlation metadata |
| `GET /api/replay/state` | replayed state output |
| `GET /api/aggregate/loop/results` | aggregated loop result body |
| `POST /api/context/render` | rendered context output |
| `GET /api/event*` and `GET /api/commands/{event_id}` | read-only event and command debug responses |
| `GET /api/events/batch/{request_id}/status` and stream | batch request status body |

Worker claim and execution paths still receive the runtime data they
need. The redaction happens only on read responses intended for
operators, UIs, CLIs, and diagnostic tooling.

## Historical note: PR #617 / PR #618

The two-tier match was added in May 2026 after a production failure on
the `noetl-demo-19700101` GKE cluster. The auth0 login flow used
`auth: "{{ db_credential }}"` to route a postgres credential by alias;
both `_sanitize_recursive` (write side) and `_redact_response_recursive`
(read side) were blindly redacting alias values purely because the key
name partial-matched `credential`/`auth`. The worker then looked up
`/api/credentials/[REDACTED]` and got a 404, the postgres step ran
with no DSN, `create_user_session` returned no rows, and the gateway
returned `401 Failed to create session: Database error`.

PR #617 patched the write-side `_sanitize_recursive`. PR #618 patched
the read-side `_redact_response_recursive` after Phase D retesting
showed the bug also lived in the response path (the worker fetches
externalized `render_context` via `/api/temp/{execution_id}/{name}`,
which runs the response redactor).

The leak surface for resolved secret values is unchanged. The producer
scrub layer (`producer_scrub_payload` — keychain-manifest-aware) is the
primary defence for secret leaves; `_is_response_secret_value` patterns
catch wire-shape secrets regardless of key name; caller-supplied
`secret_values` and `additional_keys` cover the explicit-flag cases.
The relaxation only un-redacts short identifier-shaped strings under
partial-match keys — the alias names the keychain pattern needs.

## Operator checklist

When an execution uses keychain references or user bearer tokens:

1. `noetl status --json <execution-id>` may still show the variable
   names that were present.
2. Secret-bearing values appear as `[REDACTED]`.
3. Non-sensitive context, IDs, paths, counts, and business payloads stay
   visible so operators can debug the execution.
4. If a provider payload includes signed URLs or token-bearing query
   parameters, those URL values are also replaced with `[REDACTED]`.
5. Treat any unmasked token-shaped value in a response as a security
   bug and file it against `noetl/core/sanitize.py` plus the endpoint
   that returned it.

Safe response shape example:

```json
{
  "execution_id": "634023187587531501",
  "variables": {
    "keychain": "[REDACTED]",
    "openai_token": "[REDACTED]",
    "anthropic_token": "[REDACTED]",
    "safe_region": "us-central1"
  }
}
```

## Related

- [Credential Resolution Flow](credential-resolution-flow) — end-to-end
  mechanics of how a credential reference travels from a playbook's
  `keychain:` block to the worker's tool execution, including the
  `$noetl_ref` placeholder shape that survives this page's scrub.
- [Credential API](credential) — keychain storage and credential CRUD.
- [Auth](auth) — playbook `auth:` resolution and tool credential maps.
- [Secrets](secrets) — explicit secret-manager step support.
- [Execution](execution) — execution detail, event, status, and analyze
  endpoints.
- [Ephemeral Blueprints](https://github.com/noetl/docs/blob/main/docs/architecture/ephemeral_blueprints.md)
  — architecture notes for transient execution blueprints.
- [AI execution model rule](https://github.com/noetl/ai-meta/blob/main/agents/rules/execution-model.md)
  — cross-agent guidance for credentials and runtime handling.
