# Cilium

## 1. What is Cilium?

Cilium is an open-source CNI plugin that uses eBPF (extended Berkeley Packet Filter) technology for high-performance networking, security, and observability in Kubernetes. It provides L3/L4 and L7 network policies, transparent encryption, and built-in observability through Hubble.

## 2. Why do we need Cilium?

Traditional CNI plugins rely on iptables for packet processing, which becomes slow with thousands of rules. Cilium uses eBPF programs in the Linux kernel for much faster packet processing, advanced L7 policy enforcement (HTTP, gRPC, Kafka), and deep observability without sidecars.

| Traditional CNI | Cilium |
|---|---|
| iptables-based | eBPF-based |
| L3/L4 policies only | L3/L4 + L7 policies |
| No built-in observability | Hubble for flow visibility |
| Requires kube-proxy | Can replace kube-proxy |

## 3. YAML Configuration

Example Cilium Network Policy with L7 filtering:

```yaml
apiVersion: cilium.io/v2
kind: CiliumNetworkPolicy
metadata:
  name: allow-get-only
spec:
  endpointSelector:
    matchLabels:
      app: api-server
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
                path: "/api/v1/.*"
```

## 4. How does it work?

1. Cilium agent runs as a DaemonSet on every node.
2. When a Pod is created, Cilium attaches eBPF programs to its network interface.
3. eBPF programs handle packet forwarding, load balancing, and policy enforcement in-kernel.
4. Hubble collects flow data from eBPF programs for observability.
5. Cilium can operate in VXLAN overlay, native routing, or DSR (Direct Server Return) mode.

## 5. What happens if Cilium agent restarts?

When the Cilium agent restarts, eBPF programs remain loaded in the kernel, so existing connections continue working. The agent reconnects to the Kubernetes API, resynchronizes state, and updates eBPF maps if policies changed. There is minimal disruption to running workloads.

## 6. Difference between Cilium and Calico

| Feature | Cilium | Calico |
|---|---|---|
| Data plane | eBPF | iptables/eBPF |
| L7 policies | Native (HTTP, gRPC, Kafka) | Limited |
| Observability | Hubble (built-in) | External tools needed |
| Performance | Highest | High |
| Maturity | Growing rapidly | Very mature |
| Complexity | Higher | Medium |

## 7. Important Commands

Install Cilium:

```bash
cilium install
```

Check Cilium status:

```bash
cilium status
kubectl get pods -n kube-system -l k8s-app=cilium
```

Enable Hubble observability:

```bash
cilium hubble enable --ui
```

View network flows:

```bash
hubble observe
```

Run connectivity test:

```bash
cilium connectivity test
```

## 8. Interview Questions

**Q1. What is eBPF and why does Cilium use it?**
eBPF allows running sandboxed programs in the Linux kernel without modifying kernel source. Cilium uses it for efficient packet processing, avoiding iptables overhead and enabling features like L7 filtering and observability directly in the kernel.

**Q2. What is Hubble in Cilium?**
Hubble is Cilium's built-in observability platform. It provides network flow visibility, service dependency maps, DNS monitoring, and HTTP/gRPC metrics by reading data from eBPF programs without adding sidecars.

**Q3. Can Cilium enforce L7 network policies?**
Yes. Cilium can filter traffic based on HTTP methods, paths, headers, and even gRPC and Kafka operations. This is not possible with standard Kubernetes NetworkPolicy objects.

**Q4. How does Cilium replace kube-proxy?**
Cilium implements Service load balancing directly in eBPF, handling ClusterIP, NodePort, and LoadBalancer services. This eliminates iptables rules from kube-proxy and provides better performance with features like DSR and Maglev hashing.

**Q5. What are CiliumNetworkPolicy resources?**
CiliumNetworkPolicy is a custom resource that extends standard Kubernetes NetworkPolicy with L7 rules, DNS-based policies, CIDR policies, and identity-based security. They are enforced by eBPF programs on each node.
