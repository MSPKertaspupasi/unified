# Subsystem — fragment-monitor (the TON/Fragment producer)

> **Last verified:** 2026-06-20 (target design). Part of the
> [unified blueprint](../blueprint.md). Separate repo: `fragment-monitor-rs`
> (Rust/Tokio). Shared contract:
> `fragment-monitor-rs/docs/unified/fragment-monitor-unification-plan.md`.

## What it is — and the decision it encodes (Q1)

fragment-monitor becomes the **single source of truth for all TON/Fragment NFT data**,
**replacing** UDV2's in-house NFT-explorer. It stays a **separate service** (not merged
into the backend binary), runs under a **docker-compose profile** in the UDV2 stack, and
writes directly to the **shared `username_dashboard_v2` Postgres via sqlx** — into the
tables the backend already reads. It keeps posting a **raw public market feed** to its
own dedicated **public** Telegram channel.

```mermaid
flowchart TB
  classDef owner fill:#dbe9ff,stroke:#1565c0,color:#0d2a4d,stroke-width:2px
  classDef ext fill:#e8e0ff,stroke:#5e35b1,color:#2a1a52
  classDef keep fill:#d6f5d6,stroke:#2e7d32,color:#14391b
  classDef gone fill:#ffe1e1,stroke:#c62828,color:#5a1717,stroke-dasharray:5 3

  subgraph FM["💎 fragment-monitor-rs (PRODUCER · separate service)"]
    STREAM["stream.rs — TonAPI WS<br/>real-time mints/bids/sales/offers"]:::owner
    ENUM["enumerate.rs (NEW) — TonAPI REST<br/>full ~560k catalog + sale-state diff"]:::owner
    PROC["process.rs — classify + emit"]:::owner
    DBW["db.rs (NEW) — sqlx runtime queries<br/>NO migrations, NO compile-time macros"]:::owner
    TGCH["telegram.rs — raw posts"]:::owner
  end
  subgraph TON["🌐 TonAPI (public — direct, no proxy)"]
    WS["wss://tonapi.io/v2/websocket"]:::ext
    REST["GET /v2/nfts/collections/{id}/items"]:::ext
  end
  subgraph PG["⚙️ shared Postgres (username_dashboard_v2)"]
    NI["ton_nft_items · _transfers · _auctions · ton_sync_state"]:::owner
    FE["fragment_events (id PK · ON CONFLICT DO NOTHING)"]:::owner
  end
  subgraph BE["UDV2 backend (CONSUMER · private)"]
    ROLL["fragment.rs rollup → fragment_demand"]:::keep
    SEG["segment.rs — pinyin/hanzi/lang/meaning"]:::keep
    ALERT["forum-topic Market alerts (lang · meaning)"]:::keep
  end
  PUB["📣 PUBLIC Telegram channel (raw feed)"]:::ext
  subgraph OLD["🗑️ RETIRED in UDV2"]
    X["nft_full_resync · nft_incremental_sync · nft_backfill_history<br/>nft_event_processor write paths · tonapi collection enum"]:::gone
  end

  WS --> STREAM
  REST --> ENUM
  STREAM --> PROC
  ENUM --> PROC
  PROC --> DBW
  PROC --> TGCH --> PUB
  DBW --> NI
  DBW --> FE
  FE -->|"LISTEN/NOTIFY or poll(received_at)"| ROLL
  ROLL --> SEG --> ALERT
```

## The 5 facts

| Fact | Value |
|---|---|
| **Input** | TonAPI **WS stream** (real-time) + TonAPI **REST** collection-items enumeration (catalog). **Direct to tonapi — no residential proxy** (public API; save phones for Telegram MTProto) |
| **Output** | `ton_nft_items / _transfers / _auctions / ton_sync_state` + `fragment_events` in shared PG; **raw posts** to the public channel |
| **Trigger** | WS push (sub-second); REST enumeration sweep (`ENUMERATE_INTERVAL_SECS`, ~30m); reconciler backfill from `lt` cursors |
| **Cadence** | stream = continuous; enumeration = ~30m full sweep (~560 pages); cursors in `ton_sync_state` make both resumable |
| **Limit** | TonAPI key rate limits (reuse `ApiPool` keys); idempotency via `fragment_events` PK + `ton_nft_transfers` UNIQUE + `ton_nft_items` PK |

## What UDV2 retires (the consumer-side work)
- **Delete/disable** `backend/src/jobs/tasks/{nft_full_resync,nft_incremental_sync,nft_backfill_history}.rs`
  and the **write paths** in `tonapi/client.rs` + `services/nft_event_processor.rs`.
- **Keep** the `ton_nft_*` tables (now written by fragment-monitor) and **keep**
  `services/fragment.rs` rollup + `segment::classify` + forum alerts — they just read
  DB-sourced events now (switch `api/v1/ingest.rs` from webhook → DB).
- **Schema stays UDV2-owned**: fragment-monitor runs **no** migrations; any column it
  needs is added by fabel in one idempotent `0080_fragment_monitor_takeover.sql`.

## Boundary with SOLD detection (don't conflate)
fragment-monitor observes the **global** Fragment market (every NFT, every wallet).
That is **not** my SOLD. **SOLD stays UDV2's** `wallet_sale_events` (TON into *my*
watched wallet, buyer ∉ my watch_only) — see [wallet-and-sold](wallet-and-sold.md).
fragment-monitor data can **corroborate** a sale (price/time) but never *replace* the
wallet-proceeds proof (Law ④).

## Open items for the build HANDOFF (from the FM plan, unresolved)
- **LISTEN/NOTIFY vs poll** for the backend to pick up new `fragment_events`.
- Does fragment-monitor write **all** `ton_nft_*`, or only `ton_nft_items` +
  `fragment_events` with the backend deriving transfers? (Plan assumes it writes all.)
- Exact new columns (if any) for `0080_*` — verify against live `0010/0031/0058/0059`.
- **GHCR image name + CI** for fragment-monitor (match `ghcr.io/bayugtt/udv2-backend`
  convention); compose `build:` override for local dev.
- Cutover: run webhook **in parallel** with direct sqlx during Phase 1–2, retire after.
