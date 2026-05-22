# DSL Parser

`DSLParser` — the **YAML → Playbook model** converter. Loads YAML,
runs canonical-v10 validation (rejecting deprecated patterns), and
constructs typed Pydantic models. Used by the [Catalog](catalog) at
register-time and by the engine on every command fetch.

**Source:** [`noetl/core/dsl/engine/parser/`](https://github.com/noetl/noetl/tree/main/noetl/core/dsl/engine/parser)
- [`__init__.py`](https://github.com/noetl/noetl/blob/main/noetl/core/dsl/engine/parser/__init__.py) — convenience functions + singleton
- [`core.py`](https://github.com/noetl/noetl/blob/main/noetl/core/dsl/engine/parser/core.py) — `DSLParser` class
- [`validation.py`](https://github.com/noetl/noetl/blob/main/noetl/core/dsl/engine/parser/validation.py) — `ParserValidationMixin` with v10 enforcement
- [`common.py`](https://github.com/noetl/noetl/blob/main/noetl/core/dsl/engine/parser/common.py) — shared imports for the parser package

## Public API

```python
from noetl.core.dsl.engine.parser import (
    DSLParser,
    get_parser,                    # global singleton accessor
    parse_playbook,                # convenience: parse YAML string
    parse_playbook_file,           # convenience: parse YAML file
    validate_playbook,             # validate-only, no model construction returned
    validate_playbook_file,
)
```

The singleton `get_parser()` is what every internal caller uses —
the parser has a small per-process cache, so reusing the singleton
avoids re-parsing the same playbook on every command fetch.

## `DSLParser.parse(yaml_content, cache_key=None) -> Playbook`

The core entry point. Pipeline:

1. **Cache check** — if `cache_key` is set and present in the
   parser's `_cache` dict, return the cached `Playbook` without
   re-parsing. Cache hits are common: parsing the same registered
   playbook across many command fetches.
2. **YAML load** — `yaml.safe_load(yaml_content)`. Errors raise
   `ValueError("Invalid YAML: ...")`.
3. **Canonical-v10 validation** — `_validate_canonical_v10(data)`
   from the validation mixin (see below). Rejects deprecated
   patterns *before* model construction so the failure message
   stays clear.
4. **Model construction** — `Playbook(**data)`. Pydantic's own
   validation runs at this stage — type checks, range checks,
   the `model_validator` hooks per model.
5. **Cache store** — if `cache_key` is set, store the validated
   playbook for next time.
6. **Return.**

```python
parser = get_parser()
playbook = parser.parse(yaml_content, cache_key="playbook_path_v3")
# playbook is now a fully-typed Playbook model
```

## File-loading convenience

```python
playbook = parser.parse_file(file_path, use_cache=True)
```

Reads the file, derives `cache_key` from its absolute path (so
multiple imports of the same file share the cache), and delegates
to `parse(...)`.

`parse_playbook_file(path)` is the module-level convenience
function — same effect via the singleton.

## Validate-only paths

```python
ok, error_message = parser.validate(yaml_content)
ok, error_message = parser.validate_file(file_path)
```

These bypass the cache and return `(bool, str | None)`. Used by:

- The [Catalog](catalog)'s `POST /catalog/register` to check
  incoming YAML before storing.
- Operator tooling that wants to lint a playbook without committing
  it to the catalog.
- Tests.

## `ParserValidationMixin._validate_canonical_v10`

The mixin in [`validation.py`](https://github.com/noetl/noetl/blob/main/noetl/core/dsl/engine/parser/validation.py)
enforces the **canonical v10 format**: a strict subset of what
prior DSL versions accepted. The mixin **rejects** deprecated
patterns:

| Rejected pattern | Use instead |
|---|---|
| `tool: postgres` (string) | `tool: {kind: postgres}` (object). |
| `tool: {type: postgres}` (old `type` field) | `tool: {kind: postgres}` (new `kind` field). |
| `next: [step_a, step_b]` (bare list) | `next: {spec: {mode: ...}, arcs: [...]}`. |
| `step.when: "{{ ... }}"` (per-step conditional) | `step.spec.policy.admit.rules: [...]`. |
| `case:` block (case/when as a step kind) | Multiple `next.arcs` with `when:` conditions. |
| `expr:` / `eval:` at step level | Jinja expressions in `when:` only. |
| `vars:` at playbook root | Inside `workload:` or `ctx:`. |

The full check is ~580 lines and is intentionally exhaustive — the
v10 format is the **only** supported shape going forward, and
contradictory features (e.g., both `case:` and `next.arcs`) would
be ambiguous to execute.

Each rejection raises a `ValueError` with a path-prefixed message
identifying the offending key (`step[2].tool: must be an object with
'kind' field, got string 'postgres'`).

## What v10 enforces structurally

- **`tool.kind` is required** — drives [Runtime Execution](execution_runtime)
  dispatch. The old `type` field is gone.
- **`tool` may be a single object or a pipeline list.** A list
  means each tool runs in sequence with the prior tool's output
  feeding the next.
- **`task.spec.policy.rules` for output handling.** No more `eval:`
  evaluations; output transformations are policy-driven.
- **`next.spec.mode` + `next.arcs[]`** for routing. `next.spec.mode`
  is `exclusive` (first-match) or `inclusive` (all matches fire,
  becoming a fan-out — picked up by the [Planner](dsl_planner)).
- **`step.spec.policy.admit.rules`** for admission. Replaces the
  per-step `step.when:` shortcut.
- **`loop.spec.mode`** for iteration mode (`local` / `distributed`).

## Two-tier validation

Validation runs in **two passes**:

1. **Pre-construction** (`_validate_canonical_v10`) — rejects
   deprecated patterns and structural shape errors before any
   Pydantic model is built. Catches "you're using the wrong DSL
   version" cases with friendly messages.
2. **Pydantic validation** (inside `Playbook(**data)`) — type
   checks, range checks, `model_validator` hooks. Catches
   "you wrote the right kind of thing but with the wrong value"
   cases.

Both pass-or-fail messages are surfaced to the caller via
`ValueError` — the catalog endpoint catches and turns them into
HTTP 400 with the message in the response.

## Caching semantics

The cache is process-local and keyed by an opaque string. The
parser **doesn't** invalidate the cache on file change — callers
that need fresh parses set `use_cache=False` (the file-based
helpers do this when called via the validate-only path).

For the catalog flow, the playbook stays the same once registered
(versioning is per-version, never an in-place edit), so caching
under `f"catalog:{catalog_id}"` is safe forever.

Clear the cache manually if needed:

```python
parser.clear_cache()                    # everything
parser.clear_cache(cache_key="...")     # one key
```

## Step lookup helpers

```python
step = parser.get_step(playbook, step_name)   # → Step | None
names = parser.list_steps(playbook)            # → list[str]
```

Used by the [DSL Engine](dsl_engine)'s state store to look up a
step's definition when handling its events.

## Serialization back to YAML

```python
data = parser.to_dict(playbook)           # → dict
yaml_str = parser.to_yaml(playbook)        # → str (default_flow_style=False)
```

Both use Pydantic's `model_dump(by_alias=True, exclude_none=True)`.
Useful for ops tools that want to re-emit a playbook after
modifying it programmatically (e.g., an "explain" playbook that
inserts annotations).

## Configuration

The parser itself has no env vars. Cache size is unbounded — the
process-local dict grows monotonically. For long-running servers
processing many distinct playbooks, periodic `clear_cache()` calls
keep memory in check (the server's lifecycle hooks do this on
startup).

## Operations

### "My playbook fails validation with a vague message"

The validation mixin tries to be specific — paths look like
`step[3].next: missing 'spec' / 'arcs' field`. If the message is
generic, the failure is likely in Pydantic's later pass (after the
v10 mixin succeeds). Pydantic's errors are structured:

```python
try:
    parse_playbook(yaml_content)
except ValueError as e:
    # Pydantic ValidationError converts to ValueError; inspect e.args
    print(e)
```

The full Pydantic error message has the field path and reason —
look for `loc=(...)` and `msg=...` segments.

### "I want to lint locally"

```bash
# via the parser CLI exposed as a module
python -c "from noetl.core.dsl.engine.parser import validate_playbook_file; \
           ok, msg = validate_playbook_file('foo.yaml'); \
           print('OK' if ok else msg)"
```

Or use the Rust [CLI](cli):

```bash
noetl catalog validate --file foo.yaml
```

The latter goes through the same parser (the CLI's `catalog
validate` command POSTs to a server-side endpoint that calls
`validate_playbook`).

### "I'm porting a pre-v10 playbook"

The validation messages identify each rejected pattern with the
canonical replacement. Walk the rejections one at a time; once
all clear, the file parses. The
[DSL spec page](dsl) shows the canonical shape side-by-side with
the deprecated forms.

## Related

- [DSL](dsl) — user-facing playbook language reference
- [DSL Engine](dsl_engine) — what the parsed `Playbook` flows into
- [Models](dsl_models) — the Pydantic types `parse` constructs
- [Catalog](catalog) — primary consumer; calls `validate_playbook`
  at register-time
- [DSL Render](render) — orthogonal: the parser handles the
  structural YAML shape, render handles per-field Jinja expansion
  at run-time
