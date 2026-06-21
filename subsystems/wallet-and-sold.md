# Subsystem — Wallet automation & SOLD detection

> **Last verified:** 2026-06-20 (target design). Part of the
> [unified blueprint](../blueprint.md). **UDV2-owned** and distinct from
> [fragment-monitor](fragment-monitor.md): this watches **my** wallets; fragment-monitor
> watches the **global** market. Encodes **Law ④** (SOLD = wallet proof).

## Wallet automation cycle

```mermaid
sequenceDiagram
  autonumber
  participant WS as wallet_scan (15m)
  participant CH as TON / tonapi
  participant DB as DB
  participant BS as balance_snapshot (1h)
  participant AT as auto_transfer (5m)
  participant TC as transfer_confirm (1m)
  participant OP as Bot

  WS->>CH: scan watched 'automation' wallets
  CH-->>WS: sale inbound (username + TON)
  WS->>DB: wallet_sale_events (SOLD proof)
  WS->>OP: 💰 resale notify (watched = instant)
  BS->>CH: read balance → watched_wallets.last_balance_nano
  AT->>DB: find balance ≥ min_transfer_balance_nano
  alt nothing fundable (snapshot stale)
    AT->>CH: live re-read (gated balance_freshness_secs=300)
  end
  AT->>CH: sweep → transfer_destinations (split_pct)
  AT->>DB: auto_transfers (pending → confirming)
  TC->>CH: confirm
  TC->>DB: auto_transfers → confirmed/failed
```

## SOLD discrimination (Law ④ — the gate that stops false SOLDs)

```mermaid
flowchart TB
  S{"name flipped claimed → nft?"}
  S -->|"no"| KEEP["still held (inventory)"]
  S -->|"yes"| EV{"wallet_sale_events row?<br/>(real TON into my wallet)"}
  EV -->|"no"| NOTSOLD["NOT sold<br/>(third-party/friend mint) — do not mark SOLD"]
  EV -->|"yes"| BUYER{"buyer ∈ my watch_only wallets?<br/>(address normalized 0: ↔ UQ/EQ)"}
  BUYER -->|"yes"| SELF["self-buy — NOT sold"]
  BUYER -->|"no"| SOLD["✅ SOLD · price = wallet_sale_events TON"]
```

## The 5 facts

| Fact | Value |
|---|---|
| **Input** | watched wallets (`watch_only` / `automation`), tonapi balances + transactions; encrypted seeds for automation |
| **Output** | `wallet_sale_events` (SOLD proof), `auto_transfers` (sweep ledger), `wallet_notifications`; `usernames` flips to `nft` on confirmed SOLD |
| **Trigger** | `wallet_scan` 15m; `balance_snapshot` 1h; `auto_transfer` 5m; `transfer_confirm` 1m |
| **Cadence** | snapshot hourly but sweep every 5m with a **gated live re-read** (300s) so transfers don't stall on stale balance |
| **Limit** | seeds never logged/exported (`wallet_seed_vaults`); cursor reset = explicit operator action; SOLD requires evidence (gated since 0076) |

## Boundary & corroboration
- **SOLD authority stays here** (`wallet_sale_events`). fragment-monitor's global sales can
  **corroborate** price/time but never replace the my-wallet-proceeds proof.
- **Address normalization** (`0:` ↔ `UQ/EQ`) is mandatory — without it a self-buy leaks as
  a false SOLD (the 2026-06-16 bug, evidence-gated in migration 0076).

## Stores (all UDV2-owned, unchanged)
`wallet_groups` · `watched_wallets` · `wallet_scan_state` · `wallet_sale_events` ·
`wallet_seed_vaults` (encrypted) · `auto_transfers` · `transfer_destinations` ·
`wallet_notifications`.
