# NetworkPolicy Fundamentals

## 1. What is a NetworkPolicy?

A `NetworkPolicy` is a Kubernetes resource (`networking.k8s.io/v1`) that controls network traffic flow at the IP address or port level (OSI Layer 3 and Layer 4) for Pods.

By default, all Pods in a Kubernetes cluster are non-isolated and can communicate freely with any other Pod or external endpoint. A `NetworkPolicy` restricts which traffic is allowed to and from selected Pods.

Key components of a `NetworkPolicy`:
- `podSelector`: Selects the target Pods to which the policy applies.
- `policyTypes`: Specifies whether the policy applies to `Ingress`, `Egress`, or both.
- `ingress`: Defines allowed incoming traffic rules.
- `egress`: Defines allowed outgoing traffic rules.

## 2. Why do we need NetworkPolicy?

Without a `NetworkPolicy`, any compromised Pod in a cluster can scan and connect to sensitive workloads such as databases, internal APIs, or payment services across namespaces.

| Scenario | Without NetworkPolicy | With NetworkPolicy |
|---|---|---|
| Frontend to Database | Frontend can reach any Pod directly | Only authorized Backend Pods can reach Database |
| Cross-Namespace Access | All namespaces can talk freely | Traffic across namespaces is restricted by label selectors |
| Compromised Pod | Can laterally move across the cluster | Lateral movement is blocked at the network layer |

`NetworkPolicy` enforces zero-trust network segmentation inside the cluster.

## 3. YAML Configuration

```yaml
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: api-allow-frontend
  namespace: default
spec:
  podSelector:
    matchLabels:
      app: api
  policyTypes:
    - Ingress
    - Egress
  ingress:
    - from:
        - podSelector:
            matchLabels:
              app: frontend
      ports:
        - protocol: TCP
          port: 8080
  egress:
    - to:
        - podSelector:
            matchLabels:
              app: database
      ports:
        - protocol: TCP
          port: 5432
```

## 4. How does it work?

1. You create a `NetworkPolicy` resource in a specific namespace.
2. The `podSelector` matches all Pods in that namespace with the specified labels (here, `app: api`).
3. Those matched Pods become isolated for the directions listed in `policyTypes` (`Ingress` and `Egress`).
4. The cluster CNI plugin (such as Calico, Cilium, or Weave Net) translates the policy into iptables, eBPF, or OVS rules on the nodes.
5. Only traffic matching at least one `ingress` or `egress` rule is permitted; all other traffic in the selected direction is dropped.
6. Policies are additive: if multiple policies select the same Pod, the allowed traffic is the union of all matching policies.

## 5. What happens if the CNI plugin does not support NetworkPolicy?

Suppose you apply a `NetworkPolicy` in a cluster using a basic CNI plugin like Flannel (without a policy controller).

- Kubernetes accepts and stores the `NetworkPolicy` object in etcd without errors.
- `kubectl get networkpolicy` shows the resource as created.
- However, no network rules are enforced on the nodes, so all Pods continue to communicate unrestricted.

**Important:** NetworkPolicy enforcement requires a CNI plugin that implements the NetworkPolicy API (for example, Calico, Cilium, or Antrea).

## 6. Difference between NetworkPolicy, Service, and Ingress

| Resource | Purpose | Layer | Scope |
|---|---|---|---|
| NetworkPolicy | Controls allowed Pod-to-Pod and external traffic | L3 / L4 | Pod traffic isolation |
| Service | Exposes Pods behind a stable virtual IP and DNS name | L4 | Service discovery and load balancing |
| Ingress | Routes external HTTP/HTTPS traffic to cluster Services | L7 | External HTTP routing |

## 7. Important Commands

List NetworkPolicies in the current namespace:

```bash
kubectl get networkpolicy
```

List NetworkPolicies across all namespaces:

```bash
kubectl get netpol -A
```

Describe a NetworkPolicy to inspect selectors and rules:

```bash
kubectl describe networkpolicy api-allow-frontend
```

Apply a NetworkPolicy manifest:

```bash
kubectl apply -f networkpolicy.yaml
```

Test Pod-to-Pod connectivity from a temporary Pod:

```bash
kubectl run test-pod --rm -it --image=busybox:1.36 --restart=Never -- wget -qO- --timeout=2 http://api:8080
```

## 8. Interview Questions

**Q1. What is the default network behavior for Pods in Kubernetes?**

By default, Pods are non-isolated, meaning all incoming and outgoing traffic is allowed unless a `NetworkPolicy` selects the Pod.

**Q2. Are NetworkPolicies namespaced or cluster-scoped?**

`NetworkPolicy` is a namespaced resource, and its `podSelector` only selects Pods within the same namespace.

**Q3. How do multiple NetworkPolicies interact when they select the same Pod?**

NetworkPolicies are additive. A Pod is allowed to send or receive traffic if at least one matching policy permits it; there are no explicit deny rules.

**Q4. Can Kubernetes enforce NetworkPolicy without a compatible CNI plugin?**

No. The Kubernetes API server stores the `NetworkPolicy` object, but the CNI plugin is responsible for enforcing the rules on the cluster nodes.

**Q5. What happens when `podSelector` is set to `{}` in a NetworkPolicy?**

An empty `podSelector: {}` selects every Pod in the namespace where the `NetworkPolicy` is created.
