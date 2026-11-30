# Host-Based Routing

## 1. What is Host-Based Routing?

Host-Based Routing (also called virtual host routing) is a Kubernetes Ingress feature that routes incoming HTTP/HTTPS requests to different backend Services based on the `Host` HTTP header (domain name or subdomain).

It allows multiple domain names or subdomains to share a single Ingress resource and a single external IP address, such as:
- `api.example.com`
- `web.example.com`
- `admin.example.com`
- `blog.example.com`

## 2. Why do we need Host-Based Routing?

Suppose you host multiple independent applications in a Kubernetes cluster and want to expose them on different domains without provisioning a separate cloud LoadBalancer for each one.

| Host Header | Backend Service | Service Port |
|---|---|---|
| `app1.example.com` | `app1-service` | 80 |
| `app2.example.com` | `app2-service` | 80 |
| `api.example.com` | `api-service` | 8080 |

Instead of paying for three separate LoadBalancer IPs, a single Ingress Controller receives all traffic and forwards each request based on its hostname.

## 3. YAML Configuration

```yaml
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: host-based-ingress
  namespace: default
spec:
  ingressClassName: nginx
  rules:
    - host: app1.example.com
      http:
        paths:
          - path: /
            pathType: Prefix
            backend:
              service:
                name: app1-service
                port:
                  number: 80
    - host: app2.example.com
      http:
        paths:
          - path: /
            pathType: Prefix
            backend:
              service:
                name: app2-service
                port:
                  number: 80
```

## 4. How does it work?

1. DNS resolves `app1.example.com` and `app2.example.com` to the external IP of the Ingress Controller Service.
2. A client sends an HTTP request to `http://app1.example.com/` with the header `Host: app1.example.com`.
3. The Ingress Controller receives the request and inspects the `Host` header.
4. It matches `app1.example.com` against the `spec.rules[].host` entries in the Ingress resource.
5. The Ingress Controller forwards the traffic directly to the Endpoints (Pods) of `app1-service` on port 80.
6. Requests with `Host: app2.example.com` are similarly routed to `app2-service`.

## 5. What happens if a request arrives with an unmatched Host header?

Suppose a client sends a request with `Host: unknown.example.com` or accesses the Ingress IP directly without a matching `Host` header.

- None of the `spec.rules[].host` entries match the incoming request.
- If `spec.defaultBackend` is configured on the Ingress (or a controller-wide default backend exists), the request is routed to that default backend.
- Otherwise, the Ingress Controller returns an HTTP `404 Not Found` response.

**Important:** Wildcard hostnames such as `*.example.com` are supported in `spec.rules[].host`, matching a single DNS label prefix (for example, `foo.example.com` matches, while `a.b.example.com` does not).

## 6. Difference between Host-Based Routing, Path-Based Routing and Wildcard Host Routing

| Routing Type | Match Criteria | Example | Use Case |
|---|---|---|---|
| Host-Based Routing | HTTP `Host` header | `api.example.com` vs `web.example.com` | Serving multiple domains or subdomains behind one IP |
| Path-Based Routing | URL path under a host | `example.com/api` vs `example.com/web` | Routing microservices under a single domain |
| Wildcard Host Routing | Wildcard prefix in `host` | `*.example.com` | Multi-tenant apps with dynamic subdomains |

## 7. Important Commands

Create or apply the Ingress manifest:

```bash
kubectl apply -f host-based-ingress.yaml
```

List Ingress resources:

```bash
kubectl get ingress
```

Inspect routing rules and backend endpoints:

```bash
kubectl describe ingress host-based-ingress
```

Create a host-based Ingress imperatively:

```bash
kubectl create ingress host-based-ingress --class=nginx \
  --rule="app1.example.com/=app1-service:80" \
  --rule="app2.example.com/=app2-service:80"
```

Test host-based routing with `curl` without changing DNS:

```bash
curl -H "Host: app1.example.com" http://<INGRESS-IP>/
curl -H "Host: app2.example.com" http://<INGRESS-IP>/
```

## 8. Interview Questions

**Q1. How does Kubernetes Ingress determine which backend Service receives a request in host-based routing?**

The Ingress Controller inspects the HTTP `Host` header on the incoming request and matches it against the `spec.rules[].host` fields defined in the Ingress resource.

**Q2. Can you combine host-based routing and path-based routing in the same Ingress?**

Yes. Each `host` rule contains an `http.paths` list, allowing you to route by hostname first and then by URL path within that host.

**Q3. Does Kubernetes Ingress perform DNS configuration automatically for `spec.rules[].host`?**

No, unless an external controller such as ExternalDNS is deployed. By default, you must configure DNS A/CNAME records to point those hostnames to the Ingress Controller's external IP.

**Q4. How do wildcard hosts work in Kubernetes Ingress?**

A wildcard host such as `*.example.com` matches any single subdomain label like `dev.example.com`, but does not match nested subdomains like `a.dev.example.com` or the apex domain `example.com`.

**Q5. How can you test host-based Ingress routing locally before updating public DNS?**

You can pass a custom `Host` header with `curl -H "Host: app1.example.com" http://<INGRESS-IP>/` or use `curl --resolve app1.example.com:80:<INGRESS-IP> http://app1.example.com/`.
