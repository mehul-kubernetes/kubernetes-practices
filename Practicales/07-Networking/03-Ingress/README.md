# Ingress

## 1. What is Ingress?

`Ingress` is a Kubernetes API object (`networking.k8s.io/v1`) that manages external HTTP and HTTPS access to internal ClusterIP Services inside a cluster.

It provides Layer 7 routing capabilities such as:
- Host-based routing (`api.example.com`, `web.example.com`)
- Path-based routing (`/api`, `/images`)
- TLS/SSL termination

## 2. Why do we need Ingress?

Using a separate `LoadBalancer` Service for every microservice creates one cloud load balancer and one public IP per Service, which is expensive and hard to manage.

With Ingress, you expose a single external entry point (via one Ingress Controller) and route traffic to dozens of internal `ClusterIP` Services based on domain names, URL paths, and TLS certificates.

## 3. YAML Configuration

```yaml
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: app-ingress
spec:
  ingressClassName: nginx
  rules:
    - host: shop.example.com
      http:
        paths:
          - path: /api
            pathType: Prefix
            backend:
              service:
                name: api-svc
                port:
                  number: 8080
          - path: /
            pathType: Prefix
            backend:
              service:
                name: web-svc
                port:
                  number: 80
```

## 4. How does it work?

1. An Ingress Controller (such as NGINX, Traefik, or HAProxy) runs inside the cluster and watches the API server for `Ingress` resources.
2. You create internal `ClusterIP` Services for your backend applications (`api-svc`, `web-svc`).
3. You create an `Ingress` resource defining host/path rules and `ingressClassName`.
4. The Ingress Controller translates the `Ingress` rules into reverse-proxy configuration.
5. External client HTTP/HTTPS traffic hits the Ingress Controller, which terminates TLS (if configured) and proxies the request to the matching backend Service's Pods.

## 5. What happens if you create an Ingress without an Ingress Controller?

Suppose you apply an `Ingress` YAML manifest in a fresh cluster that has no Ingress Controller installed.

- `kubectl apply` succeeds, and `kubectl get ingress` shows the resource.
- However, the `ADDRESS` column remains empty, and no traffic is routed.
- An `Ingress` resource is only a configuration rule; without an Ingress Controller to read and enforce it, nothing listens for external HTTP/HTTPS requests.

**Important:** Always verify both the `Ingress` resource and a running Ingress Controller Pod in the cluster.

## 6. Difference between Ingress, NodePort and LoadBalancer

| Feature | NodePort | LoadBalancer | Ingress |
|---|---|---|---|
| OSI Layer | Layer 4 (TCP/UDP) | Layer 4 (TCP/UDP) | Layer 7 (HTTP/HTTPS) |
| Host & Path Routing | No | No | Yes |
| TLS Termination | No (handled by app) | Optional (cloud LB) | Yes (via Kubernetes Secrets) |
| Cost / IP efficiency | Uses node IPs + high ports | One public LB per Service | One LB shared across many Services |
| Kubernetes Kind | `Service` | `Service` | `Ingress` (+ Controller) |

## 7. Important Commands

List all Ingress resources:

```bash
kubectl get ingress
```

List IngressClass resources:

```bash
kubectl get ingressclass
```

Describe an Ingress to inspect rules, backends, and events:

```bash
kubectl describe ingress app-ingress
```

Create an Ingress imperatively using `kubectl`:

```bash
kubectl create ingress app-ingress --class=nginx --rule="shop.example.com/api=api-svc:8080" --rule="shop.example.com/=web-svc:80"
```

Test an Ingress locally by passing the `Host` header with `curl`:

```bash
curl -H "Host: shop.example.com" http://<INGRESS_IP>/api
```

## 8. Interview Questions

**Q1. Can an Ingress route non-HTTP traffic like raw TCP or SSH?**

Standard Kubernetes `Ingress` objects only support HTTP and HTTPS. Raw TCP/UDP requires specific Ingress Controller extensions (ConfigMaps/CRDs) or a `LoadBalancer`/`NodePort` Service.

**Q2. What happens if you create an Ingress resource without an Ingress Controller?**

The Ingress object is stored in etcd, but no routing occurs and the `ADDRESS` field stays blank.

**Q3. Which Service type should backend Services use behind an Ingress?**

`ClusterIP` (the default), because the Ingress Controller runs inside the cluster and routes traffic to backend Services internally.

**Q4. What API version is used for Ingress in modern Kubernetes?**

`networking.k8s.io/v1`.

**Q5. How do you test host-based Ingress routing before DNS is configured?**

Pass a `Host` header in `curl` (e.g., `curl -H "Host: shop.example.com" http://<INGRESS_IP>/`).
