# Execution API

REST surface for the **execution lifecycle**: starting, observing,
finalizing, cancelling, and analyzing playbook executions. The
authoritative state lives in `noetl.event`; this API is the
read-and-control surface that operators and the UI use.

**Source:** [`noetl/server/api/execution/`](https://github.com/noetl/noetl/tree/main/noetl/server/api/execution)
([endpoint.py](https://github.com/noetl/noetl/blob/main/noetl/server/api/execution/endpoint.py),
[schema.py](https://github.com/noetl/noetl/blob/main/noetl/server/api/execution/schema.py))

## Endpoints

| Method | Path | Purpose |
|---|---|---|
| `GET` | `/executions` | List executions. |
| `GET` | `/executions/{execution_id}` | Single execution with optional event page. |
| `GET` | `/executions/{execution_id}/events` | Paginated event log. |
| `GET` | `/executions/{execution_id}/cancellation-check` | Lightweight liveness/cancel poll for workers. |
| `POST` | `/executions/{execution_id}/cancel` | Cancel a running execution (optionally cascading to children). |
| `POST` | `/executions/{execution_id}/finalize` | Force-finalize an abandoned execution. |
| `POST` | `/executions/cleanup` | Bulk cancel stuck executions older than N minutes. |
| `POST` | `/executions/{execution_id}/analyze` | Synchronous analysis bundle (metrics + findings + AI prompt). |
| `POST` | `/executions/{execution_id}/analyze/ai` | Analysis + run an AI playbook over the result. |

## Core response shape

### `ExecutionEntryResponse`

```python
class ExecutionEntryResponse(AppBaseModel):
    execution_id: str
    catalog_id: str
    path: str
    version: int
    status: str                # COMPLETED | RUNNING | FAILED | CANCELLED | ...
    start_time: datetime
    end_time: Optional[datetime]
    duration_seconds: Optional[float]
    duration_human: Optional[str]   # "3h 54m 21s"
    progress: int                   # 0..100
    result: Optional[JsonValue]
    error: Optional[str]
    parent_execution_id: Optional[str]
```

### `ExecutionDetailResponse`

Extends `ExecutionEntryResponse` with an embedded event page:

```python
class ExecutionDetailResponse(ExecutionEntryResponse):
    events: list[ExecutionEventResponse] = []
    events_included: bool = True
    events_endpoint: str
    pagination: Optional[ExecutionEventsPagination] = None
```

### `ExecutionEventResponse`

```python
class ExecutionEventResponse(AppBaseModel):
    execution_id: str
    event_id: int
    event_type: str
    node_id: Optional[str]
    node_name: Optional[str]
    status: Optional[str]
    created_at: Optional[datetime]
    timestamp: Optional[datetime]    # alias for created_at
    context: Optional[JsonValue]
    result: Optional[JsonValue]
    error: Optional[str]
    catalog_id: Optional[str]
    parent_execution_id: Optional[str]
    parent_event_id: Optional[str]
    duration: Optional[float]
```

### `ExecutionEventsPagination`

```python
class ExecutionEventsPagination(AppBaseModel):
    page: int
    page_size: int
    total_events: int
    total_pages: int
    has_next: bool
    has_prev: bool
```

## Lifecycle control

### Cancel — `POST /executions/{id}/cancel`

```python
class CancelExecutionRequest(BaseModel):
    reason: Optional[str] = "User requested cancellation"
    cascade: bool = True    # also cancel child executions
```

```python
class CancelExecutionResponse(BaseModel):
    status: str                            # "cancelled" | "already_completed" | "not_found"
    execution_id: str
    cancelled_executions: list[str]         # including children when cascade=True
    message: str
```

Cancellation writes `execution.cancelled` to `noetl.event`. Workers
poll `cancellation-check` (see below) and abort their current step
when they see it.

### Cancellation check — `GET /executions/{id}/cancellation-check`

Cheap poll that workers call frequently during long-running steps to
discover that someone hit cancel. Returns a small JSON with
`{cancelled: bool, reason: str | null}`. Designed to be safe to call
many times per second per execution — access logs are typically
suppressed for this path under the project's
[logging hygiene](https://github.com/noetl/ai-meta/blob/main/agents/rules/logging.md)
rules.

### Finalize — `POST /executions/{id}/finalize`

```python
class FinalizeExecutionRequest(BaseModel):
    reason: str = "Abandoned or timed out"
```

```python
class FinalizeExecutionResponse(BaseModel):
    status: str          # "finalized" | "already_completed" | "not_found"
    execution_id: str
    message: str
```

Force-write a terminal state when the execution is stuck with no
running workers and cancel didn't take. Distinct from cancel: this is
the manual override; cancel is the cooperative path.

### Bulk cleanup — `POST /executions/cleanup`

```python
class CleanupStuckExecutionsRequest(BaseModel):
    older_than_minutes: int = 5   # cancel executions older than this without a terminal event
    dry_run: bool = False
```

```python
class CleanupStuckExecutionsResponse(BaseModel):
    cancelled_count: int
    execution_ids: list[str]
    message: str
```

Operator escape hatch when many executions are stuck (e.g., after a
NATS outage). Pair with `dry_run=true` first to see the candidate list.

## Observability

### List — `GET /executions`

Returns `list[ExecutionEntryResponse]`. Typical query string flags
control filtering and pagination (see the endpoint source for the full
matrix).

**Terminal-state derivation.** The endpoint reads primarily from the
`noetl.execution` projection (`status`, `last_event_type`, `end_time`)
because the projection is denormalized for cheap UI polling. The
projection can lag behind the immutable event log when a
`playbook.completed` / `playbook.failed` / `workflow.completed` /
`workflow.failed` / `execution.cancelled` event fires but the
projection write that follows it is delayed or missed (most often on
nested-playbook completion). To keep the listing in sync with the
event log without falling back to a full event-log scan, the SQL
includes a `LEFT JOIN LATERAL` against `noetl.event` for each row in
the page that finds the latest terminal event for that
`execution_id`. When such an event exists, its `event_type`, `status`,
and `created_at` are preferred over the projection's columns. The
existing index `idx_event_exec_type ON noetl.event (execution_id,
event_type, event_id DESC)` makes the per-row lookup O(log n), so the
endpoint still fits inside the `SET LOCAL statement_timeout = '8s'`
budget for UI polling.

The per-execution endpoint `GET /executions/{id}/status` continues to
read the event log directly and has always been correct; the LATERAL
join above brings the listing endpoint to the same correctness without
abandoning the projection as the primary read.

### Detail — `GET /executions/{id}`

Returns `ExecutionDetailResponse` with an embedded first page of
events. Use `events=false` to skip the event page if the caller only
wants the entry metadata.

### Events page — `GET /executions/{id}/events`

Independent paginated endpoint over `noetl.event` for the given
execution. Returns events with `ExecutionEventResponse` shape and a
pagination block. Use this when the embedded page in detail isn't
enough, or for incremental scroll in the UI.

## Analysis

Two related endpoints synthesize a structured report over an execution
for diagnosis and AI-assisted root-cause work.

### `POST /executions/{id}/analyze` — synchronous bundle

Returns `AnalyzeExecutionResponse`:

```python
class AnalyzeExecutionResponse(BaseModel):
    execution_id: str
    path: str
    status: str
    generated_at: datetime
    summary: dict          # step counts, durations, error categories
    findings: list[dict]   # detected anomalies (slow step, repeated error, …)
    recommendations: list[str]
    cloud: dict            # cloud-link query helpers (e.g. GCP Logs Explorer URLs)
    playbook: dict         # playbook metadata (+ optional content)
    event_sample: list[dict]
    ai_prompt: str         # ready-to-paste prompt for an external AI
```

Input knobs:

| Field | Default | Range | Effect |
|---|---|---|---|
| `max_events` | `1200` | 100–10000 | Cap on events loaded. |
| `event_sample_size` | `120` | 20–1000 | Latest-events tail included in the AI prompt. |
| `include_playbook_content` | `false` | — | Embed full playbook YAML in the bundle. |

### `POST /executions/{id}/analyze/ai` — run an AI playbook

Same bundle, plus invokes an analyzer playbook (default
`ops/execution_ai_analyze`) with the bundle as input. Returns
`AnalyzeExecutionWithAIResponse` containing the original bundle, the
AI playbook execution status, and a parsed `ai_report`.

Notable extras:

| Field | Default | Effect |
|---|---|---|
| `include_event_rows` / `event_rows_limit` | `true` / `120` | Send raw `noetl.event` rows to the AI playbook. |
| `include_event_log_rows` / `event_log_rows_limit` | `false` / `40` | Send `noetl.event_log` rows (per-line app log capture). |
| `analysis_playbook_path` | `ops/execution_ai_analyze` | Override the analyzer playbook. |
| `model` | `gpt-4o-mini` | OpenAI model passed into the playbook. |
| `include_patch_diff` | `true` | Ask the AI to propose a patch diff. |
| `auto_fix_mode` | `"report"` | `report` / `dry_run` / `apply`. |
| `approval_required` / `approved` | `true` / `false` | Two-key safety for `apply` mode. |
| `timeout_seconds` / `poll_interval_ms` | `180` / `1500` | Wait budget. |

`apply` mode without `approved=true` is rejected; `dry_run_recommended`
is always `true` in the response to nudge operators toward
non-destructive workflows.

## Status state machine (informational)

```
       (started)
          │
          ▼
       RUNNING
          │
   ┌──────┼──────────────────┐
   │      │                  │
   ▼      ▼                  ▼
COMPLETED FAILED       CANCELLED
                         (from cancel/finalize)
```

Status is derived from the latest terminal event in `noetl.event`:

| Source event | Resulting status |
|---|---|
| `playbook.completed` / `workflow.completed` | `COMPLETED` |
| `playbook.failed` / `workflow.failed` | `FAILED` |
| `execution.cancelled` | `CANCELLED` |

These are the same terminal markers the [command reaper](command_reaper)
checks before re-publishing commands.

## Related

- [Event Store](event_store) — authoritative state behind these endpoints
- [Catalog](catalog) — `path` / `version` / `catalog_id` referenced
  here are resolved through the catalog
- [Command Reaper](command_reaper) — checks `execution.cancelled` /
  `playbook.completed` markers to decide whether to republish stale
  commands
- [Recovery: Auto-Resume](recovery_autoresume) — automatically
  finalizes + restarts interrupted parent executions on startup
- [Replay](replay) — `/api/replay/state` consumes the same event log
  these endpoints summarize
