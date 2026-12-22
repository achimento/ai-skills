---
name: Cluster Stability Audit
description: Health and stability review of the levahub cluster. Use when asked to verify or improve cluster stability, check control-plane or etcd health, node or workload pressure, restarts, capacity, or backup health.
---

# Cluster Stability Audit

## Architecture and known risks

- The control plane is a single node: k8s-master-01-pi4 runs k3s with embedded etcd, and the second master (k8s-master-02-pi5) is currently disabled. There is no control-plane redundancy; master failure takes the cluster down.
- The master is a Raspberry Pi 4 with reserved CPU and memory for the system and kubelet; it is tainted so application workloads do not schedule there. Disk and I/O pressure on the master directly affects etcd.
- The remote oracle worker depends on Tailscale connectivity; network degradation between nodes affects cross-node traffic, which runs as Cilium VXLAN over Tailscale IPs.
- etcd snapshots are copied to the remote NAS by a backup CronJob; verify its recent runs as part of any stability review.

## Workflow

1. Nodes. Use the kubernetes MCP and VictoriaMetrics queries: node readiness, uptime, CPU, memory, and disk pressure, and allocatable versus physical capacity, especially on the Pi4 master.
2. Control plane. etcd metrics: leader changes, fsync and commit durations, database size, snapshot counts. k3s restart counts, API server readiness, and control-plane pod events.
3. Workloads. Restart counts and reasons, OOMKills, pending or unschedulable pods, PVC usage and growth, HelmRelease and Flux reconciliation status, and the system-upgrade-controller.
4. Logs. Use the victorialogs MCP to look for error bursts, backoff loops, disk pressure messages, and etcd warnings.
5. Backups. Confirm the etcd backup CronJob completed recently and successfully.
6. Report. Summarize current health, risks ranked by likelihood and impact, and concrete mitigations as proposed changes to achimento/levahub through pull requests.

## Constraints

Read-only access through the kubernetes and victorialogs MCPs. Suggested fixes go into pull requests; never restart workloads or change cluster state directly.
