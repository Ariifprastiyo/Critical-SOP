# Runbook — OpenShift / Kubernetes

## Quick health check

```bash
oc get nodes -o wide
oc get co | awk 'NR==1 || $3!="True" || $4=="True" || $5=="True"'   # OpenShift only
oc get pods -A --field-selector=status.phase!=Running,status.phase!=Succeeded
oc get events -A --sort-by=.lastTimestamp | tail -30
```

## Node NotReady

1. `oc describe node <node>` — check Conditions (MemoryPressure, DiskPressure, PIDPressure).
2. `oc debug node/<node> -- chroot /host systemctl status kubelet crio`.
3. Pending kubelet CSRs after a long shutdown or cert rotation:
   `oc get csr | grep Pending` then `oc adm certificate approve <csr>`.
4. If the node must be drained: `oc adm cordon <node>` → `oc adm drain <node> --ignore-daemonsets --delete-emptydir-data`.

## CrashLoopBackOff

```bash
oc logs <pod> -n <ns> --previous
oc describe pod <pod> -n <ns>      # OOMKilled? probe failures? missing secret/configmap?
```
Fix the cause (limits, config, dependency) — do not just delete the pod repeatedly.

## Pods stuck Pending

- `oc describe pod` → `FailedScheduling` reason: insufficient CPU/memory, node selector/taints, or unbound PVC.
- On OpenShift also check the namespace annotation `openshift.io/node-selector` and SCC admission errors.

## Router / Route not reachable

```bash
oc get pods -n openshift-ingress -o wide
oc get route -n <ns>
curl -kv https://<route-host>
```
For TLS passthrough routes, the backend must terminate TLS itself and the client must send SNI.
