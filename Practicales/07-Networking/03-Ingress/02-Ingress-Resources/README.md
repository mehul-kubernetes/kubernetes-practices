# Ingress Resources

## 1. What are Ingress Resources?

An `Ingress` resource is a namespaced Kubernetes object (`kind: Ingress`, `apiVersion: networking.k8s.io/v1`) that declares HTTP/HTTPS routing rules, hostnames, paths, TLS secrets, and backend Services.

It is purely declarative configuration stored in `etcd` and consumed by an Ingress Controller.

## 2. Why do we need Ingress Resources?

Each application team can manage its own routing rules independently as code in YAML manifests without manually editing NGINX or HAProxy configuration files.

Multiple `Ingress` resources across different namespaces can share the same Ingress Controller, keeping team configurations modular and version-controlled.

## 3. YAML Configuration

```yaml
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: multi-route-ingress
  namespace: web
  annotations:
    nginx.ingress.kubernetes.io/rewrite-target: /
spec:
  ingressClassName: nginx
  defaultBackend:
    service:
      name: fallback-svc
      port:
        number: 80
  rules:
    - host: web.example.com
      http:
        paths:
          - path: /v1
            pathType: Prefix
            backend:
              service:
                name: v1-svc
                port:
                  name: http
          - path: /v2/status
            pathType: Exact
            backend:
              service:
                name: v2-svc
                port:
                  number: 8080
```

## 4. How does it work?

1. You define an `Ingress` YAML manifest with `spec.ingressClassName`, `spec.rules`, and optional `spec.tls` or `spec.defaultBackend`.
2. Kubernetes validates the schema (`pathType` is required, and either `rules` or `defaultBackend` must be present).
3. The Ingress Controller matching `spec.ingressClassName` detects the new or updated `Ingress` resource via the Kubernetes watch API.
4. The controller validates referenced backend Services and TLS Secrets in the same namespace and updates its live proxy configuration.
5. Once programmed, the controller updates the `Ingress` resource's `.status.loadBalancer.ingress` field with its external IP or hostname.

## 5. What happens if `spec.ingressClassName` is omitted or wrong?

Suppose you create an `Ingress` without `spec.ingressClassName`, or set it to `non-existent-class`.

- If `ingressClassName` is set to a non-existent class, no Ingress Controller claims it and traffic is not routed.
- If `ingressClassName` is omitted, only a controller whose `IngressClass` has the annotation `ingressclass.kubernetes.io/is-default-class: "true"` will process it; otherwise, it is ignored.

**Important:** In CKA tasks, always check `kubectl get ingressclass` and explicitly set `spec.ingressClassName`.

## 6. Difference between Ingress Resource and IngressClass Resource

| Feature | `Ingress` | `IngressClass` |
|---|---|---|
| Scope | Namespaced | Cluster-scoped |
| Purpose | Defines routing rules (hosts, paths, TLS, backends) | Declares a type of Ingress Controller |
| Controller link | References via `spec.ingressClassName` | Specifies controller via `spec.controller` |
| Quantity | Many (per app or namespace) | Usually one per installed controller |
| Default marker | N/A | Annotation `ingressclass.kubernetes.io/is-default-class: "true"` |

## 7. Important Commands

Generate an Ingress YAML template without creating it:

```bash
kubectl create ingress multi-route-ingress --class=nginx --rule="web.example.com/v1=v1-svc:80" --dry-run=client -o yaml
```

List Ingress resources in a specific namespace:

```bash
kubectl get ingress -n web
```

Check Ingress resource status and events:

```bash
kubectl describe ingress multi-route-ingress -n web
```

View full Ingress spec and status in YAML:

```bash
kubectl get ingress multi-route-ingress -n web -o yaml
```

Inspect all available fields of `Ingress.spec`:

```bash
kubectl explain ingress.spec.rules.http.paths
```

## 8. Interview Questions

**Q1. Can a single `Ingress` resource contain multiple hosts and multiple paths?**

Yes. `spec.rules` is an array supporting multiple host entries, and each host has a `paths` array.

**Q2. How can a backend Service port be specified inside an Ingress rule?**

By port `number` (e.g., `number: 80`) or by port `name` (e.g., `name: http`, matching the Service port's `name`).

**Q3. What happens if you omit `host` in an Ingress rule?**

The rule acts as a wildcard and matches all incoming HTTP `Host` headers.

**Q4. How do you configure controller-specific features like URL path rewriting in an Ingress resource?**

Through `metadata.annotations` on the `Ingress` resource (for example, `nginx.ingress.kubernetes.io/rewrite-target`).

**Q5. What is the difference between `Ingress` and `HTTPRoute` (Gateway API)?**

`Ingress` is the traditional single-resource L7 routing API, whereas `Gateway API` (`GatewayClass`, `Gateway`, `HTTPRoute`) is the newer, role-oriented successor with richer native routing without relying heavily on annotations.
