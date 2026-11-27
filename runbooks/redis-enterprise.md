# Runbook — Redis Enterprise

## Quick health check

```bash
rladmin status extra all
rladmin status issues_only
rladmin cluster running_actions
curl -sk -u "$RE_USER:$RE_PASS" https://localhost:9443/v1/license | jq '.expired, .expiration_date'
```

## Node failure

1. `rladmin status nodes` — confirm which node is down.
2. Shards on the failed node fail over to replicas automatically (replication must be enabled).
3. Recover the node (`supervisorctl status` on the host). If unrecoverable, replace it: `rladmin node <id> remove`, then join a new node.
4. Verify all shards are back to `master`/`slave` pairs with `rladmin status shards`.

## Memory pressure / evictions

- Check `used_memory` vs. `memory_size` per database in `rladmin status databases`.
- Look for big keys: `redis-cli -h <db-endpoint> -p <port> --bigkeys`.
- Increase the database memory limit or add shards online (`rladmin tune db` / UI), with owner approval.

## Active-Active (CRDB) sync lag

```bash
crdb-cli crdb list
crdb-cli crdb get --crdb-guid <guid>
```
Check inter-cluster connectivity (ports 9443 and the syncer port range), then the `syncer` status in `rladmin status extra all`.

## License expiry

Apply the renewed license online from the UI or `PUT /v1/license`; no restart is required. Confirm the new expiry date afterwards.
