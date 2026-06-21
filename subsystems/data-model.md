# Subsystem — Data model (reconciled ER + fate-map)

> **Last verified:** 2026-06-20 (target design). Part of the
> [unified blueprint](../blueprint.md). This is the **schema north-star** after
> reconciling the three repos. Current-state truth still lives in
> `docs/DATA-MODEL.md` (verified migration 0079); this file describes the **target**
> and is what the build HANDOFF implements toward.

## Single-source law (unchanged, restated)

1. **`usernames` (flat PK) = the one current-status truth.** Status `unchecked →
   available/taken/invalid/error → claimed → nft` (**nft absorbing**).
2. **`username_events` = the one dated history** (unified from `username_status_events`
   ⊕ `checker_claim_events` ⊕ `checks` ⊕ `claimer_claim_events`).
3. Everything else **references** the hub — `claims`, `ton_nft_*`, `claim_intents`,
   `fragment_*` never *own* status.
4. **Inventory = `claims`** (claimed + imported) + on-chain NFT-in-my-wallet.
   `listings`/`seller_accounts` dropped.
5. **SOLD = `wallet_sale_events`** (TON to my wallet, buyer ∉ my watch_only), never a
   bare `claimed→nft` flip.

## Core ER — hub + branches + the reconciled market/fleet stores

```mermaid
erDiagram
    USERNAMES ||--o{ USERNAME_EVENTS : "history (on change)"
    USERNAMES ||--o{ USERNAME_SCORE_EVENTS : "score over time"
    USERNAMES ||--o{ USERNAME_DEMAND_EVENTS : "demand over time"
    USERNAMES ||--o{ USERNAME_TAGS : "tagged"
    USERNAMES ||--o{ CLAIMS : "claimed via"
    USERNAMES ||--o{ CLAIM_INTENTS : "queued for"
    USERNAMES ||--o{ TON_NFT_ITEMS : "minted as"
    USERNAMES ||--o{ WALLET_SALE_EVENTS : "sold in"
    USERNAMES ||--o{ FRAGMENT_EVENTS : "market events"
    USERNAMES ||--o| FRAGMENT_DEMAND : "demand rollup"

    TON_NFT_ITEMS ||--o{ TON_NFT_TRANSFERS : "moved"
    TON_NFT_ITEMS ||--o{ TON_NFT_AUCTIONS : "auctioned"

    TELEGRAM_APPS ||--o{ TELEGRAM_SESSIONS : "api_id pool (role)"
    PROXIES ||--o{ TELEGRAM_SESSIONS : "sticky egress IP"
    WALLET_GROUPS ||--o{ WATCHED_WALLETS : "contains"
    WATCHED_WALLETS ||--o{ WALLET_SALE_EVENTS : "observes"

    USERNAMES {
        text username PK "lowercase a-z0-9_"
        text status "enum, nft absorbing"
        int priority "tier × demand"
        timestamptz checked_at
        real result_score "100% filled"
        real demand_score "from fragment_demand (Q2)"
        real expected_price_ton
    }
    FRAGMENT_EVENTS {
        text id PK "type:nft_address:lt — written by fragment-monitor"
        text event_type "mint/bid/sale/offer/auction"
        text username FK
        bigint lt
        bigint amount_nano
        timestamptz emitted_at
    }
    FRAGMENT_DEMAND {
        text username PK "rollup — written by backend segment.rs"
        text lang "pinyin/hanzi/en/id (meaning)"
        int bids
        int sales
        bigint peak_amount_nano
    }
    TON_NFT_ITEMS {
        text address PK "0:hex — written by fragment-monitor"
        text username FK
        text owner_address
        bigint sale_price_nano
    }
    PROXIES {
        bigint id PK "NEW — residential pool mirror"
        text host
        int port
        text role_hint "checker/claimer/both"
        bool healthy
        int account_count "density accounting"
    }
    TELEGRAM_SESSIONS {
        text phone PK
        bigint api_id FK "sticky app (spread axis)"
        bigint proxy_id FK "sticky IP (spread axis) — NEW"
        text role "checker/claimer"
        bool is_premium
        int holds "cap 9/19"
    }
    WALLET_SALE_EVENTS {
        bigint id PK
        text username FK
        numeric ton_amount "SOLD price proof"
        text buyer_address
    }
```

## Fate-map — reconciled (what changed from the old blueprint)

```mermaid
flowchart TB
  classDef root fill:#fff4bf,stroke:#c79a00,color:#3d2f00,stroke-width:3px
  classDef keep fill:#d6f5d6,stroke:#2e7d32,color:#14391b
  classDef new fill:#c9f7f0,stroke:#00897b,color:#06403a,stroke-width:3px
  classDef owner fill:#dbe9ff,stroke:#1565c0,color:#0d2a4d,stroke-width:2px
  classDef gone fill:#ffe1e1,stroke:#c62828,color:#5a1717,stroke-dasharray:5 3

  subgraph HUB["🌳 HUB"]
    U["usernames · 3.3M · ROOT"]:::root
    CNT["username_status_counts · cache 60s"]:::keep
  end
  subgraph HIST["🕓 HISTORY — unified (Q2-A)"]
    H["username_events = status_events ⊕ checker_claim_events ⊕ checks ⊕ claimer_claim_events"]:::new
    SE["username_score_events · NEW"]:::new
    DE["username_demand_events · NEW"]:::new
  end
  subgraph MARKET["💎 MARKET — owner FLIPPED to fragment-monitor"]
    NI["ton_nft_items · 562k · absorbing"]:::owner
    NT["ton_nft_transfers · 1.65M"]:::owner
    NA["ton_nft_auctions · 636k"]:::owner
    SS["ton_sync_state · cursor"]:::owner
    FE["fragment_events · UN-DROPPED<br/>(fragment-monitor canonical log)"]:::owner
    FD["fragment_demand · UN-DROPPED<br/>(backend rollup + segment.rs lang/meaning)"]:::new
  end
  subgraph INV["🎯 INVENTORY = claims"]
    CL["claims · ONE write path"]:::keep
    CI["claim_intents"]:::keep
  end
  subgraph WAL["💰 WALLET / SOLD (UDV2 owns)"]
    WSE["wallet_sale_events · SOLD truth"]:::keep
    WW["watched_wallets · groups · seed_vaults · auto_transfers · destinations"]:::keep
  end
  subgraph FLT["🤖 FLEET / IDENTITY"]
    JOBS["jobs · queue"]:::keep
    SESS["telegram_sessions +proxy_id"]:::keep
    APPS["telegram_apps · role pool"]:::keep
    PX["proxies · NEW registry"]:::new
  end
  subgraph RM["🗑️ REMOVED"]
    R1["listings · seller_accounts"]:::gone
    R2["AI lane: trend_tokens · llm/nim · agent-gen · Riva"]:::gone
    R3["tag morphology 9.8M (derivable)"]:::gone
    R4["fragment_actors + remaining 0-row dead tables"]:::gone
  end

  U --> H
  U --> NI
  U --> FE
  FE --> FD
  FD --> U
  U --> CL
  U --> WSE
  PX --> SESS
  APPS --> SESS
  U -.-> CNT
```

## Producer → consumer ownership (the cross-repo contract)

| Store | **Writer (target)** | Reader | Change vs old docs |
|---|---|---|---|
| `ton_nft_items / _transfers / _auctions / ton_sync_state` | **fragment-monitor** | backend (scoring, joins, status flips) | ⚠️ **owner flipped** — UDV2 NFT-explorer write paths deleted |
| `fragment_events` | **fragment-monitor** (`id` PK, `ON CONFLICT DO NOTHING`) | backend `fragment.rs` rollup + forum alerts | ⚠️ **un-dropped** (was "dead 0-row → drop") |
| `fragment_demand` | **backend** (rollup + `segment.rs` lang/meaning) | demand_score, alerts, scoring | ⚠️ **un-dropped**; feeds `usernames.demand_score` (Q2) |
| `fragment_actors` | — | — | **dropped** (FM plan doesn't write it; revisit for buyer/seller SOLD intel) |
| `wallet_sale_events` + wallet automation | **UDV2** (wallet_scan) | SOLD discrimination, sweeps | unchanged — fragment-monitor's *global* sales ≠ my SOLD |
| `proxies` | **UDV2** (sync from proxy-manager API) | login assigner, fleet resolve | 🔜 **NEW store** (registered, migration pending) |
| `telegram_sessions` (+`proxy_id`) / `telegram_apps` | **UDV2** (login-time assigner) | checker/claimer fleet | extends 0030/0069 |

> **No-double-count rule survives:** demand/affix mining reads `fragment_demand`
> **only** — never join it with `ton_nft_*` for weights (REGISTRY anti-pattern).

## New store justification (for `REGISTRY.md` + the migration gate)

**`proxies`** — canonical store for the residential proxy pool + per-account sticky
assignment + density accounting. *Why not an existing store:* proxy-manager keeps its
own SQLite, which is **not** in the shared `username_dashboard_v2` Postgres, and the
**assignment/stickiness/health** decisions are a UDV2-domain concern (the fleet, not the
bridge, owns "which account uses which IP"). `telegram_sessions.proxy_host/port` holds
the *resolved endpoint* per account but cannot express the *pool* (health, capacity,
role_hint) needed to balance — hence a small registry table + a `proxy_id` FK.

## Open items for the build HANDOFF
- `0080_*` migration (fabel): create `proxies`, add `telegram_sessions.proxy_id`, plus
  any columns fragment-monitor needs (verify against `0010/0031/0058/0059`).
- LISTEN/NOTIFY vs poll for the backend to pick up new `fragment_events`.
- Whether fragment-monitor writes all `ton_nft_*` or only `ton_nft_items` + `fragment_events`
  with the backend deriving transfers (FM plan open-Q #2).
