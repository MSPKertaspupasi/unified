# Subsystem — Deployment topology

> **Last verified:** 2026-06-20 (target design). Part of the
> [unified blueprint](../blueprint.md). **Three repos, one shared database**, behind
> Cloudflare, deployed by **image pull** (never built on the VPS).

## Topology

```mermaid
flowchart TB
  classDef gh fill:#ededed,stroke:#9e9e9e,color:#333
  classDef be fill:#d6f5d6,stroke:#2e7d32,color:#14391b
  classDef fm fill:#dbe9ff,stroke:#1565c0,color:#0d2a4d
  classDef pm fill:#e8e0ff,stroke:#5e35b1,color:#2a1a52

  subgraph GH["GitHub (3 repos → 3 CI pipelines)"]
    R1["username-telegram"]:::gh
    R2["fragment-monitor-rs"]:::fm
    R3["proxy-manager"]:::pm
    GHCR[("GHCR · image sha-<short> immutable (private)")]:::gh
  end
  R1 --> GHCR
  R2 --> GHCR
  R3 --> GHCR

  subgraph CF["☁️ Cloudflare — DNS · TLS · WAF"]
    CFP["app domain"]:::gh
  end

  subgraph VPS1["🖥️ App VPS (Contabo) — docker compose"]
    NGINX["nginx :443 (TLS edge)"]:::be
    BE["backend (Axum) — API + Bot + Scheduler + Wallet/SOLD"]:::be
    PG[("postgres — username_dashboard_v2 (SHARED)")]:::be
    RD[("redis")]:::be
    FMS["fragment-monitor (compose profile 'fragment')<br/>writes ton_nft_* + fragment_events → PG"]:::fm
    subgraph SESS["session services (track :main, restart only on own change)"]
      CKR["udv2-checker · Pyrogram"]:::be
      CLR["udv2-claimer · Pyrogram"]:::be
      ACC["account-bot · login flow"]:::be
    end
  end

  subgraph VPS2["🖥️ Proxy VPS (host networking) — separate (binds :443 VLESS)"]
    PMG["proxy-manager (Go + Xray) — VLESS-reverse :443 + SOCKS5 ports"]:::pm
  end

  subgraph NET["🌐 external"]
    TG["Telegram MTProto"]:::gh
    TON["TonAPI / Fragment (public)"]:::gh
    PHONES["📱 ~10 residential phones"]:::pm
  end

  GHCR -->|"deploy.sh PULL (no build on VPS)"| BE
  GHCR --> FMS
  GHCR --> PMG
  CFP --> NGINX --> BE
  BE --> PG
  BE --> RD
  FMS --> PG
  CKR -->|"WS + JWT(token_type)"| BE
  CLR --> BE
  ACC --> BE
  CKR -->|"socks5h sticky port"| PMG
  CLR --> PMG
  PHONES -->|"VLESS-reverse"| PMG
  PMG --> TG
  FMS --> TON
  BE -->|"GET /api/proxy (60s sync)"| PMG
```

## The 5 facts

| Fact | Value |
|---|---|
| **Input** | merged `main` per repo → CI builds + pushes immutable `sha-<short>` images to GHCR |
| **Output** | running services pulled onto the App VPS (compose) + the Proxy VPS; shared `username_dashboard_v2` Postgres |
| **Trigger** | push to `main` → GitHub Actions → build/push → deploy (pull). Rollback = redeploy old tag |
| **Cadence** | on merge; **session services restart only when their own code changes** (24h Telegram sessions survive backend deploys) |
| **Limit** | VPS **never builds from source** (image missing ⇒ deploy abort, not compile); migrations applied by backend only |

## Why two VPSes
proxy-manager needs **host networking** to bind **:443** (VLESS-reverse) + the SOCKS port
range; the backend already owns **:443** behind Cloudflare/nginx on the App VPS. They
**collide**, so proxy-manager runs on its **own host**. The App VPS reaches it over the
network (`GET /api/proxy` sync + the fleet's `socks5h://` dials).

## Conventions (unchanged)
- **CI/CD deploys** — push to `main`; do not manually rsync/ssh-build the VPS.
- **fragment-monitor** joins UDV2's compose under `profiles: ["fragment"]`,
  `depends_on: postgres (service_healthy)`, runtime sqlx (no migrations at build).
- **Schema is backend-owned** — fragment-monitor & proxy-manager author **no** migrations
  against the shared DB; the `0080_*` takeover migration is fabel's.
- **Observability** (opt-in profile): Prometheus + Loki + Grafana scrape `/metrics`.
