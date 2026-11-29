# CockroachDB (distributed SQL)

**Idea:** Postgres-compatible SQL (normal Postgres driver) that does sharding + replication for you.
**Analogy:** hand sharding = 5 filing cabinets and you remember which drawer holds what. CockroachDB = one smart cabinet that reorganises its own drawers and keeps 3 copies of each.

## How it works
1. **Auto-splitting** — tables cut into **ranges** (~512 MB, ordered by primary key). Too big → split and move to a less busy node. No shard map to manage.
2. **3 copies per range, Raft consensus** — a write is done when a majority (2 of 3) agree. One node dies → the other two carry on, no failover step.
3. **Distributed ACID transactions** — a transfer across two ranges/nodes is still one transaction (no hand-written saga).

## Costs
- **Write latency**: consensus round trips; worse across regions.
- **Serializable by default** → under contention a transaction is aborted with **`40001` (restart transaction)** → app must retry.
- Splits by key **range** → sequential IDs = hot spot again → use **UUIDs** (random → spread across ranges).

## Retry errors (40001)
- €100 balance, two €80 withdrawals at the same moment, both read €100 → both commit = −€60.
- CockroachDB detects the clash: one commits, the other gets `40001`.
- App re-runs the **whole** transaction → re-reads €20 → "insufficient funds". Correct.
- `sqlalchemy-cockroachdb` has `run_transaction()` = the retry loop.
- **Trap:** a transaction may run twice → never call an external API inside it; do it outside with an idempotency key.
- Plain Postgres (read committed) doesn't abort → use `SELECT ... FOR UPDATE` instead.

## UUID caveat
- Random UUIDs: good in CockroachDB (scatter inserts). In single-node Postgres slightly worse for the B-tree (inserts land everywhere, less cache-friendly).

## Interview lines
- "CockroachDB gives Postgres-style SQL with auto-sharding, 3-way Raft replication and cross-node ACID — paid for with write latency and serializable retries."
- "Use UUID keys so inserts don't all hit one range; wrap transactions in a retry loop and keep external calls outside."
