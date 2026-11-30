# Service Mesh

## 1. What is a Service Mesh?

A Service Mesh is a dedicated infrastructure layer for handling service-to-service communication in Kubernetes and microservices architectures.

It manages cross-cutting networking concerns outside application code, such as:
- Traffic routing and load balancing
- Mutual TLS (mTLS) encryption and identity
- Retries, timeouts, and circuit breaking
- Distributed tracing, metrics, and access logs

## 2. Why do we need a Service Mesh?

In a microservices cluster, services communicate continuously over the network. Without a service mesh, every microservice must implement networking logic in its own language and libraries.

| Without Service Mesh | With Service Mesh |
|---|---|
| TLS and retries coded in each app | Handled uniformly by sidecar proxies |
| Basic L4 load balancing via kube-proxy | L7 routing (HTTP/gRPC headers, paths, weights) |
| Limited service-to-service visibility | Built-in telemetry, metrics, and tracing |

It decouples network reliability, security, and observability from application business logic.

## 3. YAML Configuration

Example enabling Istio sidecar injection on a namespace and defining a basic `VirtualService` for a `reviews` service:

```yaml
apiVersion: v1
kind: Namespace
metadata:
  name: production
  labels:
    istio-injection: enabled
---
apiVersion: networking.istio.io/v1
kind: VirtualService
metadata:
  name: reviews-route
  namespace: production
spec:
  hosts:
    - reviews
  http:
    - route:
        - destination:
            host: reviews
            subset: v1
          weight: 90
        - destination:
            host: reviews
            subset: v2
          weight: 10
```

## 4. How does it work?

1. A service mesh control plane (such as `istiod` or Linkerd control plane) runs in the cluster.
2. When Pods are created in an injection-enabled namespace, a mutating admission webhook injects a sidecar proxy container into each Pod.
3. Network traffic entering and leaving each Pod is redirected through the sidecar proxy.
4. The control plane distributes routing rules, mTLS certificates, and policy configurations to all proxies.
5. Sidecar proxies enforce policies, encrypt traffic, and emit telemetry without requiring application changes.

## 5. What happens if the service mesh control plane goes down?

Suppose the control plane Pod restarts or becomes temporarily unavailable.

- Existing data plane sidecar proxies continue forwarding traffic using their last known configuration.
- Active mTLS connections continue working until certificates expire.
- Configuration updates, new route propagation, and automatic sidecar injection for new Pods pause until the control plane recovers.

**Important:** Separating the control plane from the data plane prevents brief control plane outages from dropping live application traffic.

## 6. Difference between Service Mesh, Kubernetes Service, and Ingress

| Feature | Description |
|---|---|
| Kubernetes Service | Provides stable virtual IP, DNS name, and L4 load balancing for Pods |
| Ingress | Manages external north-south HTTP/HTTPS access into cluster Services |
| Service Mesh | Manages east-west (and optional ingress) L7 traffic, mTLS security, and observability between services |

## 7. Important Commands

Check namespaces with Istio sidecar injection enabled:

```bash
kubectl get namespaces --show-labels
```

List Pods and verify injected sidecar container counts (for example `2/2`):

```bash
kubectl get pods -n production
```

List Istio VirtualServices and DestinationRules:

```bash
kubectl get virtualservices,destinationrules -n production
```

Check Linkerd control plane health (if using Linkerd):

```bash
linkerd check
```

Inspect logs of a Pod's sidecar proxy container:

```bash
kubectl logs -n production deploy/reviews -c istio-proxy
```

## 8. Interview Questions

**Q1. What is a Service Mesh in Kubernetes?**

It is a dedicated infrastructure layer, typically implemented with sidecar proxies, that handles service-to-service traffic management, security (mTLS), and observability outside application code.

**Q2. What are the two main planes of a Service Mesh?**

The data plane (proxies that intercept and forward traffic) and the control plane (components that configure, secure, and manage those proxies).

**Q3. Why is a Service Mesh needed when Kubernetes already has Services and kube-proxy?**

Kubernetes Services and `kube-proxy` operate mainly at Layer 4 without built-in mTLS identity, L7 HTTP/gRPC traffic splitting, circuit breaking, or per-request telemetry.

**Q4. Does a Service Mesh replace Ingress or Gateway?**

No. Ingress or Kubernetes Gateway API handles north-south traffic entering the cluster, while a Service Mesh primarily governs east-west service-to-service traffic (though many meshes also provide an ingress gateway).

**Q5. What are the common Service Mesh implementations for Kubernetes?**

Popular implementations include Istio, Linkerd, Cilium Service Mesh, and Consul Connect.
