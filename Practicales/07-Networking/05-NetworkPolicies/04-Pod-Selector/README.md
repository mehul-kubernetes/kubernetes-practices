# Pod Selector in NetworkPolicy

## 1. What is `podSelector`?

`podSelector` is a label selector field inside a `NetworkPolicy` that identifies which Pods are targeted by the policy or which Pods are allowed as traffic peers.

It appears in two places within a `NetworkPolicy`:
- `spec.podSelector`: Selects the target Pods in the policy's namespace to which the policy applies.
- `spec.ingress[].from[].podSelector` or `spec.egress[].to[].podSelector`: Selects source or destination Pods allowed to communicate with the target Pods.

`podSelector` uses standard Kubernetes label selectors (`matchLabels` and `matchExpressions`).

## 2. Why do we need `podSelector`?

Kubernetes Pods are ephemeral and receive dynamic IP addresses whenever they are rescheduled. Writing firewall rules using Pod IPs would break every time a Pod restarts.

Using `podSelector` allows policies to follow Pods dynamically by their labels:
- Select all Pods of a microservice (`app: orders`) regardless of replica count or IP changes.
- Target Pods with multiple matching labels (`tier: backend`, `env: prod`).
- Apply namespace-wide rules using an empty selector (`podSelector: {}`).

## 3. YAML Configuration

```yaml
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: cache-allow-api
  namespace: production
spec:
  podSelector:
    matchLabels:
      app: redis
      tier: cache
  policyTypes:
    - Ingress
  ingress:
    - from:
        - podSelector:
            matchExpressions:
              - key: app
                operator: In
                values:
                  - order-service
                  - cart-service
      ports:
        - protocol: TCP
          port: 6379
```

## 4. How does it work?

1. `spec.podSelector` matches every Pod in the `production` namespace that has both labels `app: redis` and `tier: cache`.
2. Inside `ingress.from`, the peer `podSelector` uses `matchExpressions` to match Pods in the `production` namespace whose `app` label is either `order-service` or `cart-service`.
3. Whenever a new replica of `order-service` or `redis` is created with those labels, the CNI plugin automatically updates the rules with the new Pod IP.
4. Pods without matching labels are excluded from the rule.

## 5. What happens if `podSelector` is empty (`{}`)?

Suppose a `NetworkPolicy` sets `spec.podSelector: {}` or uses `podSelector: {}` inside an `ingress.from` rule.

- In `spec.podSelector: {}`: It matches **all Pods** in the policy's namespace. This is commonly used for default-deny or namespace-wide baseline policies.
- In `from[].podSelector: {}` (without `namespaceSelector`): It allows traffic from **all Pods in the same namespace** as the NetworkPolicy.
- In `to[].podSelector: {}` (without `namespaceSelector`): It allows traffic to **all Pods in the same namespace**.

**Important:** A `podSelector` inside `from` or `to` without a `namespaceSelector` only matches Pods in the same namespace as the `NetworkPolicy` itself.

## 6. Difference between `matchLabels`, `matchExpressions`, and `{}`

| Selector Syntax | Behavior | Example Use Case |
|---|---|---|
| `matchLabels` | Exact key-value equality (all pairs must match) | `app: redis` and `tier: cache` |
| `matchExpressions` | Set-based matching (`In`, `NotIn`, `Exists`, `DoesNotExist`) | `app` in `[order-service, cart-service]` |
| `{}` (empty selector) | Matches all Pods in the namespace | Default-deny or allow-all within a namespace |

## 7. Important Commands

Check labels on Pods in a namespace:

```bash
kubectl get pods -n production --show-labels
```

Find Pods matching a specific label selector:

```bash
kubectl get pods -n production -l app=redis,tier=cache
```

Apply the NetworkPolicy:

```bash
kubectl apply -f cache-allow-api.yaml
```

Inspect which Pods and selectors the policy targets:

```bash
kubectl describe networkpolicy cache-allow-api -n production
```

Add or update a Pod label to test policy matching:

```bash
kubectl label pod test-client -n production app=order-service
```

## 8. Interview Questions

**Q1. Can `spec.podSelector` select Pods across multiple namespaces?**

No. `spec.podSelector` only selects Pods within the same namespace where the `NetworkPolicy` is deployed.

**Q2. What does `spec.podSelector: {}` mean?**

It selects every Pod in the namespace of the `NetworkPolicy`.

**Q3. What happens if a `podSelector` has both `matchLabels` and `matchExpressions`?**

All requirements from both `matchLabels` and `matchExpressions` are combined with a logical AND; a Pod must satisfy all of them to be selected.

**Q4. Can a `NetworkPolicy` omit `spec.podSelector` completely?**

No. `spec.podSelector` is a required field in `NetworkPolicySpec`, though it can be set to `{}` to select all Pods in the namespace.

**Q5. How do you allow traffic from Pods in a different namespace using `podSelector`?**

You must combine `podSelector` with `namespaceSelector` in the same `from` or `to` entry.
