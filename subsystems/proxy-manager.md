# Subsystem — proxy-manager (residential-IP bridge)

> **Last verified:** 2026-06-20 (target design). Part of the
> [unified blueprint](../blueprint.md). Separate repo: `proxy-manager`
> (Go · Gin · Xray-core). Production-ready v2.0.0 (Xray VLESS-reverse + REALITY +
> Vision). Consumed by [account-identity-and-spreading](account-identity-and-spreading.md).

## What it is

A *residential-IP bridge*: Android phones on home WiFi (residential IPs) tunnel **out**
to the VPS over **Xray VLESS-reverse + REALITY + Vision** (the "mux"-class multiplexing),
so VPS-based consumers (the managed checker/claimer fleet) egress from a **residential
IP** instead of the datacenter IP — minimizing Telegram bans. Each phone is exposed to
consumers as **one authenticated SOCKS5 port** on the VPS.

```mermaid
flowchart TB
  classDef ext fill:#e8e0ff,stroke:#5e35b1,color:#2a1a52
  classDef keep fill:#d6f5d6,stroke:#2e7d32,color:#14391b
  classDef new fill:#c9f7f0,stroke:#00897b,color:#06403a,stroke-width:3px

  subgraph PHONES["📱 ~10 Android phones (home WiFi · residential IPs)"]
    C1["xray client → VLESS-reverse<br/>flow xtls-rprx-vision · REALITY"]:::ext
  end
  subgraph PMVPS["🖥️ proxy-manager VPS (host networking)"]
    REG["xray inbound :443 — VLESS-reverse registrations<br/>(REALITY: mimics microsoft.com TLS)"]:::ext
    S1["SOCKS5 :11001 (auth) → reverse tag → phone 1"]:::ext
    S2["SOCKS5 :11002 (auth) → reverse tag → phone 2"]:::ext
    API["REST (Bearer): /api/proxy · /api/proxy/:id/check · /api/stats<br/>health = TCP-CONNECT to NEUTRAL target (Google, never Telegram)"]:::ext
    SQLITE[("SQLite — pool of proxies (its own store)")]:::ext
  end
  subgraph UDV2["⚙️ UDV2 backend"]
    SYNC["proxy sync job (60s)"]:::new
    PROXREG[("proxies registry (mirror)")]:::new
  end
  subgraph FLEET["🤖 managed fleet (VPS)"]
    CHK["checker / claimer<br/>socks5h://user:pass@pm-host:PORT"]:::keep
  end

  C1 -->|"dials out (NAT traversal)"| REG
  S1 -. routes to .-> C1
  S2 -. routes to .-> C1
  API --> SQLITE
  API -. "GET /api/proxy (pool + health)" .-> SYNC --> PROXREG
  CHK -->|"sticky port (assigned per account)"| S1
```

## The 5 facts

| Fact | Value |
|---|---|
| **Input** | phone registrations (VLESS-reverse to :443); admin REST calls to create/list proxies |
| **Output** | per-phone **SOCKS5 port** (`socks5h://user:pass@host:PORT`) with a residential egress; health/status via `/api/proxy` + `/api/stats` + Prometheus |
| **Trigger** | phone connects/reconnects; operator creates a proxy; health-checker probes each port (neutral target) on a cycle |
| **Cadence** | continuous tunnels; health probe every cycle with hysteresis (offline after N consecutive misses) |
| **Limit** | **~10 phones = ~10 residential IPs** (hardware-bound); port range 11000–19999; **no rotation, no per-session affinity** — the consumer owns account→port |

## What UDV2 must own (this is the integration line)
proxy-manager is a **generic bridge** — it does **not** know about Telegram sessions.
UDV2 owns:
- **The account→port map** — sticky per account, balanced, role-aware
  (see [account-identity-and-spreading](account-identity-and-spreading.md)).
- **A `proxies` registry** mirroring `/api/proxy` (host, port, creds, healthy,
  account_count, role_hint), refreshed ~60s.
- **Pause-not-rehome** on a down proxy (preserve sticky IPs).

## Deployment placement (important)
proxy-manager uses **host networking** to bind **:443** (VLESS-reverse inbound) + the
SOCKS port range. The UDV2 backend sits behind **Cloudflare → nginx on :443** on its own
VPS. **:443 collides**, so proxy-manager runs on a **separate host** (its own VPS /
domain, e.g. `proxy.*`). The managed fleet dials proxy-manager's SOCKS ports across the
network; standalone (HP) checkers don't need it (they *are* residential). See
[deployment-topology](deployment-topology.md).

## Xray config shape (reference)
- **Server (VPS):** one VLESS inbound :443 (REALITY + `xtls-rprx-vision`) with **all
  phones as reverse-tagged clients**; **N SOCKS inbounds** (one per port), each auth'd
  and routed into its phone's reverse tag; freedom outbound.
- **Phone:** single VLESS outbound with `reverse` (dials VPS, NAT-traverses, serves
  traffic back out its residential `freedom` egress). BBR + TFO tuned.

## Open items for the build HANDOFF
- **Credential storage** — `/api/proxy` returns per-port `user:pass`; decide where UDV2
  keeps them (encrypted in `proxies`? fetch-on-resolve?) and how they're redacted in logs.
- **API auth** — store the proxy-manager Bearer token in `app_settings` (not env-only?)
  alongside the existing dashboard proxy settings.
- **Scale headroom** — at ~100–500 accounts/IP, validate residential tolerance per phone;
  the model scales by **adding phones**, not by rotating (which bans).
