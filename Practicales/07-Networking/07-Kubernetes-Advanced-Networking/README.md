# Kubernetes Advanced Networking

## 1. What is Kubernetes Advanced Networking?

Kubernetes Advanced Networking covers the underlying network infrastructure components that enable cluster networking. This includes kube-proxy, iptables, IPVS, eBPF, overlay vs underlay networking, and protocols like VXLAN and BGP that power Pod-to-Pod and Service-to-Pod communication.

## 2. Why do we need to understand Advanced Networking?

Understanding advanced networking is essential for troubleshooting complex network issues, optimizing performance, and making architectural decisions about CNI plugins and proxy modes. It is a key topic for the CKA exam.

| Topic | Relevance |
|---|---|
| kube-proxy | Service routing on every node |
| iptables | Traditional packet filtering |
| IPVS | High-performance load balancing |
| eBPF | Next-generation packet processing |
| Overlay/Underlay | Network topology choices |

## 3. YAML Configuration

Configure kube-proxy mode via ConfigMap:

```yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: kube-proxy
  namespace: kube-system
data:
  config.conf: |
    apiVersion: kubeproxy.config.k8s.io/v1alpha1
    kind: KubeProxyConfiguration
    mode: "ipvs"
    ipvs:
      scheduler: "rr"
      strictARP: true
```

## 4. How does it work?

1. kube-proxy watches the Kubernetes API for Service and Endpoint changes.
2. It programs iptables rules or IPVS tables on each node for Service routing.
3. When traffic hits a Service ClusterIP, the rules redirect it to a backend Pod.
4. The CNI plugin handles Pod-to-Pod routing via overlay or native routing.
5. Advanced options like eBPF bypass iptables entirely for better performance.

## 5. What happens if kube-proxy is not running on a node?

If kube-proxy is not running, Service ClusterIPs and NodePorts stop working on that node. Pods on the node cannot reach Services by their ClusterIP. Direct Pod-to-Pod communication still works (handled by CNI). Existing iptables/IPVS rules remain until they become stale.

## 6. Difference between proxy modes

| Feature | iptables | IPVS | eBPF (Cilium) |
|---|---|---|---|
| Performance | Degrades with scale | O(1) lookup | Highest |
| Load balancing | Random | Multiple algorithms | Multiple |
| Connection tracking | conntrack | conntrack | eBPF maps |
| Scalability | Thousands of services | Tens of thousands | Highest |
| Session affinity | Yes | Yes | Yes |

## 7. Important Commands

Check kube-proxy mode:

```bash
kubectl get configmap kube-proxy -n kube-system -o yaml | grep mode
```

View iptables rules:

```bash
iptables -t nat -L KUBE-SERVICES
```

Check IPVS rules:

```bash
ipvsadm -Ln
```

Restart kube-proxy:

```bash
kubectl rollout restart daemonset kube-proxy -n kube-system
```

## 8. Interview Questions

**Q1. What are the three kube-proxy modes?**
userspace (legacy, slow), iptables (default, uses NAT rules), and IPVS (high-performance, hash-based load balancing). eBPF-based solutions like Cilium can replace kube-proxy entirely.

**Q2. Why is IPVS faster than iptables?**
iptables evaluates rules sequentially (O(n) complexity). IPVS uses hash tables for O(1) lookups regardless of the number of services. IPVS also supports multiple load balancing algorithms.

**Q3. What is the difference between overlay and underlay networking?**
Overlay encapsulates packets in tunnels (VXLAN, IPIP) over the existing network. Underlay uses the physical network directly with native routing (BGP). Overlay is more flexible; underlay has better performance.

**Q4. What is conntrack and why is it important?**
conntrack (connection tracking) tracks the state of network connections for NAT and stateful packet filtering. iptables and IPVS modes rely on conntrack. High conntrack table usage can cause performance issues and dropped connections.

**Q5. Can Kubernetes work without kube-proxy?**
Yes, with CNI plugins like Cilium that handle Service routing via eBPF. This eliminates the need for kube-proxy and provides better performance by processing packets directly in the kernel.
