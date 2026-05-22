# MCP Tool

`kind: mcp` — make a **Model Context Protocol** (MCP) JSON-RPC call
to an MCP server from a playbook step. Used to invoke tools exposed
by NoETL's own MCP catalog (e.g., the doctor / runtime-reaper MCP
surface) or any third-party MCP server.

**Source:** [`noetl/tools/mcp/`](https://github.com/noetl/noetl/tree/main/noetl/tools/mcp)
([`executor.py`](https://github.com/noetl/noetl/blob/main/noetl/tools/mcp/executor.py))

## YAML surface

```yaml
- name: detect_stuck
  kind: mcp
  server: kubernetes
  endpoint: "http://noetl-doctor.noetl.svc.cluster.local:8090/mcp"
  method: tools/call
  tool: detect_stuck_executions
  arguments:
    server_url: "{{ workload.noetl_server_url }}"
    older_than_minutes: 10
  timeout_seconds: 60
```

Common actions:

| `method` (or `action`) | Effect |
|---|---|
| `health` | GET `<endpoint>/healthz`. Liveness check. |
| `tools/list` | Initialize an MCP session, then list available tools. |
| `tools/call` | Initialize, then call one tool by name with `arguments`. |
| (anything else) | Raw JSON-RPC method with `params`. |

## Executor signature

```python
async def execute_mcp_task(
    task_config: dict[str, Any],
    context: dict[str, Any],
    jinja_env: Environment,
    task_with: dict[str, Any],
) -> dict[str, Any]: ...
```

Async. Uses `httpx.AsyncClient` per call with the resolved timeout.

## Configuration fields

All fields are Jinja-rendered against the context (step config and
`with:` merged). `with:` wins on key collision.

| Field | Default | Notes |
|---|---|---|
| `server` | `"kubernetes"` | Logical server name (for logging only). |
| `endpoint` | resolved from server | Full URL to the MCP `/mcp` endpoint. |
| `method` / `action` | `"tools/call"` | JSON-RPC method. |
| `timeout_seconds` | `60` (capped by `NOETL_WORKER_COMMAND_TIMEOUT_SECONDS`) | Per-call HTTP timeout. |
| `request_id` | `1` | Initial JSON-RPC id; increments for the actual call. |
| `protocol_version` | `"2025-03-26"` | MCP protocol version sent in `initialize`. |
| `client_name` | `"noetl-worker"` | Reported to the server on `initialize`. |
| `client_version` | `"0"` | Reported to the server on `initialize`. |
| `capabilities` | `{}` | Capabilities object sent on `initialize`. |
| `tool` / `tool_name` | — | Required for `method: tools/call`. |
| `arguments` / `args` | `{}` | Arguments dict (string is also accepted and JSON-parsed). |
| `params` | `{}` | Raw params for non-`tools/call` methods. |

## Session lifecycle

For everything except `health`:

1. **`initialize`** — POST a JSON-RPC `initialize` with
   `protocolVersion`, `capabilities`, and `clientInfo`. The server's
   response headers may carry `Mcp-Session-Id` — the executor
   captures it for the follow-up call. If the server doesn't return
   one, the executor logs a debug and continues as stateless
   JSON-RPC.
2. **Actual call** — POST the requested method (`tools/list`,
   `tools/call`, or raw method) with `Mcp-Session-Id` if it was
   set. The JSON-RPC `id` is `request_id + 1`.
3. **Envelope parsing** —
   [`_parse_mcp_envelope`](https://github.com/noetl/noetl/blob/main/noetl/tools/mcp/executor.py)
   parses the response, raises a `RuntimeError` on JSON-RPC `error`
   objects (preserving the error's message), returns the envelope
   on success.

The session ID isn't persisted across step boundaries — each step
is a fresh init + call. For stateful conversations, the MCP server
itself must hold state keyed off something the playbook passes in
(e.g., `execution_id` in arguments).

## Endpoint resolution

`_resolve_endpoint(config, context)` accepts:

- A full URL (`http://...` / `https://...`) — used as-is.
- A pre-configured server name (`kubernetes` / `doctor` / …) —
  resolved via the MCP catalog / env vars (deployment-dependent).

The trailing slash is stripped (`_trim_slash`) and the `/mcp` path
appended where appropriate. `_resolve_health_endpoint(endpoint)`
replaces the trailing `/mcp` (if any) with `/healthz`.

## Result shape

### `health`

```python
{
    "status": "ok",
    "server": "kubernetes",
    "endpoint": "http://...",
    "method": "health",
    "healthy": True,
    "text": "<healthz response body>",
}
```

### `tools/list`

```python
{
    "status": "ok",
    "server": "...",
    "method": "tools/list",
    "tools": [
        {"name": "detect_stuck_executions", "description": "..."},
        ...
    ],
    "raw": {<the full JSON-RPC envelope>},
}
```

### `tools/call`

```python
{
    "status": "ok",
    "server": "...",
    "method": "tools/call",
    "tool": "detect_stuck_executions",
    "result": {<tool-defined response>},
    "raw": {<the full JSON-RPC envelope>},
}
```

The tool-defined response under `result` is whatever the MCP tool
returned (varies by tool — NoETL's runtime-reaper tools return
counts and execution-id lists; other tools return whatever their
JSON Schema says).

## Error taxonomy

| Failure | `error` |
|---|---|
| Missing endpoint | `ValueError("MCP endpoint is required")`. |
| Missing `tool` for `tools/call` | `ValueError("mcp tool name is required for tools/call")`. |
| `arguments` not a dict / parseable JSON | `ValueError("mcp arguments must be an object")`. |
| HTTP non-2xx | `httpx.HTTPStatusError` bubbles up. |
| JSON-RPC error response | `RuntimeError(<server-provided message>)`. |
| Timeout | `httpx.TimeoutException`. |
| Unparseable envelope | `ValueError("Invalid MCP response for <context>: ...")`. |

All exceptions become `{"status": "error", "error": <str>}` at the
executor boundary.

## Configuration

| Env var | Default | Effect |
|---|---|---|
| `NOETL_MCP_REQUEST_TIMEOUT_SECONDS` | `60.0` | Default `timeout_seconds`. |
| `NOETL_WORKER_COMMAND_TIMEOUT_SECONDS` | `180.0` | Upper bound on `timeout_seconds` (so an MCP call can't exceed the worker's overall command budget). |

## NoETL's own MCP catalog

NoETL exposes runtime-management tools through its own MCP server
surface. The most useful ones live in the
[`noetl-doctor`](https://github.com/noetl/doctor) crate
(separate repo) — `detect_stuck_executions`,
`inspect_stale_commands`, `reachability_smoke`,
`trigger_command_reaper`, etc. The MCP tool here is the
playbook-side caller; the doctor is the server.

## Related

- [Tools](tools) — dispatch contract
- [Command Reaper](command_reaper) — typical target of MCP-driven
  monitoring (`trigger_command_reaper` MCP call)
- [HTTP](http) — alternative when the target is a plain REST API
  rather than an MCP server (no `initialize` ceremony, no envelope
  parsing)
- noetl-doctor (separate repo) — the canonical MCP server NoETL's
  ops playbooks call into
