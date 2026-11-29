# Replication, failover, backups / PITR (Postgres)

## Replication = copies of ALL data
- Primary takes all writes; replicas receive the **WAL** stream and replay it.
- **Sync replica**: commit waits until the replica has the WAL → no data loss on failover, slightly slower writes (`synchronous_standby_names`).
- **Async read replicas**: commit doesn't wait → fast, but **replication lag** → a read right after a write can be stale (read-your-writes: read from primary for that user/request).
- Setup: `wal_level`, `max_wal_senders`, replication role + `pg_hba`, `pg_basebackup -R` → `standby.signal`.

## Failover
- Postgres has no auto-failover built in. **Patroni + etcd**: leader lock with TTL, majority of 3 → promote the sync replica, old primary demoted → no split brain. Manual = `pg_promote()`.
- Redis equivalent = **Sentinel**.
- **PgBouncer** = connection pooler (1000 app connections → ~50 DB connections). Not failover.

## Replication is NOT a backup
- `DELETE FROM accounts` by mistake → the sync replica copies it within milliseconds. Replication protects against **hardware** failure, not **human** mistakes.

## PITR (point-in-time recovery)
- **Base backup** (photo) + **continuous WAL archive** (video). Tools: pgBackRest, WAL-G, or the managed-DB checkbox.
- Recovery:
  1. Restore base backup into a **NEW, separate instance**.
  2. Replay WAL up to just **before** the bad statement (`recovery_target_time`) and stop. You can't skip one WAL record and continue.
  3. **Diff** restored copy vs live primary → find the deleted rows → INSERT only those back into the live primary (check for conflicts, e.g. reused IDs).
  4. Throw the restored copy away. Live system stays up; good writes since the delete are kept.
- Promote the restored copy only if the live primary is unusable — then rebuild replicas from the new primary.

## RPO vs RTO
- **RPO** = how much data you can lose (looks backwards). **RTO** = how long you're down (looks forwards).

## Prevention
- Soft delete (`deleted_at`), audit log, least privilege (app user can't `DROP`), delayed replica (lags e.g. 1 h on purpose).

## Interview lines
- "Sync replica for zero-loss failover via Patroni, async replicas for reads — watch replication lag."
- "Replication isn't a backup — a bad DELETE replicates instantly. That's what PITR is for."
- "Restore to a separate instance just before the incident, diff, re-insert the missing rows into live."
