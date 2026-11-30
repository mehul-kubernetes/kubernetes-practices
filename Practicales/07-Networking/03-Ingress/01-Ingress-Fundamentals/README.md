# Ingress Fundamentals

## 1. What is Ingress Fundamentals?

Ingress Fundamentals covers the core concepts behind Kubernetes Layer 7 traffic management: how external HTTP/HTTPS requests enter the cluster, match routing rules, terminate TLS, and reach backend `ClusterIP` Services.

It relies on two distinct pieces working together:
- The **Ingress resource** (declarative routing rules)
- The **Ingress Controller** (the reverse proxy executing those rules)

## 2. Why do we need Ingress Fundamentals?

Understanding Ingress fundamentals prevents common misconfigurations when exposing applications.

Instead of exposing each microservice on random `NodePort` ports (`30000-32767`) or paying for multiple cloud LoadBalancers, Ingress centralizes routing, SSL/TLS certificates, virtual hosting, and URL path rewriting at a single HTTP/HTTPS entry point.

## 3. YAML Configuration

```yaml
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: fundamental-ingress
spec:
  ingressClassName: nginx
  tls:
    - hosts:
        - app.example.com
      secretName: app-tls-secret
  rules:
    - host: app.example.com
      http:
        paths:
          - path: /
            pathType: Prefix
            backend:
              service:
                name: frontend-svc
                port:
                  number: 80
```

## 4. How does it work?

1. **External Client Request:** A browser sends `https://app.example.com/` to the external LoadBalancer or NodePort of the Ingress Controller.
2. **TLS Termination:** The Ingress Controller reads the TLS certificate and private key from `app-tls-secret` (`kubernetes.io/tls` Secret) and decrypts HTTPS traffic.
3. **Rule Matching:** The controller matches the HTTP `Host` header (`app.example.com`) and URL path (`/`) against the Ingress rules.
4. **Backend Forwarding:** The controller looks up the Endpoints/EndpointSlices of `frontend-svc` and forwards the request directly to a healthy Pod IP (bypassing extra kube-proxy hops in many controllers).

## 5. What happens if no rule matches an incoming HTTP request?

Suppose a user requests `http://unknown.example.com/missing` which does not match any `host` or `path` in the Ingress.

- If `spec.defaultBackend` is configured on the Ingress, traffic is sent to that fallback Service.
- If no `defaultBackend` is defined, the Ingress Controller returns its own default `404 Not Found` backend response.

**Important:** Every Ingress path rule must specify `pathType` (`Exact`, `Prefix`, or `ImplementationSpecific`) in `networking.k8s.io/v1`.

## 6. Difference between Ingress Path Types

| `pathType` | Matching Behavior | Example Rule `/api` Matches | Example Rule `/api` Does Not Match |
|---|---|---|---|
| `Exact` | Exact case-sensitive string match | `/api` | `/api/`, `/api/v1`, `/apiv1` |
| `Prefix` | Matches URL path prefix split by `/` | `/api`, `/api/`, `/api/v1` | `/apiv1`, `/v1/api` |
| `ImplementationSpecific` | Depends on the specific IngressClass | Controller-defined | Controller-defined |

## 7. Important Commands

Create a TLS Secret for Ingress HTTPS termination:

```bash
kubectl create secret tls app-tls-secret --cert=tls.crt --key=tls.key
```

Create a simple Ingress with TLS and Prefix path imperatively:

```bash
kubectl create ingress fundamental-ingress --class=nginx --rule="app.example.com/=frontend-svc:80,tls=app-tls-secret"
```

Check Ingresses and their assigned Address:

```bash
kubectl get ingress
```

Inspect detailed Ingress routing and backend endpoints:

```bash
kubectl describe ingress fundamental-ingress
```

Verify the backend Service and its Endpoints exist:

```bash
kubectl get svc,ep frontend-svc
```

## 8. Interview Questions

**Q1. What are the two components required for Kubernetes Ingress to work?**

An `Ingress` API resource (defining rules) and an `Ingress Controller` (running Pods that implement those rules).

**Q2. What Secret type is required for Ingress TLS termination?**

`kubernetes.io/tls` (containing `tls.crt` and `tls.key` keys).

**Q3. With `pathType: Prefix` and `path: /app`, does a request to `/apple` match?**

No. `Prefix` matching splits by `/`, so `/app` matches `/app` and `/app/123`, not `/apple`.

**Q4. Does an Ingress resource have to be in the same namespace as the backend Service?**

Yes. Standard `Ingress` resources can only route to Services in the same namespace.

**Q5. What is `spec.defaultBackend` used for?**

It specifies a fallback Service to handle requests that do not match any defined `host` or `path` rules in the Ingress.
