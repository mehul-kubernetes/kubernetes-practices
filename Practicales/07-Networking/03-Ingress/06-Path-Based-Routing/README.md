# Path-Based Routing

## 1. What is Path-Based Routing?

Path-Based Routing is a Kubernetes Ingress capability that directs incoming HTTP/HTTPS traffic to different backend Services based on the URL path requested after the domain name.

It enables a single domain to serve multiple backend microservices, such as:
- `example.com/web`
- `example.com/api`
- `example.com/auth`
- `example.com/static`

## 2. Why do we need Path-Based Routing?

Suppose you run a single website (`shop.example.com`) composed of multiple independent backend Services.

| Request URL | Path | Backend Service | Service Port |
|---|---|---|---|
| `shop.example.com/` | `/` | `frontend-service` | 80 |
| `shop.example.com/api` | `/api` | `api-service` | 8080 |
| `shop.example.com/orders` | `/orders` | `orders-service` | 8080 |

Path-based routing lets all microservices share one domain and one Ingress endpoint while keeping each service independently deployable and scalable.

## 3. YAML Configuration

```yaml
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: path-based-ingress
  namespace: default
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
                name: api-service
                port:
                  number: 8080
          - path: /orders
            pathType: Exact
            backend:
              service:
                name: orders-service
                port:
                  number: 8080
          - path: /
            pathType: Prefix
            backend:
              service:
                name: frontend-service
                port:
                  number: 80
```

## 4. How does it work?

1. A client sends a request to `http://shop.example.com/api/v1/items`.
2. DNS resolves `shop.example.com` to the Ingress Controller's external IP.
3. The Ingress Controller matches the `Host` header (`shop.example.com`) and evaluates the `http.paths` entries.
4. Each path uses a required `pathType`:
   - `Exact`: Matches the URL path strictly and case-sensitively (`/orders` matches `/orders`, not `/orders/` or `/orders/1`).
   - `Prefix`: Matches based on a URL path prefix split by `/` (`/api` matches `/api`, `/api/`, and `/api/v1/items`, but not `/apiv2`).
   - `ImplementationSpecific`: Matching behavior depends on the IngressClass implementation.
5. Longest matching paths take precedence over shorter prefixes (so `/api` wins over `/`), and `Exact` matches take precedence over `Prefix` matches for the same path.
6. The Ingress Controller forwards the request to the matching Service's backend Pods.

## 5. What happens if the backend application expects `/` instead of `/api`?

Suppose a client requests `http://shop.example.com/api/users`, and `api-service` only listens on `/users` rather than `/api/users`.

- By default, Kubernetes Ingress passes the original request path (`/api/users`) unchanged to the backend Pod.
- The backend application returns `404 Not Found` because it does not have a `/api/users` route.
- To strip or modify the path prefix before forwarding, you must configure a rewrite annotation on the Ingress (for example, `nginx.ingress.kubernetes.io/rewrite-target: /$2` with a regex path on NGINX Ingress).

**Important:** Every path in `networking.k8s.io/v1` Ingress must specify a `pathType` (`Exact`, `Prefix`, or `ImplementationSpecific`), or the API server rejects the manifest.

## 6. Difference between Path-Based Routing pathTypes

| pathType | Matching Rule | Example Path | Matches `/app/v1`? | Matches `/app2`? |
|---|---|---|---|---|
| `Exact` | Strict case-sensitive match | `/app` | No | No |
| `Prefix` | Segment-based prefix match split by `/` | `/app` | Yes | No |
| `ImplementationSpecific` | Defined by the Ingress Controller | `/app(/\|$)(.*)` | Controller-dependent | Controller-dependent |

## 7. Important Commands

Apply the path-based Ingress manifest:

```bash
kubectl apply -f path-based-ingress.yaml
```

List Ingress resources and assigned addresses:

```bash
kubectl get ingress
```

Describe the Ingress to inspect rules, pathTypes, and backends:

```bash
kubectl describe ingress path-based-ingress
```

Create a path-based Ingress imperatively:

```bash
kubectl create ingress path-based-ingress --class=nginx \
  --rule="shop.example.com/api*=api-service:8080" \
  --rule="shop.example.com/orders=orders-service:8080" \
  --rule="shop.example.com/*=frontend-service:80"
```

Test different paths using `curl`:

```bash
curl -H "Host: shop.example.com" http://<INGRESS-IP>/api
curl -H "Host: shop.example.com" http://<INGRESS-IP>/orders
curl -H "Host: shop.example.com" http://<INGRESS-IP>/
```

## 8. Interview Questions

**Q1. What are the three valid `pathType` values in Kubernetes `networking.k8s.io/v1` Ingress?**

The three valid values are `Exact`, `Prefix`, and `ImplementationSpecific`.

**Q2. In `Prefix` matching, does `path: /app` match a request to `/apple`?**

No. Prefix matching in Kubernetes Ingress splits paths by `/`, so `/app` matches `/app`, `/app/`, and `/app/info`, but not `/apple`.

**Q3. If both `/app` (Exact) and `/app` (Prefix) exist, or `/` and `/api` exist, which rule wins?**

Kubernetes Ingress gives precedence to the longest matching path, and when paths are identical, `Exact` takes precedence over `Prefix`.

**Q4. Why do backend services sometimes return 404 when accessed via path-based Ingress routing?**

Because the Ingress Controller forwards the full URL path (such as `/api/health`) to the backend Pod unless a path rewrite annotation or Gateway URLRewrite filter is configured.

**Q5. How do you create an Exact vs Prefix path using `kubectl create ingress`?**

In `kubectl create ingress --rule`, a trailing `*` (like `host/api*=svc:80`) creates a `Prefix` pathType, whereas omitting `*` (like `host/api=svc:80`) creates an `Exact` pathType.
