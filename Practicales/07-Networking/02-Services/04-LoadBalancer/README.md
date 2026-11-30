# LoadBalancer Service

## 1. What is a LoadBalancer Service?

`LoadBalancer` is a Kubernetes Service type that exposes an application externally using an external load balancer provisioned by a cloud provider (AWS, GCP, Azure) or an on-prem controller (such as MetalLB).

It automatically builds on top of `ClusterIP` and `NodePort`, adding a dedicated external IP address or DNS hostname to distribute incoming traffic across nodes.

## 2. Why do we need LoadBalancer?

While `NodePort` exposes an application on `<NodeIP>:<NodePort>`, using it directly in production has drawbacks:
- Clients must know individual node IPs and use high ports (`30000-32767`).
- If a node goes down, clients pointing to that node's IP lose connectivity.
- Standard ports like `80` and `443` cannot be used directly as NodePorts by default.

A `LoadBalancer` Service provides a single highly available external entry point on standard ports (such as `80` or `443`) and spreads traffic across healthy cluster nodes.

## 3. YAML Configuration

```yaml
apiVersion: v1
kind: Service
metadata:
  name: web-lb
spec:
  type: LoadBalancer
  selector:
    app: web
  ports:
    - name: http
      protocol: TCP
      port: 80
      targetPort: 8080
```

## 4. How does it work?

1. You create a Service with `type: LoadBalancer`.
2. Kubernetes creates a `ClusterIP` and assigns a `NodePort` (from `30000-32767`) automatically.
3. The Cloud Controller Manager (or MetalLB in bare-metal clusters) detects the `LoadBalancer` Service and provisions an external load balancer via the provider's API.
4. The external load balancer gets a public or external IP/hostname, which Kubernetes writes into `status.loadBalancer.ingress` (visible under `EXTERNAL-IP` in `kubectl get svc`).
5. External users connect to `<EXTERNAL-IP>:80`, the external LB forwards traffic to `<NodeIP>:<NodePort>`, and `kube-proxy` routes it to `<PodIP>:8080`.

## 5. What happens if `EXTERNAL-IP` stays in `<pending>` state?

Suppose you create a `LoadBalancer` Service in a local `kubeadm` cluster or Kind cluster without MetalLB or a Cloud Controller Manager.

- Kubernetes still creates the `ClusterIP` and `NodePort`, so internal and `<NodeIP>:<NodePort>` access still work.
- However, no external controller exists to allocate an external load balancer IP, so `EXTERNAL-IP` remains `<pending>` indefinitely.
- To resolve this, either deploy a cloud/on-prem LB controller (like MetalLB), check cloud controller IAM permissions/quotas if on a cloud cluster, or switch to `NodePort` / `Ingress`.

## 6. Difference between NodePort, LoadBalancer, and Ingress

| Feature | NodePort | LoadBalancer | Ingress |
|---|---|---|---|
| OSI Layer | L4 (TCP/UDP) | L4 (TCP/UDP) | L7 (HTTP/HTTPS) |
| External IP Provisioned | No (uses Node IPs) | Yes (one LB per Service) | Shared LB via Ingress Controller |
| Ports Supported | `30000-32767` | Any standard port (e.g., 80, 443) | 80 / 443 with TLS termination |
| Host/Path Routing | No | No | Yes (`example.com/api`) |
| Cost at Scale | Free | Expensive if many Services | Cost-effective (single LB for many Services) |

## 7. Important Commands

Create a LoadBalancer Service from a Deployment:

```bash
kubectl expose deployment web --name=web-lb --type=LoadBalancer --port=80 --target-port=8080
```

Create LoadBalancer Service YAML with dry-run:

```bash
kubectl create service loadbalancer web-lb --tcp=80:8080 --dry-run=client -o yaml
```

Check if `EXTERNAL-IP` is assigned or `<pending>`:

```bash
kubectl get svc web-lb -w
```

Inspect LoadBalancer events and ingress status:

```bash
kubectl describe svc web-lb
```

Check Cloud Controller Manager or MetalLB logs if `EXTERNAL-IP` is stuck:

```bash
kubectl get pods -n kube-system
kubectl get events --field-selector involvedObject.name=web-lb
```

## 8. Interview Questions

**Q1. Does a `LoadBalancer` Service also allocate a `ClusterIP` and a `NodePort`?**

Yes, unless `allocateLoadBalancerNodePorts: false` is explicitly configured (with supported controllers), Kubernetes allocates both a `ClusterIP` and a `NodePort`.

**Q2. Why might `EXTERNAL-IP` show `<pending>` for a `LoadBalancer` Service?**

Because the cluster lacks a Cloud Controller Manager or bare-metal LB controller (like MetalLB), or the cloud provider failed/ran out of quota to provision the LB.

**Q3. How can you restrict which client IP ranges can access a `LoadBalancer` Service?**

By setting `spec.loadBalancerSourceRanges` with a list of allowed CIDRs (when supported by the cloud provider).

**Q4. When should you prefer an `Ingress` over multiple `LoadBalancer` Services?**

When exposing multiple HTTP/HTTPS Services, because `Ingress` shares a single external load balancer and supports host/path routing and TLS termination, avoiding the cost of one cloud LB per Service.

**Q5. What is `externalTrafficPolicy: Local` used for in a `LoadBalancer` Service?**

It configures health checks so the external LB only sends traffic to nodes running healthy Pods for that Service, avoiding extra cross-node hops and preserving client source IPs.
