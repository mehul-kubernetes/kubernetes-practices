# IPBlock in Network Policies

## 1. What is IPBlock?

IPBlock is a Network Policy selector that allows or denies traffic based on IP address ranges (CIDR blocks). Unlike podSelector and namespaceSelector which match Kubernetes resources, IPBlock matches external traffic sources or destinations by their IP addresses.

## 2. Why do we need IPBlock?

IPBlock is essential for controlling traffic between Pods and external systems. When you need to allow traffic from a specific external IP range (like a corporate network) or deny traffic to certain external IPs, podSelector and namespaceSelector cannot help because external systems are not Kubernetes objects.

| Selector | Matches | Use Case |
|---|---|---|
| podSelector | Pods by labels | Internal Pod-to-Pod |
| namespaceSelector | Namespaces by labels | Cross-namespace |
| IPBlock | IP address ranges | External traffic |

## 3. YAML Configuration

```yaml
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: allow-external-cidr
  namespace: default
spec:
  podSelector:
    matchLabels:
      app: web
  policyTypes:
    - Ingress
    - Egress
  ingress:
    - from:
        - ipBlock:
            cidr: 10.0.0.0/8
            except:
              - 10.0.1.0/24
      ports:
        - port: 80
          protocol: TCP
  egress:
    - to:
        - ipBlock:
            cidr: 0.0.0.0/0
            except:
              - 192.168.0.0/16
      ports:
        - port: 443
          protocol: TCP
```

## 4. How does it work?

1. The ipBlock field specifies a CIDR range to allow traffic from or to.
2. The except field optionally excludes sub-ranges within the CIDR.
3. For ingress, it filters incoming traffic from matching source IPs.
4. For egress, it filters outgoing traffic to matching destination IPs.
5. The CNI plugin (Calico, Cilium) translates IPBlock into iptables or eBPF rules.

## 5. What happens if you use IPBlock for Pod-to-Pod traffic within the cluster?

IPBlock should not be used for intra-cluster Pod traffic because Pod IPs are dynamic and unpredictable. When a Pod is restarted, it gets a new IP that may not fall within the specified CIDR. Use podSelector or namespaceSelector for internal traffic. IPBlock is designed for external or infrastructure-level IP ranges.

## 6. Difference between IPBlock selectors

| Feature | cidr | except |
|---|---|---|
| Purpose | IP range to allow | Sub-range to exclude from cidr |
| Format | CIDR notation (10.0.0.0/8) | CIDR notation (10.0.1.0/24) |
| Required | Yes | No |
| Multiple values | One per ipBlock | Multiple allowed |
| Scope | Broad allow | Narrow deny within allow |

## 7. Important Commands

Apply IPBlock Network Policy:

```bash
kubectl apply -f ipblock-policy.yaml
```

Verify Network Policy:

```bash
kubectl get networkpolicy allow-external-cidr -o yaml
```

Test connectivity from allowed IP:

```bash
curl -v http://<pod-ip>:80
```

Describe Network Policy:

```bash
kubectl describe networkpolicy allow-external-cidr
```

## 8. Interview Questions

**Q1. What is IPBlock in Kubernetes Network Policies?**
IPBlock is a selector that matches traffic based on CIDR IP ranges. It is used to control ingress from or egress to external IP addresses that are not represented by Kubernetes Pods or namespaces.

**Q2. What is the except field in IPBlock?**
The except field specifies CIDR ranges to exclude from the main cidr block. For example, allowing 10.0.0.0/8 but excepting 10.0.1.0/24 allows all 10.x.x.x IPs except the 10.0.1.x range.

**Q3. Can IPBlock and podSelector be combined in the same rule?**
Yes. Within a single ingress or egress rule, you can combine ipBlock with podSelector or namespaceSelector using the from/to array. Items in the same array element are ANDed; separate elements are ORed.

**Q4. Does IPBlock work with IPv6?**
Yes. IPBlock supports both IPv4 and IPv6 CIDR notation. For IPv6, use the standard notation like 2001:db8::/32.

**Q5. Why should IPBlock not be used for Pod-to-Pod traffic?**
Pod IPs are ephemeral and change when Pods restart. Using CIDR ranges for Pod traffic is fragile. Use podSelector or namespaceSelector for internal cluster traffic, which matches by labels regardless of IP changes.
