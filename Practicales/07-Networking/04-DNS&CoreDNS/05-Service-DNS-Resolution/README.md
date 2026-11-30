# Service DNS Resolution

## 1. What is Service DNS Resolution?

Service DNS resolution allows Pods in a Kubernetes cluster to discover and communicate with Services using human-readable DNS names instead of raw IP addresses.

Whenever a Kubernetes Service is created, CoreDNS automatically creates a DNS record mapping the Service name to its ClusterIP (or to the backend Pod IPs in the case of a Headless Service).

Standard Service DNS format:
```text
<service-name>.<namespace>.svc.<cluster-domain>
```

For example, a Service named `backend` in namespace `prod` has the FQDN:
```text
backend.prod.svc.cluster.local
```

## 2. Why do we need Service DNS Resolution?

Pod IP addresses are ephemeral and Service ClusterIPs can change if a Service is deleted and recreated. Applications need a stable, environment-independent way to connect to other components.

Key benefits include:
- Decoupling applications from hardcoded IP addresses
- Seamless communication across namespaces
- Automatic load balancing across healthy backend Pods
- Support for SRV records to discover port numbers and protocols

| Service Type | DNS Record Returned |
|---|---|
| ClusterIP | Single A record pointing to the Service ClusterIP |
| Headless (`clusterIP: None`) | Multiple A records pointing to each ready Pod IP |
| ExternalName | CNAME record pointing to the external DNS name |

## 3. YAML Configuration

```yaml
apiVersion: v1
kind: Service
metadata:
  name: web-service
  namespace: default
spec:
  selector:
    app: web
  ports:
    - name: http
      protocol: TCP
      port: 80
      targetPort: 8080
---
apiVersion: v1
kind: Service
metadata:
  name: external-db
  namespace: default
spec:
  type: ExternalName
  externalName: db.example.com
```

## 4. How does it work?

1. You create a Service `web-service` in the `default` namespace.
2. Kubernetes assigns a ClusterIP (e.g., `10.96.45.12`) to the Service.
3. CoreDNS watches the Kubernetes API for Service and EndpointSlice updates.
4. CoreDNS registers `web-service.default.svc.cluster.local` with IP `10.96.45.12`, plus an SRV record `_http._tcp.web-service.default.svc.cluster.local`.
5. When a Pod in the `default` namespace queries `web-service`, `/etc/resolv.conf` search domains expand it to `web-service.default.svc.cluster.local`.
6. CoreDNS returns `10.96.45.12`, and kube-proxy routes the traffic to one of the healthy backend Pods.

## 5. What happens if a Service has no ready Endpoints?

Suppose `web-service` exists, but all its backend Pods are down or failing readiness probes.

- For a standard ClusterIP Service, CoreDNS still resolves `web-service.default.svc.cluster.local` to the Service's ClusterIP, though connections to that IP will be refused or time out.
- For a Headless Service (`clusterIP: None`), CoreDNS returns `NXDOMAIN` (non-existent domain) because there are no ready Pod IPs to return, unless `publishNotReadyAddresses: true` is set on the Service.

**Important:** Service DNS resolution works even before backend Pods are ready for ClusterIP Services, but actual network traffic requires healthy endpoints.

## 6. Difference between ClusterIP DNS, Headless Service DNS and ExternalName DNS

| Feature | ClusterIP Service | Headless Service | ExternalName Service |
|---|---|---|---|
| `spec.clusterIP` | Assigned IP | `None` | Not assigned |
| DNS Record Type | A / AAAA (Service IP) | A / AAAA (Pod IPs) | CNAME |
| Load Balancing | Done by kube-proxy | Done by client (DNS round-robin) | Done by external DNS |
| Use Case | Standard stateless services | StatefulSets, direct Pod discovery | Aliasing external services |

## 7. Important Commands

List Services and their ClusterIPs:

```bash
kubectl get svc -A
```

Check endpoints backing a Service:

```bash
kubectl get endpoints web-service
kubectl get endpointslices -l kubernetes.io/service-name=web-service
```

Test Service DNS resolution from inside a temporary Pod:

```bash
kubectl run dns-test --image=busybox:1.28 --rm -it --restart=Never -- nslookup web-service.default.svc.cluster.local
```

Query SRV record for a named Service port:

```bash
kubectl run dns-test --image=busybox:1.28 --rm -it --restart=Never -- nslookup -type=srv _http._tcp.web-service.default.svc.cluster.local
```

## 8. Interview Questions

**Q1. What is the FQDN format for a Kubernetes Service?**

`<service-name>.<namespace>.svc.cluster.local` (assuming the default cluster domain `cluster.local`).

**Q2. How does a Headless Service behave differently in DNS?**

Instead of returning a single ClusterIP, CoreDNS returns A records containing the IP addresses of all ready Pods selected by the Service.

**Q3. What DNS record type does an ExternalName Service create?**

It creates a `CNAME` record mapping `<service-name>.<namespace>.svc.cluster.local` to the value specified in `spec.externalName`.

**Q4. What are Kubernetes DNS SRV records used for?**

SRV records allow clients to discover the port number and target hostname for named ports on a Service, using the format `_<port-name>._<protocol>.<service>.<namespace>.svc.cluster.local`.

**Q5. Does a NodePort or LoadBalancer Service get a DNS record?**

Yes. NodePort and LoadBalancer Services also have a ClusterIP, so CoreDNS creates the same `<service>.<namespace>.svc.cluster.local` DNS record for internal cluster resolution.
