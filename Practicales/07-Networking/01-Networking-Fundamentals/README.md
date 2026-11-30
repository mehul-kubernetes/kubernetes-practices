# Networking Fundamentals

## 1. What is Kubernetes Networking Fundamentals?

Kubernetes Networking Fundamentals describes how containers, Pods, Nodes, Services, and external clients communicate across a Kubernetes cluster without manual port mapping or NAT between Pods.

Core networking communication paths in Kubernetes include:
- Container-to-container communication inside the same Pod
- Pod-to-Pod communication on the same Node and across different Nodes
- Pod-to-Service communication using virtual ClusterIPs
- External-to-Service communication via NodePort, LoadBalancer, or Ingress

## 2. Why do we need Networking Fundamentals?

In traditional container runtimes, containers on different hosts cannot reach each other directly without port forwarding or host-level NAT.

In a Kubernetes cluster, workloads are scheduled dynamically across Nodes:

| Pod Name | Node | Pod IP |
|---|---|---|
| web-0 | worker-1 | 10.244.1.10 |
| api-0 | worker-2 | 10.244.2.15 |
| db-0 | worker-3 | 10.244.3.20 |

Understanding networking fundamentals ensures Pods can discover and communicate reliably regardless of which Node schedules them.

## 3. YAML Configuration

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: web-app
spec:
  replicas: 2
  selector:
    matchLabels:
      app: web-app
  template:
    metadata:
      labels:
        app: web-app
    spec:
      containers:
        - name: nginx
          image: nginx:1.25
          ports:
            - containerPort: 80
---
apiVersion: v1
kind: Service
metadata:
  name: web-app-svc
spec:
  selector:
    app: web-app
  ports:
    - protocol: TCP
      port: 80
      targetPort: 80
  type: ClusterIP
```

## 4. How does it work?

1. Each Pod receives its own unique IP address from the cluster Pod CIDR.
2. Containers inside the same Pod share a single network namespace and communicate over `localhost`.
3. A virtual ethernet pair (`veth`) connects each Pod network namespace to the Node network bridge or CNI router.
4. The CNI plugin configures routes or overlays so Pods on different Nodes reach each other directly by Pod IP.
5. `kube-proxy` watches Services and Endpoints to program iptables or IPVS rules that forward Service traffic to backend Pod IPs.
6. CoreDNS resolves Service names (such as `web-app-svc.default.svc.cluster.local`) to Service ClusterIPs.

## 5. What happens if a CNI plugin is not installed?

Suppose you initialize a cluster with `kubeadm init` and do not deploy a CNI plugin.

- Nodes remain in `NotReady` state.
- Newly created Pods (including CoreDNS) stay in `Pending` or `ContainerCreating` state because no IP addresses can be assigned.
- Pod-to-Pod and Pod-to-Service communication across the cluster fails until a CNI plugin is applied.

**Important:** Kubernetes delegates Pod IP allocation and network wiring to a CNI plugin; without one, cluster networking is non-functional.

## 6. Difference between Container-to-Container, Pod-to-Pod, and Pod-to-Service Networking

| Communication Type | Mechanism | Scope |
|---|---|---|
| Container-to-Container | Shared network namespace (`localhost`) | Within a single Pod |
| Pod-to-Pod | CNI plugin (`veth`, bridge, routing/overlay) | Across any Node in the cluster |
| Pod-to-Service | `kube-proxy` (iptables/IPVS) + CoreDNS | Stable virtual IP load-balanced to Pods |

## 7. Important Commands

Check cluster Nodes and internal IPs:

```bash
kubectl get nodes -o wide
```

Check Pods with their assigned Pod IPs and Nodes:

```bash
kubectl get pods -A -o wide
```

Check Services and their ClusterIPs:

```bash
kubectl get svc -A
```

Inspect Endpoints mapped to a Service:

```bash
kubectl get endpoints web-app-svc
```

Test DNS and HTTP connectivity from a temporary Pod:

```bash
kubectl run net-test --rm -it --image=busybox -- sh -c "nslookup web-app-svc && wget -qO- http://web-app-svc"
```

## 8. Interview Questions

**Q1. What are the four fundamental networking layers in Kubernetes?**

Container-to-container networking, Pod-to-Pod networking, Pod-to-Service networking, and External-to-Service networking.

**Q2. How do two containers in the same Pod communicate?**

They share the same network namespace (created by the pause container), so they share the same IP address and communicate over `localhost` on distinct ports.

**Q3. Why does a Pod get its own IP instead of each container getting one?**

Kubernetes treats a Pod as the atomic unit of scheduling and networking, allowing tightly coupled containers in a Pod to share an IP, port space, and `localhost`.

**Q4. Which Kubernetes component is responsible for Service IP routing on Nodes?**

`kube-proxy` (or a CNI plugin operating in kube-proxy replacement mode, such as Cilium eBPF) programs packet forwarding rules from ClusterIPs to backend Pod IPs.

**Q5. Why do Pods stay in Pending/ContainerCreating on a fresh cluster without CNI?**

Because `kubelet` calls the CNI plugin to allocate an IP and attach the Pod network interface; without a CNI plugin configured, the Node stays `NotReady` and Pod networking cannot initialize.
