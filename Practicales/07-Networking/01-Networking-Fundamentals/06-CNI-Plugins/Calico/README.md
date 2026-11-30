# Calico

## 1. What is Calico?

Calico is a widely-used open-source CNI plugin for Kubernetes that provides networking and network policy enforcement. It supports multiple data plane modes including iptables, IPVS, and eBPF, and can operate with overlay (VXLAN, IPIP) or native BGP routing for high-performance Pod networking.

## 2. Why do we need Calico?

Calico is one of the most popular production-grade CNI plugins because it combines networking with robust network policy enforcement. It supports both overlay and non-overlay modes, making it flexible for different infrastructure types from cloud to bare metal.

| Feature | Benefit |
|---|---|
| Network Policies | Fine-grained traffic control |
| BGP Routing | High-performance, no encapsulation overhead |
| IPIP/VXLAN | Works across different subnets |
| WireGuard encryption | Secure Pod-to-Pod traffic |

## 3. YAML Configuration

Install Calico with default configuration:

```yaml
apiVersion: operator.tigera.io/v1
kind: Installation
metadata:
  name: default
spec:
  calicoNetwork:
    bgp: Enabled
    ipPools:
      - blockSize: 26
        cidr: 192.168.0.0/16
        encapsulation: VXLANCrossSubnet
        natOutgoing: Enabled
        nodeSelector: all()
```

Example Network Policy with Calico:

```yaml
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: allow-frontend
spec:
  podSelector:
    matchLabels:
      app: backend
  ingress:
    - from:
        - podSelector:
            matchLabels:
              app: frontend
      ports:
        - port: 8080
```

## 4. How does it work?

1. Calico runs as a DaemonSet (calico-node) on every cluster node.
2. Each node is assigned a block of IPs from the configured IP pool.
3. When a Pod is created, Calico assigns an IP and creates a veth pair.
4. In BGP mode, routes are exchanged between nodes for direct routing.
5. In overlay mode, packets are encapsulated in VXLAN or IPIP tunnels.
6. Felix (Calico agent) programs iptables or eBPF rules for network policies.

## 5. What happens if calico-node Pod crashes on a node?

If calico-node crashes, existing Pods on that node continue to work with their current network configuration. However, new Pods cannot be scheduled with networking, network policy updates are not applied, and BGP routes may become stale. Kubernetes will attempt to restart the calico-node Pod automatically via the DaemonSet controller.

## 6. Difference between Calico routing modes

| Feature | BGP (No Overlay) | IPIP | VXLAN |
|---|---|---|---|
| Encapsulation | None | IP-in-IP | UDP |
| Performance | Best | Good | Good |
| Cross-subnet | Needs BGP peering | Yes | Yes |
| MTU overhead | None | 20 bytes | 50 bytes |
| Use case | Bare metal, same L2 | Mixed environments | Cloud, any network |

## 7. Important Commands

Install Calico:

```bash
kubectl apply -f https://raw.githubusercontent.com/projectcalico/calico/v3.26.0/manifests/calico.yaml
```

Check Calico status:

```bash
kubectl get pods -n kube-system -l k8s-app=calico-node
```

Install calicoctl:

```bash
kubectl apply -f https://raw.githubusercontent.com/projectcalico/calico/v3.26.0/manifests/calicoctl.yaml
```

Check Calico node status:

```bash
calicoctl node status
```

View IP pools:

```bash
calicoctl get ippools -o wide
```

## 8. Interview Questions

**Q1. What are the main components of Calico?**
Felix (policy enforcement agent), BIRD (BGP daemon for route distribution), confd (configuration management), and the Calico API server. Felix runs on every node and programs routes and ACLs.

**Q2. What is the difference between Calico BGP and VXLAN modes?**
BGP mode uses native routing without encapsulation for best performance but requires L2 adjacency or BGP peering. VXLAN mode encapsulates packets in UDP tunnels, working across any network but with slight overhead.

**Q3. How does Calico enforce network policies?**
Calico uses Felix to translate Kubernetes NetworkPolicy objects into iptables rules (or eBPF programs) on each node. It supports both Kubernetes standard and Calico-specific extended network policies.

**Q4. What is Calico's eBPF data plane?**
Calico can use eBPF instead of iptables for packet processing. eBPF provides better performance, native service load balancing (replacing kube-proxy), and improved observability.

**Q5. Can Calico replace kube-proxy?**
Yes, when using the eBPF data plane, Calico can handle Service routing natively, eliminating the need for kube-proxy. This provides better performance and reduced resource usage.
