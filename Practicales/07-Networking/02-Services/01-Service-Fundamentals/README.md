# Service Fundamentals

## 1. What are Service Fundamentals?

Service fundamentals cover the core building blocks that make Kubernetes Services work: labels and selectors, port mappings (`port`, `targetPort`, `nodePort`), `Endpoints` / `EndpointSlices`, `kube-proxy`, and CoreDNS service discovery.

Understanding these internals is essential for creating, exposing, and troubleshooting applications in the CKA exam.

## 2. Why do we need to understand Service Fundamentals?

Most Kubernetes networking failures happen at the Service boundary—such as mismatched labels, wrong `targetPort`, unready Pods, or DNS lookup issues.

Knowing Service fundamentals lets you:
- Route traffic accurately between multi-tier applications (frontend -> backend -> database).
- Expose multi-port Services cleanly with named ports.
- Diagnose why a Service returns connection refused or empty endpoints within seconds.

## 3. YAML Configuration

A Pod and matching Service using a named `targetPort` and session affinity:

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: api-pod
  labels:
    app: api
    tier: backend
spec:
  containers:
    - name: api
      image: nginx:alpine
      ports:
        - name: web-port
          containerPort: 80
---
apiVersion: v1
kind: Service
metadata:
  name: api-svc
spec:
  selector:
    app: api
    tier: backend
  sessionAffinity: ClientIP
  ports:
    - name: http
      protocol: TCP
      port: 8080
      targetPort: web-port
```

## 4. How does it work?

1. **Label Matching**: The Service looks for Pods having all labels defined in `spec.selector` (`app: api` and `tier: backend`).
2. **Endpoint Population**: The control plane creates an `Endpoints` and `EndpointSlice` object containing the IP addresses of all matching Pods that are `Ready`.
3. **DNS Registration**: CoreDNS creates an A/AAAA record for `api-svc.<namespace>.svc.cluster.local` pointing to the Service's `ClusterIP`.
4. **Traffic Forwarding**: `kube-proxy` intercepts connections destined for `<ClusterIP>:8080` via `iptables` or `IPVS` and forwards them to `<PodIP>:80` (resolved from `web-port`).
5. **Session Affinity**: With `sessionAffinity: ClientIP`, traffic from the same client IP is routed to the same backend Pod when possible (default is `None`, which distributes randomly/round-robin).

## 5. What happens if `targetPort` or `selector` is misconfigured?

Suppose `spec.selector` has a typo (`app: apii`) or `targetPort` points to `8081` while the container listens on `80`.

- **Selector typo**: `kubectl get endpoints api-svc` shows `<none>`. Traffic to the Service fails immediately because no backend Pods are selected.
- **Wrong `targetPort`**: `kubectl get endpoints api-svc` shows the Pod IP with port `8081`, but connections fail with `Connection refused` because nothing is listening on port `8081` inside the container.
- **Failing readinessProbe**: Even with correct labels and ports, Pods failing their `readinessProbe` are removed from Endpoints until they become ready.

## 6. Difference between Endpoints, EndpointSlices, and kube-proxy Modes

| Concept / Mode | Role / Behavior | Key Characteristic |
|---|---|---|
| `Endpoints` | Legacy object storing Pod IP:Port pairs for a Service | Single object per Service; scales poorly for huge Services |
| `EndpointSlice` | Modern scalable replacement for Endpoints | Splits endpoints into slices (default max 100 per slice) |
| `kube-proxy` (`iptables`) | Uses Linux netfilter `iptables` rules | O(n) rule evaluation; default in many clusters |
| `kube-proxy` (`ipvs`) | Uses Linux kernel IPVS hash tables | O(1) lookup; better performance at large scale |

## 7. Important Commands

Verify Service selector and Pod labels match:

```bash
kubectl get svc api-svc -o wide
kubectl get pods --show-labels
```

Check Endpoints and EndpointSlices:

```bash
kubectl get ep api-svc
kubectl get endpointslices -l kubernetes.io/service-name=api-svc
```

Test Service DNS and connectivity from a temporary Pod:

```bash
kubectl run tmp-test --image=busybox:1.36 --rm -it --restart=Never -- nslookup api-svc
kubectl run tmp-test --image=curlimages/curl --rm -it --restart=Never -- curl -s http://api-svc:8080
```

Check `kube-proxy` pods and mode:

```bash
kubectl get pods -n kube-system -l k8s-app=kube-proxy
kubectl logs -n kube-system -l k8s-app=kube-proxy | head -n 30
```

## 8. Interview Questions

**Q1. What happens when a Pod fails its `readinessProbe` while attached to a Service?**

The Pod's IP is removed from the Service's `Endpoints` and `EndpointSlices` so `kube-proxy` stops sending new traffic to it until it becomes `Ready` again.

**Q2. Can a Service expose multiple ports?**

Yes. You can define multiple entries under `spec.ports`, and when doing so, each port entry must have a unique `name`.

**Q3. How do you reach a Service located in a different namespace?**

Using its cross-namespace DNS name: `<service-name>.<namespace>` or the FQDN `<service-name>.<namespace>.svc.cluster.local`.

**Q4. Why were EndpointSlices introduced alongside Endpoints?**

Large Services with thousands of Pods caused huge single `Endpoints` objects to be synced on every Pod change. `EndpointSlices` split them into smaller chunks (up to 100 endpoints each) for better scalability.

**Q5. What is a named `targetPort` in a Service?**

Instead of hardcoding a port number, `targetPort` can reference a container port's `name` defined in the Pod spec, allowing different Pods to expose different port numbers under the same logical name.
