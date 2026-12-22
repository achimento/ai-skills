---
name: Kubernetes Debugging
description: General workflow for debugging workloads and cluster problems on the levahub Kubernetes cluster. Use when diagnosing failing pods, crash loops, scheduling problems, connectivity issues, or resource problems.
---

# Kubernetes Debugging

Work the problem in this order and keep evidence for each step.

1. Identify the scope. Which namespace, workload, or node? What changed recently? Use the kubernetes MCP to inspect the resource and its events.
2. Events. Recent events for the pod, its workload, and its node usually name the problem directly: image pull errors, failed probes, scheduling constraints, OOMKills.
3. Logs. Pod logs through the kubernetes MCP, and wider log queries through the victorialogs MCP. Narrow by namespace, pod, and time range first.
4. Metrics. VictoriaMetrics queries through the kubernetes MCP for resource usage, saturation, and changes around the time the problem started.
5. Network. Cilium network policies, Services, Endpoints, Gateways, and HTTPRoutes when the problem is connectivity. Remember cross-node traffic runs over Tailscale and the oracle worker is remote.
6. Constraints. Kubernetes access is read-only through MCP servers. Do not exec into pods, restart workloads, or change resources. Propose the fix as a pull request to achimento/levahub when requested.
7. Report. State the diagnosis with the evidence that supports it, the suggested fix, and any checks you could not perform.

Notes for this cluster: single control plane on k8s-master-01-pi4 (k3s with etcd); gVisor runs the OpenCode pods on k8s-worker-03-hpz2; Home Assistant runs hostNetwork on k8s-worker-02-msi; the public ingress runs on k8s-worker-01-oracle behind Cloudflare.
