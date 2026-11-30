# ExternalName Service

## 1. What is ExternalName Service?

`ExternalName` is a Kubernetes Service type that maps a Service name inside the cluster to an external DNS name instead of using label selectors or Pod IPs.

When a Pod queries an `ExternalName` Service, CoreDNS returns a `CNAME` record pointing to the configured external hostname, such as:
- External managed databases (RDS, Cloud SQL)
- Third-party APIs
- Legacy services running outside the Kubernetes cluster
- Services in another namespace or external domain

## 2. Why do we need ExternalName Service?

Applications inside the cluster often need to connect to external systems without hardcoding external hostnames into application configuration.

Suppose an external database is hosted at `db.example.com`:
- Pods connect using a consistent internal Service name such as `external-db`.
- If the external endpoint changes later, you only update the `externalName` field in the Service manifest instead of redeploying application Pods.
- No `kube-proxy` rules, ClusterIP, or Endpoints are created because resolution happens purely at the DNS layer.

## 3. YAML Configuration

```yaml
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

1. Create a Service with `spec.type: ExternalName` and `spec.externalName` set to a fully qualified domain name.
2. Kubernetes creates the Service object without assigning a ClusterIP and without creating Endpoints or EndpointSlices.
3. CoreDNS watches the Service and configures a DNS `CNAME` record mapping `external-db.default.svc.cluster.local` to `db.example.com`.
4. A Pod sends a DNS lookup for `external-db`.
5. CoreDNS responds with the `CNAME` record pointing to `db.example.com`.
6. The Pod resolves `db.example.com` to its IP address and connects directly to the external service.

## 5. What happens if the external hostname changes or is invalid?

Suppose the external database migrates from `db.example.com` to `new-db.example.com`.

- Update `spec.externalName` in the Service to `new-db.example.com`.
- CoreDNS updates the `CNAME` response without restarting application Pods.
- If `externalName` is set to an IP address instead of a DNS name, or points to an unreachable domain, DNS resolution or TLS certificate hostname validation may fail because `ExternalName` only performs DNS aliasing and does not proxy traffic or rewrite HTTP `Host` headers.

**Important:** `ExternalName` does not support port mapping, health checks, or load balancing, and `externalName` should be a DNS name rather than an IP address.

## 6. Difference between ClusterIP, NodePort, LoadBalancer and ExternalName

| Service Type | Selector Used | ClusterIP Assigned | Routing Mechanism | Primary Use Case |
|---|---|---|---|---|
| ClusterIP | Yes | Yes | kube-proxy virtual IP | Internal cluster communication |
| NodePort | Yes | Yes | Static port on every node | Exposing services on node IP and port |
| LoadBalancer | Yes | Yes | Cloud load balancer | Exposing services externally in cloud |
| ExternalName | No | No | DNS CNAME record | Aliasing an external DNS name inside cluster |

## 7. Important Commands

Create the ExternalName Service:

```bash
kubectl apply -f externalname-svc.yaml
```

Create an ExternalName Service imperatively:

```bash
kubectl create service externalname external-db --external-name=db.example.com
```

Check Services:

```bash
kubectl get svc
```

Describe the ExternalName Service:

```bash
kubectl describe svc external-db
```

Test DNS resolution from a temporary Pod:

```bash
kubectl run dns-test --image=busybox:1.36 --rm -it --restart=Never -- nslookup external-db
```

## 8. Interview Questions

**Q1. What is an ExternalName Service in Kubernetes?**

It is a Service type that maps an internal Kubernetes Service name to an external DNS name using a `CNAME` record instead of a selector and ClusterIP.

**Q2. Does an ExternalName Service get a ClusterIP or Endpoints?**

No. It does not allocate a ClusterIP and does not create Endpoints, because redirection happens at the DNS level.

**Q3. How does traffic flow when a Pod accesses an ExternalName Service?**

The Pod resolves the Service via CoreDNS, receives a `CNAME` record to the external hostname, resolves that hostname to an IP, and connects directly without `kube-proxy` proxying.

**Q4. Can we use an IP address in `spec.externalName`?**

No. `externalName` is designed for DNS hostnames because CoreDNS returns a `CNAME` record, which cannot point directly to a raw IP address.

**Q5. What is a common caveat with ExternalName Services over HTTPS?**

Since the client connects using the internal Service name while the external server presents a certificate for its external hostname, TLS verification or HTTP `Host` header checks may fail unless handled by the client or server.
