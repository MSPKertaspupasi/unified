# Subsystem — Surfaces (operator bot · frontend · public channel)

> **Last verified:** 2026-06-20 (target design). Part of the
> [unified blueprint](../blueprint.md). **Three distinct Telegram/UI surfaces** — don't
> conflate them (different tokens, audiences, trust levels).

| Surface | Audience | Trust | Purpose |
|---|---|---|---|
| **Operator Bot** (UDV2, Rust, Bot API long-poll) | you (admin allowlist) | private, fail-closed | day-to-day control plane |
| **Frontend** (React + Vite) | you (auth'd, big screen) | private | deep observability / analysis |
| **Public market channel** ([fragment-monitor](fragment-monitor.md)) | anyone | public, **raw** | live Fragment market feed (signal/marketing) |
| *(account-bot login broker)* | you | private | the `/login` FSM (see [account-identity](account-identity-and-spreading.md)) |

## Operator Bot — control plane

```mermaid
flowchart TB
  BOT(["🤖 Operator Bot — Rust · long-poll<br/>auth: APP__TELEGRAM__ADMIN_IDS + supergroup notify (cache 300s · fail-closed)"])
  BOT --> G1["🚀 FLEET<br/>/sessions /apps · pause/resume/drain<br/>session health · proxy status · /capacity"]
  BOT --> G2["👁️ WATCH & TIERS<br/>/watch glob [tier] · /promote · auto-claim ON/OFF · /preview"]
  BOT --> G3["🎯 CLAIM<br/>🔥 one-tap claim · /autoclaim · /unclaim<br/>manual-claim (phone → app picker)"]
  BOT --> G4["✍️ GENERATE (deterministic)<br/>/genreal · /genword · /gensyllable · /vocab"]
  BOT --> G5["🔐 ACCOUNTS<br/>/login (number → role → app → sticky proxy)<br/>caps · premium"]
  BOT --> G6["📊 STATUS & MARKET<br/>/status · /digest · /budget · /sales · /resale<br/>/demand · /roi · /inventory (from claims)"]
```

## Frontend — observability plane

```mermaid
flowchart TB
  FE(["📊 Frontend — React + Vite"])
  FE --> P1["🏠 Dashboard · status counts · throughput · discovery rate"]
  FE --> P2["🌳 Username tree · one name → full branch history (dd/mm/yy)"]
  FE --> P3["🔎 Usernames · search/filter/sort hub (millions)"]
  FE --> P4["📈 Funnel ROI · generated→checked→available→claimed→SOLD→TON"]
  FE --> P5["🤖 Fleet grid · per-session caps · flood · last-seen · proxy · app"]
  FE --> P6["💹 Demand analytics · time-window peaks (username_demand_events)"]
  FE --> P7["💎 NFT + 💰 Wallets · on-chain items · verified sales · sweeps"]
  FE --> P8["📚 Tags browser · DICT-[country]-[source] · DICT-PLACE · len:"]
```

## The 5 facts

| Fact | Value |
|---|---|
| **Input** | operator commands (bot); auth'd HTTP (frontend); market events (public channel from fragment-monitor) |
| **Output** | fleet/claim/watch actions + alerts (bot); dashboards/drill-downs (frontend); raw market posts (public channel) |
| **Trigger** | operator interaction; `watch_check` 30s + claimer submit + resale notify + daily digest + Alertmanager (14 rules) → bot |
| **Cadence** | bot long-poll continuous; frontend on-demand; public channel as events arrive |
| **Limit** | bot auth fail-closed (allowlist + `getChatAdministrators` cache 300s); `callback_data` ≤ 64 bytes; MarkdownV2 escaping; no AI-gen commands |

## Notes
- **Bot-first ops**: day-to-day runs from the bot; the frontend is for analysis that
  won't fit in chat. Prioritize bot UX.
- The **Fleet grid** now shows each session's **app + sticky proxy** (the new spreading
  axes) and proxy health from the `proxies` registry.
