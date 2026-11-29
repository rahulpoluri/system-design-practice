# Caching depth

## Patterns
- **Cache-aside** (most common): read cache → miss → DB → fill cache.
- **Write-through**: write DB + cache together → fresh, slower writes.
- **Write-behind**: write cache, flush later → lost if Redis dies → counters only, never money.

## Invalidation
- Write DB **then DELETE** the key (don't update it: racing writers leave an old value; deleting *before* the write lets a reader refill the old value). TTL as safety net.

## Stampede (hot key expires, 1000 requests rebuild at once)
- Lock / single-flight in **Redis**: `SET lock:key <uuid> NX EX 5` → exactly one winner rebuilds, others wait ~50 ms or serve stale.
  - `NX` = only if not exists (Redis single-threaded → one OK). `EX 5` = auto-expire if the winner crashes. Release only if value == your token (Lua, atomic).
- Jittered TTLs, stale-while-revalidate.
- An in-process cache does NOT fix a stampede (it's empty too at rebuild time).

## Hot key
- In-process L1 cache for a few seconds, or replicate the key (`key:1..N`).

## Why Redis and not app RAM?
- 10 pods × 4 workers = 40 separate caches → lower hit rate, inconsistent, invalidation can't reach all, deploys wipe them, shared state (rate-limit counters, locks, sessions) must be shared.
- Use both: L1 in-process (seconds) + L2 Redis.

## Interview lines
- "Cache-aside, write DB then delete the key, TTL as a net."
- "Stampede: a Redis lock with NX EX so one request rebuilds."
