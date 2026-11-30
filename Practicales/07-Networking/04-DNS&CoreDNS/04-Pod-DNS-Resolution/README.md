# Pod DNS Resolution

## 1. What is Pod DNS Resolution?

Pod DNS resolution is the mechanism by which Kubernetes assigns DNS records to Pods and enables Pods to resolve both Service names and individual Pod hostnames inside the cluster.

Every Pod receives a DNS A/AAAA record based on its IP address, following a predictable pattern managed by CoreDNS.

Standard Pod DNS format:
```text
<pod-ip-dashed>.<namespace>.pod.<cluster-domain>
```

For example, a Pod with IP `10.244.1.5` in the `default` namespace has the DNS name:
```text
10-244-1-5.default.pod.cluster.local
```

## 2. Why do we need Pod DNS Resolution?

While most applications communicate through Kubernetes Services, certain workloads need to address individual Pods directly by DNS name.

Common use cases include:
- Stateful applications (databases, message brokers) using StatefulSets and Headless Services
- Peer-to-peer cluster node discovery (e.g., Cassandra, Redis Cluster, etcd)
- Direct Pod-to-Pod debugging and health verification
- Applications requiring stable Pod hostnames and subdomains

| Pod Type | DNS Name Format |
|---|---|
| Standard Pod (by IP) | `10-244-1-5.default.pod.cluster.local` |
| Pod behind Headless Service | `web-0.nginx.default.svc.cluster.local` |
| Pod with hostname and subdomain | `custom-host.custom-sub.default.svc.cluster.local` |

## 3. YAML Configuration

```yaml
apiVersion: v1
kind: Service
metadata:
  name: my-subdomain
  namespace: default
spec:
  clusterIP: None
  selector:
    app: web
  ports:
    - port: 80
      targetPort: 80
---
apiVersion: v1
kind: Pod
metadata:
  name: web-pod
  namespace: default
  labels:
    app: web
spec:
  hostname: web-1
  subdomain: my-subdomain
  containers:
    - name: nginx
      image: nginx:alpine
```

## 4. How does it work?

1. When a Pod is scheduled and assigned an IP address (e.g., `10.244.1.5`), kubelet injects `/etc/resolv.conf` into the Pod pointing to the cluster DNS Service (`kube-dns`).
2. CoreDNS watches Pod and EndpointSlice objects via the Kubernetes API.
3. For any Pod, CoreDNS automatically resolves `<dashed-ip>.<namespace>.pod.cluster.local` to the Pod IP.
4. If the Pod specifies `spec.hostname` and `spec.subdomain` matching a Headless Service (`clusterIP: None`) in the same namespace, CoreDNS also creates an A record for `<hostname>.<subdomain>.<namespace>.svc.cluster.local`.
5. When another Pod queries that DNS name, CoreDNS returns the target Pod's IP address directly.

## 5. What happens if a Pod is deleted and recreated?

Suppose a standalone Pod with IP `10.244.1.5` is deleted and recreated.

- The newly created Pod generally receives a different IP address (e.g., `10.244.2.9`).
- Its IP-based DNS record changes to `10-244-2-9.default.pod.cluster.local`.
- The old DNS record `10-244-1-5.default.pod.cluster.local` stops resolving.
- If the Pod is managed by a `StatefulSet` with a Headless Service, the Pod keeps the same `<pod-name>.<service-name>.<namespace>.svc.cluster.local` DNS name while CoreDNS updates the record to point to the new IP.

**Important:** Never hardcode IP-based Pod DNS names in application configs because Pod IPs are ephemeral. Use Services or StatefulSet DNS names instead.

## 6. Difference between Pod DNS and Service DNS

| Feature | Pod DNS | Service DNS |
|---|---|---|
| Target | Individual Pod IP | ClusterIP or Pod IPs (Headless) |
| Format (default) | `<ip-dashed>.<ns>.pod.cluster.local` | `<svc>.<ns>.svc.cluster.local` |
| Stability | Changes if Pod IP changes (unless StatefulSet) | Stable across Pod restarts |
| Load Balancing | None (points to single Pod) | Load balances across matching Pods |

## 7. Important Commands

Create a temporary test Pod to run DNS lookups:

```bash
kubectl run dns-test --image=busybox:1.28 --rm -it --restart=Never -- sh
```

Resolve a Pod's IP-based DNS name inside the test Pod:

```bash
nslookup 10-244-1-5.default.pod.cluster.local
```

Resolve a Pod using hostname and subdomain:

```bash
nslookup web-1.my-subdomain.default.svc.cluster.local
```

Check Pod IP addresses and names:

```bash
kubectl get pods -o wide
```

Verify CoreDNS `pods` mode in the ConfigMap:

```bash
kubectl get configmap coredns -n kube-system -o yaml
```

## 8. Interview Questions

**Q1. What is the default DNS record format for a Pod in Kubernetes?**

`<pod-ip-with-dashes>.<namespace>.pod.cluster.local`, for example `10-244-0-12.default.pod.cluster.local`.

**Q2. How can a regular Pod get a custom FQDN without using a StatefulSet?**

By setting `spec.hostname` and `spec.subdomain` in the Pod specification and creating a Headless Service (`clusterIP: None`) with the same name as `subdomain` in the same namespace.

**Q3. What does `pods insecure` in the CoreDNS Corefile mean?**

It tells CoreDNS to resolve IP-based Pod DNS queries (`<ip-dashed>.<ns>.pod.cluster.local`) directly by parsing the IP from the query name without verifying against the Kubernetes API whether a Pod with that IP actually exists in that namespace.

**Q4. Can a Pod resolve another Pod's name directly by just `<pod-name>`?**

No, unless the Pod belongs to a StatefulSet/Headless Service (or uses `hostname`/`subdomain`) and is queried via `<hostname>.<service-name>`. A plain Pod name alone does not get a DNS record.

**Q5. How does a StatefulSet Pod's DNS name look?**

`<statefulset-name>-<ordinal>.<headless-service-name>.<namespace>.svc.cluster.local`, such as `mysql-0.mysql.default.svc.cluster.local`.
