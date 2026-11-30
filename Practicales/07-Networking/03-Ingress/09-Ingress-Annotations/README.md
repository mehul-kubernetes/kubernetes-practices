# Ingress Annotations

## 1. What are Ingress Annotations?

Ingress Annotations are key-value metadata pairs placed under `metadata.annotations` in an Ingress resource to configure controller-specific features that are not part of the standard Kubernetes Ingress API specification.

They are commonly used to configure:
- URL path rewriting
- SSL/TLS redirects and backend protocols
- Rate limiting and request timeouts
- CORS headers and client body size limits
- Sticky sessions (session affinity)

## 2. Why do we need Ingress Annotations?

The core Kubernetes Ingress API intentionally supports only basic host, path, and TLS routing. Real-world production proxies require advanced Layer 7 behaviors.

| Requirement | Standard Ingress Spec? | Configured Via Annotation (NGINX Example) |
|---|---|---|
| Path rewriting | No | `nginx.ingress.kubernetes.io/rewrite-target` |
| Force HTTPS redirect | No | `nginx.ingress.kubernetes.io/ssl-redirect` |
| Upload size limit | No | `nginx.ingress.kubernetes.io/proxy-body-size` |
| Rate limiting | No | `nginx.ingress.kubernetes.io/limit-rps` |

Annotations allow each Ingress Controller (NGINX, Traefik, AWS ALB, HAProxy) to expose its proxy-specific capabilities on standard Ingress objects.

## 3. YAML Configuration

```yaml
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: annotated-ingress
  namespace: default
  annotations:
    nginx.ingress.kubernetes.io/rewrite-target: /$2
    nginx.ingress.kubernetes.io/use-regex: "true"
    nginx.ingress.kubernetes.io/ssl-redirect: "true"
    nginx.ingress.kubernetes.io/proxy-body-size: "10m"
    nginx.ingress.kubernetes.io/proxy-read-timeout: "60"
spec:
  ingressClassName: nginx
  rules:
    - host: app.example.com
      http:
        paths:
          - path: /api(/|$)(.*)
            pathType: ImplementationSpecific
            backend:
              service:
                name: api-service
                port:
                  number: 8080
```

## 4. How does it work?

1. You add controller-specific keys under `metadata.annotations` on the Ingress resource.
2. Note that all annotation values in Kubernetes YAML must be strings (for example, `"true"`, `"10m"`, `"60"`).
3. The Ingress Controller watches Ingress resources matching its `ingressClassName`.
4. It reads the annotations and translates them into proxy configuration directives (for example, `nginx.conf` `rewrite`, `client_max_body_size`, and `proxy_read_timeout`).
5. When a client sends `http://app.example.com/api/users`, the rewrite annotation strips `/api` and forwards `/users` to `api-service`.

## 5. What happens if you use an annotation with a typo or wrong Ingress Controller?

Suppose you apply `nginx.ingress.kubernetes.io/rewrite-target` on an Ingress managed by Traefik or AWS Load Balancer Controller, or misspell the annotation key.

- The Kubernetes API server accepts the YAML without error because annotations are arbitrary string maps and are not schema-validated by Kubernetes.
- The Ingress Controller silently ignores unknown or foreign annotations.
- The expected behavior (such as path rewriting or body size limits) does not take effect.

**Important:** Previously `kubernetes.io/ingress.class` was set via an annotation, which is now deprecated in favor of the `spec.ingressClassName` field in `networking.k8s.io/v1`.

## 6. Difference between Ingress Annotations, IngressClass Parameters and Gateway API Filters

| Mechanism | Portability | Validation | Where Configured |
|---|---|---|---|
| Ingress Annotations | Controller-specific (vendor prefix) | None (arbitrary strings) | `metadata.annotations` on Ingress |
| IngressClass `parameters` | Controller-specific CRD | CRD OpenAPI schema validation | `spec.parameters` on IngressClass |
| Gateway API Filters | Standardized across implementations | Strict Kubernetes API schema | `spec.rules[].filters` on HTTPRoute |

## 7. Important Commands

Apply an Ingress with annotations:

```bash
kubectl apply -f annotated-ingress.yaml
```

Inspect annotations on an existing Ingress:

```bash
kubectl describe ingress annotated-ingress
```

View only the annotations in JSONPath:

```bash
kubectl get ingress annotated-ingress -o jsonpath='{.metadata.annotations}'
```

Add or update an annotation imperatively:

```bash
kubectl annotate ingress annotated-ingress \
  nginx.ingress.kubernetes.io/proxy-body-size="20m" --overwrite
```

Inspect generated NGINX config inside the Ingress Controller Pod (for debugging annotations):

```bash
kubectl exec -n ingress-nginx <ingress-controller-pod> -- cat /etc/nginx/nginx.conf
```

## 8. Interview Questions

**Q1. Why are Ingress annotations needed when Kubernetes already has an Ingress `spec`?**

The standard Ingress `spec` only covers basic host/path routing and TLS; annotations allow Ingress Controllers to expose advanced proxy features like rewrites, timeouts, CORS, and rate limiting.

**Q2. What data type must every annotation value be in Kubernetes YAML?**

Every annotation value must be a string, so booleans and numbers must be quoted (e.g., `"true"`, `"60"`).

**Q3. What does `nginx.ingress.kubernetes.io/rewrite-target` do?**

It rewrites the URL path before forwarding the request to the backend Service, commonly used to strip a path prefix such as `/api`.

**Q4. Why is `kubernetes.io/ingress.class` annotation discouraged in modern Kubernetes?**

It was deprecated in `networking.k8s.io/v1` and replaced by the first-class `spec.ingressClassName` field, which references an `IngressClass` resource cleanly.

**Q5. Why did the Gateway API emerge as a successor to annotation-heavy Ingresses?**

Different Ingress Controllers use incompatible annotations; the Gateway API standardizes advanced routing features like header modification, URL rewrites, and traffic splitting directly in the API schema.
