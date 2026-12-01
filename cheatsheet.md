# System design cheat sheet (one page, keep open next to the drawing board)

## 0. The 90-minute clock
| Min | Step | Say out loud |
|---|---|---|
| 0–5 | Clarify | Who uses it? What scale? What matters most: latency, consistency, cost? |
| 5–15 | Requirements + numbers | 4–6 functional · NFRs with numbers · out of scope |
| 15–25 | API + data model | 3–5 endpoints · 2–4 tables · which DB and why |
| 25–40 | High-level diagram | Walk ONE write and ONE read end to end |
| 40–70 | 2–3 deep dives | "Which part do you want to go deeper on?" |
| 70–80 | Failure · testing · monitoring | What breaks, how I'd know, how I'd test it |
| 80–90 | Questions | |
Rules: keywords not sentences · round all maths · state trade-offs ("X, because Y; cost is Z").

## 1. Estimation shortcuts
- 1 day ≈ **100k s** (86,400) → **1M/day ≈ 12/s**, 100M/day ≈ 1,200/s
- Peak ≈ **2–3× average** · reads:writes is usually 10:1 to 100:1
- 2^10 ≈ 1 thousand · 2^20 ≈ 1 million · 2^30 ≈ 1 billion
- Sizes: int/bigint/timestamp **8 B** · UUID **16 B** · short text ~50 B · row overhead ~24 B · index entry ≈ key + 24 B
- **1 KB × 1M = 1 GB** · 1 KB × 1B = 1 TB
- Key length: base62 → 62^6 ≈ 57 billion · 62^7 ≈ 3.5 trillion
- Servers needed = peak req/s ÷ req/s per server (+ 1 spare)

## 2. Latency (orders of magnitude)
| Operation | Time |
|---|---|
| RAM read | 100 ns |
| SSD random read | 100 µs |
| Redis GET (same DC) | ~1 ms |
| Postgres indexed query | 1–10 ms |
| Same-DC network round trip | 0.5 ms |
| User → data centre (EU) | 20–50 ms |
| Cross-continent | 100–150 ms |
| External bank/3rd-party API | 200 ms – several s (assume slow + flaky) |

## 3. What one box handles (rough, for "how many servers?")
| Component | Ballpark |
|---|---|
| Python API process (Flask/FastAPI, simple I/O) | 500–1k req/s; a server ~2–5k |
| Go service | 5–10× Python per core, lower memory |
| Postgres single node | ~10k simple writes/s · 10–50k indexed reads/s · few TB comfortably |
| Redis node | ~100k ops/s · RAM-bound (tens of GB) |
| Kafka partition | ~10 MB/s; scale by adding partitions |

**Elasticsearch node:** RAM-heavy (heap = ½ RAM, max ~31 GB; other ½ = OS file cache) · SSD · 8–16 vCPU · ~64 GB RAM ↔ 1–2 TB disk (search-heavy) · index ≈ raw × 1.5 × (1 + replicas) · shards 10–50 GB · min 3 nodes · hot-warm tiers for old data.

**When to shard Postgres:** < 1 TB never · 1–10 TB partition + archive + bigger box · > 10 TB or > ~10–20k writes/s sustained → consider. Real triggers: working set > RAM, one primary maxed on writes, restore/migrations take hours. Order: vertical → read replicas → cache → partitioning → shard last.

## 4. Availability
99.9% = 8.8 h/year · **99.99% = 52 min/year** · 99.999% = 5 min/year. Chain multiplies (two 99.9% parts in series = 99.8%); redundancy adds nines.

## 5. Quick decisions
| Choice | Pick A when… | Pick B when… |
|---|---|---|
| **SQL (Postgres)** vs **NoSQL (DynamoDB/Mongo/Cassandra)** | relations, transactions, money, ad-hoc queries | huge scale, simple key access, flexible schema |
| **Replication** vs **sharding** | read load / failover (copies) | data or write volume too big for one node (split) |
| **Strong** vs **eventual** consistency | money, balances, permissions | feeds, counters, analytics |
| **Cache-aside + TTL** vs **write-through** | read-heavy, staleness OK | must never read stale |
| **Queue (SQS/RabbitMQ)** vs **stream (Kafka)** | tasks, one consumer per job, retries/DLQ | events, many consumers, replay, ordering per key |
| **Sync** vs **async** | fast (<~1 s) and the user waits | slow/flaky work → 202 + job id + status |
| **Polling** vs **webhook** vs **WebSocket** | simple clients | server→server notify | live UI, two-way |
| **L4** vs **L7** load balancer | raw TCP, very fast | routing by path/header, TLS termination |
| **Blob store (S3)** | files, images, exports: never in the DB | |
| **Search (Elasticsearch)** | full-text / fuzzy search; DB stays the source of truth | |
| ID generation | auto-increment (one DB) · UUID (anywhere, 16 B) · Snowflake (sortable, distributed) · counter + base62 (short codes) | |
| Rate limiting | token bucket (allows bursts) · sliding window (smooth) · in Redis, per API key | |

## 6. Reliability toolkit (name them, in this order)
Timeouts → retries with **exponential backoff + jitter** → **circuit breaker** (per dependency) → **idempotency key** (safe retries) → **DLQ + alert** → **outbox pattern** (DB write + event, no lost events) → bulkhead (one bad dependency can't eat all workers).

## 7. Security quick list
TLS everywhere · auth: API key / OAuth2 client credentials (B2B), JWT (users) · secrets in a vault/KMS · encrypt sensitive columns (AES-GCM) · HMAC-signed webhooks + timestamp · least-privilege DB users · audit log · GDPR: retention + delete.

## 8. Testing per component (Martin asks this)
Unit (pure logic, adapters with fixtures) · **contract tests** (our API schema, 3rd-party responses) · integration (real DB in Docker, fake external service that times out/500s on purpose) · load test the hot path (k6/Locust) · chaos: kill a node, does failover work? · in prod: canary + feature flags.

## 9. Monitoring
Golden signals: **latency (p50/p99) · traffic · errors · saturation** · per-dependency error rate (feeds the circuit breaker) · queue depth / DLQ size · alerts on SLO burn, not on every error · tracing id through all services.

## 10. Which DB for what
| Type | Example | Use for |
|---|---|---|
| Relational | Postgres, CockroachDB | money, relations, ACID, ad-hoc queries — **default** |
| Key-value/cache | Redis | counters, rate limits, cache, locks, TTL |
| Wide-column | Cassandra | huge write volume, key access, time series |
| Document | MongoDB, DynamoDB | flexible schema, raw JSON per bank |
| Search | Elasticsearch | full-text/fuzzy; DB stays source of truth |
| Blob | S3 | files, raw payloads, exports |
| Stream | Kafka | events, many consumers, replay |
| Time-series | TimescaleDB | metrics over time |
| Graph | Neo4j | many-hop relationships (fraud rings) |
Say: "Postgres by default (money → ACID), Redis for counters/cache, S3 for raw, Kafka for events; add others only with a reason."

**Postgres vs CockroachDB:** PG = one primary + replicas, vertical scale, failover via Patroni, Read Committed. CRDB = all nodes write, auto-split ranges, Raft 3 copies, distributed ACID, **Serializable**, client must **retry on 40001**, higher write latency, PG wire-compatible, use **UUID keys** (sequential = hot range). Never call a bank API inside a transaction.

## 11. Hashing, encryption, signing
| Family | Examples | Reversible | Use for |
|---|---|---|---|
| Hash | SHA-256 | no | checksums, dedupe keys, integrity |
| Password hash | bcrypt, Argon2 | no (slow + salt) | passwords |
| HMAC | HMAC-SHA256 | no (needs secret) | webhook signatures, request signing |
| Symmetric | AES-256-GCM | yes, same key | data at rest: bank tokens, encrypted columns |
| Asymmetric | RSA, ECC | yes, private key | key exchange (TLS), small secrets |
| Signature | RS256, ES256, Ed25519 | — (verify) | JWT RS256, TLS certs, eIDAS (PSD2) |
| Encoding | Base64 | yes, anyone | format only — NOT security |
TLS = asymmetric handshake → AES traffic. JWT = signed not encrypted (HS256 = HMAC, RS256 = signature). Bank tokens = AES-GCM, key in KMS (envelope). Words: **hash** passwords, **encrypt** tokens, **sign** messages, **verify** (not decode).
