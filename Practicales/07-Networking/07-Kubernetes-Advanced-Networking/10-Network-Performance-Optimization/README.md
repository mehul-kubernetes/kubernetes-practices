# Network Performance Optimization

## 1. What is Network Performance Optimization?

Network Performance Optimization in Kubernetes involves tuning network configurations to maximize throughput, minimize latency, and efficiently use resources. This includes choosing the right CNI, proxy mode, MTU settings, DNS tuning, and kernel parameters.

## 2. Why do we need Network Performance Optimization?

Default Kubernetes networking configurations prioritize compatibility over performance. For high-throughput, low-latency workloads, optimization can significantly improve application response times and cluster efficiency.

| Optimization | Impact |
|---|---|
| eBPF instead of iptables | Lower latency, less CPU |
| Native routing instead of overlay | Full MTU, no encap overhead |
| IPVS instead of iptables proxy | Better Service routing at scale |
| DNS caching | Reduced DNS latency |
| Kernel tuning | Higher throughput |

## 3. YAML Configuration

NodeLocal DNSCache for DNS optimization:

```yaml
apiVersion: apps/v1
kind: DaemonSet
metadata:
  name: node-local-dns
  namespace: kube-system
spec:
  selector:
    matchLabels:
      k8s-app: node-local-dns
  template:
    metadata:
      labels:
        k8s-app: node-local-dns
    spec:
      hostNetwork: true
      containers:
        - name: node-cache
          image: registry.k8s.io/dns/k8s-dns-node-cache:1.22.23
          args:
            - -localip
            - "169.254.20.10"
            - -conf
            - "/etc/Corefile"
```

## 4. How does it work?

1. Choose eBPF-based CNI (Cilium) for in-kernel packet processing.
2. Use native routing (BGP) instead of overlay when possible.
3. Switch kube-proxy to IPVS mode for large clusters.
4. Deploy NodeLocal DNSCache to reduce DNS latency.
5. Set correct MTU values for the network path.
6. Tune kernel parameters (conntrack table size, socket buffers).

## 5. What happens if MTU is set incorrectly?

If MTU is too high, packets are fragmented or dropped, causing retransmissions and poor performance. If MTU is too low, more packets are needed for the same data, increasing overhead. For overlay networks, reduce MTU by encapsulation overhead (50 for VXLAN, 20 for IPIP).

## 6. Difference between optimization approaches

| Area | Default | Optimized |
|---|---|---|
| Proxy mode | iptables | IPVS or eBPF |
| CNI mode | Overlay (VXLAN) | Native routing (BGP) |
| DNS | CoreDNS only | NodeLocal DNSCache |
| MTU | Auto-detected | Manually tuned |
| Kernel buffers | Default | Tuned for throughput |
| Connection tracking | Default limits | Increased limits |

## 7. Important Commands

Check current MTU:

```bash
kubectl exec <pod-name> -- ip link show eth0 | grep mtu
```

Deploy NodeLocal DNSCache:

```bash
kubectl apply -f node-local-dns.yaml
```

Tune kernel parameters:

```bash
sysctl -w net.core.somaxconn=32768
sysctl -w net.ipv4.tcp_max_syn_backlog=32768
sysctl -w net.netfilter.nf_conntrack_max=1000000
```

Benchmark network performance:

```bash
kubectl exec <iperf-server> -- iperf3 -s
kubectl exec <iperf-client> -- iperf3 -c <server-ip> -t 30
```

Check conntrack usage:

```bash
conntrack -C
cat /proc/sys/net/netfilter/nf_conntrack_max
```

## 8. Interview Questions

**Q1. What is the most impactful network optimization for large clusters?**
Switching from iptables to IPVS or eBPF (Cilium) for Service routing. At scale, iptables sequential rule evaluation becomes the biggest bottleneck, and IPVS/eBPF provide O(1) performance.

**Q2. What is NodeLocal DNSCache?**
A DaemonSet that runs a DNS cache on each node. Pods query the local cache first, reducing latency and load on CoreDNS. It also avoids conntrack issues with UDP DNS packets.

**Q3. How do you determine the correct MTU for Pods?**
Start with the network interface MTU (usually 1500), subtract encapsulation overhead (50 for VXLAN, 20 for IPIP), and set the Pod network MTU accordingly. Test with ping -M do -s <size> to verify.

**Q4. What kernel parameters should be tuned for high-throughput?**
Increase nf_conntrack_max for more connections, increase tcp_max_syn_backlog for connection bursts, increase somaxconn for socket backlogs, and tune tcp_rmem/tcp_wmem for buffer sizes.

**Q5. How do you benchmark Kubernetes network performance?**
Use iperf3 or netperf between Pods for throughput and latency testing. Test same-node and cross-node scenarios. Compare overlay vs native routing performance. Measure DNS resolution latency with dig or nslookup.
