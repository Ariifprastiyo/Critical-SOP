# Runbook — ClickHouse

## Quick health check

```sql
SELECT * FROM system.replicas WHERE is_readonly OR absolute_delay > 300;
SELECT database, table, count() AS parts FROM system.parts WHERE active GROUP BY 1,2 ORDER BY parts DESC LIMIT 10;
SELECT name, free_space, total_space FROM system.disks;
SELECT query_id, elapsed, query FROM system.processes ORDER BY elapsed DESC LIMIT 10;
```
```bash
echo mntr | nc keeper1.example.local 2181 | grep -E 'zk_server_state|zk_followers|zk_outstanding_requests'
```

## Keeper quorum lost / replicas read-only

1. Check each Keeper node: `systemctl status clickhouse-keeper`, `echo ruok | nc <host> 2181`.
2. Restore a majority (2 of 3). Replicated tables leave read-only mode automatically.
3. If a replica stays read-only: `SYSTEM RESTART REPLICA db.table;`.

## Too many parts (inserts rejected)

- Cause: many small inserts. Batch them (≥ 10k rows or ≥ 1 s per insert) or enable `async_insert`.
- Short-term: `OPTIMIZE TABLE db.table PARTITION <p>;` on the hottest partitions (off-peak).

## Long-running or runaway query

```sql
KILL QUERY WHERE query_id = '<id>';
```
Then apply limits on the offending user's settings profile (`max_execution_time`, `max_memory_usage`).

## Disk full

Drop or move old partitions with owner approval (`ALTER TABLE … DROP PARTITION` / `MOVE PARTITION … TO DISK`), or tighten TTL rules.
