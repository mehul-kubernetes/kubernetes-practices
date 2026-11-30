# Network Policy

## 1. What is a Network Policy?

A Network Policy is a Kubernetes resource that controls the traffic flow between Pods at the IP address or port level. It acts as a firewall for Pod-to-Pod communication, allowing you to define which Pods can communicate with each other and which external endpoints they can access.

## 2. Why do we need Network Policies?

By default, all Pods in a Kubernetes cluster can communicate with any other Pod without restriction. This is a security risk. Network Policies implement the principle of least privilege by allowing only authorized traffic flows.

| Without Network Policy | With Network Policy |
|---|---|
| All Pods can communicate | Only allowed traffic flows |
| Compromised Pod has full access | Blast radius limited |
| No network segmentation | Micro-segmentation |
| Fails security audits | Meets compliance requirements |

## 3. YAML Configuration

```yaml
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: backend-policy
  namespace: production
spec:
  podSelector:
    matchLabels:
      app: backend
  policyTypes:
    - Ingress
    - Egress
  ingress:
    - from:
        - podSelector:
            matchLabels:
              app: frontend
        - namespaceSelector:
            matchLabels:
              name: monitoring
      ports:
        - port: 8080
          protocol: TCP
  egress:
    - to:
        - podSelector:
            matchLabels:
              app: database
      ports:
        - port: 5432
          protocol: TCP
    - ports:
        - port: 53
          protocol: UDP
        - port: 53
          protocol: TCP
```

## 4. How does it work?

1. The podSelector selects which Pods the policy applies to.
2. policyTypes specifies whether the policy controls Ingress, Egress, or both.
3. Ingress rules define allowed incoming traffic sources and ports.
4. Egress rules define allowed outgoing traffic destinations and ports.
5. The CNI plugin (Calico, Cilium) translates policies into iptables or eBPF rules.
6. Traffic not matching any allow rule is denied (once a policy selects a Pod).

## 5. What happens if no Network Policy selects a Pod?

If no Network Policy selects a Pod, all traffic (ingress and egress) is allowed by default. The Pod is considered non-isolated. Once any Network Policy selects a Pod, it becomes isolated and only traffic explicitly allowed by policies is permitted.

## 6. Difference between Network Policy selectors

| Selector | Matches | Use Case |
|---|---|---|
| podSelector | Pods by labels in same namespace | Same-namespace communication |
| namespaceSelector | All Pods in matching namespaces | Cross-namespace access |
| podSelector + namespaceSelector | Specific Pods in specific namespaces | Precise cross-namespace |
| ipBlock | External IP ranges | External system access |

## 7. Important Commands

Apply Network Policy:

```bash
kubectl apply -f network-policy.yaml
```

List Network Policies:

```bash
kubectl get networkpolicy -n production
```

Describe Network Policy:

```bash
kubectl describe networkpolicy backend-policy -n production
```

Test connectivity:

```bash
kubectl exec -it frontend-pod -- curl -s --max-time 3 http://backend:8080
```

Delete Network Policy:

```bash
kubectl delete networkpolicy backend-policy -n production
```

## 8. Interview Questions

**Q1. What CNI plugins support Network Policies?**
Calico, Cilium, Weave Net, and Antrea support Network Policies. Flannel does NOT support them. Without a compatible CNI, Network Policy objects are created but not enforced.

**Q2. Are Network Policies additive or subtractive?**
Additive. Multiple policies selecting the same Pod are combined (ORed). A policy can only allow traffic, never deny what another policy allows. The effective policy is the union of all matching policies.

**Q3. What is the default behavior when no Network Policy exists?**
All traffic is allowed. Pods are non-isolated by default. Once any policy selects a Pod, it becomes isolated and unmatched traffic is denied.

**Q4. How do you implement a default deny policy?**
Create a Network Policy with podSelector: {} (selects all Pods) and policyTypes listing Ingress and/or Egress, with no ingress or egress rules. This denies all traffic of the specified types.

**Q5. Can Network Policies filter traffic by port?**
Yes. The ports field in ingress and egress rules specifies allowed port and protocol combinations. If ports is omitted, all ports are allowed for that rule.
