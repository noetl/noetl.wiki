# Claim Policy

The single arbitration function that decides whether an existing
command claim should be reclaimed by a new requester. Called by the
`/api/commands/{id}/claim` endpoint and by the
[command reaper](command_reaper) when it republishes a notification
that lands on an already-claimed command.

**Source:** [`noetl/claim_policy.py`](https://github.com/noetl/noetl/blob/main/noetl/claim_policy.py)

## Why a separate module

Command-claim arbitration is **load-bearing for correctness**: get it
wrong and you either duplicate work (two workers on one command) or
strand work (no worker after the original died). The logic is
intentionally isolated in a tiny standalone module so it can be
unit-tested exhaustively against every state combination, with no I/O
or framework dependencies.

The [Command Reaper](command_reaper) module's docstring explicitly
defers to this function: the reaper never decides reclaim itself, it
just republishes the NATS notification and lets the claim endpoint
consult this policy.

## Interface

```python
@dataclass(frozen=True)
class ClaimReclaimDecision:
    reclaim: bool
    reason: Optional[str] = None         # populated when reclaim=True
    retry_reason: Optional[str] = None   # populated when reclaim=False


def decide_reclaim_for_existing_claim(
    *,
    existing_worker: Optional[str],
    requesting_worker: str,
    claim_age_seconds: float,
    lease_seconds: float,
    worker_runtime_status: Optional[str],
    worker_heartbeat_age_seconds: Optional[float],
    heartbeat_stale_seconds: float,
    healthy_worker_hard_timeout_seconds: float,
) -> ClaimReclaimDecision: ...
```

All arguments are keyword-only so callers must be explicit. The
decision is pure — no I/O, no side effects, fully deterministic.

## Inputs

| Field | Meaning |
|---|---|
| `existing_worker` | `worker_id` currently holding the claim, or `None` if none. |
| `requesting_worker` | `worker_id` requesting the (potentially new) claim. |
| `claim_age_seconds` | Wall-clock seconds since the existing claim was taken. |
| `lease_seconds` | The lease duration the existing worker promised to hold. |
| `worker_runtime_status` | Latest `noetl.runtime` status for `existing_worker` (`"ready"`, `"offline"`, …, or `None`). |
| `worker_heartbeat_age_seconds` | Seconds since the existing worker's last heartbeat (`None` if no heartbeat record). |
| `heartbeat_stale_seconds` | Threshold above which a heartbeat counts as stale. |
| `healthy_worker_hard_timeout_seconds` | Absolute cap on a single claim's lifetime even if the worker is healthy. Pathological-hang escape hatch. |

## Decision tree

```
┌─ existing_worker is empty OR == requesting_worker ─► no reclaim,
│                                                       retry_reason=
│                                                       "same_worker_or_unclaimed"
│
│ claim_age < lease_seconds ────────────────────────► no reclaim,
│                                                       retry_reason="lease_active"
│
│ worker_runtime_status not "ready" ────────────────► RECLAIM
│                                                       reason="worker_inactive"
│
│ heartbeat age >= heartbeat_stale_seconds ─────────► RECLAIM
│                                                       reason="worker_heartbeat_stale"
│
│ worker is "ready" + heartbeat fresh +
│   claim_age < healthy_worker_hard_timeout ─────────► no reclaim,
│                                                       retry_reason=
│                                                       "healthy_worker_active"
│
│ worker is "ready" + heartbeat fresh +
│   claim_age >= healthy_worker_hard_timeout ────────► RECLAIM
│                                                       reason="healthy_worker_hard_timeout"
│
└─ default ────────────────────────────────────────► RECLAIM
                                                        reason="lease_expired"
```

The order matters: each branch shortcuts the rest. In practice the
common path is "lease active → no reclaim" (the original worker is
still running) or "worker offline → reclaim" (the original worker died).

## Reasons reference

| `decision.reason` | When set |
|---|---|
| `"worker_inactive"` | Existing worker's runtime status is non-`ready`. |
| `"worker_heartbeat_stale"` | Heartbeat age ≥ stale threshold. |
| `"healthy_worker_hard_timeout"` | Healthy worker has held the claim past the hard timeout escape hatch. |
| `"lease_expired"` | Catch-all — lease window elapsed and no healthier-path covered the case. |

| `decision.retry_reason` | When set |
|---|---|
| `"same_worker_or_unclaimed"` | No existing claim, or the same worker is re-claiming (likely a retry). |
| `"lease_active"` | Claim is still inside its lease window — wait it out. |
| `"healthy_worker_active"` | Existing worker is healthy and within the hard timeout. |

`reason` is the audit log for "why we yanked the claim"; `retry_reason`
is the explanation a worker can use to back off and try again.

## Goals (encoded in the policy)

1. **Prevent duplicate execution** while a healthy worker is still
   running a long command. The lease + heartbeat freshness + hard
   timeout combination is what makes this safe.
2. **Reclaim quickly from inactive / stale workers.** If a worker
   crashes mid-command, the claim must move to a live worker within
   one stale-heartbeat window.
3. **Keep an eventual hard timeout.** Pathological hung commands (e.g.,
   worker process alive but stuck in a syscall) eventually get
   reclaimed regardless of liveness, so playbooks don't stall
   indefinitely.

## Where it's called from

- The claim endpoint when a worker requests a (possibly conflicting)
  claim.
- [Command Reaper](command_reaper) republishes notifications that flow
  back through the claim endpoint, where this function decides what
  happens for already-claimed rows. The reaper itself never inspects
  the decision — it just lets the endpoint sort it out.

## Related

- [Command Reaper](command_reaper) — the periodic reaper that
  republishes orphaned/stranded commands; defers to this policy
- [Frames](frames) — frame leases use a similar (but distinct) lease
  arbitration; same conceptual pattern at a different granularity
- [Event Store](event_store) — `command.claimed` and `command.reclaimed`
  events emitted at the endpoint write here
