# Subsystem — Demand & scoring

> **Last verified:** 2026-06-20 (target design). Part of the
> [unified blueprint](../blueprint.md). Encodes **Q2**: `demand_score` is fed by the
> `fragment_demand` rollup (real on-chain sales + language meaning), deterministic, no ML.

## Demand engine (Q2 — what orders the queue)

`demand_score` is the lever that decides **which names the fleet checks/claims first**
(capacity ≪ inventory, so spend it on the hottest names). It is computed **deterministically**
from real market signal — no ML, explainable.

```mermaid
flowchart LR
  classDef owner fill:#dbe9ff,stroke:#1565c0,color:#0d2a4d,stroke-width:2px
  classDef keep fill:#d6f5d6,stroke:#2e7d32,color:#14391b
  classDef root fill:#fff4bf,stroke:#c79a00,color:#3d2f00,stroke-width:3px

  FE["fragment_events<br/>(mints · bids · sales · offers)<br/>written by fragment-monitor"]:::owner
  ROLL["fragment.rs rollup"]:::keep
  SEG["segment.rs<br/>pinyin/hanzi · lang · meaning"]:::keep
  FD["fragment_demand<br/>bids · sales · peak · lang/head/meaning"]:::keep
  WSE["wallet_sale_events<br/>(my realized sales)"]:::keep
  DS["usernames.demand_score<br/>deterministic · NULLS LAST"]:::root
  DEV["username_demand_events<br/>(peak + when)"]:::keep
  Q["checker/claimer queue<br/>priority = tier × demand_score"]:::keep

  FE --> ROLL --> SEG --> FD --> DS
  WSE --> DS
  DS --> DEV
  DS --> Q
```

> **No-double-count** (REGISTRY anti-pattern): demand/affix mining reads `fragment_demand`
> **only** — never join it with `ton_nft_*` for weights.

## Scoring tree (versioned, unchanged)

```mermaid
flowchart TB
  HEAD["scoring version (HEAD)<br/>scoring_versions WHERE is_active · v2.6<br/>bump ⇒ /rescore-all"]
  HEAD --> TOTAL["Total 0..100<br/>0.40·linguistic + 0.35·market + 0.25·aesthetic"]
  HEAD --> DEM["demand_score<br/>deterministic from fragment_demand (+ wallet sales)<br/>ORDERS the fleet queue"]
  HEAD --> EXP["expected_price_ton<br/>resale price prediction (TON)"]
  HEAD --> TRASH["trash (bool)<br/>is_trash() AND no market data"]
```

## The 5 facts

| Fact | Value |
|---|---|
| **Input** | `fragment_demand` (rollup of `fragment_events`) + `wallet_sale_events`; active `scoring_versions` weights |
| **Output** | `usernames.demand_score` (+ `result_score`, `expected_price_ton`, `trash`); `username_demand_events` history |
| **Trigger** | new `fragment_events` (LISTEN/NOTIFY or poll) → rollup → demand recompute; `/rescore-all` on a scoring-version bump |
| **Cadence** | demand updates as market events arrive; scores recomputed on version bump; `value_model_retrain` **OFF by default** (Q4-A optional) |
| **Limit** | scores comparable **only within one `scoring_versions`**; `result_score` already 100% filled; `value_lexicon` empty **by design** |

## Decisions encoded
- **Q2 = `fragment_demand` rollup** — real-sale-driven + language-aware, the operator's
  "dictionary + real past/ongoing sale detection" direction. Still **deterministic**.
- **No AI generation / no ML demand** — the AI lane (Riva/NIM/agent-gen) is removed;
  `value_model_retrain` stays optional and OFF.
- **Version-scoped** — bump `scoring_versions` (new migration, single active row) whenever
  values become non-comparable, then `/rescore-all`.
