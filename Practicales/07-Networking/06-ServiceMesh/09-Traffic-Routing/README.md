# Traffic Routing

## 1. What is Traffic Routing?

Traffic Routing in a service mesh is the mechanism that determines how requests are directed to specific service versions or endpoints based on criteria like HTTP headers, URL paths, source identity, or percentage weights. It enables advanced deployment patterns beyond simple load balancing.

## 2. Why do we need Traffic Routing?

Basic Kubernetes Services route traffic equally to all Pods. Traffic routing allows directing specific users to new versions, routing by geography, testing new features with select audiences, and implementing sophisticated deployment strategies.

| Routing Type | Use Case |
|---|---|
| Header-based | Route beta users to v2 |
| Path-based | Route /api/v2 to new service |
| Weight-based | Canary deployments |
| Source-based | Route by calling service |

## 3. YAML Configuration

```yaml
apiVersion: networking.istio.io/v1beta1
kind: VirtualService
metadata:
  name: reviews
spec:
  hosts:
    - reviews
  http:
    - match:
        - headers:
            end-user:
              exact: "test-user"
      route:
        - destination:
            host: reviews
            subset: v3
    - match:
        - uri:
            prefix: /api/v2
      route:
        - destination:
            host: reviews
            subset: v2
    - route:
        - destination:
            host: reviews
            subset: v1

---
apiVersion: networking.istio.io/v1beta1
kind: DestinationRule
metadata:
  name: reviews
spec:
  host: reviews
  subsets:
    - name: v1
      labels:
        version: v1
    - name: v2
      labels:
        version: v2
    - name: v3
      labels:
        version: v3
```

## 4. How does it work?

1. VirtualService defines match conditions and destination routes.
2. DestinationRule defines subsets based on Pod labels (versions).
3. The control plane distributes routing config to sidecar proxies.
4. When a request arrives, the proxy evaluates match rules top to bottom.
5. The first matching rule determines the destination.
6. If no rule matches, the last route (default) is used.

## 5. What happens if a routing rule references a non-existent subset?

If a VirtualService routes to a subset that does not exist in the DestinationRule, or if no Pods match the subset labels, requests to that destination will fail with a 503 error. Istio analysis (istioctl analyze) can detect this configuration error.

## 6. Difference between routing match types

| Match Type | Field | Example | Use Case |
|---|---|---|---|
| Exact | exact: "value" | Header equals "v2" | Specific matches |
| Prefix | prefix: "/api" | URI starts with /api | Path routing |
| Regex | regex: ".*test.*" | Pattern matching | Complex patterns |
| Headers | headers: {...} | Custom header values | User segmentation |
| URI | uri: {...} | URL path matching | API versioning |

## 7. Important Commands

Apply routing rules:

```bash
kubectl apply -f virtual-service.yaml
kubectl apply -f destination-rule.yaml
```

View current routes:

```bash
kubectl get virtualservice reviews -o yaml
```

Test header-based routing:

```bash
curl -H "end-user: test-user" http://reviews:8080/
```

Validate routing configuration:

```bash
istioctl analyze
```

## 8. Interview Questions

**Q1. What is the order of route evaluation in a VirtualService?**
Routes are evaluated top to bottom. The first matching rule is applied. If no rule matches, the last route (without a match condition) acts as the default. This is why the default route should always be last.

**Q2. What is a DestinationRule subset?**
A subset defines a group of Pods within a Service, identified by labels. For example, Pods with label version: v2 form the v2 subset. VirtualService routes traffic to these subsets.

**Q3. Can you route traffic based on the source service?**
Yes. Using sourceLabels in the match condition, you can route differently based on which service is making the request. This enables service-to-service routing customization.

**Q4. What happens if no default route is defined?**
If no match condition is satisfied and there is no default route, the request returns a 404 error. Best practice is to always include a default route at the bottom of the VirtualService.

**Q5. How do you do blue-green deployment with traffic routing?**
Create subsets for blue and green versions. Route 100% traffic to blue. When green is ready, update the VirtualService to route 100% to green. If issues arise, switch back to blue instantly.
