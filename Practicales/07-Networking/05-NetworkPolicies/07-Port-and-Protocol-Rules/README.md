# Port and Protocol Rules in Network Policies

## 1. What are Port and Protocol Rules?

Port and Protocol Rules in Kubernetes Network Policies specify which ports and protocols (TCP, UDP, SCTP) are allowed for ingress and egress traffic. They provide fine-grained control over which specific network connections are permitted between Pods and external systems.

## 2. Why do we need Port and Protocol Rules?

Without port-level filtering, a Network Policy that allows traffic from a source allows access to all ports on the target Pod. Port and protocol rules restrict access to only the necessary ports, following the principle of least privilege and reducing the attack surface.

| Without Port Rules | With Port Rules |
|---|---|
| All ports open to allowed source | Only specified ports open |
| Wider attack surface | Minimal attack surface |
| Cannot differentiate services | Per-service access control |

## 3. YAML Configuration

```yaml
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: port-protocol-policy
  namespace: default
spec:
  podSelector:
    matchLabels:
      app: api-server
  policyTypes:
    - Ingress
    - Egress
  ingress:
    - from:
        - podSelector:
            matchLabels:
              app: frontend
      ports:
        - port: 8080
          protocol: TCP
        - port: 8443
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

1. The ports field in an ingress or egress rule specifies allowed port and protocol combinations.
2. Each port entry can specify a port number (or named port) and protocol.
3. If no ports are specified in a rule, all ports are allowed for that rule.
4. If no protocol is specified, TCP is the default.
5. Multiple port entries in the same rule are ORed (any matching port is allowed).

## 5. What happens if you forget to allow DNS egress (port 53)?

If you apply an egress Network Policy without allowing port 53 (both UDP and TCP), the Pod cannot perform DNS resolution. All service name lookups fail, and the application cannot connect to other Services by name even if the data port is allowed. Always include DNS port 53 in egress rules.

## 6. Difference between port specification options

| Feature | Numeric Port | Named Port | Port Range |
|---|---|---|---|
| Syntax | port: 8080 | port: http | endPort: 8090 |
| Flexibility | Fixed | Matches container port name | Range of ports |
| Kubernetes version | All | All | v1.25+ |
| Example | port: 80 | port: "http-web" | port: 8080, endPort: 8090 |

## 7. Important Commands

Apply port-based Network Policy:

```bash
kubectl apply -f port-protocol-policy.yaml
```

Verify ports in Network Policy:

```bash
kubectl get networkpolicy port-protocol-policy -o jsonpath='{.spec.ingress[*].ports}'
```

Test specific port connectivity:

```bash
kubectl exec -it test-pod -- nc -zv api-server-pod-ip 8080
```

Check if port is open:

```bash
kubectl exec -it test-pod -- wget --spider --timeout=3 http://api-server:8080
```

## 8. Interview Questions

**Q1. What is the default protocol if not specified in a Network Policy port rule?**
TCP. If you need to allow UDP traffic (like DNS on port 53), you must explicitly specify protocol: UDP.

**Q2. What happens if the ports field is omitted from a Network Policy rule?**
If ports is omitted, the rule allows traffic on all ports. This is a broader permission. Best practice is to always specify ports explicitly.

**Q3. Can you use named ports in Network Policies?**
Yes. You can reference ports by their name as defined in the container spec. For example, if a container defines a port named http-web, you can use port: "http-web" in the Network Policy.

**Q4. What is endPort and when was it introduced?**
endPort defines a port range from port to endPort (inclusive). It was introduced as stable in Kubernetes v1.25. It allows rules like port: 8080, endPort: 8090 to cover ports 8080 through 8090.

**Q5. Why is it important to allow DNS port 53 in egress policies?**
Pods need DNS to resolve Service names. If egress policies block port 53 (UDP and TCP), DNS resolution fails and the Pod cannot communicate with any Service by name, even if the data port is allowed.
