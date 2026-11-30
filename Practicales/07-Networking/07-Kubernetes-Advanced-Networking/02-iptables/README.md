# iptables in Kubernetes

## 1. What is iptables?

iptables is a Linux kernel firewall tool that manages packet filtering and NAT rules. In Kubernetes, kube-proxy uses iptables to implement Service routing by creating DNAT rules that redirect traffic from Service ClusterIPs to backend Pod IPs.

## 2. Why do we need iptables in Kubernetes?

iptables is the default mechanism that makes Kubernetes Services work. When traffic is sent to a Service ClusterIP, iptables NAT rules intercept the packet and redirect it to one of the backend Pod IPs, enabling the Service abstraction.

| Function | iptables Role |
|---|---|
| Service ClusterIP | DNAT to Pod IP |
| NodePort | Accept on node port, DNAT to Pod |
| Masquerading | SNAT for outbound Pod traffic |
| Network Policy | ACCEPT/DROP rules |

## 3. YAML Configuration

kube-proxy iptables configuration:

```yaml
apiVersion: kubeproxy.config.k8s.io/v1alpha1
kind: KubeProxyConfiguration
mode: "iptables"
iptables:
  masqueradeAll: false
  masqueradeBit: 14
  syncPeriod: 30s
  minSyncPeriod: 1s
```

## 4. How does it work?

1. kube-proxy creates chains in the nat table: KUBE-SERVICES, KUBE-SVC-*, KUBE-SEP-*.
2. KUBE-SERVICES chain matches Service ClusterIPs.
3. Each Service gets a KUBE-SVC-* chain with rules for each backend.
4. Random probability rules distribute traffic across backends.
5. KUBE-SEP-* chains perform DNAT to the actual Pod IP and port.
6. KUBE-POSTROUTING handles source NAT (masquerading) for return traffic.

## 5. What happens if iptables rules become too many?

With thousands of Services, iptables performance degrades because rules are evaluated sequentially (O(n)). Rule updates become slow as the entire table must be rewritten. This causes increased latency and CPU usage on nodes. For large clusters, switching to IPVS mode solves this problem.

## 6. Difference between iptables tables and chains

| Table | Purpose | Key Chains |
|---|---|---|
| nat | Address translation | PREROUTING, POSTROUTING, OUTPUT |
| filter | Packet filtering | INPUT, FORWARD, OUTPUT |
| mangle | Packet modification | All hooks |

| Kubernetes Chain | Table | Purpose |
|---|---|---|
| KUBE-SERVICES | nat | Match Service ClusterIPs |
| KUBE-SVC-* | nat | Per-Service backend selection |
| KUBE-SEP-* | nat | Per-endpoint DNAT |
| KUBE-POSTROUTING | nat | Masquerade for return traffic |

## 7. Important Commands

List Service NAT rules:

```bash
iptables -t nat -L KUBE-SERVICES -n --line-numbers
```

View rules for a specific Service:

```bash
iptables -t nat -L KUBE-SVC-XXXXXX -n
```

Count total iptables rules:

```bash
iptables -t nat -L | wc -l
```

Watch iptables rule changes:

```bash
watch -n 2 'iptables -t nat -L KUBE-SERVICES -n | wc -l'
```

Flush and resync (caution):

```bash
kubectl rollout restart daemonset kube-proxy -n kube-system
```

## 8. Interview Questions

**Q1. How does iptables implement Service load balancing?**
kube-proxy creates probability-based rules. For a Service with 3 backends, the first rule matches with 1/3 probability, the second with 1/2, and the third always. This achieves approximately equal distribution.

**Q2. What is the scalability limit of iptables mode?**
iptables performs well up to around 5,000 Services. Beyond that, rule evaluation becomes slow (O(n) sequential), updates take longer, and CPU usage increases. IPVS is recommended for larger clusters.

**Q3. What is DNAT in the context of Kubernetes Services?**
DNAT (Destination NAT) changes the destination IP of a packet. When traffic hits a Service ClusterIP, iptables DNAT rules change the destination to a backend Pod IP, redirecting the traffic transparently.

**Q4. What is masquerading and when is it used?**
Masquerading (SNAT) replaces the source IP of a packet with the node's IP. It is used when Pod traffic leaves the node so that return traffic can find its way back. kube-proxy configures masquerade rules in KUBE-POSTROUTING.

**Q5. How do you debug iptables issues in Kubernetes?**
List rules with iptables -t nat -L -n, trace packets with iptables -t nat -L KUBE-SVC-* -n, check kube-proxy logs for sync errors, and use conntrack -L to view connection tracking table entries.
