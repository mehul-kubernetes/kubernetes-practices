# Kubernetes Networking

## 1. What is Kubernetes Networking?

Kubernetes networking is a flat, cluster-wide network model that enables Pods, Services, and external clients to communicate seamlessly without requiring manual NAT between Pods.

Kubernetes enforces four core networking requirements:
- Every Pod gets its own unique cluster IP address.
- Pods on any node can communicate with Pods on any other node directly without NAT.
- Agents on a node (such as kubelet) can communicate with all Pods on that node.
- Services and DNS (CoreDNS) provide stable virtual IPs and service discovery across ephemeral Pod IPs.

## 2. Why do we need Kubernetes Networking?

Pods are ephemeral: they get rescheduled, scaled, and replaced with new IP addresses. Applications cannot rely on hardcoded Pod IPs.

Kubernetes networking solves this through layered abstractions:

| Layer | Component | Role |
|---|---|---|
| Pod Network | CNI Plugin (Calico, Cilium, Flannel) | Assigns Pod IPs and routes Pod-to-Pod traffic across nodes |
| Service Network | `kube-proxy` + ClusterIP | Provides a stable virtual IP and load balancing across matching Pods |
| DNS | CoreDNS | Resolves Service names (`svc.namespace.svc.cluster.local`) to IPs |
| North-South Traffic | Ingress / Gateway API / LoadBalancer | Routes external HTTP/HTTPS and TCP traffic into the cluster |
| Traffic Control | NetworkPolicy | Acts as a Pod-level firewall restricting ingress and egress traffic |

## 3. YAML Configuration

Example combining a Service and a NetworkPolicy restricting Pod access:

```yaml
apiVersion: v1
kind: Service
metadata:
  name: web-svc
  namespace: default
spec:
  selector:
    app: web
  ports:
    - protocol: TCP
      port: 80
      targetPort: 80
---
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: allow-frontend-to-web
  namespace: default
spec:
  podSelector:
    matchLabels:
      app: web
  policyTypes:
    - Ingress
  ingress:
    - from:
        - podSelector:
            matchLabels:
              role: frontend
      ports:
        - protocol: TCP
          port: 80
```

## 4. How does it work?

1. A CNI plugin configures network interfaces (`veth` pairs, bridges, or eBPF/overlay routes) when a Pod is created and allocates an IP from the Pod CIDR.
2. CoreDNS runs in `kube-system` and watches Services and EndpointSlices to answer DNS queries from Pods (`/etc/resolv.conf` inside each Pod points to CoreDNS).
3. When a Pod calls `http://web-svc`, CoreDNS resolves `web-svc` to its stable ClusterIP.
4. `kube-proxy` (in `iptables` or `IPVS` mode) intercepts traffic destined for the ClusterIP and load-balances it to healthy backend Pod IPs listed in the EndpointSlice.
5. If a `NetworkPolicy` is applied and supported by the CNI plugin, only traffic matching the allowed `from` selectors and `ports` can reach `app: web` Pods.

## 5. What happens if no NetworkPolicy exists or CoreDNS is down?

- **If no NetworkPolicy selects a Pod**: Kubernetes allows all ingress and egress traffic to and from that Pod by default.
- **If a NetworkPolicy selects a Pod**: Any traffic not explicitly allowed by the policy's `ingress` or `egress` rules is denied (note that the CNI plugin must support NetworkPolicy, such as Calico or Cilium; Flannel alone does not enforce NetworkPolicy).
- **If CoreDNS Pods are down**: Pods can still reach Services by ClusterIP, but DNS lookups like `web-svc.default.svc.cluster.local` will time out.

**Important:** NetworkPolicy rules are additive (union of all matching policies) and evaluate traffic at the Pod level.

## 6. Difference between CNI, kube-proxy, CoreDNS, Ingress and NetworkPolicy

| Component | Layer | Primary Responsibility |
|---|---|---|
| CNI Plugin | L2 / L3 Pod Network | Assigns Pod IPs, connects Pods across nodes, enforces NetworkPolicies |
| kube-proxy | L4 Service Virtual IP | Maintains iptables/IPVS rules for ClusterIP and NodePort routing |
| CoreDNS | DNS Service Discovery | Resolves Service and Pod DNS names inside the cluster |
| Ingress / Gateway | L7 HTTP/HTTPS Routing | Host/path routing and TLS termination for external traffic |
| NetworkPolicy | L3 / L4 Firewall | Controls allowed ingress and egress Pod traffic |

## 7. Important Commands

Check node internal and external IPs:

```bash
kubectl get nodes -o wide
```

Check Pod IPs and nodes:

```bash
kubectl get pods -o wide
```

Check Services and Endpoints:

```bash
kubectl get svc,endpoints,endpointslices
```

Check CoreDNS Pods and Service in `kube-system`:

```bash
kubectl get pods,svc -n kube-system -l k8s-app=kube-dns
```

Check NetworkPolicies:

```bash
kubectl get networkpolicy -A
kubectl describe networkpolicy allow-frontend-to-web
```

Test DNS and connectivity from a temporary Pod:

```bash
kubectl run net-test --image=busybox:1.36 --rm -it --restart=Never -- nslookup kubernetes.default
```

Inspect CNI configuration on a node:

```bash
ls /etc/cni/net.d/
```

## 8. Interview Questions

**Q1. What are the core rules of the Kubernetes networking model?**

Every Pod receives its own IP, Pods can communicate with any other Pod across nodes without NAT, and node agents can communicate with all Pods on that node.

**Q2. What is the difference between Pod CIDR and Service CIDR?**

Pod CIDR is the IP range assigned to Pods across cluster nodes by the CNI plugin, whereas Service CIDR is the virtual IP range used for `ClusterIP` Services managed by the API server and `kube-proxy`.

**Q3. How does `kube-proxy` route traffic to Pods?**

`kube-proxy` watches Services and EndpointSlices and programs `iptables` or `IPVS` rules on each node to forward ClusterIP/NodePort traffic to backend Pod IPs.

**Q4. What is the full DNS name format for a Kubernetes Service?**

`<service-name>.<namespace>.svc.cluster.local`.

**Q5. What happens when you create a NetworkPolicy in a cluster using a CNI like Flannel that does not support NetworkPolicies?**

The `NetworkPolicy` object is accepted and stored by the Kubernetes API server, but no traffic filtering is enforced because the CNI plugin does not implement NetworkPolicy enforcement.
