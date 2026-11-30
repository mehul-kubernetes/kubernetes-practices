# Allow Network Policies

## 1. What are Allow Policies?

Allow Policies are Network Policies that explicitly permit specific traffic flows between Pods, namespaces, or external IP ranges. After establishing a default deny baseline, allow policies are created to open only the necessary communication paths between services.

## 2. Why do we need Allow Policies?

After applying a default deny policy, all traffic is blocked. Allow policies restore connectivity for legitimate communication paths only. They implement the principle of least privilege by granting access only where needed.

| Step | Action |
|---|---|
| 1 | Apply default deny to block everything |
| 2 | Allow DNS egress for all Pods |
| 3 | Allow ingress to frontend from external |
| 4 | Allow frontend to backend |
| 5 | Allow backend to database |

## 3. YAML Configuration

```yaml
# Allow DNS egress for all Pods
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: allow-dns
  namespace: production
spec:
  podSelector: {}
  policyTypes:
    - Egress
  egress:
    - ports:
        - port: 53
          protocol: UDP
        - port: 53
          protocol: TCP

---
# Allow frontend to backend on port 8080
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: allow-frontend-to-backend
  namespace: production
spec:
  podSelector:
    matchLabels:
      app: backend
  policyTypes:
    - Ingress
  ingress:
    - from:
        - podSelector:
            matchLabels:
              app: frontend
      ports:
        - port: 8080
          protocol: TCP
```

## 4. How does it work?

1. Each allow policy targets specific Pods using podSelector.
2. Ingress rules define which sources can send traffic to selected Pods.
3. Egress rules define which destinations selected Pods can reach.
4. Multiple policies are combined additively (ORed) for the same Pod.
5. If any policy allows a connection, it is permitted regardless of other policies.

## 5. What happens if two allow policies conflict?

Network Policies cannot conflict because they are additive. If one policy denies all traffic (default deny) and another allows traffic from frontend Pods, the allow policy wins for frontend traffic. Policies only add permissions, never remove them. The effective policy for a Pod is the union of all matching policies.

## 6. Difference between allow policy patterns

| Pattern | Selector Used | Example |
|---|---|---|
| Same namespace | podSelector | frontend to backend |
| Cross namespace | namespaceSelector + podSelector | monitoring to all namespaces |
| External IP | ipBlock | corporate network to ingress |
| All Pods | podSelector: {} | DNS egress for everyone |
| Specific port | ports | Only port 8080 TCP |

## 7. Important Commands

Apply allow policy:

```bash
kubectl apply -f allow-frontend-to-backend.yaml
```

List all policies for a namespace:

```bash
kubectl get networkpolicy -n production
```

Test allowed connectivity:

```bash
kubectl exec -it frontend-pod -- curl -s --max-time 3 http://backend:8080
```

Describe policy details:

```bash
kubectl describe networkpolicy allow-frontend-to-backend -n production
```

## 8. Interview Questions

**Q1. How do allow policies interact with default deny policies?**
Allow policies are additive on top of default deny. The default deny blocks everything, and each allow policy opens specific traffic flows. The effective policy is the union of all policies.

**Q2. What is the recommended order for applying Network Policies?**
First create allow policies for essential traffic (DNS, monitoring, health checks), then apply the default deny policy. This prevents service disruption during rollout.

**Q3. Can you allow traffic from a specific namespace?**
Yes. Use namespaceSelector with label matching. The source namespace must have the matching label. Combine with podSelector for more granular control within the namespace.

**Q4. How do you allow all egress but deny all ingress?**
Create a default deny policy with policyTypes: [Ingress] only. Since no egress policy is applied, all outgoing traffic remains allowed by default.

**Q5. What is the minimum allow policy needed after a full default deny?**
At minimum, allow DNS egress (port 53 UDP/TCP) for all Pods. Without DNS, Pods cannot resolve Service names and effectively cannot communicate even if data port policies exist.
