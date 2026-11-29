# D4 — Account Verification (Qwist-style) — Phase 1

**Interviewer prompt:** "A lending fintech onboards a user who typed in their name and IBAN. Design the system that verifies, within seconds, that this IBAN really belongs to this person — using open banking instead of document upload or micro-deposits. Optionally the fintech also wants the user's accounts and transactions from the same login."

**Opening line to say:** "The user's bank already did full KYC at account opening. We reuse that trust: the user logs into their bank through us, we read the account-holder name, and we compare it with the name the fintech gave us."

---

## 1. Requirements

**Clarifying questions I ask first**
- Who are the clients? → B2B: fintechs, lenders, neobanks, marketplaces. Each has its own users.
- One-time or ongoing? → **One-time** in this phase (ongoing access = phase 2).
- Do we get the IBAN up front? → Sometimes. If yes, skip bank search (big conversion win).
- What exactly is returned? → a **match level**, not a yes/no; the client decides.
- How long may we keep the data? → **one-time data is deleted after 1 hour**; the receipt itself is kept for audit.
- Which countries/banks? → EU-wide, ~3,400 banks in 33 countries.
- Volume? → see §2.

**Functional**
1. Client (server-to-server) creates a verification flow: `name`, `redirect_uri`, optional `iban`, `language`, `readout` (`ACCOUNTS`, `TRANSACTIONS`).
2. We return a **widget URL** + `flow id`. Client redirects the user (or embeds an iframe).
3. In the widget the user picks their bank (skipped if IBAN given), logs in, completes **SCA** (Strong Customer Authentication: app push, TAN, or redirect to the bank).
4. We read account(s) + account-holder name(s) from the bank (PSD2 AIS).
5. We **name-match** the provided name against all holders → affinity `VERY_HIGH | HIGH | MEDIUM | LOW`.
6. Widget redirects the user back with `code`, `flow_id`, `success`, `abort`, `state` (or sends a `postMessage` in iframe mode).
7. Client exchanges the code (single use, 1 h) for an access token (1 h) and fetches the **verification receipt**; with readout, also `/accounts` and `/transactions`.
8. Optional **webhook** to the client when the flow finishes (my addition — see deep dive 7.5).

**Non-functional**
- **Security & compliance first:** BaFin-regulated, PSD2, GDPR. Bank credentials never stored; PII encrypted; full audit trail.
- **Availability:** our platform 99.95 %. End-to-end success is capped by the banks — design so **one bad bank never hurts the others**.
- **Latency:** API p99 < 300 ms. Verification after SCA: p50 < 5 s, p95 < 20 s (bank-bound). Widget screens < 1 s.
- **Consistency:** strong for flow state, codes and tokens (a code must never be used twice). Eventual is fine for analytics and webhooks.
- **Data retention:** readout data deleted **1 h** after the flow; receipts kept ~13 months (assumption: client audit needs).
- **Tenant isolation:** a client sees only its own flows.
- **EU data residency.**

**Out of scope (phase 1):** ongoing access + daily sync, payments (PIS), income/risk reports, the full bank catalog pipeline, billing.

**Insight to say out loud:** "Traffic is small. The hard parts are **(1) thousands of unreliable bank integrations, (2) a long human step in the middle (SCA), (3) security of a one-time code + token handoff, (4) deleting data reliably after one hour.**"

---

## 2. Back-of-the-envelope — traffic & scale

Assumptions: 300 business clients · **3 M verification flows / month** (≈ 100k/day) · 70 % complete.

| | Calculation | Result |
|---|---|---|
| Flows created | 100k / 86,400 s | ~1.2 /s avg → **~15 /s peak** (×12, onboarding spikes at 18:00–22:00 + marketing campaigns) |
| Widget calls | ~2 screen calls + ~20 status polls (SCA ~60 s, poll every 3 s) | ~300 req/s peak (cheap Redis reads) |
| Client API calls | 4 per flow (create, token, receipt, + accounts/transactions) | ~60 req/s peak |
| Bank calls | ~3 data calls + ~15 consent-status polls | ~270 /s peak, spread over many banks |
| **Concurrent open flows** | Little's law: 15 /s × ~120 s (user at SCA) | **~1,800 flows waiting at once** |

**The key number is the last one.** Requests per second are tiny; what matters is **~2,000 long-waiting bank sessions**. Holding a thread per session would waste memory → workers must be **async I/O** (asyncio / Go goroutines), and flow state must live in the **database, not in a worker's memory**, so any worker can pick the flow up after SCA.

IDs: UUIDv4 / UUIDv7 for `flow_id` (128 bit, unguessable, safe to put in URLs; v7 is time-ordered → nicer B-tree inserts in Postgres).

---

## 3. API

### 3a. Public client API (from Qwist's docs)

**Auth:** server-to-server calls use **client credentials** (`client_id` + secret → client token). User data calls use the **user access token** from the code exchange. All over TLS.

| Endpoint | Request | Success | Failures |
|---|---|---|---|
| `POST /onetime/account-verification` | `{redirect_uri, name, account?, language?, readout[], state?}` | **200/201** `{location: <widget URL with token>, id: <flow_id>}` | 400 (code 1000, field errors) · 401 · 403 (scope) · 429 |
| *(user goes through widget, comes back)* | `redirect_uri?code&flow_id&success&abort&state` | — | `abort=true` → cancelled · `success=false, abort=false` → failed |
| `POST /auth/token` | `{grant_type: authorization_code, code, redirect_uri}` | **200** `{access_token (1 h), token_type, expires_in, refresh_token, scope}` | 400 invalid/used/expired code · 401 bad client |
| `GET /rest/account-verifications/{id}` | Bearer user token | **200** receipt `{id, provided{name, iban}, matched{name, affinity}, account{name, type, owners[], iban, currency}}` | 401 · 404 (not ready / not yours) · 423 locked (retry w/ backoff) |
| `GET /rest/accounts`, `GET /rest/transactions` | Bearer user token, only if readout requested | **200** lists (cursor pagination) | 401 · 403 (scope) · 404 after 1 h deletion |

**Error body:** `{error: {code, group, description, data}}` — `group` ∈ `client | user | bank | general | connectivity`. This grouping is good design: it tells the caller **whose fault** it is (fix your request / user typed wrong TAN / bank down / us / bank not supported).

### 3b. Internal widget API (my design — the widget is a SPA talking to our backend)

Authenticated by the short-lived **widget token** (signed JWT, ~30 min, contains `flow_id`, `client_id`).

| Endpoint | Purpose |
|---|---|
| `GET /widget/flows/{id}` | flow config: language, prefilled IBAN, branding, current step |
| `GET /widget/banks?q=sparkasse&country=DE` | bank search (from cached catalog; shows "under maintenance") |
| `POST /widget/flows/{id}/bank` | choose bank → returns which login fields + SCA methods |
| `POST /widget/flows/{id}/credentials` | login fields, **JWE-encrypted in the browser** (only for banks needing embedded login) → **202** |
| `GET /widget/flows/{id}/status` | poll every 1–2 s (or SSE): `SCA_REQUIRED {method, challenge}` / `FETCHING` / `DONE` / `FAILED {code}` |
| `POST /widget/flows/{id}/challenge` | user answers TAN / confirms decoupled SCA → **202** |
| `POST /widget/flows/{id}/abort` | user cancels |

Why **202 + poll**: talking to the bank takes seconds and may need SCA in between; we never hold the browser request open while waiting on a bank.

---

## 4. Data model

**Postgres** (relational, ACID for codes/tokens, mature). Alternative: CockroachDB if we need multi-region active-active — Qwist engineers fork `sqlalchemy-cockroachdb`, so ask about it.

```
clients            (id PK, name, status, webhook_url, webhook_secret_enc, created_at)
client_redirect_uris (client_id FK, uri)            -- exact-match allow-list
client_credentials (client_id FK, secret_hash, scopes[], rotated_at)

verification_flows (
  id UUID PK,                 -- = flow_id, returned to client
  client_id FK  NOT NULL,     -- tenant key on every query
  state TEXT,                 -- CREATED | BANK_SELECTED | SCA_PENDING | FETCHING | COMPLETED | FAILED | ABORTED | EXPIRED
  provided_name_enc BYTEA,    -- PII, encrypted (envelope encryption, KMS)
  provided_iban_enc BYTEA,
  iban_hash  BYTEA,           -- HMAC(iban) → lookups/fraud signals without decrypting
  redirect_uri, client_state, language, readout TEXT[],
  bank_id FK NULL, error_code INT NULL,
  version INT,                -- optimistic locking for state transitions
  created_at, updated_at, expires_at )
  INDEX (client_id, created_at DESC)   -- client listings / support
  INDEX (state, expires_at)            -- expiry sweeper

auth_codes   (code_hash PK, flow_id FK, client_id, redirect_uri, expires_at, used_at NULL)
access_tokens(token_hash PK, flow_id FK, client_id, scopes, expires_at, revoked_at)
   -- store only HASHES of codes/tokens: a DB leak doesn't leak usable tokens

verification_receipts (
  flow_id PK FK, matched_name_enc, affinity TEXT,
  account_name, account_type, owners_enc, iban_enc, currency,
  match_algo_version TEXT,    -- reproducibility / audit
  created_at, retain_until )

readout_data (flow_id FK, kind ACCOUNTS|TRANSACTIONS, payload_enc BYTEA, delete_after)
   -- encrypted with a PER-FLOW data key → crypto-shredding (deep dive 7.4)
   -- partitioned by hour → drop whole partitions

flow_events  (flow_id, seq, type, at, details)   -- append-only audit trail
outbox       (id, flow_id, event_type, payload, created_at, sent_at)  -- webhooks + analytics

banks        (id, name, bic, country, standard, connector_config JSONB, sca_methods[], status)
bank_health  (bank_id, window_start, attempts, successes, p95_ms, breaker_state)
```

**Why these choices**
- Flow state in the DB, not in worker memory → any worker resumes after SCA; crashes lose nothing.
- **State machine with optimistic locking:** `UPDATE verification_flows SET state='FETCHING', version=version+1 WHERE id=$1 AND state='SCA_PENDING' AND version=$2` → rowcount 0 = someone else moved it (double click, two workers). This is the lost-update fix from S25.
- Tenant isolation: every query carries `client_id` from the **authenticated client token**, never from the request.
- Bank credentials (PIN/password) are **not in any table**: used in memory for the bank session only (one-time flow).

---

## 5. Back-of-the-envelope — storage

| Table | Row size | Rows | Size |
|---|---|---|---|
| verification_flows | ~1 KB (encrypted fields + metadata) | 3 M/month × 13 months ≈ 40 M | ~40 GB |
| receipts | ~1 KB | ~2 M/month × 13 ≈ 26 M | ~26 GB |
| flow_events | ~200 B × ~10 per flow | 400 M | ~80 GB |
| readout_data | 90 days of transactions ≈ 300 tx × 300 B ≈ 100 KB/flow, only ~20 % of flows, **lives 1 h** | ~15 flows/s × 3600 × 20 % ≈ 10k flows | **~1 GB at any moment** |
| Indexes | ~30–50 % of tables | | ~60 GB |

**Total ≈ 200–250 GB** → one Postgres primary + sync replica (+ async read replica) handles this easily; hot data (last days' flows + all indexes we touch) fits in a 64 GB RAM box. No sharding. Events could move to cheaper storage (S3 + Athena / ClickHouse) after 30 days.

---

## 6. High-level diagram

```mermaid
flowchart LR
  C[Client backend\nfintech] -->|create flow / token / receipt| GW[API gateway\nTLS · client auth · rate limit per client · trace id]
  U[User browser / app\nWidget SPA] -->|widget API, JWE creds| GW
  GW --> API[Flow API service\nstateless, Python]
  GW --> AUTH[Auth service\ncodes · tokens · client creds]
  API --> PG[(Postgres primary\n+ sync replica)]
  AUTH --> PG
  API --> R[(Redis\nflow status cache · catalog · rate limits)]
  API -->|enqueue job| Q[[Queue\nKafka / SQS]]
  Q --> W[Bank connector workers\nasync I/O, adapters per standard]
  W -->|PSD2 AIS: Berlin Group / STET / UK OB / FinTS| B[(3,400 banks)]
  W --> NM[Name-match module\nversioned]
  W --> PG
  W --> R
  PG --> OB[Outbox relay] --> WH[Webhook sender\nHMAC · retries · DLQ] --> C
  W --> M[Metrics per bank\nPrometheus/Grafana]
  KMS[(KMS / HSM)] -.data keys.-> API & W
  SW[Expiry + deletion sweeper\ncron] --> PG
```

**Happy path — every call, numbered** (decoupled SCA = push to banking app, IBAN known)

Read it in 4 acts. `autonumber` numbers every arrow; solid = request, dashed = response.

```mermaid
sequenceDiagram
  autonumber
  participant C as Fintech backend
  participant U as User browser (Qwist widget page)
  participant Q as Qwist backend
  participant W as Qwist connector worker
  participant B as Bank (PSD2 API)

  rect rgba(150,150,150,0.12)
  Note over C,Q: ACT 1 — set up (fintech server ↔ Qwist): 1 call
  C->>Q: POST /onetime/account-verification {name, iban, redirect_uri, state}
  Q-->>C: 201 {location: widget URL + token, id: flow_id}
  C-->>U: HTTP 302 redirect to widget URL (browser navigation, not an API call)
  end

  rect rgba(120,100,220,0.10)
  Note over U,B: ACT 2 — user logs in at the bank (widget ↔ Qwist, Qwist ↔ bank)
  U->>Q: GET /widget/flows/{id} (config, bank preselected from IBAN)
  Q-->>U: 200 {bank, language, branding}
  U->>Q: POST /widget/flows/{id}/start
  Q-->>U: 202 Accepted (work continues in background)
  Q->>W: enqueue job "start bank session"
  W->>B: POST /consents (create consent)
  B-->>W: 201 {consent_id, sca: decoupled}
  Note over B: bank sends push to user's banking app
  end

  rect rgba(220,140,60,0.10)
  Note over U,B: ACT 3 — waiting for SCA (two polling loops run in parallel)
  loop every ~3 s until DONE (widget ↔ Qwist, cheap Redis read)
    U->>Q: GET /widget/flows/{id}/status
    Q-->>U: 200 {state: SCA_PENDING}
  end
  loop every ~3–5 s until authorised (worker ↔ bank)
    W->>B: GET /consents/{consent_id}/status
    B-->>W: 200 {status: received → valid}
  end
  W->>B: GET /accounts (+ owner names)
  B-->>W: 200 {iban, owners: [Maria Müller]}
  W->>W: name match → affinity HIGH
  W->>Q: save receipt, state = COMPLETED, create one-time code
  U->>Q: GET /widget/flows/{id}/status
  Q-->>U: 200 {state: DONE, redirect_url with code}
  end

  rect rgba(60,170,130,0.10)
  Note over C,Q: ACT 4 — result back to the fintech: 2 calls
  U-->>C: browser redirect to redirect_uri?code&flow_id&success=true&state
  C->>Q: POST /auth/token {grant_type=authorization_code, code, redirect_uri}
  Q-->>C: 200 {access_token (1 h)}
  C->>Q: GET /rest/account-verifications/{flow_id} (Bearer token)
  Q-->>C: 200 {matched: {affinity: HIGH}, account: {...}}
  end
```

**Call count per flow (assume SCA takes ~60 s)**

| Between | Calls | What |
|---|---|---|
| Fintech → Qwist | **3** | create flow · exchange code · fetch receipt (+2 if readout: `/accounts`, `/transactions`) |
| Browser navigations | **2** | fintech → widget · widget → fintech callback (redirects, not API calls) |
| Widget → Qwist | **~2 + ~20** | load config + start · status polls (60 s ÷ 3 s) |
| Qwist worker → Bank | **~3 + ~15** | create consent · accounts · owners · consent-status polls (60 s ÷ 4 s) |
| **Total per flow** | **~45** | dominated by the two polling loops |

At 15 flows/s peak → ~300 widget polls/s (Redis reads, trivial) and ~225 bank status polls/s spread over many banks.

**Who waits for what (the part that's easy to mix up)**
- The **fintech** never polls. After step 2 it just waits for the user's browser to come back with the code (steps after Act 3).
- The **widget page** polls Qwist, because the bank tells **Qwist's backend** (not the browser) that the user approved.
- The **worker** polls the bank, because in decoupled SCA the bank has no callback to us — we must ask.
- The widget **does the final redirect itself** once status = DONE. The redirect is the *result* of the waiting, not the thing being waited for.
- **Redirect-style SCA** (user is sent to the bank's own login page) needs no polling: the bank redirects the user back to Qwist, and that return is the signal.
- Polling cost grows with SCA time → poll with backoff (1 s, 2 s, 3 s … max 5 s) or use **SSE / long polling** (one open request, server answers when state changes).

---

## 7. Deep dives

### 7.1 The code + token handoff (security of the redirect) — they WILL ask this
It's OAuth 2.0 authorization-code flow:
- **Why a code and not the token in the URL?** URLs leak (browser history, logs, Referer). The code is useless alone: it needs the **client's secret** to exchange, it's **single use** and dies in 1 h.
- **Single use, atomically:** `UPDATE auth_codes SET used_at=now() WHERE code_hash=$1 AND used_at IS NULL AND expires_at>now() RETURNING flow_id` → 0 rows = reject. If a code is used twice, **revoke the tokens already issued from it** (sign of interception).
- **Bound to client + redirect_uri:** exchange must come from the same `client_id` and the same `redirect_uri` as the flow. Redirect URIs are **pre-registered, exact match** → no open redirect that sends codes to an attacker.
- **`state`:** client-generated random value echoed back → client checks it matches the user's session (CSRF / session mix-up). It also tells the client *which* user came back.
- **Widget token:** short-lived signed JWT with `flow_id` → anyone with the URL can only act on that one flow, for ~30 min.
- **Tokens stored as hashes**; access token 1 h; one-time flow → refresh token not needed (docs say don't store it).
- **iframe mode:** results via `postMessage`; we only post to the client's registered origin, and the client must check `event.origin`. CSP `frame-ancestors` lists the client's domains → no clickjacking by other sites.
- **Credentials (embedded banks):** encrypted in the browser with our public key (**JWE**) → even TLS-terminating proxies and logs never see a PIN. Never stored for one-time flows.

### 7.2 Bank connectivity — the real hard part
- **3,400 banks, a handful of standards:** Berlin Group NextGenPSD2, STET (FR), UK Open Banking, Polish API, plus **FinTS/HBCI** in Germany. → **One adapter per standard + a per-bank config row** (base URL, quirks, SCA methods) + small subclasses for weird banks. "Dozens of adapters, thousands of config rows."
- **Canonical model:** every adapter maps to our `Account {iban, owners[], type, currency}` → the rest of the system never sees bank formats.
- **Three SCA styles** the state machine must handle:
  - **Redirect:** user is sent to the bank's own page, comes back to our callback URL.
  - **Decoupled:** push to the banking app; we **poll the bank** for consent status.
  - **Embedded:** bank asks for a TAN, user types it in our widget → `POST /challenge`.
- **Timeouts everywhere** (connect 3 s, read 10–20 s). A stuck bank must not hold a worker forever.
- **Retries** only for safe reads, with exponential backoff + jitter, max 2–3 — and never retry a login (could lock the user's account after wrong PIN attempts).
- **Circuit breaker per bank** (closed → open → half-open): if Bank X fails 50 % in 1 min, stop calling it, show "Bank X is currently unavailable" in the widget **before** the user types anything, test with one request after 30 s.
- **Bulkhead:** per-bank concurrency limit (e.g. max 50 sessions to one bank) → one slow bank can't eat all workers.
- **Bank health feeds the catalog:** `bank_health` → catalog `status=degraded` → widget warns. Same data → Grafana: success rate per bank, SCA completion, p95.
- **Testing:** sandbox "demo bank" + recorded bank responses (contract tests per adapter) + synthetic monitoring (scheduled test logins on real sandbox banks).

### 7.3 Name matching
Pipeline (deterministic, versioned):
1. **Normalise both sides:** Unicode NFKC, lowercase, strip titles (`Dr.`, `Prof.`, `Herr/Frau`), transliterate umlauts **both ways** (`ü` → `ue` and `u`), remove punctuation, collapse spaces.
2. **Tokenise + sort** → order doesn't matter (`"Müller, Maria"` = `"Maria Müller"`).
3. **Compare against every owner** (joint accounts have 2+ holders) → take the best.
4. **Score:** exact token set → `VERY_HIGH`; small edit distance per token (Jaro-Winkler / Levenshtein ≤ 1–2) or missing middle name → `HIGH`; one token matches (first name only, maiden name) → `MEDIUM`; nothing → `LOW`.
5. Store `match_algo_version` on the receipt → same input always explainable later (auditors, disputes).
- **Client decides** (docs recommend VERY_HIGH/HIGH = accept, MEDIUM = manual review, LOW = reject). We return evidence, not a verdict.
- **Edge cases to mention:** company accounts (holder = GmbH), name change after marriage, banks returning only "M. Müller" (→ cap at HIGH), banks that don't expose the owner name at all (→ fall back: error `owner name not available`, or verify via a payment/transaction reference — phase 2).
- **Limits (say this — shows judgement):** it proves *name ↔ account*, not identity documents. For AML-grade KYC combine with document ID.

### 7.4 Deleting one-time data after 1 hour — reliably
- Readout data is written to **hourly partitions** (`readout_data_2026113021`) → a cron **drops whole partitions** older than 1 h + a safety window. Dropping a partition is instant; no VACUUM storm from millions of DELETEs.
- Tokens expire after 1 h anyway → API returns 404 after that.
- **Backups problem:** PITR backups keep deleted data for 30 days. Fix = **crypto-shredding**: each flow's readout is encrypted with its own data key (wrapped by KMS); deleting the key makes every copy (replicas, backups, logs) unreadable. Delete key → data gone everywhere.
- **Logs:** never log bodies with IBANs/names/transactions; structured logging with a redaction filter; trace ids instead of PII.
- **Proof:** deletion job writes an audit event + metric `oldest_readout_age_seconds` with an alert if > 70 min.

### 7.5 "User finished at the bank but closed the tab" — the redirect gap
The redirect is the only channel in the docs' basic flow. If the browser dies after SCA, the client never gets the code → user is verified at the bank, but the client thinks they abandoned.
- **Fix: server-side completion webhook** (Qwist has a Notifications API): on `COMPLETED`, write an **outbox** row in the same transaction → relay sends `POST client.webhook_url {event_id, flow_id, status}`; **thin event**, HMAC-signed with timestamp, retried with backoff for ~24 h → DLQ.
- Client then fetches the result with its **client credentials** (or a status endpoint `GET /flows/{id}` → `COMPLETED`) instead of relying on the browser.
- At-least-once delivery → client dedupes on `event_id`.

### 7.6 Flow state machine + expiry
```
CREATED → BANK_SELECTED → SCA_PENDING ⇄ (challenge) → FETCHING → COMPLETED
        ↘ ABORTED (user)      ↘ FAILED (bank/user error, with error group+code)
        ↘ EXPIRED (sweeper: no progress for 30 min)
```
- Transitions only via conditional UPDATE (7.1/4) → double clicks and duplicate queue messages are harmless (**idempotent workers**).
- Queue delivers at least once → worker checks state before acting: "already FETCHING? skip."
- Sweeper marks stale flows EXPIRED and closes bank sessions.

---

## 8. NFR walk-back

| NFR | Where the design meets it |
|---|---|
| Security | OAuth code flow (single use, bound to client + redirect_uri, `state`), hashed tokens, JWE credentials, no credential storage, envelope encryption + KMS, CSP frame-ancestors, gateway authN + service authZ (`client_id` on every query) |
| Compliance / GDPR | EU-only hosting, 1 h deletion via partition drop + crypto-shredding, PII-free logs, append-only `flow_events` audit, versioned match algorithm |
| Availability 99.95 % | stateless API pods (≥ 3, multi-AZ), Postgres primary + sync replica + Patroni failover, queue absorbs spikes, flow state in DB (worker crash = job redelivered) |
| Bank failures don't spread | timeouts, circuit breaker + bulkhead **per bank**, degraded status shown before login |
| Latency | widget/API served from Postgres + Redis cache; bank work async (202 + poll); catalog cached; async I/O workers for ~2k concurrent sessions |
| Correctness | conditional state transitions, idempotent workers, single-use codes via atomic UPDATE |
| Tenant isolation | `client_id` from token only; 404 (not 403) for other clients' flows; per-client rate limits at the gateway |
| Observability | per-bank success rate / p95 / breaker state, funnel per step (created → bank → SCA → done), alerts on deletion lag and webhook DLQ |

---

## 9. Curveballs the interviewer may add (with my answer)

- **"10× traffic (Black Friday for a BNPL client)?"** → API/workers scale horizontally; the limit is **banks** (their rate limits) → per-bank concurrency caps + queue + widget "try again in a minute"; DB still tiny.
- **"A big bank (Sparkasse) goes down for 2 hours."** → breaker opens, widget shows it before login, alert to on-call + status page, no retry storm (jitter, half-open probes). Clients see `group=bank, code=20003`.
- **"Make it ongoing (daily sync)."** → store consent (90/180 days), background sync max 4 unattended calls/day per PSD2, `last_synced_at`, webhooks on new data, refresh tokens become relevant. = D3.
- **"Fraud: someone verifies with a stolen bank login?"** → we can't prevent it, but give signals: same `iban_hash` verified for different names / many clients in a short time, device fingerprint, velocity → risk flag in receipt. Client combines with their own checks.
- **"Why Postgres and not CockroachDB?"** → 250 GB, ~100 writes/s → one primary is plenty; Cockroach pays off for multi-region active-active or much bigger scale, at the cost of write latency and serializable retries. (Ask what they use.)
- **"Move a part to Go?"** → candidate = connector workers (many concurrent bank sessions, I/O-bound, goroutines); measure first. Strangler: new Go worker consumes the same queue for one standard, shadow-compare canonical output, then canary.
- **"How do you test this?"** → unit tests on name matching (table of tricky names), contract tests per adapter with recorded bank responses, sandbox demo bank end-to-end in CI, synthetic monitoring in prod.
- **"How would you roll out a new matching algorithm?"** → run v2 in shadow on live flows, compare affinity distribution + disagreements, review samples, then switch; receipt keeps the version.

---

## 10. Doc fixes
- [ ] Draw `diagram.png` by hand (from the mermaid above) — practise drawing it in 5 min
- [ ] Check with Qwist which DB they actually use (Postgres vs CockroachDB) and whether completion webhooks exist for this product
- [ ] Phase 2: ongoing access + consent renewal (link to D3)

## 11. Self-check (say out loud, no peeking)
- [ ] Why does account verification work at all? (bank did KYC; we reuse it)
- [ ] The 3 public API calls + what each returns, token lifetimes (code 1 h single use, access 1 h)
- [ ] Why a code in the redirect, not a token? What stops code theft? (`state`, registered redirect_uri, client secret, single use)
- [ ] The key scale number (concurrent flows via Little's law) and why it means async workers + state in DB
- [ ] 3 SCA styles and how the state machine handles each
- [ ] Adapter per standard + per-bank config; circuit breaker + bulkhead per bank
- [ ] Name matching steps + the 4 affinity levels + what it does NOT prove
- [ ] How data is gone after 1 h — including backups (crypto-shredding)
- [ ] The closed-tab problem and the webhook fix
- [ ] NFR walk-back in 60 seconds
