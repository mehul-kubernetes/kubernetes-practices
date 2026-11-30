# Namespace Selector in NetworkPolicy

## 1. What is `namespaceSelector`?

`namespaceSelector` is a label selector used inside `ingress.from` or `egress.to` rules of a `NetworkPolicy` to allow traffic from or to Pods located in specific namespaces.

Because `NetworkPolicy` is a namespaced resource, `podSelector` alone only matches Pods in the same namespace. `namespaceSelector` enables controlled cross-namespace communication based on namespace labels.

In Kubernetes 1.21+, every namespace automatically gets the immutable label:
- `kubernetes.io/metadata.name: <namespace-name>`

## 2. Why do we need `namespaceSelector`?

Large clusters isolate teams, environments, and shared infrastructure into separate namespaces (such as `frontend`, `backend`, `monitoring`, and `ingress-nginx`).

| Scenario | Without `namespaceSelector` | With `namespaceSelector` |
|---|---|---|
| Same-namespace Pods | Matched by `podSelector` | Matched by `podSelector` |
| Cross-namespace Monitoring (Prometheus) | Cannot target `monitoring` namespace specifically | Allows scraping only from `monitoring` namespace |
| Environment Isolation (`dev` vs `prod`) | Hard to separate across namespaces | Blocks `dev` Pods from reaching `prod` Pods |

## 3. YAML Configuration

```yaml
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: allow-monitoring-and-frontend
  namespace: backend
spec:
  podSelector:
    matchLabels:
      app: orders-api
  policyTypes:
    - Ingress
  ingress:
    - from:
        - namespaceSelector:
            matchLabels:
              kubernetes.io/metadata.name: monitoring
          podSelector:
            matchLabels:
              app: prometheus
        - namespaceSelector:
            matchLabels:
              env: frontend
      ports:
        - protocol: TCP
          port: 8080
```

## 4. How does it work?

1. The policy applies to Pods labeled `app: orders-api` in the `backend` namespace.
2. In the `ingress.from` array, the first item combines `namespaceSelector` and `podSelector` under a single list entry (`-`):
   - It allows traffic only from Pods labeled `app: prometheus` inside the `monitoring` namespace.
3. The second list entry (`-`) specifies only `namespaceSelector: {matchLabels: {env: frontend}}`:
   - It allows traffic from **all Pods** in any namespace labeled `env: frontend`.
4. Only TCP port `8080` is permitted for both rules.

## 5. What happens if `namespaceSelector` and `podSelector` are written as separate list items?

Compare these two YAML structures:

**Combined (Single `-` entry = Logical AND):**
```yaml
from:
  - namespaceSelector:
      matchLabels:
        project: myproject
    podSelector:
      matchLabels:
        role: frontend
```
Allows traffic only from Pods labeled `role: frontend` inside namespaces labeled `project: myproject`.

**Separate (`-` on each selector = Logical OR):**
```yaml
from:
  - namespaceSelector:
      matchLabels:
        project: myproject
  - podSelector:
      matchLabels:
        role: frontend
```
Allows traffic from **all Pods** in namespaces labeled `project: myproject`, OR from Pods labeled `role: frontend` in the policy's own namespace.

**Important:** A single hyphen difference completely changes the security posture from AND to OR. Always verify list indentation in `from` and `to` rules.

## 6. Difference between `namespaceSelector` alone, `podSelector` alone, and combined

| Selector Configuration | Scope | Meaning |
|---|---|---|
| `podSelector` only | Policy's own namespace | Matching Pods in the same namespace |
| `namespaceSelector` only | Matching namespaces | All Pods in any namespace matching the label |
| `namespaceSelector: {}` | All namespaces | All Pods across every namespace in the cluster |
| `namespaceSelector` + `podSelector` (same item) | Matching namespaces | Matching Pods inside matching namespaces |

## 7. Important Commands

View labels on all namespaces:

```bash
kubectl get namespaces --show-labels
```

Label a namespace for policy matching:

```bash
kubectl label namespace frontend env=frontend
```

Apply the NetworkPolicy:

```bash
kubectl apply -f allow-monitoring-and-frontend.yaml
```

Describe the NetworkPolicy:

```bash
kubectl describe networkpolicy allow-monitoring-and-frontend -n backend
```

Test connectivity from a Pod in another namespace:

```bash
kubectl run curl-test -n frontend --rm -it --image=curlimages/curl -- curl -m 2 http://orders-api.backend.svc.cluster.local:8080
```

## 8. Interview Questions

**Q1. What automatic label does Kubernetes add to every namespace that can be used with `namespaceSelector`?**

Kubernetes automatically sets `kubernetes.io/metadata.name: <namespace-name>` on namespaces (since Kubernetes 1.21).

**Q2. What does `namespaceSelector: {}` allow?**

It matches all namespaces in the cluster, so when used alone in `from` or `to`, it allows traffic from or to Pods in every namespace.

**Q3. Can `namespaceSelector` be used in `spec.podSelector` to apply a single NetworkPolicy to multiple namespaces?**

No. `spec.podSelector` only applies to Pods in the policy's own namespace. `namespaceSelector` is only valid inside `ingress.from` and `egress.to`.

**Q4. How do you allow traffic only from a specific Pod in a specific namespace?**

Put both `namespaceSelector` and `podSelector` under the same YAML list item (single `-`) in `from` or `to`.

**Q5. What happens if a target namespace does not have the expected label?**

No traffic from that namespace will match the `namespaceSelector` rule until the label is added to the namespace.
