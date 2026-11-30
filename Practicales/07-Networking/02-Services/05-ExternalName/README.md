# ExternalName Service

## 1. What is an ExternalName Service?

`ExternalName` is a special Kubernetes Service type that maps a Service name to an external DNS hostname by returning a DNS `CNAME` record instead of proxying traffic through `ClusterIP` or Pod selectors.

It is mainly used to give Pods a consistent internal Service name for external dependencies such as:
- Managed cloud databases (e.g., AWS RDS `mydb.12345.us-east-1.rds.amazonaws.com`)
- External third-party APIs
- Legacy services running outside the Kubernetes cluster

## 2. Why do we need ExternalName?

Suppose your application connects to a database hosted outside Kubernetes, and later you plan to migrate that database inside the cluster or swap environments (dev -> prod).

Without `ExternalName`:
- You would hardcode external hostnames across application configs and manifests.
- Changing the external endpoint would require updating application configs and restarting Pods.

With `ExternalName`, Pods simply connect to `my-db` (or `my-db.prod.svc.cluster.local`), and only the Service's `externalName` field needs to change across environments.

## 3. YAML Configuration

```yaml
apiVersion: v1
kind: Service
metadata:
  name: my-db
  namespace: default
spec:
  type: ExternalName
  externalName: prod-db.example.com
```

Notice that an `ExternalName` Service:
- Does **not** have `spec.selector`
- Does **not** have `spec.ports` (optional/ignored for DNS redirection)
- Does **not** allocate a `ClusterIP`

## 4. How does it work?

1. You create an `ExternalName` Service named `my-db` with `externalName: prod-db.example.com`.
2. Kubernetes does **not** create any `ClusterIP`, `Endpoints`, or `kube-proxy` rules for this Service.
3. CoreDNS watches the `ExternalName` Service and creates a `CNAME` record mapping `my-db.default.svc.cluster.local` to `prod-db.example.com`.
4. When a Pod queries `my-db`, CoreDNS returns the `CNAME` pointing to `prod-db.example.com` and resolves its external IP.
5. The Pod connects directly to that external IP over the network.

## 5. What happens if `externalName` is an IP address or the target expects a specific TLS/Host header?

Suppose you put an IP address in `externalName` or call an HTTPS external server expecting its own hostname.

- **IP address in `externalName`**: DNS `CNAME` records are defined for domain names, not raw IP addresses, so CoreDNS/clients may fail or behave unexpectedly. (For mapping a Service to an external IP, use a selectorless `ClusterIP` Service paired with manual `Endpoints`/`EndpointSlice` instead.)
- **HTTP `Host` header / TLS SNI mismatch**: Because redirection happens purely at the DNS level, the client still sends `Host: my-db` or checks TLS certificates against `my-db`, which may fail if the external server only accepts `prod-db.example.com`.

## 6. Difference between ExternalName Service and Selectorless ClusterIP + Endpoints

| Feature | `ExternalName` Service | Selectorless `ClusterIP` + Manual `Endpoints` |
|---|---|---|
| Target Format | DNS hostname (`CNAME`) | Specific IP address(es) |
| Allocates `ClusterIP` | No | Yes |
| Uses `kube-proxy` | No (DNS-only) | Yes (proxies via iptables/IPVS) |
| Port Translation | No | Yes (`port` -> `targetPort`) |
| Best For | External domain names (RDS, SaaS APIs) | External static IPs (on-prem DB servers) |

## 7. Important Commands

Create an ExternalName Service imperatively:

```bash
kubectl create service externalname my-db --external-name=prod-db.example.com
```

Verify the ExternalName Service (note `CLUSTER-IP` is `<none>`):

```bash
kubectl get svc my-db
kubectl describe svc my-db
```

Verify there are no Endpoints created:

```bash
kubectl get endpoints my-db
```

Test DNS CNAME resolution from inside a Pod:

```bash
kubectl run dns-test --image=busybox:1.36 --rm -it --restart=Never -- nslookup my-db.default.svc.cluster.local
```

## 8. Interview Questions

**Q1. Does an `ExternalName` Service create a `ClusterIP` or `Endpoints`?**

No. It operates strictly at the DNS level using a `CNAME` record and has no `ClusterIP`, no selectors, and no `Endpoints`.

**Q2. How does traffic reach the external target when using `ExternalName`?**

CoreDNS returns a `CNAME` pointing to `spec.externalName`, resolves it, and the Pod connects directly to the external destination without going through `kube-proxy`.

**Q3. Can you use an IP address in `spec.externalName`?**

No, `externalName` must be a valid DNS hostname because it maps to a DNS `CNAME` record. For an external IP, use a Service without a selector and manually create an `Endpoints` object.

**Q4. How do you create an `ExternalName` Service with `kubectl`?**

Run `kubectl create service externalname <name> --external-name=<domain>`.

**Q5. What is a common pitfall when calling HTTPS external APIs via `ExternalName`?**

TLS certificate validation or virtual-host routing may fail if the client uses the internal Service name (`my-db`) instead of the external server's expected hostname.
