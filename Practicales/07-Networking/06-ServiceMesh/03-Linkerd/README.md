# Linkerd

## 1. What is Linkerd?

Linkerd is a lightweight, open-source service mesh for Kubernetes. It provides mutual TLS, observability, and reliability features with minimal resource overhead and complexity. Linkerd uses its own ultra-light Rust-based proxy (linkerd2-proxy) instead of Envoy.

## 2. Why do we need Linkerd?

Linkerd is designed for simplicity and performance. It provides the core service mesh features (mTLS, golden metrics, retries) with significantly less resource usage and operational complexity compared to Istio.

| Aspect | Linkerd | Istio |
|---|---|---|
| Proxy | linkerd2-proxy (Rust) | Envoy (C++) |
| Memory per sidecar | ~10 MB | ~40-60 MB |
| Latency overhead | <1 ms | 2-5 ms |
| Setup complexity | Simple | Complex |
| Feature set | Core mesh features | Extensive features |

## 3. YAML Configuration

Linkerd ServiceProfile for per-route metrics and retries:

```yaml
apiVersion: linkerd.io/v1alpha2
kind: ServiceProfile
metadata:
  name: webapp.default.svc.cluster.local
  namespace: default
spec:
  routes:
    - name: GET /api/users
      condition:
        method: GET
        pathRegex: /api/users
      isRetryable: true
    - name: POST /api/users
      condition:
        method: POST
        pathRegex: /api/users
```

## 4. How does it work?

1. Linkerd control plane components run in the linkerd namespace.
2. The linkerd-proxy sidecar is injected into application Pods.
3. All traffic is transparently proxied through linkerd2-proxy.
4. mTLS is automatically enabled between meshed Pods.
5. Golden metrics (success rate, latency, throughput) are collected automatically.
6. The Linkerd dashboard provides real-time visibility.

## 5. What happens if you mesh a Pod that uses gRPC server-side streaming?

Linkerd handles gRPC natively, including server-side, client-side, and bidirectional streaming. The proxy correctly manages HTTP/2 multiplexing. No special configuration is needed. This is an advantage of Linkerd's protocol-aware proxy.

## 6. Difference between Linkerd and Istio

| Feature | Linkerd | Istio |
|---|---|---|
| Proxy | linkerd2-proxy (Rust) | Envoy (C++) |
| mTLS | Automatic | Automatic |
| Traffic splitting | Yes (TrafficSplit) | Yes (VirtualService) |
| L7 policies | ServiceProfile | VirtualService + AuthorizationPolicy |
| Dashboard | Built-in | Kiali (separate) |
| Multi-cluster | Yes | Yes |
| Complexity | Low | High |

## 7. Important Commands

Install Linkerd CLI:

```bash
curl -sL https://run.linkerd.io/install | sh
```

Check prerequisites:

```bash
linkerd check --pre
```

Install Linkerd control plane:

```bash
linkerd install | kubectl apply -f -
```

Inject sidecar into deployment:

```bash
kubectl get deploy -o yaml | linkerd inject - | kubectl apply -f -
```

View Linkerd dashboard:

```bash
linkerd dashboard
```

Check mesh status:

```bash
linkerd check
```

## 8. Interview Questions

**Q1. What makes Linkerd different from Istio?**
Linkerd uses a lightweight Rust-based proxy with lower resource usage and latency. It focuses on simplicity and core mesh features, while Istio provides a broader feature set with more complexity.

**Q2. What are golden metrics in Linkerd?**
Golden metrics are success rate, request latency (p50, p95, p99), and request throughput. Linkerd automatically collects these for every meshed service without application instrumentation.

**Q3. How does Linkerd handle mTLS?**
Linkerd automatically enables mTLS for all communication between meshed Pods. It uses its own identity system tied to Kubernetes ServiceAccounts. No manual certificate management is needed.

**Q4. What is a TrafficSplit in Linkerd?**
TrafficSplit is a resource that enables canary deployments and A/B testing by splitting traffic between multiple Services based on weights, following the SMI (Service Mesh Interface) specification.

**Q5. Can Linkerd work with non-HTTP traffic?**
Yes. Linkerd supports TCP proxying for non-HTTP traffic. For TCP, it provides mTLS and connection-level metrics but cannot do HTTP-level routing or retries.
