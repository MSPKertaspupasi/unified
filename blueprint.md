# BLUEPRINT — UDV2 (Username Dashboard V2)

> **Apa ini.** Cetak-biru *build-ready* untuk seluruh sistem: satu halaman visual
> (Mermaid) yang menggambar **semua subsistem** — database, BOT Telegram
> (checker & claimer via **Pyrogram**), frontend, fleet 24/7, NFT/wallet — dengan
> penjelasan singkat **behavior + lifecycle** tiap bagian.
>
> Ini **menggantikan** mark `⚠️ ASSUMED` dan open-question di
> [TARGET-SYSTEM](TARGET-SYSTEM.md): tiap pilihan dikunci ke **jawaban
> rekomendasi** DESIGN v2 §9 (Q1=A, Q2=A, Q3=A, Q4=A, Q5=resolved, Q6=A, Q7=keep)
> dan koreksi **replica-verified 2026-06-18** (migration-79, 3,320,703 rows) sudah
> dipakai sebagai angka kanonik.
>
> **Stack:** Backend **Rust (Axum/Tokio)** · **PostgreSQL** + **Redis** · **Docker**
> di **VPS (Contabo)** di belakang **Cloudflare**. Remote agent (checker/claimer)
> = **Pyrogram (MTProto)**. Frontend = **React + Vite**. Observability opt-in =
> **Prometheus/Loki/Grafana**.
>
> **4 hukum yang tidak boleh dilanggar:** ① `nft` **absorbing** (terminal, tak
> pernah ditimpa) · ② **claim ≠ buy** · ③ **satu baris/nama = satu status
> sekarang** (hub `usernames` satu-satunya sumber status) · ④ **SOLD wajib bukti
> `wallet_sale_events`** (TON nyata), bukan sekadar flip `claimed→nft`.

---

## 0. Unifikasi 3 repo + indeks subsistem

Blueprint ini sekarang **menyatukan 3 repo**: `username-telegram` (hub/fleet/bot/
frontend/wallet), `fragment-monitor-rs` (produsen NFT/Fragment), `proxy-manager`
(jembatan IP residensial Xray VLESS). Tiap subsistem punya doc detail + mermaid penuh
di [`subsystems/`](subsystems/data-model.md):

| Subsistem | Doc |
|---|---|
| Data model (ER + fate-map reconciled) | [data-model](subsystems/data-model.md) |
| Lifecycle & invariants (4 hukum + §13) | [lifecycle-and-invariants](subsystems/lifecycle-and-invariants.md) |
| ⭐ Account identity & proxy spreading | [account-identity-and-spreading](subsystems/account-identity-and-spreading.md) |
| proxy-manager (Xray VLESS-reverse) | [proxy-manager](subsystems/proxy-manager.md) |
| Fleet checker & claimer (Pyrogram) | [fleet-checker-claimer](subsystems/fleet-checker-claimer.md) |
| fragment-monitor (produsen TON/Fragment) | [fragment-monitor](subsystems/fragment-monitor.md) |
| Demand & scoring | [demand-and-scoring](subsystems/demand-and-scoring.md) |
| Wallet automation & SOLD | [wallet-and-sold](subsystems/wallet-and-sold.md) |
| Surfaces (bot · frontend · public channel) | [surfaces-bot-and-frontend](subsystems/surfaces-bot-and-frontend.md) |
| Deployment topology | [deployment-topology](subsystems/deployment-topology.md) |

> **3 reconsiliasi besar vs versi lama doc ini:** ① NFT-explorer UDV2 → **fragment-monitor
> takeover** (produsen tunggal `ton_nft_*` + `fragment_events`); ② `fragment_events` +
> `fragment_demand` **TIDAK jadi di-drop** (mereka jalur demand · Q2); ③ "Proxy pool
> (SOCKS5) checker-B/claimer-A" → **proxy-manager** (≤~10 HP residensial, port SOCKS5
> sticky per-akun; 5k akun share 10 IP, spread juga via `telegram_apps`).

---

## 1. Sistem dalam satu layar — dua plane

```mermaid
flowchart TB
  OP(["👤 Operator"])

  subgraph CTRL["🎛️ CONTROL PLANE — Telegram Bot (HP, 24/7)"]
    BOT["fleet start/stop · tiers · /watch · auto-claim<br/>manual-claim · login accounts · status · alerts"]
  end
  subgraph OBS["📊 OBSERVABILITY PLANE — Frontend (layar besar)"]
    FE["dashboards · username tree+history · funnel ROI<br/>fleet grid · demand analytics · NFT/wallet · tags"]
  end

  OP -->|"harian, di mana saja"| BOT
  OP -->|"analisis dalam"| FE

  subgraph CORE["⚙️ CORE (always-on · Rust/Axum di VPS)"]
    API["Backend API — Axum/Tokio<br/>API + Bot + Scheduler + NFT/Wallet services"]
    DB[("PostgreSQL<br/>usernames hub + branches")]
    REDIS[("Redis<br/>cache + locks")]
    Q[["Job queue<br/>Postgres SKIP LOCKED"]]
  end
  BOT --> API
  FE --> API
  API --> DB
  API --> REDIS
  API --> Q

  subgraph FLEET["🤖 FLEET — worker 24/7 (mesinnya)"]
    SCHED["Scheduler<br/>tier cadence + backlog"]
    CHK["Checker agents ×N<br/>Pyrogram"]
    CLM["Claimer agents ×M<br/>Pyrogram"]
    NFTX["fragment-monitor<br/>produsen NFT/Fragment · repo terpisah"]
    WALL["Wallet automation<br/>sweep proceeds"]
  end
  SCHED --> Q
  Q --> CHK
  Q --> CLM
  CHK --> DB
  CLM --> DB
  NFTX --> DB
  WALL --> DB

  subgraph EXT["🌐 EXTERNAL"]
    PROXY{{"proxy-manager<br/>≤~10 HP residensial · SOCKS5 sticky per-akun"}}
    TG["Telegram MTProto"]
    TON["TON · tonapi · Fragment"]
  end
  CHK --> PROXY
  CLM --> PROXY
  PROXY --> TG
  NFTX --> TON
  WALL --> TON
```

**Behavior.** Dua plane: **bot** (kontrol harian dari HP) dan **frontend**
(analisis dalam, layar besar). Keduanya hanya bicara ke **Backend API**; semua
kebenaran ada di Postgres (hub `usernames`), Redis untuk cache/lock. **Fleet**
jalan nonstop dari antrian `jobs` (SKIP LOCKED). Scale target: **jutaan nama ×
ratusan akun sesi × 24/7**.

---

## 2. Arsitektur deployment (Docker · VPS · Cloudflare · CI/CD)

```mermaid
flowchart TB
  subgraph GH["GitHub"]
    REPO["main"]
    CI["Actions: CI → build+push → Deploy"]
    GHCR[("GHCR<br/>image sha-&lt;short&gt; immutable (private)")]
  end
  REPO --> CI --> GHCR

  subgraph CF["☁️ Cloudflare"]
    CFP["DNS · TLS · WAF"]
  end

  subgraph VPS["🖥️ VPS (Contabo) — docker compose"]
    direction TB
    NGINX["reverse proxy / TLS edge"]
    BE["backend (Axum)<br/>API + Operator Bot + Scheduler + NFT/Wallet"]
    PG[("postgres-1")]
    RD[("redis-1")]
    subgraph AGENTS["session services (track :main)"]
      CKR["udv2-checker · Pyrogram · managed"]
      CLR["udv2-claimer · Pyrogram · managed"]
      ACC["account-bot · login flow"]
    end
    subgraph OBSP["observability (profile opt-in)"]
      PROM["prometheus"]
      LOKI["loki"]
      GRAF["grafana"]
    end
  end
  GHCR -->|"deploy.sh PULL image (tidak build di VPS)"| BE
  CFP --> NGINX --> BE
  BE --> PG
  BE --> RD
  CKR -->|"WS + JWT(token_type)"| BE
  CLR -->|"WS + JWT(token_type)"| BE
  BE -.scrape /metrics.-> PROM
  PROM --> GRAF
  LOKI --> GRAF

  subgraph HP["📱 HP operator (standalone)"]
    HPC["HP checker · self-update"]
    HPL["hp-claimer · transfer manual"]
  end
  HPC -->|"WS + JWT"| BE
  HPL -->|"WS + JWT"| BE

  subgraph NET["🌐"]
    PXY{{"SOCKS5 proxy pool"}}
    TGM["Telegram MTProto"]
    TONM["TON / tonapi / Fragment"]
  end
  CKR --> PXY
  CLR --> PXY
  HPC --> TGM
  HPL --> TGM
  PXY --> TGM
  BE --> TONM
```

**Behavior + lifecycle.** Deploy = **pull image `sha-<short>`** immutable dari
GHCR; VPS **tidak pernah** build dari source (image hilang ⇒ deploy abort,
bukan compile). Rollback = redeploy tag lama (push-button). **Session services**
(checker/claimer/account-bot) jalur build terpisah, track `:main`, **restart
hanya saat kodenya sendiri berubah** → sesi Telegram 24 jam tidak terganggu oleh
deploy backend. Agent **managed** (VPS) pakai proxy residensial & **tidak
self-update**; **standalone** (HP) pakai IP residensial asli & self-update saat
restart.

---

## 3. Data root — pohon `username` (apa yang dibawa tiap nama)

```mermaid
flowchart LR
  U(["🌳 username<br/>ROOT · flat PK · a-z0-9_"])
  U --> ST["status<br/>NOW: usernames.status<br/>HISTORY: username_events (on change)"]
  U --> CK["check<br/>NOW: checked_at + check_count (tiap probe)<br/>HISTORY: append saat status berubah (R1)"]
  U --> SC["score<br/>NOW: result_score (100% terisi)<br/>HISTORY: username_score_events"]
  U --> DM["demand<br/>NOW: demand_score (deterministik · Q4-A)<br/>HISTORY: username_demand_events (peak + kapan)"]
  U --> CL["claim<br/>NOW: status=claimed + claims ledger<br/>ONE write contract (B6)"]
  U --> NF["nft<br/>ton_nft_* (on-chain)<br/>ABSORBING · UPSERT creates root (B5)"]
  U --> TG["tags<br/>DICT-[country]-[source]<br/>DICT-PLACE-[country] · len:"]
```

**Disiplin.** Tiap cabang punya pola sama: **nilai-sekarang di hub** + **riwayat
append-saat-berubah** (tabel `*_events`, ditandai `source`) yang dipaksa **trigger
DB**. Baca *"sekarang"* dari hub · *"kapan/which"* dari events · *"hitung cepat"*
dari projection cache.

---

## 4. Database — skema target (end-state efisien)

### 4.1 Core ER — hub + cabang + riwayat

```mermaid
erDiagram
    USERNAMES ||--o{ USERNAME_EVENTS : "log (on change)"
    USERNAMES ||--o{ USERNAME_SCORE_EVENTS : "skor over time"
    USERNAMES ||--o{ USERNAME_DEMAND_EVENTS : "demand over time"
    USERNAMES ||--o{ USERNAME_TAGS : "ditag"
    USERNAMES ||--o{ CLAIMS : "diklaim via"
    USERNAMES ||--o{ CLAIM_INTENTS : "diantri untuk"
    USERNAMES ||--o{ TON_NFT_ITEMS : "minted as"
    USERNAMES ||--o{ WALLET_SALE_EVENTS : "terjual di"
    SCORING_VERSIONS ||--o{ USERNAMES : "scope result_score"
    TON_NFT_ITEMS ||--o{ TON_NFT_TRANSFERS : "dipindah"
    TON_NFT_ITEMS ||--o{ TON_NFT_AUCTIONS : "dilelang"
    WALLET_GROUPS ||--o{ WATCHED_WALLETS : "berisi"
    WATCHED_WALLETS ||--o{ WALLET_SALE_EVENTS : "mengamati"
    WATCHED_WALLETS ||--o{ AUTO_TRANSFERS : "disweep dari"
    TRANSFER_DESTINATIONS ||--o{ AUTO_TRANSFERS : "menerima"
    WATCHED_PATTERNS ||--o{ WATCHED_PATTERN_ITEMS : "list"

    USERNAMES {
        text username PK "lowercase a-z0-9_"
        text status "enum unchecked..nft (absorbing)"
        int priority "0 backlog · 5/10 promoted"
        timestamptz checked_at "tiap probe"
        int check_count "denormalized"
        real result_score "100% terisi"
        real demand_score "deterministik (Q4-A)"
        real expected_price_ton
    }
    USERNAME_EVENTS {
        bigint id PK
        text username FK
        text old_status
        text new_status
        text result_note
        text source "checker/claimer/backfill/.."
        timestamptz ts
    }
    CLAIMS {
        bigint id PK
        text username FK
        text status "pending/claimed/taken/invalid/failed"
        text admin_phone "nama HP fisik"
        text app "label app Telegram"
        text note "nama AKUN pemegang (identitas)"
        text source "claimed/imported"
    }
    CLAIM_INTENTS {
        bigint id PK
        text username FK
        text tier
        timestamptz next_attempt_at
    }
    TON_NFT_ITEMS {
        text address PK
        text username FK
        text owner_address
    }
    WALLET_SALE_EVENTS {
        bigint id PK
        text username FK
        numeric ton_amount "bukti harga SOLD"
        text buyer_address
    }
    WATCHED_WALLETS {
        text address PK
        text wallet_mode "watch_only/automation"
        bigint group_id FK
        numeric last_balance_nano
    }
    AUTO_TRANSFERS {
        bigint id PK
        text status "pending/confirming/confirmed/failed"
    }
    USERNAME_TAGS {
        text username FK
        text tag "DICT-* / len:"
    }
    SCORING_VERSIONS {
        int id PK
        bool is_active "satu baris aktif (v2.6)"
    }
```

### 4.2 Inventaris tabel — fate sudah diputuskan (lean)

```mermaid
flowchart TB
  classDef root fill:#fff4bf,stroke:#c79a00,color:#3d2f00,stroke-width:3px
  classDef keep fill:#d6f5d6,stroke:#2e7d32,color:#14391b
  classDef new fill:#c9f7f0,stroke:#00897b,color:#06403a,stroke-width:3px
  classDef cache fill:#e8e0ff,stroke:#5e35b1,color:#2a1a52
  classDef gone fill:#ffe1e1,stroke:#c62828,color:#5a1717,stroke-dasharray:5 3

  subgraph HUB["🌳 HUB"]
    usernames["usernames · 3.3M · ROOT"]:::root
    counts["username_status_counts · cache 60s"]:::cache
  end
  subgraph HIST["🕓 HISTORY — disatukan (Q2-A)"]
    uevents["username_events · old→new · source · ts<br/>= status_events ⊕ checker_claim_events ⊕ checks ⊕ claimer_claim_events"]:::new
    scoreev["username_score_events"]:::new
    demandev["username_demand_events"]:::new
  end
  subgraph TAGS["🏷️ TAGS — slim (R7)"]
    utags["username_tags<br/>DICT-[country]-[source] · DICT-PLACE · len:"]:::keep
  end
  subgraph SCO["📊 SCORE"]
    sv["scoring_versions · aktif=v2.6"]:::keep
    sm["scoring_models"]:::keep
  end
  subgraph INV["🎯 CLAIM = sumber inventory"]
    claims["claims · ONE write path (B6)"]:::keep
    intents["claim_intents"]:::keep
  end
  subgraph CHAIN["💎 NFT / on-chain"]
    items["ton_nft_items · absorbing · ←fragment-monitor"]:::keep
    transfers["ton_nft_transfers · ←fragment-monitor"]:::keep
    auctions["ton_nft_auctions · ←fragment-monitor"]:::keep
    sales["wallet_sale_events · SOLD · ←UDV2 wallet_scan"]:::keep
    syncst["ton_sync_state · cursor · ←fragment-monitor"]:::keep
    fev["fragment_events · log pasar · ←fragment-monitor (UN-DROP)"]:::new
    fdem["fragment_demand · rollup+segment.rs · ←UDV2 (UN-DROP)"]:::new
  end
  subgraph WAL["💰 WALLET automation"]
    wg["wallet_groups"]:::keep
    ww["watched_wallets"]:::keep
    wss["wallet_scan_state"]:::keep
    wsv["wallet_seed_vaults · encrypted"]:::keep
    at["auto_transfers"]:::keep
    td["transfer_destinations"]:::keep
    wn["wallet_notifications"]:::keep
  end
  subgraph WATCH["👁️ WATCH / tiers"]
    wp["watched_patterns"]:::keep
    wpi["watched_pattern_items"]:::keep
  end
  subgraph GEN["✍️ GENERATION — deterministik (R10)"]
    psug["pattern_suggestions"]:::keep
  end
  subgraph FLT["🤖 FLEET / accounts"]
    jobs["jobs · queue"]:::keep
    wh["worker_health"]:::keep
    ctok["checker_tokens"]:::keep
    cltok["claimer_tokens"]:::keep
    sess["telegram_sessions · +proxy_id (sticky)"]:::keep
    appx["telegram_apps · role pool (spread)"]:::keep
    prox["proxies · BARU · pool residensial (sync proxy-manager)"]:::new
    rel["remote_releases"]:::keep
  end
  subgraph SYS["🔐 AUTH / system"]
    au["auth_users / auth_sessions"]:::keep
    aal["auth_audit_log / audit_log"]:::keep
    idem["idempotency_keys"]:::keep
    ff["feature_flags"]:::keep
    appset["app_settings · minus AI keys"]:::keep
  end
  subgraph RM["🗑️ DIBUANG demi efisiensi"]
    r1["listings · seller_accounts (R3)"]:::gone
    r2["lane AI: trend_tokens · llm_provider · nim_client<br/>token_budget · ai_generate · agent-gen · Riva (R10)"]:::gone
    r3["tag morfologi 9.8M + pattern: 2.2M (R7)"]:::gone
    r4["dead 0-row: value_lexicon · generation_jobs<br/>fragment_actors · channel_* · saved_patterns · resale_notify_log · _configs"]:::gone
  end

  usernames --> uevents
  usernames --> scoreev
  usernames --> demandev
  usernames --> utags
  usernames --> claims
  usernames --> items
  usernames -.-> counts
```

**Behavior.** Hub flat-PK tetap (sudah optimal). Riwayat **disatukan jadi satu
log** `username_events`; backfill diambil dari `checker_claim_events` (**1.2M**
transisi nyata), **bukan** dari `checked_at`. **Inventory = `claims`** (incl.
`source='imported'`); `listings`/`seller_accounts` dibuang. **SOLD =
`wallet_sale_events`**. **NFT/Fragment**: produsen tunggal = `fragment-monitor`
(tulis `ton_nft_*` + `fragment_events`); UDV2 pensiunkan NFT-explorer → konsumen.
`fragment_events`+`fragment_demand` **TETAP** (jalur demand · Q2); `proxies` registry
**BARU**. Buang: lane AI (R10), tag morfologi derivable (R7), tabel 0-row mati (kecuali
fragment_events/demand). Detail: [subsystems/data-model](subsystems/data-model.md).

---

## 5. Lifecycle satu nama (state machine, 24/7)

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

  available --> claimed: claim (auto-claim ON / manual)
  available --> nft: fragment-monitor
  taken --> nft: fragment-monitor

  claimed --> nft: SOLD (pembeli asing)
  claimed --> taken: sehat (masih dipegang)
  claimed --> invalid: LOST (akun di-ban)
  claimed --> error: LOST (akun di-ban)

  nft --> [*]: ABSORBING — tidak pernah keluar

  note right of nft
    nft terminal. claimed to nft = SOLD HANYA jika
    buyer bukan watch_only wallet kita DAN ada
    wallet_sale_events row. Selain itu = self-buy.
  end note
  note left of taken
    Untuk nama yang KITA pegang:
    taken = aman · invalid/error = LOST (ban)
  end note
```

**Lifecycle.** `nft` **absorbing** — tidak pernah ditimpa (checker skip `nft` +
`claimed`). Semua status non-nft **terus di-recheck per tier** (loop): nama tidak
pernah "selesai" sampai `claimed` atau `nft`. Untuk nama yang **kita pegang**:
`taken` = sehat, `invalid`/`error` = **LOST**, `claimed→nft` = **SOLD** dengan
syarat bukti di §9.

---

## 6. Mesin 24/7 — checker & claimer (Pyrogram)

### 6.1 Loop fleet (siapa bicara ke siapa)

```mermaid
---
id: ed5b943b-0d24-464d-93cb-a741dfa4303c
---
sequenceDiagram
  autonumber
  participant SCH as Scheduler
  participant Q as Job queue (SKIP LOCKED)
  participant CHK as Checker (Pyrogram ×N)
  participant PXY as SOCKS5 proxy pool
  participant TG as Telegram MTProto
  participant DB as usernames hub
  participant CLM as Claimer (Pyrogram ×M)
  participant OP as Bot / alerts

  Note over SCH: tier high/med/low/inactive dari /watching
  loop per tier cadence
    SCH->>Q: enqueue checks (priority = tier × demand)
  end
  loop nonstop, semua worker
    CHK->>Q: lease batch (cap-aware + flood-aware)
    CHK->>PXY: probe usernames
    PXY->>TG: MTProto resolve
    TG-->>CHK: available / taken / invalid / error
    CHK->>DB: set status + checked_at + append event if changed
    alt jadi available + auto-claim ON
      DB->>Q: enqueue claim_intent
      CLM->>Q: lease intent
      CLM->>PXY: buat channel, assign @username
      PXY->>TG: MTProto channel ops
      CLM->>DB: status=claimed + claims ledger + event
      CLM->>OP: claimed @name
    else available, auto-claim OFF
      DB->>OP: alert available, claim?
    end
  end
```

### 6.2 Internal remote agent (satu binary)

```mermaid
flowchart TB
  subgraph AGENT["🤖 Unified remote agent (satu binary)"]
    direction TB
    AUTH["JWT auth → token_type tentukan peran<br/>checker | claimer | both"]
    WS["WS link ke backend<br/>(checker_ws / claimer_ws)"]
    LEASE["lease loop<br/>tarik batch dari job queue"]
    GATE{"sesi sehat?<br/>checks_today &lt; cap<br/>now &gt; flood_until"}
    PYRO["Pyrogram MTProto client<br/>(per telegram_session)"]
    REPORT["report hasil → append checks/claims<br/>bump checks_today / flood_until / last_seen"]
  end
  AUTH --> WS --> LEASE --> GATE
  GATE -->|"ya"| PYRO
  GATE -->|"tidak → skip/cooldown"| LEASE
  PYRO -->|"via SOCKS5"| TGN["Telegram"]
  PYRO --> REPORT --> WS

  subgraph MODES["mode deploy (GLOSSARY §A)"]
    M1["managed (VPS) → proxy residensial · CI/CD · tak self-update"]
    M2["standalone (HP) → IP residensial asli · self-update saat restart"]
  end
```

**Behavior.** Satu binary, **peran ditentukan `token_type`** (checker/claimer/
both). Lease batch dari antrian dengan gating **cap harian** + **`flood_until`** +
cooldown; MTProto via **Pyrogram** lewat **proxy-manager** (port SOCKS5 sticky
per-akun; ≤~10 HP residensial — lihat
[account-identity](subsystems/account-identity-and-spreading.md)). **Checker hanya
probe**; **claimer buat channel → assign
@username** (claim = assign, gratis — **bukan beli**). Counter di-bump **sebelum**
kirim supaya rate-limit Telegram tak merusak state.

---

## 7. Satu jalur tulis per cabang (disiplinnya)

```mermaid
flowchart LR
  W["1 · set_change_source(tx, who)<br/>session var: checker/claimer/bot/backfill"]
  U2["2 · UPDATE usernames SET branch = new"]
  T["3 · trigger record_branch_event<br/>AFTER UPDATE OF branch<br/>WHEN old IS DISTINCT FROM new"]
  E["INSERT username_branch_events<br/>(old, new, source, ts)"]
  W --> U2 --> T -->|"hanya saat benar berubah → murah"| E

  subgraph BRANCHES["satu template, semua cabang"]
    B1["status → username_events ✅ ada"]
    B2["score → username_score_events"]
    B3["demand → username_demand_events"]
    B4["check → append saat status-change (R1)"]
  end
```

**Disiplin.** Generalisasi pola status (sudah ada) ke semua cabang: trigger nulis
event **hanya saat `old IS DISTINCT FROM new`** → murah. Satu jalur tulis per
cabang = sumber tunggal, **tidak ada store paralel**.

---

## 8. Scoring tree (versioned)

```mermaid
flowchart TB
  HEAD["scoring version (HEAD)<br/>scoring_versions WHERE is_active · v2.6<br/>bump ⇒ /rescore-all"]
  HEAD --> TOTAL["Total 0..100<br/>0.40·linguistic + 0.35·market + 0.25·aesthetic"]
  HEAD --> DEM["demand_score<br/>deterministik (Q2) dari fragment_demand<br/>(rollup fragment_events + segment.rs) + wallet_sale_events<br/>MENGURUTKAN antrian checker/claimer"]
  HEAD --> EXP["expected_price_ton<br/>prediksi harga resale (TON)"]
  HEAD --> TRASH["trash (bool)<br/>is_trash() AND no market data"]
```

**Behavior.** `scoring_versions` aktif = **kontrak**; bump ⇒ `/rescore-all` (skor
hanya sebanding dalam satu versi). `result_score` sudah **100% terisi**.
`demand_score` diisi **deterministik dari `fragment_demand`** (rollup `fragment_events`
\+ `segment.rs` lang/meaning · Q2) — explainable, tanpa ML — dan dia yang **mengurutkan
antrian** (spend kapasitas ke demand tertinggi; long-tail best-effort).

---

## 9. Wallet automation + deteksi SOLD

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
  CH-->>WS: sale masuk (username + TON)
  WS->>DB: wallet_sale_events (bukti SOLD)
  WS->>OP: 💰 resale notify (watched = instant)
  BS->>CH: baca balance → watched_wallets.last_balance_nano
  AT->>DB: cari balance ≥ min_transfer_balance_nano
  alt tak ada yang fundable (snapshot basi)
    AT->>CH: live re-read (gated balance_freshness_secs=300)
  end
  AT->>CH: sweep → transfer_destinations (split_pct)
  AT->>DB: auto_transfers (pending → confirming)
  TC->>CH: confirm
  TC->>DB: auto_transfers → confirmed/failed
```

```mermaid
flowchart TB
  S{"nama flip claimed → nft?"}
  S -->|"tidak"| KEEP["masih dipegang (inventory)"]
  S -->|"ya"| EV{"ada baris wallet_sale_events?<br/>(TON nyata ke wallet saya)"}
  EV -->|"tidak"| NOTSOLD["BUKAN sold<br/>(mint teman/pihak-ketiga) — jangan tandai SOLD"]
  EV -->|"ya"| BUYER{"buyer ∈ watch_only wallet saya?<br/>(alamat dinormalisasi 0: ↔ UQ/EQ)"}
  BUYER -->|"ya"| SELF["self-buy (BUKAN sold)"]
  BUYER -->|"tidak"| SOLD["✅ SOLD · price = wallet_sale_events TON"]
```

**Behavior + fix.** Siklus: deteksi sale on-chain → `wallet_sale_events` → sweep
proceeds ke `transfer_destinations` (split). Snapshot per jam tapi sweep tiap 5
menit; kalau snapshot basi, sweep **re-read live sekali** (gated 300s) supaya
transfer tak nyangkut. **SOLD wajib bukti TON** + **normalisasi alamat**
(`0:` ↔ `UQ/EQ`) — kalau tidak, self-buy bocor jadi false SOLD (bug 2026-06-16,
sudah digate evidence di 0076).

---

## 10. BOT Telegram — control plane

```mermaid
flowchart TB
  BOT(["🤖 Operator Bot — Rust · Bot API long-poll<br/>auth: APP__TELEGRAM__ADMIN_IDS allowlist<br/>+ admin supergrup notify (cache 300s · fail-closed)"])
  BOT --> G1["🚀 FLEET<br/>/sessions /apps · pause/resume/drain<br/>session health · proxy · /capacity"]
  BOT --> G2["👁️ WATCH & TIERS<br/>/watch glob [tier] · /promote (pin)<br/>auto-claim ON/OFF per pattern · /preview"]
  BOT --> G3["🎯 CLAIM<br/>🔥 one-tap claim · /autoclaim · /unclaim<br/>manual-claim interaktif (phone → app picker)"]
  BOT --> G4["✍️ GENERATE (deterministik)<br/>/genreal · /genword · /gensyllable<br/>/vocab · /suggestions"]
  BOT --> G5["📊 STATUS & ALERTS<br/>/status · /digest · /budget<br/>14 rule Alertmanager → bot"]
  BOT --> G6["💎 MARKET / SELL<br/>/sales · /resale · /demand · /roi<br/>/inventory (dari claims) · /holdings"]
```

```mermaid
flowchart LR
  N1["watch_check (30s)<br/>match available"] -->|"≤5 one-tap 🔥 buttons (demand + ~TON)"| OPN(["operator"])
  N2["claimer submit<br/>tiap percobaan"] -->|"✅ claimed / ❌ lost / 🔁 retry / ⛔ exhausted"| OPN
  N3["resale_notify<br/>sale di-persist"] -->|"watched = instant · global ≥ 50 TON (flag)"| OPN
  N4["daily_digest · retrain digest"] -->|"ringkasan"| OPN
  N5["Alertmanager (14 rule)"] -->|"bearer webhook"| OPN
```

**Behavior.** Bot = **control surface utama** (Rust, Bot API long-poll, client
hand-rolled). Auth = allowlist `ADMIN_IDS` + admin supergrup notify (verifikasi
`getChatAdministrators`, cache 300s, **fail-closed**). Perintah di grup dijawab
**di thread yang sama** (ops-in-topic); DM tetap broadcast semua-admin. Flow
interaktif **edit pesan in-place**; `callback_data` `|`-delimited **≤ 64 byte**;
semua substitusi dinamis di-escape **MarkdownV2** (`bot::md(...)`).

---

## 11. Frontend — observability plane

```mermaid
flowchart TB
  FE(["📊 Frontend — React + Vite (SSR-aware · rate bucket per session)"])
  FE --> P1["🏠 Dashboard<br/>status counts · throughput/jam · discovery rate"]
  FE --> P2["🌳 Username tree<br/>satu nama → riwayat penuh tiap cabang<br/>timeline status/score/demand/check (dd/mm/yy)"]
  FE --> P3["🔎 Usernames<br/>search / filter / sort hub (jutaan)"]
  FE --> P4["📈 Funnel ROI<br/>generated→checked→available→claimed→SOLD→TON<br/>(SOLD dari wallet_sale_events)"]
  FE --> P5["🤖 Fleet grid<br/>per-session caps · flood · last-seen · health"]
  FE --> P6["💹 Demand analytics<br/>time-window: '1–30 Jun: pattern apa yang peak?'<br/>(username_demand_events)"]
  FE --> P7["💎 NFT + 💰 Wallets<br/>on-chain items · sale activity (verified) · sweeps"]
  FE --> P8["📚 Tags browser<br/>DICT-[country]-[source] · DICT-PLACE · len:"]
```

**Behavior.** Frontend = **analisis dalam** yang tak muat di chat. Andalan:
**username tree** (riwayat penuh satu nama, `dd/mm/yy`), **funnel ROI** (SOLD dari
`wallet_sale_events`), **demand analytics** time-window (`username_demand_events`),
**fleet grid** (cap/flood/last-seen). Date disimpan `timestamptz` (Q1-A),
ditampilkan `dd/mm/yy`.

---

## 12. Scheduler & cadence (loop target)

| Cadence | Job | Efek |
|---|---|---|
| 30s | **watch_check** | promote due-candidates + alert match available |
| ext | **fragment-monitor** (WS stream + REST enum) | market data → `ton_nft_*` + `fragment_events`; flip → `nft` |
| 60s | refresh_username_status_counts | refresh cache `username_status_counts` |
| 1m | transfer_confirm | majukan baris `auto_transfers` |
| 5m | claim_intents reaper | recover lease stuck > 15 min |
| 5m | auto_transfer | sweep wallet `automation` ≥ min balance |
| 15m | wallet_scan | deteksi sale di watched wallet → `wallet_sale_events` |
| 1h | wallet_balance_snapshot | cache balance on-chain per wallet |
| 6h | suggest_patterns | mine sales → `pattern_suggestions` |
| daily 04:00 | suggestions expiry | drop pending > 30d |
| nightly | **tier_review** | re-tier watch `auto_tier`; retire exhausted (reversible) |
| daily 02:00 (host cron) | full backup | Postgres dump + Redis RDB + secrets GPG |
| monthly 1st 03:30 (host cron) | DR drill | restore round-trip + compare |
| Sun 07:00 UTC | value_model_retrain | **opsional (Q4-B)** — default OFF di Q4-A |

> Catatan: `generation_feedback` (09:15 UTC) + lane AI **dihapus** di target (R10).
> Cursor reset (`ton_sync_state`/`wallet_scan_state`) = **aksi operator eksplisit**,
> tidak pernah periodik (pelajaran outage 2026-05-31).

---

## 13. Invariants & consumption rules (hukumnya)

0. **Single source of truth** — `usernames` = status sekarang; `username_events` =
   riwayat. Tabel lain (`claims`/`ton_nft_*`/`claim_intents`) **mereferensi**, tidak
   memiliki status.
1. **`nft` absorbing** — terminal, tanpa kecuali.
2. **claim ≠ buy** — jangan pernah silangkan stream sale ke antrian claim.
3. **SOLD = bukti `wallet_sale_events`** (+ normalisasi alamat) — bukan flip
   `claimed→nft` telanjang.
4. **`NULLS LAST`** — ordering demand harus toleran state kosong (self-healing).
5. **Version-scoped scores** — banding `result_score` hanya dalam satu
   `scoring_versions`.
6. **Idempotency replay** — duplicate `Idempotency-Key` ⇒ replay response tersimpan.
7. **Cursor discipline** — reset cursor = aksi operator eksplisit.
8. **Dequeue filter** — `status='pending'` selalu (partial index).
9. **One write path/branch** — `set_change_source` dulu, lalu `UPDATE`, trigger
   nulis event.
10. **Sticky identity** — jangan pernah churn proxy IP / `telegram_app` akun hidup;
   **proxy mati ⇒ pause akunnya, bukan rehome** (rehome = churn IP = ban). Lihat
   [account-identity](subsystems/account-identity-and-spreading.md).

---

## 14. Urutan build (DESIGN §4, DEV-PHASE: destruktif diizinkan)

```mermaid
flowchart LR
  B10["B10 · hapus lane AI<br/>(simplifikasi terbesar · buka jalan B7)"] --> B9["B9 · drop listings<br/>(inventory = claims + NFT)"]
  B9 --> B5["B5 · NFT UPSERT roots<br/>(pakai ulang nft_filter.rs:104-107)"]
  B5 --> B1["B1 · backfill status history<br/>(dari checker_claim_events 1.2M)"]
  B1 --> B7["B7 · slim tags<br/>(buang morfologi · re-ns DICT-*)"]
  B7 --> B34["B3/B4 · demand + score history<br/>(demand deterministik · Q4-A)"]
  B34 --> B6["B6 · claim funnel<br/>(SATU write path · reconcile 1,677)"]
```

**Proses.** Tiap B-item dibangun di **replica** dulu, operator verifikasi via
overlay `⛁ Sumber data`, baru **fabel** yang menulis migration (claude tidak nulis
migration). B10 duluan karena melenyapkan permukaan paling banyak.
