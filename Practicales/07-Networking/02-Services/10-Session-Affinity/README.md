# Session Affinity

## 1. What is Session Affinity?

Session Affinity (also called sticky sessions) in a Kubernetes Service ensures that requests from a particular client IP address are consistently routed to the same backend Pod.

By default, Kubernetes Services use `sessionAffinity: None`, distributing requests across ready backend Pods randomly or round-robin. Setting `sessionAffinity: ClientIP` enables IP-based stickiness.

## 2. Why do we need Session Affinity?

Some applications store session state, temporary caches, or active connection context in local Pod memory rather than an external shared store like Redis.

If consecutive requests from the same user hit different Pods, the user can get logged out or lose session state. Session Affinity keeps a client pinned to the same Pod for a configurable timeout period.

## 3. YAML Configuration

```yaml
apiVersion: v1
kind: Service
metadata:
  name: sticky-web-svc
spec:
  selector:
    app: web
  ports:
    - protocol: TCP
      port: 80
      targetPort: 8080
  sessionAffinity: ClientIP
  sessionAffinityConfig:
    clientIP:
      timeoutSeconds: 10800
```

## 4. How does it work?

1. A Service is configured with `sessionAffinity: ClientIP`.
2. `kube-proxy` programs iptables (using `--recent`) or IPVS persistence rules on each node.
3. When a client IP sends its first request to the Service VIP, `kube-proxy` picks a healthy backend Pod and records the client IP mapping.
4. Subsequent requests from that same client IP within `timeoutSeconds` (default `10800` seconds, or 3 hours; valid range `1` to `86400`) are forwarded to the same backend Pod.
5. Each new request from that client resets the inactivity timer.

## 5. What happens if the pinned Pod is deleted or fails readiness?

Suppose a client is pinned to Pod `web-1`, and `web-1` crashes or fails its readiness probe.

- `web-1` is removed from the active Service endpoints.
- `kube-proxy` removes `web-1` from the forwarding rules.
- The next request from the client is routed to another healthy Pod (e.g., `web-2`), and the client is then pinned to `web-2`.

**Important:** Kubernetes Service `sessionAffinity` only supports `ClientIP` (Layer 4). If multiple users sit behind the same NAT/proxy or Ingress controller without preserving client IP, all of them share one source IP and hit the same Pod.

## 6. Difference between None and ClientIP Session Affinity

| Feature | `sessionAffinity: None` | `sessionAffinity: ClientIP` |
|---|---|---|
| Traffic distribution | Random / balanced across all ready Pods | Pinned per source client IP |
| Configuration field | Default when omitted | `sessionAffinity: ClientIP` |
| Timeout setting | N/A | `sessionAffinityConfig.clientIP.timeoutSeconds` (default 10800s) |
| Load balancing fairness | High | Can cause uneven load if clients share a NAT IP |
| Best use case | Stateless microservices | Apps needing short-term IP stickiness |

## 7. Important Commands

Create a Service with Session Affinity imperatively and inspect YAML:

```bash
kubectl create service clusterip sticky-svc --tcp=80:8080 --dry-run=client -o yaml
```

Patch an existing Service to enable ClientIP session affinity:

```bash
kubectl patch service web-svc -p '{"spec":{"sessionAffinity":"ClientIP"}}'
```

Verify sessionAffinity settings on a Service:

```bash
kubectl get svc sticky-web-svc -o jsonpath='{.spec.sessionAffinity}{"\n"}'
```

Describe the Service to check Session Affinity and Timeout:

```bash
kubectl describe svc sticky-web-svc
```

Test connectivity repeatedly from a test Pod to verify sticky routing:

```bash
kubectl run curl-test --image=curlimages/curl --rm -it --restart=Never -- sh -c 'for i in 1 2 3 4 5; do curl -s http://sticky-web-svc; echo ""; done'
```

## 8. Interview Questions

**Q1. What values are supported for `spec.sessionAffinity` in a Kubernetes Service?**

Only `None` (default) and `ClientIP`.

**Q2. What is the default timeout for `sessionAffinity: ClientIP`?**

`10800` seconds (3 hours), configurable via `spec.sessionAffinityConfig.clientIP.timeoutSeconds` between `1` and `86400` seconds.

**Q3. Does Kubernetes Service `sessionAffinity` support HTTP cookie-based stickiness?**

No. Kubernetes Services operate at Layer 4 (TCP/UDP) and only support `ClientIP`. Cookie-based affinity must be handled at Layer 7 by an Ingress Controller or Gateway.

**Q4. What happens when a client behind an HTTP proxy connects to a Service with `ClientIP` affinity?**

All requests appear to come from the proxy's IP address, so `kube-proxy` routes all users behind that proxy to the same single backend Pod.

**Q5. What happens if `externalTrafficPolicy: Cluster` is used with NodePort/LoadBalancer and `sessionAffinity: ClientIP`?**

Source NAT (SNAT) may mask the original client IP when traffic hops across nodes, causing `sessionAffinity` to see the node IP instead of the real client IP unless `externalTrafficPolicy: Local` is set.
