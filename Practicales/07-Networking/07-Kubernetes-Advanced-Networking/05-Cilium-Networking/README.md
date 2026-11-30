# Cilium Networking

## 1. What is Cilium Networking?

Cilium Networking is a comprehensive eBPF-based networking solution for Kubernetes that provides CNI networking, load balancing, network policies (L3-L7), encryption, and observability. It can fully replace kube-proxy and traditional CNI plugins with a high-performance eBPF data plane.

## 2. Why do we need Cilium Networking?

Cilium provides the highest networking performance by processing packets in the kernel via eBPF. It supports advanced features like L7 network policies, transparent encryption, Hubble observability, and multi-cluster networking that traditional CNI plugins cannot match.

| Feature | Traditional CNI + kube-proxy | Cilium |
|---|---|---|
| Packet processing | iptables | eBPF (in-kernel) |
| Network policies | L3/L4 only | L3/L4 + L7 |
| Observability | External tools | Hubble (built-in) |
| Encryption | Separate setup | Native WireGuard/IPsec |
| kube-proxy | Required | Replaced |

## 3. YAML Configuration

```yaml
apiVersion: cilium.io/v2
kind: CiliumNetworkPolicy
metadata:
  name: l7-api-policy
spec:
  endpointSelector:
    matchLabels:
      app: api
  ingress:
    - fromEndpoints:
        - matchLabels:
            app: frontend
      toPorts:
        - ports:
            - port: "80"
              protocol: TCP
          rules:
            http:
              - method: GET
                path: "/api/v1/users"
              - method: POST
                path: "/api/v1/users"
```

## 4. How does it work?

1. Cilium agent runs as a DaemonSet on every node.
2. eBPF programs are attached to Pod network interfaces for packet processing.
3. BPF maps store service endpoints, policy rules, and connection state.
4. Service load balancing happens in eBPF, replacing kube-proxy.
5. CiliumNetworkPolicy resources define L3-L7 access rules.
6. Hubble collects flow data from eBPF for observability.

## 5. What happens if you upgrade Cilium on a running cluster?

Cilium supports rolling upgrades. The DaemonSet is updated node by node. During upgrade on each node, there may be brief disruption. eBPF programs are reloaded with the new version. Existing connections may be interrupted on the upgrading node. Rolling updates minimize cluster-wide impact.

## 6. Difference between Cilium features

| Feature | Description |
|---|---|
| CNI | Pod IP assignment and networking |
| kube-proxy replacement | eBPF-based Service load balancing |
| Network Policy | L3/L4 and L7 policy enforcement |
| Hubble | Flow-based observability and monitoring |
| ClusterMesh | Multi-cluster connectivity |
| Encryption | WireGuard or IPsec transparent encryption |
| Bandwidth Manager | Pod-level bandwidth limiting |
| Egress Gateway | Controlled egress through specific nodes |

## 7. Important Commands

Install Cilium:

```bash
cilium install
```

Check Cilium status:

```bash
cilium status --wait
```

Enable Hubble:

```bash
cilium hubble enable --ui
```

View BPF service map:

```bash
cilium bpf lb list
```

Run connectivity test:

```bash
cilium connectivity test
```

View network flows:

```bash
hubble observe --follow
```

## 8. Interview Questions

**Q1. How does Cilium replace kube-proxy?**
Cilium implements Service load balancing in eBPF programs that run in the kernel. It uses BPF maps for O(1) endpoint lookups, supports DSR (Direct Server Return), and Maglev consistent hashing for better performance than iptables.

**Q2. What is Hubble?**
Hubble is Cilium's observability platform. It provides real-time network flow visibility, service dependency maps, DNS monitoring, and L7 metrics by reading data from eBPF programs without sidecar overhead.

**Q3. What is ClusterMesh in Cilium?**
ClusterMesh enables multi-cluster connectivity where Pods across different clusters can communicate directly. It provides global service discovery and cross-cluster network policies.

**Q4. How does Cilium handle L7 policies?**
Cilium uses eBPF-based L7 proxy (Envoy) for HTTP, gRPC, and Kafka traffic. CiliumNetworkPolicy resources can filter by HTTP method, path, headers, and gRPC service names.

**Q5. What encryption options does Cilium support?**
Cilium supports WireGuard (simpler, better performance) and IPsec (standards-based) for transparent node-to-node encryption. All Pod traffic is encrypted without application changes.
