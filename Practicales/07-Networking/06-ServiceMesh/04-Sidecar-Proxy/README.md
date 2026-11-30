# Sidecar Proxy

## 1. What is a Sidecar Proxy?

A Sidecar Proxy is a secondary container that runs alongside the main application container in a Pod. In a service mesh, it intercepts all inbound and outbound network traffic, applying policies for routing, security (mTLS), retries, and observability without modifying the application code.

## 2. Why do we need a Sidecar Proxy?

Sidecar proxies decouple network concerns from application logic. Instead of implementing TLS, retries, circuit breaking, and metrics in every service, the sidecar handles all of these transparently. This provides consistent behavior across all services regardless of programming language.

| Concern | Without Sidecar | With Sidecar |
|---|---|---|
| TLS | Each app implements | Automatic mTLS |
| Retries | Custom per service | Configured centrally |
| Metrics | Instrumentation needed | Automatic collection |
| Tracing | Library per language | Transparent |

## 3. YAML Configuration

Manual sidecar injection example:

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: app-with-sidecar
spec:
  containers:
    - name: app
      image: myapp:v1
      ports:
        - containerPort: 8080
    - name: envoy-sidecar
      image: envoyproxy/envoy:v1.28
      ports:
        - containerPort: 15001
      volumeMounts:
        - name: envoy-config
          mountPath: /etc/envoy
  volumes:
    - name: envoy-config
      configMap:
        name: envoy-config
```

## 4. How does it work?

1. The sidecar container is injected into the Pod (automatically via webhook or manually).
2. iptables rules redirect all Pod traffic through the sidecar proxy.
3. Inbound traffic hits the sidecar first, which applies policies before forwarding to the app.
4. Outbound traffic from the app goes through the sidecar, which applies routing and mTLS.
5. The sidecar reports metrics and traces to the mesh control plane.

## 5. What happens if the sidecar proxy crashes?

If the sidecar proxy crashes, all network traffic to and from the application container is disrupted because iptables rules redirect traffic through the sidecar. Kubernetes automatically restarts the sidecar container. During the restart window, the application experiences network unavailability.

## 6. Difference between sidecar proxy implementations

| Feature | Envoy (Istio) | linkerd2-proxy (Linkerd) | No Sidecar (Cilium) |
|---|---|---|---|
| Language | C++ | Rust | eBPF (kernel) |
| Memory usage | ~40-60 MB | ~10 MB | 0 (per-Pod) |
| Latency | 2-5 ms | <1 ms | Minimal |
| L7 features | Extensive | Core | Growing |
| Configuration | xDS API | Control plane | CRDs |

## 7. Important Commands

Check sidecar status in a Pod:

```bash
kubectl get pod <pod-name> -o jsonpath='{.spec.containers[*].name}'
```

View sidecar logs:

```bash
kubectl logs <pod-name> -c istio-proxy
```

Check sidecar injection webhook:

```bash
kubectl get mutatingwebhookconfigurations
```

Verify iptables rules in the Pod:

```bash
kubectl exec <pod-name> -c istio-proxy -- iptables -t nat -L
```

## 8. Interview Questions

**Q1. How does traffic get redirected to the sidecar proxy?**
An init container sets up iptables rules that redirect all inbound and outbound traffic through the sidecar proxy. This happens before the application starts, ensuring all traffic is intercepted.

**Q2. How is sidecar injection done automatically?**
Through a Kubernetes Mutating Admission Webhook. When a Pod is created in a namespace with the injection label, the webhook modifies the Pod spec to add the sidecar container and init container.

**Q3. What is the sidecar resource overhead?**
Each sidecar consumes CPU and memory. Envoy (Istio) uses approximately 40-60 MB memory and some CPU. linkerd2-proxy uses about 10 MB. This overhead is multiplied by the number of Pods in the mesh.

**Q4. Can you exclude certain traffic from the sidecar?**
Yes. Istio provides annotations like traffic.sidecar.istio.io/excludeOutboundPorts and traffic.sidecar.istio.io/excludeInboundPorts to bypass the sidecar for specific ports.

**Q5. What is the sidecarless or ambient mesh approach?**
Istio Ambient Mesh removes the sidecar and uses a per-node ztunnel for L4 (mTLS, telemetry) and optional waypoint proxies for L7 features. This reduces resource overhead and simplifies operations.
