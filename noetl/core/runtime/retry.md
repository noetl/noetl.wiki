# Retry

Unified **retry and repetition** policy for any tool execution. One
mechanism covers two distinct patterns: error recovery (retry on
failure with backoff) and success-driven repetition (paginate, poll,
stream). Policies are first-match — evaluate in order, first match
wins.

**Source:** [`noetl/core/runtime/retry.py`](https://github.com/noetl/noetl/blob/main/noetl/core/runtime/retry.py)

## The `when` / `then` pattern

Retry config is a list of policies, each with a `when` Jinja condition
and a `then` block describing what to do when the condition matches:

```yaml
retry:
  - when: "{{ error.status >= 500 }}"
    then:
      max_attempts: 3
      backoff_multiplier: 2.0

  - when: "{{ response.has_more }}"
    then:
      max_attempts: 100
      next_call:
        params:
          page: "{{ response.page + 1 }}"
      collect:
        strategy: append
        path: data
```

Each iteration:

1. Run the task body.
2. Evaluate each policy's `when` against the current `error` /
   `response` bindings, in order.
3. The first match runs that policy's `then` block — increment
   attempts, apply backoff, mutate the next call inputs, collect
   results.
4. No match → return whatever the task produced (success or final
   error).

`when` expressions use Jinja2 with the [`DotDict`](#dotdict-wrapper)
wrapper so `response['data']['paging']['hasMore']` can be written as
`response.data.paging.hasMore`.

## Two patterns, one engine

### Error recovery

```yaml
retry:
  - when: "{{ error.status >= 500 }}"
    then:
      max_attempts: 3
      backoff_multiplier: 2.0      # exponential
      backoff_seconds: 0.5         # base
```

| `then` field | Effect |
|---|---|
| `max_attempts` | Cap on total attempts (including the first). |
| `backoff_seconds` | Base sleep before retry. |
| `backoff_multiplier` | Multiplier per attempt (`base × multiplier ** (attempt - 1)`). |
| `max_backoff_seconds` | Cap on total sleep. |
| `jitter` | Random ± fraction applied to the sleep. |

Computed by [`_calculate_delay(then_config, attempt)`](https://github.com/noetl/noetl/blob/main/noetl/core/runtime/retry.py#L406).
The retry exits when `max_attempts` is reached or no policy matches the
current state.

### Pagination / polling / streaming

```yaml
retry:
  - when: "{{ response.has_more }}"
    then:
      max_attempts: 100
      next_call:
        params:
          page: "{{ response.page + 1 }}"
          cursor: "{{ response.next_cursor }}"
      collect:
        strategy: append
        path: data
```

| `then` field | Effect |
|---|---|
| `next_call` | Patch applied to the next task input. `params`, `body`, `headers` are merged into the original task config. Jinja-templated against the current response. |
| `collect.strategy` | `append` / `extend` / `merge` / `replace`. Controls how each iteration's slice is accumulated. |
| `collect.path` | Dotted path inside the response to extract (e.g. `data`, `result.items`). |
| `per_iteration` | List of side-effect actions to run between iterations (e.g. log, sleep, emit a worker event). |
| `max_attempts` | Cap on total iterations. |

Each iteration's data is extracted via
[`_extract_page_data`](https://github.com/noetl/noetl/blob/main/noetl/core/runtime/retry.py#L422)
and folded into the accumulator via
[`_aggregate_results`](https://github.com/noetl/noetl/blob/main/noetl/core/runtime/retry.py#L440).
The next call is rendered by
[`_build_next_request`](https://github.com/noetl/noetl/blob/main/noetl/core/runtime/retry.py#L461).

The loop exits when no policy matches (typically the API stopped
returning `has_more=true`).

## Mixing both

A single `retry` list can mix recovery and repetition policies; the
first-match rule is the only ordering. Common pattern: handle
transient errors before checking for more pages:

```yaml
retry:
  - when: "{{ error.status >= 500 }}"
    then:
      max_attempts: 5
      backoff_multiplier: 2.0
  - when: "{{ error.status == 429 }}"
    then:
      max_attempts: 10
      backoff_seconds: 5.0       # respect rate limit
  - when: "{{ response.has_more }}"
    then:
      max_attempts: 200
      next_call:
        params:
          cursor: "{{ response.next_cursor }}"
      collect:
        strategy: append
        path: items
```

## Tool-agnostic

The retry engine wraps any executor callable. It works for
HTTP / Postgres / Python / and every other tool because the
condition expression operates on the `error` and `response` dicts the
executor returns, not on tool-specific internals.

```python
from noetl.core.runtime.retry import execute_with_retry

result = execute_with_retry(
    executor_func=my_executor,
    task_config=task_config,
    task_name="my_task",
    context=context,
    jinja_env=jinja_env,
    task_with=task_with,
)
```

`execute_with_retry_async` is the async counterpart with the same
behavior.

## Shortcuts

`retry` accepts three shapes for compatibility:

| Value | Behavior |
|---|---|
| `false` | No retry. Run once. |
| `true` | Equivalent to `[{when: "{{ error is defined }}", then: {max_attempts: 3}}]` — three attempts on any error. |
| `int` (N) | Equivalent to the above with `max_attempts: N`. |
| `list[dict]` | Full custom policy. |

## `DotDict` wrapper

Jinja2 templates use attribute access (`a.b.c`) more naturally than
dict-style (`a['b']['c']`). [`DotDict`](https://github.com/noetl/noetl/blob/main/noetl/core/runtime/retry.py#L41)
recursively wraps response data so condition expressions stay readable:

```jinja
{{ response.data.paging.hasMore }}
{{ response.headers['Retry-After'] }}     # dict access still works
{{ response.data.items | length > 0 }}
```

Missing keys evaluate to `None` rather than raising, so
`{{ response.foo.bar }}` is safe to write defensively.

## Per-iteration effects

`then.per_iteration` is a list of side-effect actions executed between
iterations of a paginating retry. Run by
[`_execute_per_iteration_effects`](https://github.com/noetl/noetl/blob/main/noetl/core/runtime/retry.py#L510).
Useful for emitting progress events, sleeping with jitter against
rate limits, or stashing intermediate results in the storage tier.

## Where it's called from

Every tool executor that supports retry passes through
`execute_with_retry` (or `execute_with_retry_async`). The tool
executor passes its own normal callable as `executor_func`; the retry
layer is purely additive — it never modifies tool behavior, only
wraps it.

## Related

- [Storage](storage) — paginating retries can stream intermediate
  pages into the result store via `per_iteration` effects
- [Event Store](event_store) — `task.retry_attempted` events are
  emitted between attempts; the projector folds them into the
  execution timeline
- [Claim Policy](claim_policy) — retry happens **inside** a single
  command claim; the claim policy governs what happens when a claim
  expires entirely
