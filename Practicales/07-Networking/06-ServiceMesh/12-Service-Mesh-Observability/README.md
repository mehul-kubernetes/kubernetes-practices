# Service Mesh Observability

## 1. What is Service Mesh Observability?

Service Mesh Observability refers to the ability to understand the internal state of a distributed system by collecting and analyzing metrics, distributed traces, and access logs from sidecar proxies. It provides visibility into service health, performance, and dependencies without modifying application code.

## 2. Why do we need Service Mesh Observability?

In a microservices architecture with hundreds of services, understanding request flows, identifying bottlenecks, and debugging failures is extremely difficult without proper observability. The service mesh provides this automatically through its sidecar proxies.

| Pillar | What It Shows |
|---|---|
| Metrics | Request rate, error rate, latency (RED) |
| Traces | End-to-end request flow across services |
| Logs | Individual request details |
| Service graph | Service dependencies and traffic flow |

## 3. YAML Configuration

Enable observability in Istio:

```yaml
apiVersion: install.istio.io/v1alpha1
kind: IstioOperator
spec:
  meshConfig:
    accessLogFile: /dev/stdout
    accessLogFormat: |
      [%START_TIME%] "%REQ(:METHOD)% %REQ(X-ENVOY-ORIGINAL-PATH?:PATH)%"
      %RESPONSE_CODE% %RESPONSE_FLAGS% %BYTES_RECEIVED% %BYTES_SENT%
      %DURATION% %RESP(X-ENVOY-UPSTREAM-SERVICE-TIME)%
    enableTracing: true
    defaultConfig:
      tracing:
        sampling: 100
```

## 4. How does it work?

1. Sidecar proxies automatically collect metrics for every request (latency, status code, size).
2. Proxies generate trace spans and propagate trace context headers across services.
3. Access logs record details of each request passing through the proxy.
4. Metrics are exposed in Prometheus format on port 15090.
5. Traces are sent to a collector (Jaeger, Zipkin).
6. Tools like Kiali or Hubble visualize service graphs and traffic flow.

## 5. What happens if the observability backend is down?

If Prometheus, Jaeger, or Grafana are down, the service mesh continues to function normally. Metrics are lost (not scraped), new traces are dropped, but application traffic is unaffected. Sidecar proxies do not block on telemetry delivery. Historical data already collected remains available when backends recover.

## 6. Difference between observability tools

| Tool | Type | Purpose | Mesh |
|---|---|---|---|
| Prometheus | Metrics | Time-series metrics storage | Any |
| Grafana | Visualization | Metrics dashboards | Any |
| Jaeger | Tracing | Distributed trace analysis | Istio |
| Kiali | Service graph | Mesh topology and health | Istio |
| Hubble | Flow visibility | Network flow observation | Cilium |
| Zipkin | Tracing | Distributed tracing | Any |

## 7. Important Commands

Install Kiali for Istio:

```bash
kubectl apply -f https://raw.githubusercontent.com/istio/istio/release-1.20/samples/addons/kiali.yaml
```

Access Kiali dashboard:

```bash
istioctl dashboard kiali
```

Install Prometheus and Grafana:

```bash
kubectl apply -f https://raw.githubusercontent.com/istio/istio/release-1.20/samples/addons/prometheus.yaml
kubectl apply -f https://raw.githubusercontent.com/istio/istio/release-1.20/samples/addons/grafana.yaml
```

View proxy metrics:

```bash
kubectl exec <pod-name> -c istio-proxy -- curl localhost:15090/stats/prometheus
```

Access Jaeger for tracing:

```bash
istioctl dashboard jaeger
```

## 8. Interview Questions

**Q1. What are the three pillars of observability?**
Metrics (quantitative measurements over time), Traces (end-to-end request paths across services), and Logs (discrete event records). Together they provide complete visibility into distributed systems.

**Q2. What are RED metrics?**
RED stands for Rate (requests per second), Errors (number of failed requests), and Duration (latency distribution). These are the golden signals for monitoring microservices.

**Q3. How does distributed tracing work in a service mesh?**
The first proxy generates a trace ID and span. Each subsequent proxy creates its own span linked to the parent. Trace context is propagated via HTTP headers (like x-b3-traceid). The trace collector assembles spans into a complete request timeline.

**Q4. What is Kiali?**
Kiali is an observability console for Istio. It provides a service graph showing real-time traffic flow, health status, and configuration validation. It helps visualize mesh topology and identify issues.

**Q5. Does observability add latency?**
Minimal. Metrics collection is local to each proxy. Trace sampling reduces overhead (not every request is traced). Access logging has minimal impact. The observability overhead is typically less than 1% of total latency.
