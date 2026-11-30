# Service Endpoints

## 1. What is Service Endpoints?

An `Endpoints` object in Kubernetes stores the list of actual Pod IP addresses and ports that back a Service.

When a Service has a `selector`, Kubernetes automatically creates and updates an `Endpoints` object with the exact same name as the Service.

## 2. Why do we need Service Endpoints?

A Service provides a single stable virtual IP (`ClusterIP`), while Pods behind it are created, deleted, or marked unready dynamically.

`Endpoints` bridges the gap between the stable Service IP and the ephemeral Pod IPs so `kube-proxy` knows which healthy Pod IPs should receive traffic. You can also create manual `Endpoints` objects (for a Service without a selector) to route traffic to external IPs or legacy services.

## 3. YAML Configuration

### Standard Service with Selector (Automatic Endpoints)

```yaml
apiVersion: v1
kind: Service
metadata:
  name: web-svc
spec:
  selector:
    app: web
  ports:
    - protocol: TCP
      port: 80
      targetPort: 8080
```

### Service without Selector + Manual Endpoints

```yaml
apiVersion: v1
kind: Service
metadata:
  name: external-db
spec:
  ports:
    - protocol: TCP
      port: 5432
      targetPort: 5432
---
apiVersion: v1
kind: Endpoints
metadata:
  name: external-db
spec:
  subsets:
    - addresses:
        - ip: 192.168.10.50
      ports:
        - port: 5432
```

## 4. How does it work?

1. A Service is created with a label selector (e.g., `app: web`).
2. The Endpoints controller in `kube-controller-manager` watches Pods matching `app: web`.
3. Only Pods that are `Running` and pass their `readinessProbe` are placed in `subsets[].addresses` (ready addresses).
4. Pods that fail readiness are placed in `subsets[].notReadyAddresses` and do not receive Service traffic.
5. `kube-proxy` watches the `Endpoints` (or `EndpointSlices`) and updates iptables or IPVS rules on every node to forward traffic to ready Pod IPs.

## 5. What happens if a Service selector does not match any Pod labels?

Suppose a Service has `selector: app=web`, but the Pods are labeled `app=webapp`.

- The Service is still created without error.
- The corresponding `Endpoints` object exists, but its `ENDPOINTS` list is `<none>` (empty).
- Requests to the Service ClusterIP fail with connection refused or timeout because no backend Pod IPs exist in `Endpoints`.

**Important:** Checking `kubectl get endpoints <service-name>` is one of the fastest ways to debug a Service that is not routing traffic during the CKA exam.

## 6. Difference between Service, Endpoints and EndpointSlices

| Feature | Service | Endpoints | EndpointSlices |
|---|---|---|---|
| Purpose | Stable virtual IP and DNS entry | Single object listing all backend IPs/ports | Scalable, chunked list of backend IPs/ports |
| Scalability | N/A (single VIP) | Bottleneck at large scale (single large object) | Designed for large clusters (default max 100 endpoints per slice) |
| Manual external IP routing | Via selectorless Service | Supported via matching name | Supported (auto-mirrored or manual) |
| API Group | `v1` | `v1` | `discovery.k8s.io/v1` |

## 7. Important Commands

List all Endpoints in the current namespace:

```bash
kubectl get endpoints
```

Short command for Endpoints:

```bash
kubectl get ep
```

Describe a specific Endpoints object:

```bash
kubectl describe endpoints web-svc
```

Inspect Endpoints YAML output:

```bash
kubectl get endpoints web-svc -o yaml
```

Check both Services and Endpoints together:

```bash
kubectl get svc,ep
```

## 8. Interview Questions

**Q1. How does Kubernetes link a Service to a manual Endpoints object?**

By giving the `Endpoints` object the exact same `metadata.name` and namespace as the Service (which must have no `spec.selector`).

**Q2. What does `<none>` in `kubectl get endpoints` indicate?**

No ready Pods match the Service's label selector (either labels do not match, Pods do not exist, or Pods are failing their readiness probe).

**Q3. Do Pods that fail their readinessProbe appear in Endpoints?**

They are moved from `addresses` to `notReadyAddresses` in the `Endpoints` object, so `kube-proxy` stops sending them traffic.

**Q4. Which Kubernetes component maintains automatic Endpoints objects?**

The Endpoints controller inside `kube-controller-manager`.

**Q5. Why might you create a Service without a selector and a manual Endpoints object?**

To route traffic via a stable in-cluster Kubernetes Service name to an external IP address (such as an external database or another cluster) without running Pods for it.
