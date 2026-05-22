# Workflow

Three orchestration primitives that sit *above* the tool layer:
**playbook** (run a sub-playbook from a step), **workbook** (reusable
action catalog inside one playbook), and **result aggregation**
(collect loop iteration results into a single aggregate).

**Source:** [`noetl/core/workflow/`](https://github.com/noetl/noetl/tree/main/noetl/core/workflow)

## Package shape

```python
from noetl.core.workflow import (
    execute_playbook_task,        # kind: playbook
    execute_workbook_task,        # kind: workbook
    process_loop_aggregation_job, # loop-end aggregation worker
)
```

Each is the canonical entry point for its concept; tool dispatch in
[`noetl.core.runtime.execution.execute_task`](https://github.com/noetl/noetl/blob/main/noetl/core/runtime/execution.py)
routes `kind: playbook` and `kind: workbook` here.

## Playbook — `kind: playbook`

Execute a **sub-playbook** as a step. The parent execution waits for
the child to terminate; the child's final result becomes the step's
result.

**Source:** [`noetl/core/workflow/playbook/`](https://github.com/noetl/noetl/tree/main/noetl/core/workflow/playbook)
([executor.py](https://github.com/noetl/noetl/blob/main/noetl/core/workflow/playbook/executor.py),
[loader.py](https://github.com/noetl/noetl/blob/main/noetl/core/workflow/playbook/loader.py),
[context.py](https://github.com/noetl/noetl/blob/main/noetl/core/workflow/playbook/context.py))

### YAML

```yaml
- name: analyze_widget
  kind: playbook
  resource_path: tests/fixtures/playbooks/analyze_widget   # catalog or filesystem path
  args:
    widget_id: "{{ workload.widget_id }}"
    mode: "deep"
```

Accepts any of `resource_path` / `playbook_path` / `path` for
backward compatibility ([`get_playbook_path`](https://github.com/noetl/noetl/blob/main/noetl/core/workflow/playbook/loader.py#L18)).

### Pipeline

1. **Load** — [`loader.py`](https://github.com/noetl/noetl/blob/main/noetl/core/workflow/playbook/loader.py)
   resolves the playbook content from filesystem first (tries
   `./<path>.yaml`, `<path>.yaml`, `<path>` in order), falling back
   to a placeholder reference the broker resolves via the
   [catalog](catalog).
2. **Render** — Jinja-render the playbook body against the parent's
   context + step `args`.
3. **Build nested context** —
   [`context.py`](https://github.com/noetl/noetl/blob/main/noetl/core/workflow/playbook/context.py)
   constructs the child execution's initial workload from the
   parent's, extracts parent identifiers (parent_execution_id,
   correlation_id), and validates any loop configuration the step
   carries.
4. **Delegate to broker** — emit `playbook.invoke` to the broker;
   the broker creates a child execution row and starts step
   scheduling. The parent step blocks (via the event-driven control
   loop, not a Python `await` on the child) until the child emits a
   terminal event.

### Loop integration

A playbook step can carry a `loop:` block — one child execution
runs per iteration item. Loop validation happens in
`validate_loop_configuration` and the per-iteration results feed
into [result aggregation](#result-aggregation) at loop completion.

### Result

The child's final result (typically `step.<last_step>.data`)
becomes the parent step's `data`. The same standard envelope
applies: `status` / `data` / `text` / `error`.

## Workbook — `kind: workbook`

Reusable **action catalog** inside one playbook. Define a set of
named actions once under `workbook:`, reference them from steps
via `kind: workbook` with `action: <name>`. Useful when several
steps share the same tool config but differ only in `args`.

**Source:** [`noetl/core/workflow/workbook/`](https://github.com/noetl/noetl/tree/main/noetl/core/workflow/workbook)
([executor.py](https://github.com/noetl/noetl/blob/main/noetl/core/workflow/workbook/executor.py),
[catalog.py](https://github.com/noetl/noetl/blob/main/noetl/core/workflow/workbook/catalog.py))

### YAML

```yaml
workbook:
  - name: query_widgets
    tool:
      kind: postgres
      auth: warehouse_pg
    args:
      status: "active"
      limit: 100
  - name: notify_slack
    tool:
      kind: http
      method: POST
      endpoint: "{{ secrets.slack_webhook }}"

workflow:
  - name: load_active
    kind: workbook
    action: query_widgets

  - name: load_priority
    kind: workbook
    action: query_widgets
    args:
      status: "priority"     # overrides the default
      limit: 25

  - name: alert
    kind: workbook
    action: notify_slack
    args:
      json: { text: "{{ load_priority.data.rowcount }} priority widgets" }
```

### Pipeline

1. **Locate the workbook** — `extract_playbook_location` + `fetch_playbook_from_catalog` ([`catalog.py`](https://github.com/noetl/noetl/blob/main/noetl/core/workflow/workbook/catalog.py))
   resolve which playbook contains the workbook entry. By default,
   it's the playbook currently executing — but a workbook can live
   in a different playbook and be reused across playbooks.
2. **Find the action** — `find_workbook_action(playbook, name)`
   returns the named entry.
3. **Build action config** — [`build_action_config`](https://github.com/noetl/noetl/blob/main/noetl/core/workflow/workbook/executor.py#L23)
   merges the workbook action's defaults with the step's overrides.
   Step-supplied keys win over workbook defaults.
4. **Dispatch** — invoke the resolved tool through the normal
   `noetl.core.runtime.execution.execute_task` path.

### Canonical vs. legacy tool spec

The canonical DSL v10 shape has `tool:` as an object with `kind:`:

```yaml
tool:
  kind: postgres
  auth: pg
```

Legacy YAML may have `tool: postgres` as a bare string — both are
accepted; the executor normalizes them.

## Result aggregation — loop iteration collector

When a step has `loop:`, the engine creates one event per iteration
(`step.<name>.iteration` / `step.<name>.done`) and one final
`step.<name>.completed`. The **result aggregation worker** consumes
the iteration events and builds the aggregated value for the parent
step.

**Source:** [`noetl/core/workflow/result/aggregation.py`](https://github.com/noetl/noetl/blob/main/noetl/core/workflow/result/aggregation.py)

### Pipeline

1. `process_loop_aggregation_job(execution_id, step_name)` is
   triggered by a `step.completed` event for a step with a `loop:`
   block.
2. `fetch_iteration_results(execution_id, step_name)` calls
   `GET <NOETL_SERVER_URL>/api/aggregate/loop/results?execution_id&step_name`
   to pull the per-iteration result list.
3. Aggregation strategy comes from the step's
   `loop.result.strategy` (one of `list` / `concat` / `merge` /
   `sum` / `count` / `custom`). The worker folds the per-iteration
   list into the strategy-appropriate shape.
4. The final aggregated value is emitted as the step's `data` —
   downstream steps reference it as `{{ <step_name>.data }}` like
   any other.

### Strategies

| `strategy` | Result shape |
|---|---|
| `list` (default) | List of per-iteration results, preserving order. |
| `concat` | Concatenate iteration results (lists → flat list; strings → concatenated string). |
| `merge` | Deep-merge per-iteration dicts. Later iterations win on conflict. |
| `sum` | Numeric sum across iterations. |
| `count` | Count of non-null iterations. |
| `custom` | Run an arbitrary Jinja expression over the iteration list. |

### Fallback

If the aggregation API is unreachable (network failure, server
restart), the worker logs and falls back to an empty aggregate
rather than crashing. The next sweep — typically triggered by the
[command reaper](command_reaper) republishing — picks the work
back up.

## Where this fits

```
parent playbook execution
  │
  ▼
step "analyze"  (kind: playbook)
  │ resource_path: tests/fixtures/playbooks/analyze
  │ args: {widget_id: 42}
  │
  ├── load playbook YAML  ◄──── filesystem | catalog
  │
  ├── render against parent context
  │
  ├── build nested context (parent_execution_id, correlation_id)
  │
  ├── emit playbook.invoke  ──►  broker creates child execution
  │
  ▼
  (parent step blocks via event control loop)
  │
child execution runs ────────►  emits playbook.completed
  │
  ▼
parent step.data = child final result
```

## Related

- [Catalog](catalog) — fallback playbook source when filesystem
  resolution fails
- [Execution](execution) — parent and child each get an
  `execution_id` and a `parent_execution_id` link
- [Event Store](event_store) — `playbook.invoke`,
  `playbook.completed`, `step.iteration`, `step.completed` events
- [Tools](tools) — `kind: playbook` and `kind: workbook` plug into
  the same dispatcher as every other tool kind
- [DSL](dsl) — the language layer that defines `workflow:` and
  `workbook:` block shapes
