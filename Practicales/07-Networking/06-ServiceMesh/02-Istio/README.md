# Istio

## 1. What is Istio?

Istio is an open-source service mesh platform that provides traffic management, security, and observability for microservices running on Kubernetes. It uses Envoy sidecar proxies injected into every Pod to intercept and manage all network traffic.

## 2. Why do we need Istio?

Istio provides features that would otherwise require significant application code changes: automatic mutual TLS between services, fine-grained traffic routing, canary deployments, circuit breaking, and distributed tracing.

| Feature | Without Istio | With Istio |
|---|---|---|
| Encryption | Manual TLS certs | Automatic mTLS |
| Canary deployment | Custom scripting | Traffic weight splitting |
| Tracing | Instrument each service | Automatic distributed tracing |
| Access control | Application-level | Declarative authorization policies |

## 3. YAML Configuration

```yaml
apiVersion: security.istio.io/v1beta1
kind: AuthorizationPolicy
metadata:
  name: allow-frontend
  namespace: default
spec:
  selector:
    matchLabels:
      app: backend
  rules:
    - from:
        - source:
            principals: ["cluster.local/ns/default/sa/frontend"]
      to:
        - operation:
            methods: ["GET", "POST"]
            paths: ["/api/*"]
```

## 4. How does it work?

1. Istiod (control plane) manages configuration, certificates, and service discovery.
2. Envoy sidecars are automatically injected into Pods in labeled namespaces.
3. All traffic passes through Envoy, which applies routing, security, and telemetry rules.
4. Istiod pushes configuration updates to Envoy proxies via xDS API.
5. Citadel component handles certificate issuance and rotation for mTLS.

## 5. What happens if Envoy sidecar crashes in a Pod?

If the Envoy sidecar crashes, all network traffic to and from the application container is disrupted because traffic is routed through the sidecar. Kubernetes restarts the sidecar container automatically. During the restart, the application may experience brief network unavailability.

## 6. Difference between Istio components

| Component | Purpose |
|---|---|
| Istiod | Control plane: config, certs, discovery |
| Envoy | Data plane: sidecar proxy |
| Istio Gateway | Ingress/egress traffic management |
| VirtualService | Traffic routing rules |
| DestinationRule | Load balancing and connection settings |
| AuthorizationPolicy | Access control |

## 7. Important Commands

Install Istio:

```bash
istioctl install --set profile=demo
```

Enable auto-injection for a namespace:

```bash
kubectl label namespace default istio-injection=enabled
```

Check Istio status:

```bash
istioctl proxy-status
```

Analyze configuration for issues:

```bash
istioctl analyze --all-namespaces
```

View Envoy configuration:

```bash
istioctl proxy-config routes <pod-name>
```

## 8. Interview Questions

**Q1. What is Istiod?**
Istiod is Istio's unified control plane component. It combines Pilot (service discovery and traffic management), Citadel (certificate management), and Galley (configuration validation) into a single binary.

**Q2. How does Istio implement mTLS?**
Istiod acts as a certificate authority, issuing certificates to Envoy sidecars. Envoy proxies automatically negotiate mTLS connections between services. The PeerAuthentication resource controls mTLS mode (STRICT, PERMISSIVE, DISABLE).

**Q3. What is a VirtualService in Istio?**
VirtualService defines traffic routing rules for how requests are routed to a destination. It supports traffic splitting, URL matching, retries, timeouts, and fault injection.

**Q4. What is the difference between VirtualService and DestinationRule?**
VirtualService defines routing rules (what happens to traffic). DestinationRule defines policies applied after routing (load balancing, connection pool, outlier detection, TLS settings for subsets).

**Q5. How does Istio handle canary deployments?**
Using VirtualService weight-based routing. You can send a percentage of traffic to the new version (e.g., 10% to v2, 90% to v1) and gradually increase the weight as confidence grows.
