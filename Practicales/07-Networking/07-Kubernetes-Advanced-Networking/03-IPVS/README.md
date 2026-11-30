# IPVS (IP Virtual Server)

## 1. What is IPVS?

IPVS (IP Virtual Server) is a Linux kernel-level load balancer built on top of Netfilter. In Kubernetes, kube-proxy can use IPVS mode instead of iptables for more efficient and scalable Service routing, using hash tables for O(1) lookups.

## 2. Why do we need IPVS?

For clusters with thousands of Services, iptables becomes a bottleneck due to sequential rule evaluation. IPVS provides O(1) performance regardless of the number of Services, supports multiple load balancing algorithms, and handles high-throughput traffic more efficiently.

| Aspect | iptables | IPVS |
|---|---|---|
| Lookup complexity | O(n) | O(1) |
| Services supported | ~5,000 | 10,000+ |
| Load balancing | Random | rr, lc, dh, sh, sed, nq |
| Rule update | Full table rewrite | Incremental |
| CPU usage at scale | High | Low |

## 3. YAML Configuration

```yaml
apiVersion: kubeproxy.config.k8s.io/v1alpha1
kind: KubeProxyConfiguration
mode: "ipvs"
ipvs:
  scheduler: "rr"
  syncPeriod: 30s
  minSyncPeriod: 2s
  strictARP: true
```

## 4. How does it work?

1. kube-proxy creates IPVS virtual servers for each Service ClusterIP.
2. Backend Pods are added as real servers to the virtual server.
3. IPVS uses hash tables in the kernel for fast destination lookup.
4. The scheduler algorithm (round-robin, least-connections, etc.) selects the backend.
5. IPVS performs DNAT in the kernel, redirecting traffic to the selected Pod.
6. Changes are applied incrementally without rewriting all rules.

## 5. What happens if IPVS kernel modules are not loaded?

If the required kernel modules (ip_vs, ip_vs_rr, ip_vs_wrr, ip_vs_sh, nf_conntrack) are not loaded, kube-proxy falls back to iptables mode and logs a warning. IPVS mode requires these modules to be available on every node.

## 6. Difference between IPVS scheduling algorithms

| Algorithm | Code | Description |
|---|---|---|
| Round Robin | rr | Equal distribution in order |
| Least Connection | lc | Fewest active connections |
| Destination Hashing | dh | Hash destination IP |
| Source Hashing | sh | Hash source IP (session affinity) |
| Shortest Expected Delay | sed | Lowest (active+1)/weight |
| Never Queue | nq | Send to idle server, then sed |

## 7. Important Commands

Enable IPVS mode:

```bash
kubectl edit configmap kube-proxy -n kube-system
# Set mode: "ipvs"
kubectl rollout restart daemonset kube-proxy -n kube-system
```

Load required kernel modules:

```bash
modprobe ip_vs
modprobe ip_vs_rr
modprobe ip_vs_wrr
modprobe ip_vs_sh
modprobe nf_conntrack
```

View IPVS rules:

```bash
ipvsadm -Ln
```

Check IPVS statistics:

```bash
ipvsadm -Ln --stats
```

Verify kube-proxy mode:

```bash
kubectl logs -n kube-system -l k8s-app=kube-proxy | grep "Using ipvs"
```

## 8. Interview Questions

**Q1. Why is IPVS faster than iptables?**
IPVS uses hash tables for O(1) lookups while iptables evaluates rules sequentially (O(n)). IPVS also supports incremental updates while iptables requires full table rewrites.

**Q2. How do you switch from iptables to IPVS mode?**
Edit the kube-proxy ConfigMap and change mode to "ipvs". Ensure IPVS kernel modules are loaded on all nodes. Restart the kube-proxy DaemonSet. Set strictARP: true if using MetalLB or similar.

**Q3. What is strictARP in IPVS configuration?**
strictARP ensures the node only responds to ARP requests for its own IP addresses. This is required when using IPVS with Layer 2 load balancers like MetalLB to prevent ARP conflicts.

**Q4. What kernel modules are required for IPVS?**
ip_vs (core module), ip_vs_rr (round robin), ip_vs_wrr (weighted round robin), ip_vs_sh (source hashing), and nf_conntrack (connection tracking).

**Q5. What happens if IPVS modules are not available?**
kube-proxy automatically falls back to iptables mode and logs a warning message. The cluster continues to function but without IPVS performance benefits.
