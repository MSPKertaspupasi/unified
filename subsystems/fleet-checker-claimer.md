# Subsystem — Fleet (checker & claimer, Pyrogram)

> **Last verified:** 2026-06-20 (target design). Part of the
> [unified blueprint](../blueprint.md). The 24/7 engine: scheduler fills the queue,
> checker/claimer agents lease and act. Identity (app + proxy per session) comes from
> [account-identity-and-spreading](account-identity-and-spreading.md).

## The loop (who talks to whom)

```mermaid
sequenceDiagram
  autonumber
  participant SCH as Scheduler (tier cadence)
  participant Q as Job queue (SKIP LOCKED)
  participant CHK as Checker (Pyrogram ×N)
  participant PXY as proxy-manager SOCKS5 (sticky per session)
  participant TG as Telegram MTProto
  participant DB as usernames hub
  participant CLM as Claimer (Pyrogram ×M)
  participant OP as Bot / alerts

  loop per tier cadence
    SCH->>Q: enqueue checks (priority = tier × demand_score)
  end
  loop nonstop, all workers
    CHK->>Q: lease batch (cap-aware + flood-aware, status='pending')
    Note over CHK,PXY: resolve {api_id app, proxy_id IP} from telegram_sessions (sticky)
    CHK->>PXY: probe via assigned residential port
    PXY->>TG: MTProto resolve
    TG-->>CHK: available / taken / invalid / error
    CHK->>DB: set status + checked_at; append username_events ON CHANGE
    alt became available AND auto-claim ON
      DB->>Q: enqueue claim_intent
      CLM->>Q: lease intent
      CLM->>PXY: create channel → assign @username (claim = free, NOT buy)
      PXY->>TG: MTProto channel ops
      CLM->>DB: status=claimed + claims ledger + event
      CLM->>OP: 🔔 claimed @name
    else available, auto-claim OFF
      DB->>OP: 🔥 alert "available — claim?"
    end
  end
```

## The 5 facts

| Fact | Value |
|---|---|
| **Input** | leased job batches from `jobs` (SKIP LOCKED, `status='pending'`); each worker's sticky `{app, proxy}` from `telegram_sessions` |
| **Output** | `usernames.status` + `checked_at` updates, `username_events` on change; `claims` ledger + `claim_intents` for claimer |
| **Trigger** | scheduler enqueues per tier (high/med/low/inactive); claimer triggered by available + auto-claim ON, or operator one-tap |
| **Cadence** | continuous lease loop; counters bumped **before** send so a Telegram flood can't corrupt state |
| **Limit** | per-account `DAILY_CHECK_CAP` (checker) · `MAX_DAILY_CLAIMS` (~7) + holds 9/19 + cooldown-after-2 (claimer); `flood_until`; sticky proxy density |

## Unified remote agent (one binary, role from JWT)
One Pyrogram binary; **`token_type`** in the JWT picks the role (checker / claimer /
both). Lease loop gates on **daily cap + `flood_until` + cooldown** before each action.
Two deploy modes (GLOSSARY §A):
- **managed (VPS)** → routes via proxy-manager residential ports; CI/CD; no self-update.
- **standalone (HP)** → the phone's own residential IP (no proxy); self-updates on restart.

## Invariants this subsystem upholds
- **claim ≠ buy** — claimer *assigns* a free @username to a channel; it never touches
  TON/Fragment. Never cross the sale stream into the claim queue.
- **nft absorbing** — lease query skips `status IN ('nft','claimed')`.
- **dequeue filter** — always `WHERE status='pending'` (partial index).
- **demand ordering** — `ORDER BY ... demand_score DESC NULLS LAST` (self-healing on
  empty demand); demand_score source = [demand-and-scoring](demand-and-scoring.md).
- **sticky identity** — a session keeps its `{app, proxy}`; the fleet never rotates it.
