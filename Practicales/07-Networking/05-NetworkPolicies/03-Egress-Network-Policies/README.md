# Egress Network Policies

## 1. What is an Egress NetworkPolicy?

An Egress `NetworkPolicy` controls outgoing network traffic initiated by selected Pods in a namespace.

When `Egress` is listed in `policyTypes`, the matched Pods can only open outbound connections to destinations explicitly permitted in `spec.egress`. All other outgoing connections are blocked.

Egress rules can specify destinations using:
- `podSelector`: Target Pods in the same namespace.
- `namespaceSelector`: Target Pods in labeled namespaces.
- `ipBlock`: External or internal IP CIDR blocks.
- `ports`: Allowed destination ports and protocols.

## 2. Why do we need Egress Network Policies?

Unrestricted outbound traffic allows compromised workloads to exfiltrate data to external servers, connect to unauthorized cloud metadata endpoints, or reach restricted internal services.

| Outbound Target | Without Egress Policy | With Egress Policy |
|---|---|---|
| CoreDNS (UDP/TCP 53) | Allowed | Must be explicitly allowed if Egress is restricted |
| Database Service (5432) | Allowed | Allowed only if specified in `egress` |
| External Internet / Unknown IPs | Allowed | Blocked unless explicitly permitted |

## 3. YAML Configuration

```yaml
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: app-egress-policy
  namespace: default
spec:
  podSelector:
    matchLabels:
      app: payment-api
  policyTypes:
    - Egress
  egress:
    - to:
        - podSelector:
            matchLabels:
              app: postgres
      ports:
        - protocol: TCP
          port: 5432
    - to:
        - namespaceSelector:
            matchLabels:
              kubernetes.io/metadata.name: kube-system
          podSelector:
            matchLabels:
              k8s-app: kube-dns
      ports:
        - protocol: UDP
          port: 53
        - protocol: TCP
          port: 53
```

## 4. How does it work?

1. The `podSelector` selects all Pods with label `app: payment-api` in the `default` namespace.
2. `policyTypes: [Egress]` isolates outbound connections for those Pods.
3. The first `egress` rule permits TCP connections on port `5432` to Pods labeled `app: postgres` in the same namespace.
4. The second `egress` rule permits UDP and TCP port `53` traffic to `kube-dns` Pods in the `kube-system` namespace so DNS resolution continues to work.
5. Any other outbound request (such as `curl https://example.com` or connecting to another Pod) is dropped.

## 5. What happens if you forget to allow DNS (port 53) in an Egress policy?

Suppose you apply an Egress `NetworkPolicy` that only allows traffic to `app: postgres` on port `5432` without allowing port `53` to `kube-dns`.

- Outbound connections using a Service name like `postgres.default.svc.cluster.local` fail during DNS lookup.
- Even though port `5432` to the Pod IP is allowed, the Pod cannot resolve the Service name to an IP address.
- Applications report name resolution timeouts rather than connection refused errors.

**Important:** Whenever you enforce an Egress `NetworkPolicy`, always include a rule allowing UDP/TCP port `53` to `kube-dns` (or CoreDNS) unless DNS resolution is intentionally disabled.

## 6. Difference between Ingress and Egress Network Policies

| Feature | Ingress NetworkPolicy | Egress NetworkPolicy |
|---|---|---|
| Traffic Direction | Incoming traffic to selected Pods | Outgoing traffic from selected Pods |
| Policy Field | `spec.ingress` with `from` | `spec.egress` with `to` |
| `policyTypes` Value | `Ingress` | `Egress` |
| DNS Consideration | Not required for receiving traffic | Port 53 rule required for Service DNS lookups |

## 7. Important Commands

Apply the Egress NetworkPolicy:

```bash
kubectl apply -f app-egress-policy.yaml
```

Check NetworkPolicy details:

```bash
kubectl describe networkpolicy app-egress-policy
```

Verify DNS resolution from the restricted Pod:

```bash
kubectl exec -it payment-api-pod -- nslookup postgres.default.svc.cluster.local
```

Test allowed egress to the database port:

```bash
kubectl exec -it payment-api-pod -- nc -zv postgres 5432
```

Test blocked egress to an external IP or disallowed port:

```bash
kubectl exec -it payment-api-pod -- wget -qO- --timeout=2 http://example.com
```

## 8. Interview Questions

**Q1. What happens when `policyTypes` contains `Egress` but `egress` is omitted?**

All outgoing traffic from the selected Pods is blocked, including DNS queries.

**Q2. Why do applications often fail after applying an Egress policy even when the target Service port is allowed?**

Because Service names rely on DNS lookups over UDP/TCP port `53` to CoreDNS in `kube-system`, which gets blocked if not explicitly permitted.

**Q3. Can an Egress policy target Pods in another namespace?**

Yes, by using `namespaceSelector` (optionally combined with `podSelector`) inside the `egress.to` block.

**Q4. If `policyTypes` is omitted in a YAML that defines `spec.egress`, what does Kubernetes set?**

Kubernetes automatically sets `policyTypes` to `["Ingress", "Egress"]` only when `ingress` is also defined or defaults `policyTypes` to `["Ingress"]` plus `Egress` if `egress` is specified; explicitly listing `policyTypes: ["Egress"]` ensures only Egress is restricted.

**Q5. Does an Egress policy restrict incoming connections to the selected Pod?**

No. If only `Egress` is listed in `policyTypes`, incoming traffic remains unrestricted unless covered by an `Ingress` policy.
