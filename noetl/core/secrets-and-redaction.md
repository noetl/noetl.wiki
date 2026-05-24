# Secrets and Response Redaction

Runtime credentials enter NoETL through the keychain, the auth layer,
or explicit `kind: secrets` steps. Those values may be needed while a
worker renders a step or calls a tool, but HTTP responses must not
surface the resolved values back to clients.

**Source:** [`noetl/core/sanitize.py`](https://github.com/noetl/noetl/blob/main/noetl/core/sanitize.py),
[`noetl/server/api/execution/`](https://github.com/noetl/noetl/tree/main/noetl/server/api/execution),
[`noetl/server/api/vars/`](https://github.com/noetl/noetl/tree/main/noetl/server/api/vars),
[`noetl/server/api/result/`](https://github.com/noetl/noetl/tree/main/noetl/server/api/result),
[`noetl/server/api/temp/`](https://github.com/noetl/noetl/tree/main/noetl/server/api/temp).

## Runtime policy

- Store credential records in the [Credential API](credential), backed
  by the `noetl.keychain` table.
- Resolve credentials only when a tool or runtime helper needs them.
- Before a response crosses the HTTP boundary, run secret-bearing
  payload fields through `redact_keychain_values()`.
- Return the shared placeholder `[REDACTED]` instead of the original
  value.

This redaction is a response policy. It does not rewrite workflow state,
event rows, result payloads, or command data at rest. The larger storage
cleanup is separate work because today some workflow paths still depend
on stored resolved values during replay and status reconstruction.

## What the helper catches

`redact_keychain_values(data, additional_keys=None, secret_values=None)`
accepts any nested Python structure and returns a redacted copy. It does
not mutate the input.

The helper combines three checks:

| Check | Examples |
|---|---|
| Key-based | Field names containing `token`, `secret`, `api_key`, `password`, `authorization`, `keychain`, `credential`, or private-key terms. |
| Value-shape based | Bearer headers, basic auth headers, JWT-like strings, common provider-key prefixes, private-key headers, and URLs with credential-bearing query parameters. |
| Caller-supplied exact values | A caller can pass known secret values and the helper redacts exact or embedded matches. |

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

- [Credential API](credential) — keychain storage and credential CRUD.
- [Auth](auth) — playbook `auth:` resolution and tool credential maps.
- [Secrets](secrets) — explicit secret-manager step support.
- [Execution](execution) — execution detail, event, status, and analyze
  endpoints.
- [Ephemeral Blueprints](https://github.com/noetl/docs/blob/main/docs/architecture/ephemeral_blueprints.md)
  — architecture notes for transient execution blueprints.
- [AI execution model rule](https://github.com/noetl/ai-meta/blob/main/agents/rules/execution-model.md)
  — cross-agent guidance for credentials and runtime handling.
