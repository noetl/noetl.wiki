# Catalog API

The **catalog** is NoETL's versioned registry of declarative resources —
playbooks, agents, MCP servers, memories, credentials. Anything that
can be referenced by `path` and `version` from a playbook lives here.

**Source:** [`noetl/server/api/catalog/`](https://github.com/noetl/noetl/tree/main/noetl/server/api/catalog)
([endpoint.py](https://github.com/noetl/noetl/blob/main/noetl/server/api/catalog/endpoint.py),
[service.py](https://github.com/noetl/noetl/blob/main/noetl/server/api/catalog/service.py),
[schema.py](https://github.com/noetl/noetl/blob/main/noetl/server/api/catalog/schema.py))

## Endpoints

All catalog endpoints are POST (request bodies are non-trivial enough
that GET query strings get awkward fast).

| Path | Body | Purpose |
|---|---|---|
| `POST /catalog/register` | `CatalogRegisterRequest` | Register a new resource version. |
| `POST /catalog/list` | `CatalogEntriesRequest` | List entries with filtering. |
| `POST /catalog/agents/list` | `CatalogAgentsRequest` | List only entries with `metadata.agent=true`. |
| `POST /catalog/resource` | `CatalogEntryRequest` | Look up a single entry by `catalog_id` or `path`+`version`. |
| `POST /catalog/playbooks/explain/ai` | `ExplainPlaybookWithAIRequest` | Run an AI playbook to produce a human-readable explanation of a target playbook. |
| `POST /catalog/playbooks/generate/ai` | `GeneratePlaybookWithAIRequest` | Run an AI playbook to generate a draft playbook from a natural-language prompt. |

## Identity

Every catalog entry is identified by either:

1. **`catalog_id`** — opaque snowflake ID, highest-priority lookup
   strategy. Stable across renames.
2. **`path` + `version`** — human-readable path (`tests/fixtures/playbooks/hello_world`)
   plus an integer version (or `"latest"`).

Lookup endpoints accept either form; `CatalogEntryRequest` enforces
that at least one identifier is provided.

## `CatalogEntry`

```python
class CatalogEntry(AppBaseModel):
    catalog_id: str                            # snowflake, string-encoded
    path: str
    version: int
    kind: str                                  # "Playbook" | "Agent" | "MCP" | "Memory" | "Credential" | ...
    content: Optional[str] = None              # raw YAML text
    layout: Optional[dict[str, Any]] = None    # parsed top-level fields
    payload: Optional[dict[str, Any]] = None   # parsed full body
    meta: Optional[dict[str, Any]] = None      # tags, agent flag, capabilities, etc.
    created_at: Optional[datetime] = None
```

Field validators coerce `catalog_id` and `path` to strings on input,
parse `version` to `int`, and strip whitespace from `path`. The
underlying table also stores `layout` (top-level structural projection
of the YAML) and `payload` (the full parsed object).

## Resource types

`resource_type` is normalized (lowercase) by the service layer; the
legacy `"Playbook"` is still accepted at registration time:

| Type | Convention | Notes |
|---|---|---|
| `playbook` | YAML workflow definition | The dominant kind. |
| `agent` | Playbook with `metadata.agent=true` | Filterable via `/catalog/agents/list`. Carries `metadata.capabilities[]` for capability-based discovery. |
| `mcp` | MCP server descriptor | Used by NoETL's MCP catalog. |
| `memory` | Memory bank descriptor | Long-term agent memory. |
| `credential` | Credential descriptor | Keyed in the keychain (the secrets layer lives elsewhere; this is just the metadata pointer). |

## Listing and filtering

### `CatalogEntriesRequest`

```python
class CatalogEntriesRequest(AppBaseModel):
    resource_type: Optional[str] = None     # filter by kind
    path: Optional[str] = None              # exact path, all versions
    agent_only: bool = False                # only entries with metadata.agent=true
    capability: Optional[str] = None        # single agent capability
    capabilities: Optional[list[str]] = None  # any-of match
```

When `capability` or `capabilities` is set, `agent_only` is forced to
`True` (capability filters only make sense for agents). Capabilities
are deduplicated while preserving order. The endpoint returns all
versions for matching `path`s.

### `CatalogAgentsRequest`

Agent-specific variant; same shape minus `resource_type` (always
implicitly `agent`) and `agent_only` (always implicitly `true`).

## Registration

### `CatalogRegisterRequest`

```python
class CatalogRegisterRequest(AppBaseModel):
    content: str            # YAML body (accepts base64 or plain text)
    resource_type: str = "Playbook"
```

`content` is auto-decoded from base64 if it parses as such — useful
for CLI flows that don't want to escape YAML newlines. Raw YAML is
also accepted.

### Response

```python
class CatalogRegisterResponse(AppBaseModel):
    status: str             # "success" on the happy path
    message: str
    path: str
    version: int            # auto-incremented per-path
    catalog_id: str
    kind: str
```

Versioning is per-path: registering a new revision of an existing path
mints `version = current_max + 1`. The previous version stays in the
catalog and can still be looked up explicitly.

## AI-assisted playbook flows

Two endpoints run other playbooks against the target catalog entry and
return their structured output. These are runtime API conveniences,
not core catalog operations — the actual AI work happens inside the
referenced explainer / generator playbook.

### `POST /catalog/playbooks/explain/ai`

Spins up the explainer playbook (default `ops/playbook_ai_explain`)
against a target playbook lookup, then waits up to `timeout_seconds`
for completion (polling `poll_interval_ms`). Returns the parsed AI
report alongside the raw AI output.

| Field | Default | Notes |
|---|---|---|
| `explanation_playbook_path` | `ops/playbook_ai_explain` | Override to use a custom explainer. |
| `model` | `gpt-4o-mini` | OpenAI model passed into the playbook. |
| `gcp_auth_credential` / `openai_secret_path` | unset | Override workload credentials in the playbook. |
| `timeout_seconds` | `180` (range 30–1200) | Total wait. |
| `poll_interval_ms` | `1500` (range 200–10000) | Polling interval. |

### `POST /catalog/playbooks/generate/ai`

Same pattern, with `prompt` (natural-language request) instead of a
catalog target. The generator playbook (`ops/playbook_ai_generate`)
returns a draft YAML; the response surfaces it as
`generated_playbook` alongside the AI report.

## Service layer

[`CatalogService`](https://github.com/noetl/noetl/blob/main/noetl/server/api/catalog/service.py)
owns DB access and YAML parsing. Lookup paths:

1. By `catalog_id` — single-row PK lookup.
2. By `path` + version (`"latest"` or integer) — `SELECT … FROM
   noetl.catalog WHERE path=? ORDER BY version DESC LIMIT 1`
   (when latest), else exact match.

Registration parses the YAML once, extracts `layout` (top-level keys
projected for fast filter queries), `payload` (full parsed body), and
`meta` (tags + the boolean `agent` flag + `capabilities` list); the
row goes to `noetl.catalog` with all five fields. Agent capability
filter queries hit `meta->>'agent'` and `meta->'capabilities'` indexed
JSONB.

## Operations

### Register from the CLI

```bash
noetl catalog register --file my_playbook.yaml
# or
curl -X POST -H 'Content-Type: application/json' \
     -d '{"content": "<base64 YAML>", "resource_type": "playbook"}' \
     http://localhost:8082/catalog/register
```

### List all agents with capability "code-review"

```bash
curl -X POST -H 'Content-Type: application/json' \
     -d '{"capability": "code-review"}' \
     http://localhost:8082/catalog/agents/list
```

### Resolve "tests/fixtures/playbooks/hello_world" at latest

```bash
curl -X POST -H 'Content-Type: application/json' \
     -d '{"path": "tests/fixtures/playbooks/hello_world", "version": "latest"}' \
     http://localhost:8082/catalog/resource
```

## Related

- [Execution](execution) — every execution carries a `catalog_id`
  pointing back to the playbook it ran
- [Event Store](event_store) — `playbook.registered` events emitted on
  successful registration
- Spec: [noetl_distributed_runtime_spec.md](https://github.com/noetl/docs/blob/main/docs/features/noetl_distributed_runtime_spec.md)
  — playbooks are the unit the runtime executes
