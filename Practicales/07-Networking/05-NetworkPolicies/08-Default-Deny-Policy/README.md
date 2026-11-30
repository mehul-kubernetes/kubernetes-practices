# Default Deny Network Policy

## 1. What is a Default Deny Policy?

A Default Deny Policy is a Network Policy that blocks all ingress, egress, or both for all Pods in a namespace. It establishes a zero-trust baseline where no traffic is allowed unless explicitly permitted by other Network Policies. This is a security best practice for production clusters.

## 2. Why do we need Default Deny Policies?

By default, Kubernetes allows all traffic between Pods. This is insecure for production environments. A default deny policy ensures that only explicitly allowed traffic flows, following the principle of least privilege and preventing unauthorized access between services.

| Without Default Deny | With Default Deny |
|---|---|
| All Pods can communicate freely | No traffic unless explicitly allowed |
| Any compromised Pod has full access | Blast radius is limited |
| No network segmentation | Strong network segmentation |

## 3. YAML Configuration

```yaml
# Default deny all ingress
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: default-deny-ingress
  namespace: production
spec:
  podSelector: {}
  policyTypes:
    - Ingress

---
# Default deny all egress
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: default-deny-egress
  namespace: production
spec:
  podSelector: {}
  policyTypes:
    - Egress

---
# Default deny all traffic (both)
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: default-deny-all
  namespace: production
spec:
  podSelector: {}
  policyTypes:
    - Ingress
    - Egress
```

## 4. How does it work?

1. The empty podSelector ({}) selects ALL Pods in the namespace.
2. Specifying policyTypes without any ingress or egress rules means no traffic is allowed.
3. For ingress-only deny, outgoing traffic is still allowed.
4. For egress-only deny, incoming traffic is still allowed.
5. Additional Network Policies in the same namespace add allow rules on top.
6. Network Policies are additive; they can only add permissions, never remove them.

## 5. What happens if you apply default deny without any allow policies?

All Pods in the namespace become completely isolated. They cannot receive any incoming traffic (ingress deny) or send any outgoing traffic (egress deny). DNS resolution fails (no egress to port 53), health checks may fail, and all application communication stops. Always create allow policies for required traffic before or alongside the deny policy.

## 6. Difference between deny policy types

| Feature | Deny Ingress | Deny Egress | Deny All |
|---|---|---|---|
| Incoming traffic | Blocked | Allowed | Blocked |
| Outgoing traffic | Allowed | Blocked | Blocked |
| DNS resolution | Works | Fails (port 53 blocked) | Fails |
| Use case | Protect from unauthorized access | Prevent data exfiltration | Maximum isolation |

## 7. Important Commands

Apply default deny policy:

```bash
kubectl apply -f default-deny-all.yaml
```

Verify default deny is applied:

```bash
kubectl get networkpolicy -n production
```

Check if Pods are isolated:

```bash
kubectl exec -it test-pod -n production -- wget --spider --timeout=3 http://other-service
```

List all Network Policies in namespace:

```bash
kubectl get networkpolicy -n production -o wide
```

## 8. Interview Questions

**Q1. What does podSelector: {} mean in a Network Policy?**
An empty podSelector selects ALL Pods in the namespace. Combined with policyTypes and no rules, it creates a default deny policy affecting every Pod.

**Q2. Are Network Policies additive or subtractive?**
Network Policies are additive. Multiple policies are unioned together. A policy can only allow traffic, never deny traffic that another policy allows. Default deny works because it selects all Pods with no allow rules.

**Q3. What should you do before applying a default deny policy?**
Create allow policies for essential traffic first: DNS egress (port 53), health check ingress, and inter-service communication. Then apply the default deny. This avoids disrupting running applications.

**Q4. Does default deny affect kube-system namespace?**
Network Policies are namespace-scoped. A default deny in one namespace does not affect other namespaces. However, it may block traffic from kube-system Pods (like CoreDNS) to your namespace unless you add allow rules.

**Q5. What CNI plugin is required for Network Policies to work?**
You need a CNI plugin that supports Network Policies such as Calico, Cilium, or Weave Net. Flannel does NOT support Network Policies. Without a compatible CNI, Network Policy objects are created but not enforced.
