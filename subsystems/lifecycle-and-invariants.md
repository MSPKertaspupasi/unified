# Subsystem — Lifecycle & invariants (the laws)

> **Last verified:** 2026-06-20 (target design). Part of the
> [unified blueprint](../blueprint.md). The state machine one name moves through, and
> the non-negotiable rules every subsystem upholds.

## Lifecycle of one name (24/7)

```mermaid
stateDiagram-v2
  direction LR
  [*] --> unchecked: generate (dict / pattern / sequence)
  unchecked --> available: checker
  unchecked --> taken: checker
  unchecked --> invalid: checker
  unchecked --> error: checker
  unchecked --> nft: fragment-monitor (UPSERT creates root)

  available --> taken: re-check (tier)
  taken --> available: re-check (tier)
  error --> available: re-check (tier)
  invalid --> available: re-check (tier)

  available --> claimed: claim (auto ON / manual)
  available --> nft: fragment-monitor
  taken --> nft: fragment-monitor

  claimed --> nft: SOLD (foreign buyer + wallet proof)
  claimed --> taken: healthy (still held)
  claimed --> invalid: LOST (account banned)
  claimed --> error: LOST (account banned)

  nft --> [*]: ABSORBING — never leaves

  note right of nft
    claimed→nft = SOLD only if buyer ∉ my
    watch_only wallets AND a wallet_sale_events
    row exists. Else = self-buy / third-party mint.
  end note
```

**Loop:** every non-nft status keeps cycling back to the checker per tier — a name is
never "done" until `claimed` or `nft`. `nft` is **absorbing** (checker skips it).
NFT-status transitions are now driven by **fragment-monitor**, not a UDV2 explorer.

## One write path per branch (the discipline)

```mermaid
flowchart LR
  W["1 · set_change_source(tx, who)<br/>session var: checker/claimer/bot/backfill/fragment-monitor"]
  U["2 · UPDATE usernames SET branch = new"]
  T["3 · trigger record_branch_event<br/>AFTER UPDATE ... WHEN old IS DISTINCT FROM new"]
  E["INSERT *_events (old, new, source, ts)"]
  W --> U --> T -->|"only on real change → cheap"| E
```

Generalize the existing status pattern to all branches (status ✅, score, demand,
check). One write path per branch = single source, **no parallel store**.

## The 4 laws (inviolable)
1. **`nft` absorbing** — terminal, never overwritten.
2. **claim ≠ buy** — assignment (free, Pyrogram) is never the same stream as a Fragment/TON purchase.
3. **One row/name = one current status** — `usernames` is the only status owner.
4. **SOLD = `wallet_sale_events`** (TON to my wallet, buyer ∉ my watch_only, address-normalized) — never a bare `claimed→nft` flip.

## §13 invariants (carry verbatim) + the new one
0. **Single source of truth** — `usernames` = now, `username_events` = history; others reference.
1. `nft` absorbing — no exceptions.
2. claim ≠ buy — never cross sale → claim.
3. SOLD = `wallet_sale_events` (+ address normalization `0:` ↔ `UQ/EQ`).
4. **`NULLS LAST`** — demand ordering tolerant of empty state (self-healing).
5. **Version-scoped scores** — compare `result_score` only within one `scoring_versions`.
6. **Idempotency replay** — duplicate `Idempotency-Key` ⇒ replay stored response.
7. **Cursor discipline** — reset `ton_sync_state`/`wallet_scan_state` = explicit operator action only (2026-05-31 outage lesson).
8. **Dequeue filter** — `status='pending'` always (partial index).
9. **One write path/branch** — `set_change_source` → `UPDATE` → trigger writes event.
10. 🆕 **Sticky identity** — never churn a live account's proxy IP or `telegram_app`;
    **proxy-down ⇒ pause its accounts, not rehome** (rehoming churns the IP = ban risk).
    See [account-identity-and-spreading](account-identity-and-spreading.md).
