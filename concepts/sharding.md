# Sharding

- **Replication** = copies (all data, one write primary) → read load / failover.
- **Sharding** = split → data or write volume too big for one node.

## Shard LAST — try in this order
vertical (bigger box) → read replicas → cache → partitioning (e.g. by month) + archive → **federation** (split by service) → shard.
Thresholds: < 1 TB never · 1–10 TB partition + archive · > 10 TB or > ~10–20k writes/s sustained → consider.

## Shard key = data that is queried together
- Banking: `account_id` (or `customer_id`) → an account and all its transactions on ONE shard → "show my transactions" = single-shard query.

## Mapping key → shard
- **Range** (IDs 1–10M → shard 1 …): simple, range scans easy, BUT sequential IDs → all new rows hit the newest shard = **hot spot**.
- **Hash** (`hash(key) % N`): even spread; adding a shard reshuffles almost everything → **consistent hashing** or many logical shards (e.g. 1024) mapped onto physical nodes.
- **Directory**: lookup table key → shard; flexible, but the table is a dependency.

## Who routes?
1. **Application** — library holds the shard map. Full control, all the complexity in your code.
2. **Proxy / coordinator** — **Citus** (Postgres), **Vitess** (MySQL). App sees one DB.
3. **Distributed SQL** — **CockroachDB** shards + rebalances itself → [cockroachdb.md](cockroachdb.md).

## Costs
- Cross-shard queries → scatter-gather.
- Cross-shard transactions (transfer between accounts on 2 shards) → saga / 2PC.
- Hot keys (one giant customer) → composite key `customer_id + hash(user_id)`.
- Analytics across all shards → CDC / outbox → warehouse (OLTP vs OLAP).

## Interview lines
- "Shard last: replicas, cache, partitioning, split by service first."
- "Shard key = what's queried together — account_id, so transactions stay with their account."
- "Hash, not range, to avoid a hot newest shard; consistent hashing so adding nodes doesn't reshuffle everything."
