# Ingress Network Policies

## 1. What is an Ingress NetworkPolicy?

An Ingress `NetworkPolicy` controls incoming network traffic allowed to reach selected Pods in a namespace.

When `Ingress` is included in `policyTypes`, only incoming connections that explicitly match the rules defined under `spec.ingress` are permitted. All other incoming traffic to the selected Pods is blocked.

Ingress rules can restrict traffic based on:
- `podSelector`: Source Pods in the same namespace.
- `namespaceSelector`: Source Pods in specific labeled namespaces.
- `ipBlock`: External or internal IP CIDR ranges.
- `ports`: Specific destination ports and protocols (`TCP`, `UDP`, `SCTP`).

## 2. Why do we need Ingress Network Policies?

Backend services and databases should never accept requests from arbitrary Pods in the cluster.

Suppose you have three tiers in your application: `frontend`, `backend`, and `db`.

| Traffic Path | Expected Behavior | Without Ingress Policy | With Ingress Policy |
|---|---|---|---|
| `frontend` -> `db` | Should be blocked | Allowed | Blocked |
| `backend` -> `db` | Should be allowed | Allowed | Allowed on port 5432 |
| Unrelated Pod -> `db` | Should be blocked | Allowed | Blocked |

Ingress policies ensure that sensitive Pods only accept traffic from authorized callers on designated ports.

## 3. YAML Configuration

```yaml
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: db-ingress-policy
  namespace: default
spec:
  podSelector:
    matchLabels:
      role: db
  policyTypes:
    - Ingress
  ingress:
    - from:
        - podSelector:
            matchLabels:
              role: backend
        - namespaceSelector:
            matchLabels:
              kubernetes.io/metadata.name: monitoring
          podSelector:
            matchLabels:
              app: prometheus
      ports:
        - protocol: TCP
          port: 5432
```

## 4. How does it work?

1. The `podSelector` targets Pods labeled `role: db` in the `default` namespace.
2. `policyTypes: [Ingress]` places those Pods into ingress isolation while leaving egress unrestricted.
3. The `ingress.from` list contains two elements separated by `-`:
   - First item: any Pod in `default` with label `role: backend`.
   - Second item: any Pod with label `app: prometheus` inside a namespace labeled `kubernetes.io/metadata.name: monitoring` (AND condition because both selectors are in the same list item).
4. Both sources are permitted only on TCP port `5432`.
5. Any other incoming connection to `role: db` Pods is dropped by the CNI plugin.

## 5. What happens if `ingress` is omitted or empty when `policyTypes` has `Ingress`?

Suppose a `NetworkPolicy` specifies `policyTypes: [Ingress]` with no `ingress` rules (or `ingress: []`).

- The selected Pods are isolated for incoming traffic.
- Because zero ingress rules exist, zero sources are allowed.
- Every incoming connection to the matched Pods is denied, including traffic from other Pods in the same namespace.

**Important:** An empty `ingress: []` rule denies all incoming traffic, whereas `ingress: [{}]` allows all incoming traffic from any source on any port.

## 6. Difference between Ingress NetworkPolicy and Ingress Resource

| Feature | Ingress NetworkPolicy | Kubernetes Ingress |
|---|---|---|
| API Group | `networking.k8s.io/v1` (`kind: NetworkPolicy`) | `networking.k8s.io/v1` (`kind: Ingress`) |
| Purpose | Filters incoming L3/L4 traffic to Pods | Routes external HTTP/HTTPS traffic to Services |
| Enforced By | CNI Plugin (Calico, Cilium, etc.) | Ingress Controller (NGINX, Traefik, etc.) |
| Target | Selected Pods via `podSelector` | Backend Services by host/path rules |

## 7. Important Commands

Create or update the Ingress NetworkPolicy:

```bash
kubectl apply -f db-ingress-policy.yaml
```

Inspect the policy rules and affected Pods:

```bash
kubectl describe networkpolicy db-ingress-policy
```

Verify Pods matching the selector:

```bash
kubectl get pods -l role=db --show-labels
```

Test allowed connection from a `role=backend` Pod:

```bash
kubectl exec -it backend-pod -- nc -zv db-service 5432
```

Test blocked connection from an unauthorized Pod:

```bash
kubectl run unauthorized --rm -it --image=busybox:1.36 --restart=Never -- nc -zv -w 2 db-service 5432
```

## 8. Interview Questions

**Q1. Does an Ingress NetworkPolicy block outgoing traffic from the selected Pod?**

No. If `policyTypes` only lists `Ingress`, egress traffic from the Pod remains unrestricted unless another policy selects the Pod for `Egress`.

**Q2. What is the difference between `ingress: []` and `ingress: [{}]`?**

`ingress: []` denies all incoming traffic because no rules match, whereas `ingress: [{}]` matches all sources and ports, allowing all incoming traffic.

**Q3. If a `from` block specifies both `namespaceSelector` and `podSelector` under a single dash (`-`), how is it evaluated?**

It is evaluated as a logical AND: the traffic must come from a Pod matching `podSelector` inside a namespace matching `namespaceSelector`.

**Q4. If `namespaceSelector` and `podSelector` are under separate dashes (`-`), how is it evaluated?**

It is evaluated as a logical OR: traffic is allowed from any Pod in the matching namespace OR any matching Pod in the policy's own namespace.

**Q5. Does an Ingress NetworkPolicy affect return traffic for outgoing connections initiated by the Pod?**

No. Kubernetes NetworkPolicies are stateful, so return packets for an allowed outgoing connection are automatically permitted.
