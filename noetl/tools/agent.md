# Agent Tool

`kind: agent` — **bridge** for orchestrating external agent
frameworks (Google ADK, LangChain, custom callables) from NoETL
steps. Thin compatibility layer: takes a Python entrypoint, calls
it, returns its output. Lets a NoETL playbook drive a
multi-step LLM agent without re-implementing the framework's
runtime.

**Source:** [`noetl/tools/agent/`](https://github.com/noetl/noetl/tree/main/noetl/tools/agent)
([`executor.py`](https://github.com/noetl/noetl/blob/main/noetl/tools/agent/executor.py))

## YAML surface

```yaml
- name: triage_with_agent
  kind: agent
  framework: adk                      # adk | langchain | custom
  entrypoint: "my_agents.triage:build_agent"
  entrypoint_mode: factory            # factory | callable
  entrypoint_args:                    # kwargs to the factory
    model: "gpt-4o-mini"
    tools: ["lookup", "summarize"]
  invoke_method: "run_async"          # optional override
  payload:                            # input to the agent invocation
    issue:
      title: "{{ workload.issue_title }}"
      body: "{{ workload.issue_body }}"
  invoke_kwargs:                      # extra kwargs to the invocation
    max_iterations: 8
  on_failure:
    troubleshoot: false               # disable auto-troubleshoot
```

## Executor signature

```python
def execute_agent_task(
    task_config: dict[str, Any],
    context: dict[str, Any],
    jinja_env: Environment,
    task_with: dict[str, Any],
    log_event_callback: Optional[Callable] = None,
) -> dict[str, Any]: ...
```

Synchronous. The executor itself calls async agents via
`asyncio.run` internally where needed.

## Entrypoint resolution

`entrypoint:` is the canonical `module.path:attribute` string —
the same notation Python entry-point specs use.

```yaml
entrypoint: "noetl_extensions.agents.code_review:build_reviewer_agent"
```

[`_parse_entrypoint`](https://github.com/noetl/noetl/blob/main/noetl/tools/agent/executor.py)
splits on `:`, validates both halves are non-empty, then
`importlib.import_module(module_name)` + `getattr(module, attr)`.
Either half empty / missing → `ValueError` with a guidance message
at task-config validation time.

### `entrypoint_mode`

| Mode | Behavior |
|---|---|
| `factory` (default) | The resolved attribute is a callable that **builds** the agent. Called with `entrypoint_args` as kwargs; the returned object is the agent. |
| `callable` | The resolved attribute **is** the agent (or any callable). `entrypoint_args` are ignored. |

```python
# factory mode — the function builds the agent
def build_reviewer_agent(model: str, tools: list[str]) -> Agent:
    return Agent(name="reviewer", model=model, tools=tools)

# callable mode — the attribute is the runnable
async def review(payload: dict) -> dict:
    return {"summary": "..."}
```

## Invocation

The executor calls one method on the resolved agent. Method selection:

1. If `invoke_method:` is set, use that name.
2. Otherwise, framework-specific defaults:
   - `adk` → `run_async` (preferred) or `run`.
   - `langchain` → `ainvoke` or `invoke`.
   - `custom` → `__call__` (i.e., treat the object as a callable).

The chosen method is awaited if it's async. `payload` is passed as
the first positional argument; `invoke_kwargs` are passed as kwargs.

```python
agent = build_agent(**entrypoint_args)
method = getattr(agent, invoke_method)
result = await method(payload, **invoke_kwargs)   # if async
# or
result = method(payload, **invoke_kwargs)         # if sync
```

## Result shape

```python
{
    "status": "ok",
    "data": {
        "framework": "adk",
        "entrypoint": "my_agents.triage:build_agent",
        "result": <agent's return value>,         # whatever the agent produced
        "duration_ms": 8400,
        "iterations": 5,                          # if the agent reports it
    },
    "text": "agent: adk my_agents.triage:build_agent ok (8.4s, 5 iterations)",
}
```

The `result` field is the agent's verbatim return — typically a dict
with the agent's output payload (LangChain `AgentFinish.return_values`,
ADK `RunResponse`, custom callables' return value). Downstream steps
reference fields with normal Jinja access.

## On-failure self-troubleshoot

If the agent invocation fails, the executor can dispatch a
**self-troubleshooting agent** to diagnose the failure. Default
target: the `automation/agents/troubleshoot/diagnose_execution`
playbook in the catalog.

```yaml
on_failure:
  troubleshoot: true                              # default off via env var
  troubleshoot_path: automation/agents/troubleshoot/diagnose_execution
```

Master switch lives in the env var:

| Env var | Default | Effect |
|---|---|---|
| `NOETL_AGENT_AUTO_TROUBLESHOOT` | unset (off) | Set to `1` / `true` to enable auto-troubleshoot for all agent steps. |

Per-task `on_failure.troubleshoot: false` **always wins** so a
playbook can opt out even when the cluster has the env var on.

The troubleshoot dispatch:

1. Catches the original exception.
2. Builds a payload containing the failure context (entrypoint,
   payload, exception type and message, recent events).
3. Invokes the troubleshoot playbook via the broker (a `kind:
   playbook` style sub-execution).
4. The troubleshoot agent's recommendations are recorded on the
   step result alongside the original error.

The original task still returns `status: "error"` — the
troubleshoot is **advisory**, not retry. Pair with [retry](retry)
policies if you also want automated re-attempts.

## Error taxonomy

| Failure | `status` | `error` |
|---|---|---|
| Missing `entrypoint` | `"error"` | `"agent.entrypoint is required and must be a non-empty string"`. |
| `entrypoint` doesn't use `module:attr` notation | `"error"` | `"agent.entrypoint must use 'module.path:attribute' notation"`. |
| `importlib.import_module` fails | `"error"` | `"failed to import <module>: <ImportError>"`. |
| Resolved attribute missing | `"error"` | `"module <module> has no attribute <attr>"`. |
| Factory or invocation raised | `"error"` | Wrapped: `"agent invocation failed: <ExceptionClass>: <msg>"`. `data.iterations` may be set if the framework reported progress. |
| Invocation timeout (when set via the agent's own machinery) | `"error"` | Framework-specific (e.g., ADK's `RunTimeoutError`). |

## Configuration

| Env var | Default | Effect |
|---|---|---|
| `NOETL_AGENT_AUTO_TROUBLESHOOT` | unset | Enable auto-troubleshoot on failure for all agent steps. |
| `NOETL_AGENT_DEFAULT_INVOKE_TIMEOUT_SECONDS` | unset | Optional wall-clock cap on the invocation. |
| Framework-specific env vars (e.g., `OPENAI_API_KEY`, `GOOGLE_APPLICATION_CREDENTIALS`) | — | Honored by the underlying framework; the agent tool passes them through. |

## When to use vs. `kind: python`

| Scenario | Tool |
|---|---|
| Multi-step LLM with tools / memory / streaming | **agent** |
| One LLM call with a single prompt → response | [Python](python) calling the model SDK directly, or [HTTP](http) to the chat endpoint |
| Hand-rolled control flow with explicit step boundaries | NoETL [DSL](dsl) — express each step as its own `kind:` |
| Anything that's just a Python function | [Python](python) — agent tool adds overhead you don't need |

## Operations

### "I want to swap an agent without changing the playbook"

Move the entrypoint behind a wrapper module:

```python
# my_agents/dispatcher.py
def build_agent(framework, **kwargs):
    if framework == "adk":
        return build_adk_agent(**kwargs)
    elif framework == "langchain":
        return build_langchain_agent(**kwargs)
```

```yaml
kind: agent
entrypoint: "my_agents.dispatcher:build_agent"
entrypoint_args:
  framework: "{{ workload.agent_framework | default('adk') }}"
```

### "The agent is slow to start"

The framework's import path (ADK, LangChain) is heavy. The Python
tool caches imports between calls in the same worker, so the second
invocation of the same entrypoint is faster — but cold starts will
always pay the import cost.

For workloads with many agent calls per playbook, group them inside
a single `kind: python` step that drives the framework directly,
amortizing the import.

## Related

- [Tools](tools) — dispatch contract
- [Python](python) — when raw Python is enough
- [HTTP](http) — when calling a model API directly is simpler than
  importing a framework
- [Catalog](catalog) — agents can be registered as catalog entries
  with `metadata.agent: true` + `metadata.capabilities[]` for
  discovery via `/catalog/agents/list`
- [MCP](mcp) — for calling tools exposed by MCP servers; agents
  often expose their own tools the same way
