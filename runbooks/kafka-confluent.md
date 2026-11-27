# Runbook — Kafka / Confluent Platform

## Quick health check

```bash
BS=broker1.example.local:9092; CFG=client.properties
kafka-metadata-quorum --bootstrap-server $BS --command-config $CFG describe --status
kafka-topics --bootstrap-server $BS --command-config $CFG --describe --under-replicated-partitions
kafka-topics --bootstrap-server $BS --command-config $CFG --describe --unavailable-partitions
kafka-consumer-groups --bootstrap-server $BS --command-config $CFG --describe --all-groups | sort -k6 -nr | head
```

## Broker down

1. `systemctl status confluent-server` and `journalctl -u confluent-server -n 200` on the affected host.
2. Check disk (`df -h /var/lib/kafka`), memory/OOM (`dmesg -T | grep -i oom`) and certificates.
3. Start the broker; watch URP drop to zero before closing the incident.
4. If the host is lost, keep partitions served by remaining replicas — **do not** enable unclean leader election without approval.

## Under-replicated partitions (URP)

- Single broker → see *Broker down*.
- Many brokers → network or disk latency: check `RequestHandlerAvgIdlePercent` and `NetworkProcessorAvgIdlePercent` (< 0.3 is critical).
- After recovery, run a preferred leader election if leadership is skewed:
  `kafka-leader-election --bootstrap-server $BS --command-config $CFG --election-type preferred --all-topic-partitions`

## Disk full

1. Identify the largest topics: `kafka-log-dirs --bootstrap-server $BS --command-config $CFG --describe`.
2. Temporarily lower retention on the offending topic (with owner approval):
   `kafka-configs --bootstrap-server $BS --command-config $CFG --alter --entity-type topics --entity-name <topic> --add-config retention.ms=3600000`
3. Revert retention after disk is extended.

## Certificate expiry

```bash
openssl s_client -connect broker1.example.local:9092 </dev/null 2>/dev/null | openssl x509 -noout -enddate
keytool -list -v -keystore kafka.keystore.jks | grep -i "valid until"
```
Renew keystores/truststores, then rolling-restart components one by one (controllers → brokers → SR/Connect/REST/ksqlDB → Control Center).
