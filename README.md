# Critical Incident SOPs

![Ops](https://img.shields.io/badge/Runbooks-On--call-2EA44F?style=flat-square)
![Kafka](https://img.shields.io/badge/Kafka-231F20?style=flat-square&logo=apachekafka&logoColor=white)
![Redis](https://img.shields.io/badge/Redis-FF4438?style=flat-square&logo=redis&logoColor=white)
![ClickHouse](https://img.shields.io/badge/ClickHouse-FFCC01?style=flat-square&logo=clickhouse&logoColor=black)
![OpenShift](https://img.shields.io/badge/OpenShift-EE0000?style=flat-square&logo=redhatopenshift&logoColor=white)

First-response runbooks for the data platforms I operate. Each runbook follows the same flow so an on-call engineer can act quickly under pressure:

**Detect → Triage → Mitigate → Verify → Communicate → Post-incident**

| Runbook | Typical incidents |
|---|---|
| [Kafka / Confluent Platform](runbooks/kafka-confluent.md) | Broker down, under-replicated partitions, consumer lag, disk full, certificate expiry |
| [Redis Enterprise](runbooks/redis-enterprise.md) | Node failure, memory pressure, CRDB sync lag, license expiry |
| [ClickHouse](runbooks/clickhouse.md) | Keeper quorum loss, read-only replicas, too many parts, disk full |
| [OpenShift / Kubernetes](runbooks/openshift-kubernetes.md) | NotReady node, CrashLoopBackOff, pending pods, expired certs / CSRs |

## Severity

| Level | Definition | Response |
|---|---|---|
| **SEV-1** | Production outage or data-loss risk | Immediate; bridge call; update every 30 min |
| **SEV-2** | Degraded service, redundancy lost | Within 30 min; update every 1 h |
| **SEV-3** | No user impact, needs follow-up | Next business day |

## Ground rules

1. **Stabilise first, root-cause later.** Capture logs before restarting anything.
2. **One change at a time**, recorded with timestamp in the incident channel.
3. **Never** delete data, topics, partitions or PVCs during an incident without written approval.
4. Rolling restarts only — one node at a time, wait for full health before the next.
5. Close every SEV-1/SEV-2 with a blameless post-incident review.

> All hostnames and values here are generic examples. No customer data is stored in this repository.
