# Subsystem — Account identity & proxy spreading ⭐

> **Last verified:** 2026-06-20 (target design, pre-build). Part of the
> [unified blueprint](../blueprint.md). This is the **most operator-sensitive**
> subsystem: it decides how 1k–5k Telegram accounts share ~10 residential exit IPs
> without getting banned.

## The problem (the math that drives the whole design)

| Quantity | Today / target |
|---|---|
| Residential proxies (physical phones) | **~10 max** (hardware-bound; may grow later) |
| Telegram session accounts | **1,000 → 5,000** (500–1k checkers + claimers growing) |
| ⇒ accounts **per residential IP** | **~100–500** |

So two naïve models are **off the table**:

- ❌ **One sticky port per account** — impossible (only ~10 ports exist, not 5,000).
- ❌ **Round-robin / rotate per request** — an account that hops IPs is Telegram's
  **#1 ban signal**. Never rotate a live account's IP.

## The model — sticky-per-account on a *shared* pool, spread on two axes

Every account is **pinned for life** to exactly one `{proxy, app}` pair, assigned
once at login and never churned:

- **proxy** = one of the ~10 residential SOCKS5 ports (one phone / one egress IP).
- **app** = one `telegram_apps` row (api_id/api_hash) — a second identity axis.

New accounts are **load-balanced** across both axes so no single `(IP, app)`
fingerprint carries too many accounts. Assignment is **role-aware**: claimers do
*write* actions (create channel + set username → high ban risk) so they get **lower
density / better IPs**; checkers only *resolve* (read) so they tolerate **higher
density**.

```mermaid
flowchart TB
  classDef new fill:#c9f7f0,stroke:#00897b,color:#06403a,stroke-width:3px
  classDef keep fill:#d6f5d6,stroke:#2e7d32,color:#14391b
  classDef ext fill:#e8e0ff,stroke:#5e35b1,color:#2a1a52

  subgraph PM["📱 proxy-manager (Go · Xray VLESS-reverse) — separate service"]
    direction LR
    PH1["phone 1<br/>SOCKS5 :11001<br/>residential IP A"]:::ext
    PH2["phone 2<br/>SOCKS5 :11002<br/>residential IP B"]:::ext
    PHN["… ≤ ~10 ports<br/>(grows w/ phones)"]:::ext
    PAPI["REST: GET /api/proxy · /api/stats<br/>(health via neutral target)"]:::ext
  end

  subgraph BAL["⚖️ login-time assigner (UDV2 backend)"]
    POL["policy: balanced × role-aware × sticky<br/>density cap per proxy · per app"]:::new
  end

  subgraph DB["⚙️ UDV2 Postgres"]
    PROXREG[("proxies · NEW registry<br/>id · host · port · user/pass · role_hint<br/>healthy · account_count · synced from API")]:::new
    APPS[("telegram_apps · role pool (0069)<br/>api_id/api_hash · role∈checker/claimer/both<br/>grow to N pairs for 5k accounts")]:::keep
    SESS[("telegram_sessions<br/>+ proxy_id (sticky) · api_id (sticky app)<br/>role · is_premium · holds · caps (0030/0069)")]:::keep
  end

  subgraph FLEET["🤖 managed fleet (VPS)"]
    CHK["checker ×500–1k<br/>high density OK (read-only)"]:::keep
    CLM["claimer ×M (grows)<br/>low density (write = ban risk)"]:::keep
  end

  PAPI -. "sync every 60s" .-> PROXREG
  POL --> PROXREG
  POL --> APPS
  POL --> SESS
  SESS -->|"resolve socks5h://user:pass@host:port<br/>(lib/proxy.py precedence: per-session DB first)"| CHK
  SESS --> CLM
  CHK -->|"sticky port"| PH1
  CLM -->|"sticky port"| PH2
```

## Login-time assignment (your `/login` vision, made concrete)

This is an **extension of the existing** `account_bot/login_flow.py` (which already
picks an app + applies a proxy at login — today a *single global* proxy). The change:
swap the single global proxy for a **sticky one drawn from the pool**, and persist it.

```mermaid
sequenceDiagram
  autonumber
  participant OP as Operator (bot /login)
  participant LB as login broker (account_bot)
  participant API as UDV2 backend
  participant PM as proxy-manager API
  participant DB as Postgres

  OP->>LB: /login +62812… · role = checker|claimer
  LB->>API: request {app, proxy} for new account (role)
  API->>DB: pick app — least-loaded telegram_apps WHERE role∈{role,both}
  API->>DB: pick proxy — least-loaded healthy proxy, role-aware density cap
  Note over API,DB: balanced + sticky; operator MAY override either pick
  API-->>LB: {api_id, api_hash, proxy host:port:user:pass}
  LB->>PM: (login OTP request goes OUT via the assigned residential IP)
  LB->>DB: on success → telegram_sessions row<br/>(encrypted session, api_id, proxy_id, role, caps)
  Note over DB: assignment is now FROZEN — never churned while the account lives
```

## The 5 facts

| Fact | Value |
|---|---|
| **Input** | a freshly-logged-in account (phone + role) from `account_bot`; the live proxy pool from proxy-manager `/api/proxy` |
| **Output** | a `telegram_sessions` row with a **frozen** `{proxy_id, api_id}` pair; updated per-proxy/per-app `account_count` |
| **Trigger** | operator `/login` (new account); proxy-pool health sync (60s); a *permanently* dead proxy (rare, controlled rehome) |
| **Cadence** | assignment = once per account, at login. Pool health re-sync = 60s. Re-balance = never automatic (stickiness wins) |
| **Limit** | ~10 residential IPs; density cap per proxy (role-aware); per-account daily caps (`DAILY_CHECK_CAP`, `MAX_DAILY_CLAIMS`, holds 9/19) already enforced (0069) |

## Assignment policy (the knobs)

- **Density cap per proxy** — soft max accounts/IP, separate for checker vs claimer
  (e.g. checker 400, claimer 60). When all proxies hit cap, **block new logins** with a
  clear "add a phone or raise cap" message rather than over-stuffing one IP.
- **App fan-out** — keep accounts-per-`telegram_apps` row under a cap too; when the app
  pool is saturated, prompt to add api_id/hash pairs (my.telegram.org). Both axes spread.
- **Role-aware weighting** — claimers prefer the **healthiest, least-loaded** proxies;
  checkers fill the remainder. Tune via `role_hint` on the `proxies` row.
- **Stagger** — don't let all N accounts on one IP fire simultaneously; the fleet's
  existing lease cadence + caps already spread activity over the day.

## Failure handling — **pause, do not rehome**

```mermaid
flowchart LR
  D{"proxy unhealthy?<br/>(proxy-manager /api/stats)"} -->|"transient (blip)"| W["keep accounts assigned<br/>fleet retries / backs off"]
  D -->|"down > grace"| P["PAUSE its accounts<br/>(mark sessions unhealthy, stop leasing)<br/>NO rehome — preserve sticky IP"]
  D -->|"permanently dead<br/>(operator confirms)"| R["controlled, logged rehome<br/>to a new proxy (accepts 1 IP change)"]
```

Rehoming churns an account's IP — the exact ban trigger we avoid. So a flaky proxy
**pauses** its cohort (they resume when it returns); only an operator-confirmed *dead*
phone triggers a one-time, audited rehome.

## What already exists vs what's new

| Piece | Status |
|---|---|
| `telegram_sessions.{api_id, proxy_host, proxy_port, proxy_type}` | ✅ exists (migration `0030`) |
| `telegram_apps.role` (checker/claimer/both) + per-account `is_premium/holds/assigns_today` caps | ✅ exists (migration `0069`) |
| `login_flow.py` picks app + applies proxy at login | ✅ exists (single global proxy today) |
| `lib/proxy.py` precedence `per-session DB → dashboard cfg → env` | ✅ exists |
| **`proxies` registry** (pool mirror + health + assignment) | 🔜 **NEW** — needs `REGISTRY.md` row + migration (fabel) |
| `telegram_sessions.proxy_id` FK + login-time **balanced/role-aware** assigner | 🔜 **NEW** — extend the assigner + persist sticky pick |
| proxy-manager `/api/proxy` sync job | 🔜 **NEW** — 60s health/pool sync into `proxies` |

## Open items for the build HANDOFF
- **Credential handling** — proxy SOCKS5 `user:pass` come from proxy-manager per port.
  Store them in `proxies` (encrypted?) or fetch-on-resolve? (Existing pattern keeps
  proxy creds in env; per-port creds break that — decide storage + redaction.)
- **proxy_id vs proxy_host/port** — add a `proxy_id` FK (clean) or keep using the
  existing `proxy_host/port` columns (zero migration)? Recommend `proxy_id` FK for the
  registry join + density accounting.
- **Manual fallback** — if the proxy-manager API integration slips, the same sticky
  model works with operator-created proxies picked by hand at `/login` (only the
  auto-sync differs). Ship the model first, automate the sync second.

> Invariant added by this subsystem (see [lifecycle-and-invariants](lifecycle-and-invariants.md)):
> **account identity is sticky** — never churn a live account's proxy IP or app;
> **proxy-down ⇒ pause, not rehome**.
