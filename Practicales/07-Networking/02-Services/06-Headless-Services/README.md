# Headless Services

## 1. What is a Headless Service?

A Headless Service is a Kubernetes Service configured with `clusterIP: None`, which disables virtual IP allocation and `kube-proxy` load balancing.

Instead of returning a single `ClusterIP`, DNS queries for a Headless Service return the individual IP addresses of all matching backend Pods directly.

It is mainly used with StatefulSets and distributed systems such as:
- MySQL / PostgreSQL primary-replica clusters
- Kafka
- Elasticsearch
- Cassandra
- Consul / etcd

## 2. Why do we need Headless Services?

A normal `ClusterIP` Service randomly load-balances requests across Pods behind a single virtual IP, hiding which specific Pod a client connects to.

Stateful and clustered applications often need:
- Direct connections to a specific Pod by its stable DNS name (for example, writing only to `mysql-0` and reading from `mysql-1`).
- Peer discovery so cluster nodes can find every member's individual IP address at startup.

Headless Services solve this by exposing Pod IPs and per-Pod DNS records directly through CoreDNS.

## 3. YAML Configuration

```yaml
apiVersion: v1
kind: Service
metadata:
  name: mysql
spec:
  clusterIP: None
  selector:
    app: mysql
  ports:
    - name: mysql
      port: 3306
      targetPort: 3306
---
apiVersion: apps/v1
kind: StatefulSet
metadata:
  name: mysql
spec:
  serviceName: mysql
  replicas: 3
  selector:
    matchLabels:
      app: mysql
  template:
    metadata:
      labels:
        app: mysql
    spec:
      containers:
        - name: mysql
          image: mysql:8.0
          ports:
            - containerPort: 3306
```

## 4. How does it work?

1. You create a Service with `clusterIP: None` and a `selector` (`app: mysql`).
2. Kubernetes does not allocate a `ClusterIP`, and `kube-proxy` does not create load-balancing rules for this Service.
3. The Endpoints controller still tracks matching `Ready` Pods and populates the Service's `Endpoints` / `EndpointSlice`.
4. CoreDNS resolves `mysql.default.svc.cluster.local` to multiple `A` records—one for each Ready Pod IP.
5. When paired with a `StatefulSet` (`serviceName: mysql`), CoreDNS also creates individual stable DNS records for each Pod:
   - `mysql-0.mysql.default.svc.cluster.local`
   - `mysql-1.mysql.default.svc.cluster.local`
   - `mysql-2.mysql.default.svc.cluster.local`

## 5. What happens if a StatefulSet uses a Headless Service and `mysql-1` is recreated?

Suppose Pod `mysql-1` fails and is recreated by the StatefulSet with a new Pod IP address.

- The Pod keeps its predictable hostname `mysql-1` and subdomain `mysql`.
- The Endpoints/EndpointSlice controller updates `mysql-1`'s new IP address automatically.
- CoreDNS updates the `A` record for `mysql-1.mysql.default.svc.cluster.local` to point to the new IP.
- Other cluster members and clients continue reaching the second replica via its stable DNS name without manual reconfiguration.

## 6. Difference between ClusterIP Service, Headless Service (with Selector), and Headless Service (without Selector)

| Feature | Normal `ClusterIP` Service | Headless Service (with Selector) | Headless Service (without Selector) |
|---|---|---|---|
| `spec.clusterIP` | Assigned virtual IP | `None` | `None` |
| `kube-proxy` Load Balancing | Yes | No | No |
| `Endpoints` Generated | Automatic from matching Pods | Automatic from matching Pods | Manual (or none) |
| DNS Lookup Result | Single `A` record (ClusterIP) | Multiple `A` records (all Ready Pod IPs) | Manual Endpoint IPs (or `CNAME` if `ExternalName`) |
| Typical Use Case | Stateless apps, HTTP APIs | StatefulSets, peer discovery | Custom external endpoints without proxy |

## 7. Important Commands

Create a Headless Service YAML using dry-run:

```bash
kubectl create service clusterip mysql --clusterip="None" --tcp=3306:3306 --dry-run=client -o yaml
```

Inspect a Headless Service (shows `CLUSTER-IP: None`):

```bash
kubectl get svc mysql
kubectl describe svc mysql
```

Check Endpoints backing the Headless Service:

```bash
kubectl get endpoints mysql
```

Test DNS resolution for the Headless Service and individual StatefulSet Pods:

```bash
kubectl run dns-test --image=busybox:1.36 --rm -it --restart=Never -- nslookup mysql.default.svc.cluster.local
kubectl run dns-test --image=busybox:1.36 --rm -it --restart=Never -- nslookup mysql-0.mysql.default.svc.cluster.local
```

## 8. Interview Questions

**Q1. How do you define a Headless Service in Kubernetes?**

By setting `spec.clusterIP: None` in the Service manifest.

**Q2. What does CoreDNS return when you query a Headless Service with a selector?**

It returns multiple `A` records containing the IP addresses of all matching `Ready` Pods directly, rather than a single virtual ClusterIP.

**Q3. Does `kube-proxy` handle traffic for a Headless Service?**

No. Since there is no `ClusterIP`, `kube-proxy` does not create iptables/IPVS rules for it; clients connect directly to the Pod IPs returned by DNS.

**Q4. How do StatefulSet Pods get individual DNS names?**

By setting `spec.serviceName` on the StatefulSet to match the name of a Headless Service, producing `<pod-name>.<service-name>.<namespace>.svc.cluster.local`.

**Q5. What happens if a Headless Service has `publishNotReadyAddresses: true`?**

DNS records and Endpoints include Pods even while they are not yet `Ready`, which is useful when clustered databases need to discover peers during initial bootstrap.
