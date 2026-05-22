# DSL Render

`render_template` — the **Jinja2 rendering** every NoETL step uses to
materialize templated fields against the execution context. Also
houses `TaskResultProxy` (lazy result-store resolution), SQL-comment
preservation, and the rendering filters NoETL installs into every
Jinja environment.

**Source:** [`noetl/core/dsl/render.py`](https://github.com/noetl/noetl/blob/main/noetl/core/dsl/render.py)

## Public API

```python
from noetl.core.dsl.render import (
    render_template,        # primary entry point
    render_sql_template,    # SQL-comment-aware variant
    render_duckdb_commands, # DuckDB-multi-statement variant
    add_b64encode_filter,   # install b64encode + tojson + encrypt_secret filters
    quote_jinja2_expressions, # YAML pre-pass: wrap {{ … }} in quotes
    tojson_filter,
)
```

The most-used entry point is `render_template`. The two specialized
SQL helpers exist because SQL has its own escaping concerns (comments
contain `--` which collides with Jinja-line statements, etc.).

## `render_template(env, template, context, rules=None, strict_keys=False)`

```python
def render_template(
    env: Environment,
    template: Any,                   # str | dict | list | scalar
    context: Dict,
    rules: Dict = None,
    strict_keys: bool = False,
) -> Any: ...
```

### Behavior

1. **Install filters** — `add_b64encode_filter(env)` ensures the
   environment has `b64encode`, `tojson`, and `encrypt_secret`
   filters. Idempotent.
2. **Plain strings pass through** — if `template` is a string without
   `{{` or `{%`, it's returned unchanged.
3. **Fast path for simple dotted lookups** — if the template is a
   single bare expression like `{{ workload.facility_id }}` with no
   operators or filters, the renderer walks the context dict
   directly and returns the **raw value** (preserves int / dict /
   list types). This is the path that makes `step.data.rows`
   return an actual list, not a stringified list.
4. **Slow path** — anything more complex (filters, conditionals,
   expressions, `{% %}` statement tags) falls back to
   `env.from_string(template).render(**ctx)`. Result is always a
   string in this path.
5. **Recursive walk** — dicts and lists are walked recursively. Each
   leaf string is rendered against the same context.
6. **`strict_keys=True`** — uses `StrictUndefined`, so a missing key
   raises. Default is permissive — missing keys render as empty
   string. Use strict mode at the late-render phase right before
   tool dispatch, when every variable should be defined.

### `rules` parameter

Optional dict merged into the render context. Used for
template-fragment scoping (e.g., the executor injects step-specific
overrides without polluting the persistent workload context).

## Type-preserving lookups

This is the **load-bearing** detail for chaining step results.
Consider:

```yaml
- name: load_widgets
  kind: postgres
  command: "SELECT * FROM widgets LIMIT 100;"

- name: count_rows
  kind: python
  code: |
    print(len(args.widgets))
  args:
    widgets: "{{ load_widgets.data.rows }}"   # must stay a list, not "[{…}, {…}]"
```

The fast-path lookup in `render_template` (lines 297-316) detects
that `{{ load_widgets.data.rows }}` is a pure dotted-path expression
with no operators and walks the context dict directly, returning
the actual `list[dict]` object. Jinja's normal rendering would
stringify it.

This is why filters and operators are *deliberate* — adding
`{{ load_widgets.data.rows | tojson }}` switches to the slow path
and produces a JSON string.

## `TaskResultProxy` — lazy result-store resolution

Step results carry a **compact envelope**:

```python
{
    "status": "ok",
    "reference": {"kind": "result_ref", "ref": "<sha256>", "tier": "disk"},
    "context": {"rowcount": 1000, "duration_ms": 87}
    # but NOT "rows": [...] inline
}
```

A 1000-row result lives in the result store ([storage](storage)),
not in the event. When a template accesses `{{ load_widgets.data.rows }}`,
`TaskResultProxy` checks if `rows` is in the dict; if not, it
resolves the embedded `reference` from the result store on demand
(via `_resolve_reference_sync` — uses a thread pool to bridge the
sync Jinja context with the async `default_store.resolve()`).

The resolved data is **cached per-proxy-instance** so multiple
accesses inside the same render don't re-resolve.

### Why a proxy and not eager resolution

- **Cheap when not used.** A step that doesn't actually need its
  predecessor's rows pays nothing.
- **Compatible with chained access.** `{{ load.data.rows }}` ,
  `{{ load.data.row_count }}`, and `{{ load.data.columns }}` all
  resolve from the same reference but only one fetch happens.
- **Survives the event bus.** Events carry references; consumers
  resolve only when they actually template against the data.

The proxy is created automatically when the executor binds a step
result into the context — playbook authors never instantiate it
directly.

## Filters

`add_b64encode_filter(env)` installs three filters into the
environment if not already present:

| Filter | Effect |
|---|---|
| `b64encode` | `"hello" \| b64encode → "aGVsbG8="`. Coerces non-strings to `str()` first. |
| `tojson` | Standard `tojson` with NoETL's `DateTimeEncoder` (ISO 8601 datetimes, `default=str` for anything else). |
| `encrypt_secret` | `"{{ value \| encrypt_secret }}"` — encrypts a secret with the keychain key. Used when ingesting credentials from the playbook layer into the keychain. |

These are in addition to the standard Jinja filters (`length`,
`upper`, `default`, etc.). Add custom filters by binding to `env.filters`
before the first call.

## SQL rendering — `render_sql_template`

SQL has two collisions with Jinja:

1. **`--` line comments** look like Jinja line statements if the
   environment's `line_statement_prefix` is set.
2. **Multi-line strings** with embedded quotes inside SQL can get
   munged if not protected.

`render_sql_template` installs the same filters and then:

1. Builds a `SQLCommentPreserver` — replaces all `--…` and
   `/* … */` comments with `__NOETL_COMMENT_PLACEHOLDER_N__`
   markers.
2. Renders the (comment-free) SQL with `env.from_string(...).render(...)`.
3. Restores the comments verbatim.

The result is a SQL string ready to send to Postgres / DuckDB
without any comment / line-statement collisions.

## `render_duckdb_commands` — multi-statement DuckDB

DuckDB plays differently from Postgres: a single script may contain
many statements separated by `;`, and the playbook may want to
inject Jinja into each statement. `render_duckdb_commands`:

1. Walks `commands:` (a list of SQL strings, or one multi-statement
   string).
2. For each string, runs `render_sql_template`.
3. Returns a list of rendered SQL statements.

Used by the DuckDB tool to keep `CREATE SECRET …` and the actual
query in the same `commands:` block while still letting each
statement template independently.

## `quote_jinja2_expressions` — YAML safety

YAML's quoting rules collide with Jinja's `{{ }}`: a value like
`x: {{ workload.id }}` parses as a mapping, not a string. The
canonical fix is to quote (`x: "{{ workload.id }}"`) but it's easy
to forget.

```python
yaml_text = quote_jinja2_expressions(yaml_text)
playbook = yaml.safe_load(yaml_text)
```

The helper scans the YAML text and quotes any unquoted `{{ … }}`
expressions before parsing. Used by the playbook loader when
ingesting user-written YAML.

## Strict vs. permissive rendering

- **Permissive (default, `strict_keys=False`)** — missing variables
  render as empty string. Useful during the *early* render phase
  when not all variables are bound yet (the parent context may
  reference `step.X` for steps that haven't run yet).
- **Strict (`strict_keys=True`)** — uses `StrictUndefined`. Missing
  variables raise `UndefinedError`. Used at the *late* render
  phase right before tool dispatch, when every templated field
  should resolve.

The executor uses both at different lifecycle points. Most user
code never sees the strict flag directly.

## Operations

### "My template renders an empty string instead of failing"

Likely in permissive mode. Switch to strict at the call site:

```python
rendered = render_template(env, template, context, strict_keys=True)
```

Or use Jinja's `default()` filter:

```yaml
host: "{{ workload.db_host | default('localhost', true) }}"
```

### "My value is being stringified"

Your template has filters or operators — the slow path always
returns a string. Strip the filters if you need to preserve the
type, or use the slow path intentionally and parse downstream:

```yaml
rows_count: "{{ (load.data.rows | length) | int }}"
```

### "I get '... is not iterable' on a reference"

The proxy resolved the reference but the result wasn't a list. Use
`.data.rows` (which the proxy resolves through the reference) or
guard with `{% if load.data.rows %}`. For raw access, force
materialization with `{{ load.data.rows | list }}`.

## Related

- [DSL](dsl) — the language layer that produces the templates this
  module renders
- [Storage](storage) — `TaskResultProxy` resolves through the result
  store backend
- [Tools](tools) — every tool calls `render_template` on its own
  `task_config` strings before executing
- [Retry](retry) — `when` policies are Jinja expressions rendered
  through the same path
