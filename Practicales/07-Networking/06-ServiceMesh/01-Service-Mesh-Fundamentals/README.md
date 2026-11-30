# Service Mesh Fundamentals

## 1. What is a Service Mesh?

A Service Mesh is a dedicated infrastructure layer for managing service-to-service communication in a microservices architecture. It handles traffic management, security (mTLS), observability, and reliability features like retries and circuit breaking without requiring changes to application code.

## 2. Why do we need a Service Mesh?

As microservices grow in number, managing communication between them becomes complex. A service mesh provides consistent traffic management, security, and observability across all services without modifying application code.

| Without Service Mesh | With Service Mesh |
|---|---|
| Manual TLS implementation | Automatic mTLS |
| Custom retry logic per service | Uniform retry policies |
| No traffic visibility | Full observability |
| Load balancing in application | Infrastructure-level LB |

## 3. YAML Configuration

Example Istio VirtualService for traffic management:

```yaml
apiVersion: networking.istio.io/v1beta1
kind: VirtualService
metadata:
  name: reviews-route
spec:
  hosts:
    - reviews
  http:
    - route:
        - destination:
            host: reviews
            subset: v1
          weight: 80
        - destination:
            host: reviews
            subset: v2
          weight: 20
```

## 4. How does it work?

1. A sidecar proxy (like Envoy) is injected into every Pod.
2. All inbound and outbound traffic passes through the sidecar.
3. The control plane configures sidecar proxies with routing rules, policies, and certificates.
4. Sidecars handle mTLS, retries, timeouts, and circuit breaking transparently.
5. Telemetry data is collected from sidecars for observability.

## 5. What happens if the service mesh control plane goes down?

If the control plane (e.g., Istiod) goes down, existing sidecar proxies continue operating with their last known configuration. New Pods will not get sidecar injection, certificate rotation stops, and policy updates are not applied. The data plane continues to function in a degraded state.

## 6. Difference between popular Service Meshes

| Feature | Istio | Linkerd | Consul Connect |
|---|---|---|---|
| Sidecar proxy | Envoy | linkerd2-proxy | Envoy / built-in |
| Complexity | High | Low | Medium |
| Performance overhead | Higher | Lower | Medium |
| mTLS | Yes | Yes | Yes |
| Multi-cluster | Yes | Yes | Yes |
| Community | Large | Growing | Large |

## 7. Important Commands

Install Istio:

```bash
istioctl install --set profile=demo
```

Enable sidecar injection:

```bash
kubectl label namespace default istio-injection=enabled
```

Check mesh status:

```bash
istioctl analyze
```

View proxy status:

```bash
istioctl proxy-status
```

## 8. Interview Questions

**Q1. What is the difference between control plane and data plane in a service mesh?**
The control plane manages configuration, certificates, and policies (e.g., Istiod). The data plane consists of sidecar proxies that handle actual traffic between services.

**Q2. What is a sidecar proxy?**
A sidecar proxy is a container injected alongside the application container in every Pod. It intercepts all network traffic and applies mesh policies like mTLS, retries, and routing rules.

**Q3. Does a service mesh replace Kubernetes Services?**
No. A service mesh works on top of Kubernetes Services. It adds features like traffic splitting, mTLS, and observability that Kubernetes Services do not provide.

**Q4. What are the main features of a service mesh?**
Traffic management (routing, load balancing), security (mTLS, authorization), observability (metrics, tracing, logging), and reliability (retries, timeouts, circuit breaking).

**Q5. When should you NOT use a service mesh?**
For simple applications with few services, the overhead of a service mesh (resource usage, complexity, latency) outweighs the benefits. Consider a service mesh only when managing many microservices.
