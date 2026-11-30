# Traffic Management

## 1. What is Traffic Management in a Service Mesh?

Traffic Management refers to the ability to control how requests are routed between services. It includes features like traffic splitting, canary deployments, blue-green deployments, A/B testing, mirroring, retries, timeouts, and fault injection, all configured declaratively.

## 2. Why do we need Traffic Management?

Standard Kubernetes Services only provide basic round-robin load balancing. Traffic management in a service mesh enables advanced deployment strategies, gradual rollouts, and testing capabilities that reduce risk and improve reliability.

| Feature | Kubernetes Service | Service Mesh |
|---|---|---|
| Load balancing | Round-robin only | Multiple algorithms |
| Traffic splitting | Not supported | Weight-based routing |
| Canary deployment | Manual scaling | Declarative percentages |
| Fault injection | Not available | Configurable delays/aborts |
| Traffic mirroring | Not available | Shadow traffic |

## 3. YAML Configuration

```yaml
apiVersion: networking.istio.io/v1beta1
kind: VirtualService
metadata:
  name: app-routing
spec:
  hosts:
    - app-service
  http:
    - match:
        - headers:
            x-canary:
              exact: "true"
      route:
        - destination:
            host: app-service
            subset: v2
    - route:
        - destination:
            host: app-service
            subset: v1
          weight: 90
        - destination:
            host: app-service
            subset: v2
          weight: 10
```

## 4. How does it work?

1. VirtualService defines how traffic is routed based on headers, paths, or weights.
2. DestinationRule defines subsets (versions) and load balancing policies.
3. The control plane pushes routing configuration to sidecar proxies.
4. Proxies evaluate incoming requests against routing rules.
5. Traffic is forwarded to the matched destination with the specified policy.

## 5. What happens if a destination in a traffic split becomes unhealthy?

The service mesh's health checking and outlier detection can detect unhealthy endpoints. If all endpoints in a destination subset are unhealthy, requests to that subset fail. The mesh does not automatically redirect traffic from one subset to another. You need to update the VirtualService weights or configure fallback routes.

## 6. Difference between traffic management strategies

| Strategy | Description | Risk Level |
|---|---|---|
| Canary | Small percentage to new version | Low |
| Blue-Green | Switch all traffic at once | Medium |
| A/B Testing | Route by user attributes | Low |
| Traffic Mirroring | Copy traffic to new version | None |
| Rolling Update | Gradual Pod replacement | Low |

## 7. Important Commands

Apply traffic split:

```bash
kubectl apply -f virtual-service.yaml
```

Check VirtualService routes:

```bash
kubectl get virtualservice app-routing -o yaml
```

Monitor traffic distribution:

```bash
istioctl proxy-config routes <pod-name> --name app-service
```

Inject fault for testing:

```bash
kubectl apply -f fault-injection.yaml
```

## 8. Interview Questions

**Q1. What is traffic mirroring (shadow traffic)?**
Traffic mirroring copies live production traffic to a new version for testing. The mirrored responses are discarded. This allows testing with real traffic patterns without affecting production users.

**Q2. How does weight-based traffic splitting work?**
VirtualService routes define weights for different destinations. For example, weight 90 for v1 and 10 for v2 means 90% of traffic goes to v1 and 10% to v2. Weights must sum to 100.

**Q3. What is fault injection?**
Fault injection deliberately introduces delays or HTTP errors into service communication for testing resilience. You can configure fixed delays or abort responses with specific error codes.

**Q4. How do you implement a canary deployment with Istio?**
Create DestinationRule with subsets for v1 and v2. Create a VirtualService with traffic split (e.g., 95/5). Gradually increase v2 weight while monitoring metrics. Roll back by setting v1 weight to 100 if issues arise.

**Q5. What is the difference between VirtualService and Gateway?**
VirtualService defines routing rules for traffic within the mesh. Gateway defines entry points for external traffic into the mesh. They work together: Gateway handles external ingress, VirtualService routes traffic after it enters.
