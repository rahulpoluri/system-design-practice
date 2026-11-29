# DB internals: B-tree vs LSM, MVCC, isolation, lost update

## Storage engines
- **B-tree** (Postgres, MySQL): sorted pages, update in place, ~3–4 page reads per lookup → reads, ranges, transactions.
- **LSM** (Cassandra, RocksDB, Scylla): writes → memtable + log → flushed to immutable SSTables → compaction. Fast sequential writes, slower reads (bloom filters skip files) → event logs, metrics, IoT, chat.
- Sanity maths: 1M tx/day ≈ 12/s avg, ~40/s peak vs Postgres ~10k/s → B-tree is fine.

## MVCC
- UPDATE writes a **new row version**; the old one is marked dead.
- Each transaction reads a **snapshot** → readers never block writers.
- Cost: dead rows → **VACUUM**.

## Isolation levels (settings on top of MVCC; the "I" in ACID)
Standard has 4; Postgres effectively 3 (read uncommitted = read committed).
| Level | What you see | Hole left |
|---|---|---|
| **Read committed** (Postgres default) | fresh snapshot per *statement*; only committed data | read twice → different answers; lost update / double withdrawal possible |
| **Repeatable read** | one snapshot per *transaction* | **write skew** (two txns check a rule on their snapshot, both pass, together break it); conflicts → retry |
| **Serializable** (CockroachDB default) | as if one at a time | none — clashes aborted (`40001`) → retry |

Stronger = fewer anomalies, more aborts/locking. Repeatable read isn't "slower" — it may fail and need a retry.
- Most apps keep the default and raise it **per transaction**: repeatable read for consistent reports, serializable for invariants across rows (daily withdrawal cap, double booking).
- SQLAlchemy: `execution_options(isolation_level=...)`.

## Lost update
- Both read 100, both write 110 → one +10 lost. **BEGIN/COMMIT doesn't prevent it** (all-or-nothing ≠ protection; read and write are separate steps).
- Fixes, best first:
  1. Atomic `UPDATE ... SET balance = balance - x WHERE id = ? AND balance >= x` → check rowcount.
  2. `SELECT ... FOR UPDATE` (bank transfer: lock both rows in id order → no deadlock).
  3. Version column / compare-and-set.
  4. Repeatable read / serializable + retry.

## Detecting it
- Lost updates are **silent**. WAL is for recovery, not forensics.
- PG logs: `log_lock_waits`, deadlocks, `log_min_duration_statement`, `pgaudit`; app logs + trace id.
- Design for detection: append-only **ledger** (balance = SUM(entries)) + nightly reconciliation + audit table.

## Interview lines
- "MVCC: writers create new versions, readers read a snapshot, so they never block each other."
- "Default read committed; for money I use an atomic conditional UPDATE or FOR UPDATE, and a ledger with reconciliation to catch what slips through."
