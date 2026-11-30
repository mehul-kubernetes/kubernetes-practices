# Circuit Breaking

## 1. What is Circuit Breaking?

Circuit Breaking is a resilience pattern that prevents an application from repeatedly calling a failing service. When a service exceeds error thresholds, the circuit "opens" and subsequent requests fail immediately instead of waiting. This prevents cascading failures and gives the failing service time to recover.

## 2. Why do we need Circuit Breaking?

Without circuit breaking, a failing service gets overwhelmed with requests, consuming resources and causing cascading failures across the system. Circuit breaking isolates the failure, protects the caller, and allows the failing service to recover.

| Without Circuit Breaking | With Circuit Breaking |
|---|---|
| Failing service overwhelmed | Requests stopped early |
| Cascading failures | Failure isolated |
| Resources wasted on waiting | Fast failure response |
| Slow recovery | Service recovers faster |

## 3. YAML Configuration

Istio DestinationRule with circuit breaking:

```yaml
apiVersion: networking.istio.io/v1beta1
kind: DestinationRule
metadata:
  name: backend
spec:
  host: backend
  trafficPolicy:
    connectionPool:
      tcp:
        maxConnections: 100
      http:
        h2UpgradePolicy: DEFAULT
        http1MaxPendingRequests: 50
        http2MaxRequests: 100
        maxRequestsPerConnection: 10
    outlierDetection:
      consecutive5xxErrors: 5
      interval: 10s
      baseEjectionTime: 30s
      maxEjectionPercent: 50
```

## 4. How does it work?

1. Connection pool settings limit concurrent connections and pending requests.
2. When limits are exceeded, additional requests are rejected immediately (HTTP 503).
3. Outlier detection monitors individual endpoints for errors.
4. If an endpoint exceeds the error threshold, it is ejected from the pool.
5. After the ejection time, the endpoint is allowed back for trial.
6. If it still fails, the ejection time increases exponentially.

## 5. What happens when all endpoints are ejected?

If all endpoints in a service are ejected due to errors, there are no healthy endpoints to serve requests. Envoy has a panic threshold (default 50% with maxEjectionPercent). When the percentage of healthy hosts drops below this threshold, Envoy routes to all hosts regardless of ejection status, to avoid complete service failure.

## 6. Difference between circuit breaking settings

| Setting | Purpose | Default |
|---|---|---|
| maxConnections | Maximum TCP connections | 2^32 |
| http1MaxPendingRequests | Queued HTTP/1.1 requests | 2^32 |
| http2MaxRequests | Active HTTP/2 requests | 2^32 |
| consecutive5xxErrors | Errors before ejection | 5 |
| interval | Evaluation interval | 10s |
| baseEjectionTime | Initial ejection duration | 30s |
| maxEjectionPercent | Max endpoints ejected | 10% |

## 7. Important Commands

Apply circuit breaking policy:

```bash
kubectl apply -f destination-rule.yaml
```

Check circuit breaking status:

```bash
istioctl proxy-config cluster <pod-name> --fqdn backend.default.svc.cluster.local -o json
```

Generate load to trigger circuit breaking:

```bash
kubectl exec -it fortio-pod -- fortio load -c 20 -qps 0 -n 100 http://backend:8080/
```

View circuit breaking metrics:

```bash
kubectl exec <pod-name> -c istio-proxy -- curl localhost:15000/stats | grep circuit
```

## 8. Interview Questions

**Q1. What are the three states of a circuit breaker?**
Closed (normal, requests pass through), Open (failure threshold exceeded, requests rejected immediately), and Half-Open (after timeout, limited requests allowed to test recovery).

**Q2. What is the difference between connection pool and outlier detection?**
Connection pool limits concurrent connections and pending requests (protects from overload). Outlier detection monitors error rates and ejects unhealthy endpoints (protects from faulty hosts).

**Q3. What is the panic threshold?**
When the percentage of healthy endpoints drops below the panic threshold (50% default), Envoy ignores outlier detection and routes to all endpoints. This prevents complete service unavailability when too many endpoints are ejected.

**Q4. How does ejection time work?**
The initial ejection lasts baseEjectionTime. If the endpoint fails again after returning, the ejection time increases: baseEjectionTime * number_of_ejections. This exponential backoff prevents repeatedly hammering a failing endpoint.

**Q5. How does circuit breaking differ from rate limiting?**
Circuit breaking protects against downstream service failures by stopping requests when errors are detected. Rate limiting controls the rate of incoming requests to prevent overload regardless of downstream health.
