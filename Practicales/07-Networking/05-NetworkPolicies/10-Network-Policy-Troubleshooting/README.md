# Network Policy Troubleshooting

## 1. What is Network Policy Troubleshooting?

Network Policy troubleshooting is the process of diagnosing why traffic between Pods, Services, or external systems is being allowed or denied unexpectedly. It involves verifying policy rules, checking CNI enforcement, and testing connectivity.

## 2. Why do we need Network Policy Troubleshooting?

Network Policies can be complex with multiple selectors, ports, and overlapping rules. Misconfigured policies can block legitimate traffic or allow unauthorized access. Systematic troubleshooting ensures policies work as intended.

| Common Issue | Root Cause |
|---|---|
| Traffic blocked unexpectedly | Missing allow policy |
| Traffic allowed when should be denied | No default deny or wrong selector |
| Policies have no effect | CNI does not support policies |
| DNS resolution fails | DNS egress not allowed |
| Intermittent connectivity | Label mismatch on some Pods |

## 3. YAML Configuration

Diagnostic Pod for network testing:

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: netpol-debug
  namespace: default
  labels:
    app: debug
spec:
  containers:
    - name: debug
      image: nicolaka/netshoot
      command: ["sleep", "3600"]
```

## 4. How does it work?

1. Identify the source and destination Pods and their labels.
2. List all Network Policies in both source and destination namespaces.
3. Check if any policy selects the affected Pods (podSelector matches).
4. Verify ingress rules on the destination and egress rules on the source.
5. Confirm the CNI plugin supports and is enforcing Network Policies.
6. Test connectivity with debug tools (curl, nc, nslookup).

## 5. What happens if Network Policies are created but the CNI does not support them?

The Network Policy objects are created and stored in the API server successfully, but they have no effect. All traffic continues to flow as if no policies exist. This is a common gotcha with Flannel, which does not support Network Policies. Use Calico, Cilium, or Weave Net for enforcement.

## 6. Difference between troubleshooting approaches

| Approach | Tool | What It Checks |
|---|---|---|
| Policy review | kubectl get/describe netpol | Rule correctness |
| Connectivity test | curl, nc, wget | Actual traffic flow |
| DNS test | nslookup, dig | DNS resolution |
| Label check | kubectl get pods --show-labels | Selector matching |
| CNI verification | kubectl get pods -n kube-system | CNI plugin status |
| Logs | kubectl logs, CNI logs | Packet drops |

## 7. Important Commands

List all Network Policies:

```bash
kubectl get networkpolicy --all-namespaces
```

Describe a specific policy:

```bash
kubectl describe networkpolicy <policy-name> -n <namespace>
```

Check Pod labels match policy:

```bash
kubectl get pods -n <namespace> --show-labels
```

Test TCP connectivity:

```bash
kubectl exec -it netpol-debug -- nc -zv <target-ip> <port>
```

Test DNS resolution:

```bash
kubectl exec -it netpol-debug -- nslookup <service-name>.<namespace>
```

Check if CNI supports Network Policies:

```bash
kubectl get pods -n kube-system | grep -E "calico|cilium|weave"
```

## 8. Interview Questions

**Q1. How do you check which Network Policies apply to a Pod?**
List all Network Policies in the Pod's namespace and check which ones have podSelector matching the Pod's labels. Use kubectl get netpol -o yaml and compare selectors with kubectl get pod --show-labels.

**Q2. Why might a Network Policy not take effect?**
The CNI plugin may not support Network Policies (Flannel), the podSelector may not match any Pods due to wrong labels, or the policyTypes may not include the correct direction (Ingress/Egress).

**Q3. How do you test if a Network Policy is blocking traffic?**
Deploy a debug Pod with network tools, attempt connections with curl or nc, and verify the expected behavior. Compare results with and without the Network Policy applied.

**Q4. What is the most common mistake with Network Policies?**
Forgetting to allow DNS egress (port 53) when applying egress restrictions. Without DNS, Pods cannot resolve Service names even if the data port is allowed.

**Q5. How do you verify that Network Policies are enforced by the CNI?**
Check that a Network Policy-compatible CNI (Calico, Cilium) is running. Apply a default deny policy and verify that traffic is actually blocked. If traffic still flows, the CNI is not enforcing policies.
