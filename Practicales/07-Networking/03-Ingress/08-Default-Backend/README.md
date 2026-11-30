# Default Backend

## 1. What is Default Backend?

A Default Backend in Kubernetes Ingress is a fallback Service that handles all incoming HTTP/HTTPS requests that do not match any `host` or `path` rules defined in the Ingress resource.

It is commonly used for:
- Serving a custom `404 Not Found` error page
- Returning a branded maintenance or landing page
- Catching unmatched domain or URL traffic cleanly
- Acting as a catch-all single-service Ingress

## 2. Why do we need Default Backend?

Suppose an Ingress only defines rules for `example.com/api` and `example.com/web`, and a user visits `example.com/unknown` or hits the Ingress IP directly.

| Request | Matches Rule? | Without Default Backend | With Default Backend |
|---|---|---|---|
| `example.com/api` | Yes | Routed to `api-service` | Routed to `api-service` |
| `example.com/unknown` | No | Controller generic `404` | Routed to `default-http-backend` |
| `http://<INGRESS-IP>/` | No | Controller generic `404` | Routed to `default-http-backend` |

Configuring a `defaultBackend` ensures users see a consistent, application-friendly response instead of a raw proxy error page.

## 3. YAML Configuration

You can configure `spec.defaultBackend` alongside `spec.rules`, or create a standalone catch-all Ingress with only `defaultBackend`:

```yaml
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: ingress-with-default-backend
  namespace: default
spec:
  ingressClassName: nginx
  defaultBackend:
    service:
      name: custom-404-service
      port:
        number: 80
  rules:
    - host: example.com
      http:
        paths:
          - path: /api
            pathType: Prefix
            backend:
              service:
                name: api-service
                port:
                  number: 8080
```

## 4. How does it work?

1. An incoming request arrives at the Ingress Controller.
2. The Ingress Controller evaluates all matching `rules` (`host` and `path`).
3. If a rule matches (such as `example.com/api`), traffic goes to `api-service`.
4. If no rule matches (for example, `example.com/invalid` or an unknown host), the Ingress Controller falls back to `spec.defaultBackend`.
5. The request is forwarded to `custom-404-service` on port 80.
6. If an Ingress defines only `defaultBackend` and no `rules`, all traffic sent to that Ingress goes directly to `defaultBackend`.

## 5. What happens if the defaultBackend Service has no running Pods?

Suppose `custom-404-service` exists, but its Pods are scaled to 0 or failing readiness probes.

- The Service has no ready Endpoints.
- When an unmatched request falls back to `defaultBackend`, the Ingress Controller cannot reach a healthy Pod.
- The client receives a `503 Service Temporarily Unavailable` error instead of the custom fallback page.

**Important:** In `networking.k8s.io/v1`, `spec.defaultBackend` uses `service.name` and `service.port.number` (or `service.port.name`), replacing the deprecated `backend.serviceName` and `backend.servicePort` fields from `networking.k8s.io/v1beta1`.

## 6. Difference between Ingress defaultBackend, Controller Default Backend and Catch-All Path `/`

| Concept | Scope | Trigger Condition | Typical Behavior |
|---|---|---|---|
| `spec.defaultBackend` | Single Ingress (or global if no rules match) | Request matches no host/path rule | Routes to custom fallback Service |
| Controller `--default-backend-service` | Entire Ingress Controller | No Ingress rules or `defaultBackend` match | Serves controller-level default 404 Service |
| Catch-All Path (`path: /`, `Prefix`) | Specific `host` rule | Matches requested `host`, any unmatched path | Routes to that host's frontend Service |

## 7. Important Commands

Apply the Ingress with a default backend:

```bash
kubectl apply -f ingress-with-default-backend.yaml
```

Inspect the configured `Default backend` in `describe` output:

```bash
kubectl describe ingress ingress-with-default-backend
```

Create a standalone default-backend Ingress imperatively:

```bash
kubectl create ingress simple-default --class=nginx \
  --default-backend=custom-404-service:80
```

Verify the Service and Endpoints behind the default backend:

```bash
kubectl get svc custom-404-service
kubectl get endpoints custom-404-service
```

Test an unmatched path to confirm the default backend responds:

```bash
curl -i -H "Host: example.com" http://<INGRESS-IP>/does-not-exist
```

## 8. Interview Questions

**Q1. What is the purpose of `spec.defaultBackend` in a Kubernetes Ingress?**

It defines a fallback Service that receives any HTTP/HTTPS requests not matching any `host` or `path` rules in the Ingress.

**Q2. Can an Ingress resource exist with only `defaultBackend` and no `rules`?**

Yes. In Kubernetes `networking.k8s.io/v1`, an Ingress must specify `rules`, `defaultBackend`, or both. An Ingress with only `defaultBackend` sends all traffic to that Service.

**Q3. What is the difference between `path: /` with `pathType: Prefix` under a host and `spec.defaultBackend`?**

A `Prefix` rule for `/` only catches requests that match that specific `host`, whereas `defaultBackend` catches requests even when the `Host` header does not match any rule.

**Q4. Which status code does a default backend service typically return?**

For error fallback pages, the backend application usually returns HTTP `404 Not Found` (along with custom HTML), though it can return `200 OK` if used as a single-service catch-all Ingress.

**Q5. How do you configure a default backend using `kubectl create ingress`?**

Use the `--default-backend` flag, for example: `kubectl create ingress my-ing --class=nginx --default-backend=my-svc:80`.
