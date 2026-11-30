# Retries and Timeouts

## 1. What are Retries and Timeouts?

Retries automatically resend failed requests to improve reliability. Timeouts set maximum wait times for responses to prevent requests from hanging indefinitely. In a service mesh, these are configured at the proxy level without changing application code.

## 2. Why do we need Retries and Timeouts?

Transient failures (network glitches, temporary Pod unavailability) are common in distributed systems. Retries recover from these automatically. Timeouts prevent slow services from causing cascading failures by consuming connection pools and blocking callers.

| Without | With |
|---|---|
| Transient failures reach users | Auto-recovered transparently |
| Slow services block callers | Fail fast with timeout |
| Application must implement | Mesh handles transparently |
| Inconsistent across services | Uniform policies |

## 3. YAML Configuration

```yaml
apiVersion: networking.istio.io/v1beta1
kind: VirtualService
metadata:
  name: backend
spec:
  hosts:
    - backend
  http:
    - route:
        - destination:
            host: backend
      timeout: 5s
      retries:
        attempts: 3
        perTryTimeout: 2s
        retryOn: 5xx,connect-failure,refused-stream,reset
```

## 4. How does it work?

1. The VirtualService configures timeout and retry policies for a destination.
2. When a request is sent, the sidecar proxy starts a timeout timer.
3. If the response is not received within the timeout, the request is aborted.
4. If the response is a retryable error (5xx, connection failure), the proxy retries.
5. Each retry has its own perTryTimeout.
6. The total time is bounded by the overall timeout.

## 5. What happens if retries cause a retry storm?

If many clients retry simultaneously to an already overloaded service, it can amplify the load and worsen the problem. This is called a retry storm. Mitigate with retry budgets (limiting retry percentage), exponential backoff, circuit breaking, and limiting max retry attempts.

## 6. Difference between timeout configurations

| Setting | Purpose | Default |
|---|---|---|
| timeout | Overall request timeout | 15s (Istio) |
| perTryTimeout | Timeout per individual attempt | Same as timeout |
| attempts | Maximum number of retries | 2 |
| retryOn | Conditions that trigger retry | connect-failure |
| retryBudget | Percentage of requests allowed to retry | No limit |

## 7. Important Commands

Apply retry and timeout policy:

```bash
kubectl apply -f virtual-service.yaml
```

Verify retry configuration:

```bash
kubectl get virtualservice backend -o yaml
```

Check retry metrics:

```bash
istioctl proxy-config routes <pod-name> --name backend
```

Test timeout behavior:

```bash
kubectl exec -it test-pod -- curl -v --max-time 6 http://backend:8080/slow
```

## 8. Interview Questions

**Q1. What is the difference between timeout and perTryTimeout?**
timeout is the overall maximum time for the entire request including all retries. perTryTimeout is the maximum time for each individual attempt. The total time cannot exceed the overall timeout.

**Q2. What conditions trigger a retry by default?**
By default, Istio retries on connect-failure and refused-stream. You can configure retryOn to include 5xx, gateway-error, reset, retriable-status-codes, and others.

**Q3. How do you prevent retry storms?**
Use retry budgets to limit the percentage of requests that can be retried, limit the number of attempts, add jitter and exponential backoff, and use circuit breaking to stop requests when a service is overwhelmed.

**Q4. Should all requests be retried?**
No. Only idempotent requests (GET, DELETE, PUT) should be retried. Non-idempotent requests (POST) may cause duplicate operations if retried. Configure retry policies per route based on the operation type.

**Q5. How do timeouts prevent cascading failures?**
Without timeouts, slow services cause callers to hold open connections, exhausting their connection pools and thread pools. This cascades upstream. Timeouts free resources quickly, allowing callers to fail fast and maintain responsiveness.
