# Gateway API

## 1. What is Gateway API?

The Kubernetes Gateway API (`gateway.networking.k8s.io`) is the official, next-generation successor to the Ingress API for modeling service networking, Layer 4/Layer 7 routing, and traffic management in Kubernetes.

It splits networking responsibilities into role-oriented resources:
- `GatewayClass`: Defines the controller implementation (managed by Infrastructure Providers)
- `Gateway`: Defines the listening ports, protocols, and TLS listeners (managed by Cluster Operators)
- `HTTPRoute` / `GRPCRoute` / `TCPRoute` / `TLSRoute`: Defines routing rules, filters, and traffic splitting (managed by Application Developers)

## 2. Why do we need Gateway API?

The traditional Ingress API had several structural limitations as Kubernetes adoption matured.

| Limitation in Ingress | How Gateway API Solves It |
|---|---|
| Vendor-specific annotations for rewrites, headers, timeouts | Standardized first-class fields (`filters`, `timeouts`, `matches`) |
| Single monolithic object shared by ops and developers | Role-based split: `GatewayClass`, `Gateway`, and `*Route` |
| HTTP/HTTPS only | Native support for HTTP, gRPC, TLS, TCP, and UDP routes |
| No built-in traffic splitting | Native weighted traffic splitting for canary/blue-green rollouts |

Gateway API provides portable, strongly typed, and expressive traffic management across different controllers (Envoy Gateway, Cilium, NGINX Gateway Fabric, Istio, Traefik).

## 3. YAML Configuration

First, define a `GatewayClass` and a `Gateway`:

```yaml
apiVersion: gateway.networking.k8s.io/v1
kind: GatewayClass
metadata:
  name: eg
spec:
  controllerName: gateway.envoyproxy.io/gatewayclass-controller
---
apiVersion: gateway.networking.k8s.io/v1
kind: Gateway
metadata:
  name: prod-gateway
  namespace: infra
spec:
  gatewayClassName: eg
  listeners:
    - name: http
      protocol: HTTP
      port: 80
      allowedRoutes:
        namespaces:
          from: All
```

Then attach an `HTTPRoute` from an application namespace with weighted canary splitting:

```yaml
apiVersion: gateway.networking.k8s.io/v1
kind: HTTPRoute
metadata:
  name: app-route
  namespace: default
spec:
  parentRefs:
    - name: prod-gateway
      namespace: infra
  hostnames:
    - "app.example.com"
  rules:
    - matches:
        - path:
            type: PathPrefix
            value: /api
      backendRefs:
        - name: api-v1
          port: 80
          weight: 90
        - name: api-v2
          port: 80
          weight: 10
```

## 4. How does it work?

1. The Infrastructure Provider creates a `GatewayClass` pointing to a Gateway Controller.
2. The Cluster Operator creates a `Gateway` referencing that `GatewayClass` and opens listeners (ports, protocols, TLS certificates, and namespace permissions).
3. Application Developers create `HTTPRoute` (or `TCPRoute`/`GRPCRoute`) resources in their own namespaces and reference the `Gateway` using `spec.parentRefs`.
4. The Gateway Controller validates the attachment (checking `allowedRoutes` and `ReferenceGrant` for cross-namespace backends) and updates `status.conditions`.
5. Incoming traffic enters the `Gateway` IP, matches the `HTTPRoute` criteria (hostname, path, headers, query params, method), applies filters, and distributes requests to `backendRefs` according to their `weight`.

## 5. What happens if an HTTPRoute tries to attach to a Gateway or reference a Service in another namespace without permission?

Suppose `app-route` in namespace `app-ns` references a `Gateway` in `infra`, or routes to a `Service` in `shared-ns`.

- If the `Gateway` listener has `allowedRoutes.namespaces.from: Same` (the default), the `HTTPRoute` is rejected from attaching and its `status` shows `Accepted: False` (`NotAllowedByListeners`).
- If an `HTTPRoute` points `backendRefs` to a Service in a different namespace without an explicit `ReferenceGrant` resource in that target namespace, the cross-namespace reference is blocked (`RefNotPermitted`).

**Important:** Gateway API CRDs are not installed by default in vanilla Kubernetes; you must install the Gateway API CRD bundle and a compatible Gateway Controller.

## 6. Difference between Ingress API and Gateway API

| Feature | Ingress (`networking.k8s.io/v1`) | Gateway API (`gateway.networking.k8s.io/v1`) |
|---|---|---|
| Architecture | Single `Ingress` + `IngressClass` | Split `GatewayClass` + `Gateway` + `*Route` |
| Protocols | HTTP / HTTPS only | HTTP, HTTPS, gRPC, TLS, TCP, UDP |
| Advanced Features | Controller-specific annotations | Native filters (header mod, URL rewrite, mirror) |
| Traffic Splitting | Annotations (non-standard) | Native `weight` on `backendRefs` |
| Cross-Namespace Security | Limited / disabled by default | Explicit `allowedRoutes` and `ReferenceGrant` |
| Status & Diagnostics | Basic `loadBalancer.ingress` | Rich per-listener and per-route `conditions` |

## 7. Important Commands

Check installed Gateway API CRDs:

```bash
kubectl get crds | grep gateway.networking.k8s.io
```

List GatewayClasses, Gateways, and HTTPRoutes:

```bash
kubectl get gatewayclass
kubectl get gateway -A
kubectl get httproute -A
```

Inspect Gateway listener status and assigned address:

```bash
kubectl describe gateway prod-gateway -n infra
```

Inspect HTTPRoute attachment conditions and backend references:

```bash
kubectl describe httproute app-route
```

Check `ReferenceGrant` resources allowing cross-namespace references:

```bash
kubectl get referencegrant -A
```

## 8. Interview Questions

**Q1. What are the three core resources of the Kubernetes Gateway API?**

`GatewayClass` (controller template), `Gateway` (network entry point and listeners), and Route resources such as `HTTPRoute` (routing rules and backends).

**Q2. How does Gateway API solve the annotation sprawl problem of Ingress?**

It promotes common Layer 7 features—such as header modification, URL rewrites, request mirroring, redirects, and weighted canary splitting—into standardized, schema-validated API fields.

**Q3. How does `HTTPRoute` connect to a `Gateway`?**

An `HTTPRoute` specifies `spec.parentRefs` pointing to the target `Gateway` (name, optional namespace, and optional `sectionName` for a specific listener), while the `Gateway` listener must allow routes from that namespace via `allowedRoutes`.

**Q4. What is `ReferenceGrant` in Gateway API?**

`ReferenceGrant` is a namespaced resource placed in a target namespace to explicitly authorize resources in another namespace (like an `HTTPRoute` or `Gateway`) to reference its Services or Secrets.

**Q5. Is Gateway API replacing Ingress immediately in CKA / Kubernetes?**

Ingress remains GA and widely used, while Gateway API is the official successor (v1 GA for `GatewayClass`, `Gateway`, and `HTTPRoute`) and is increasingly tested alongside Ingress in modern Kubernetes environments.
