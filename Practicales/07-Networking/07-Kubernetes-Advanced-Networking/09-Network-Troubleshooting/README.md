# Network Troubleshooting

## 1. What is Network Troubleshooting in Kubernetes?

Network troubleshooting in Kubernetes is the systematic process of diagnosing and fixing connectivity issues between Pods, Services, nodes, and external systems. It involves checking network configuration, CNI health, DNS, kube-proxy rules, and connectivity at multiple layers.

## 2. Why do we need Network Troubleshooting?

Network issues are among the most common and difficult problems in Kubernetes. They can manifest as Pod connectivity failures, Service routing problems, DNS resolution errors, or external access issues. Systematic troubleshooting skills are essential for cluster administrators.

| Layer | Common Issues |
|---|---|
| Pod | No IP, cannot reach other Pods |
| Service | ClusterIP not routing, NodePort blocked |
| DNS | Cannot resolve service names |
| CNI | Plugin crashed, routes missing |
| Node | Firewall rules, interface issues |

## 3. YAML Configuration

Network debugging Pod:

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: netshoot
  namespace: default
spec:
  containers:
    - name: netshoot
      image: nicolaka/netshoot
      command: ["sleep", "3600"]
      securityContext:
        capabilities:
          add: ["NET_ADMIN", "NET_RAW"]
```

## 4. How does it work?

1. Identify the symptom: Pod cannot reach Service, external DNS fails, etc.
2. Check Pod status and events for scheduling or networking errors.
3. Verify CNI plugin Pods are running on all nodes.
4. Test Pod-to-Pod connectivity directly by IP.
5. Test Service connectivity by ClusterIP and DNS name.
6. Check DNS resolution, kube-proxy rules, and network policies.

## 5. What happens if you apply a network policy without a compatible CNI?

The network policy objects are created in the API server, but they have no effect. Traffic continues to flow unrestricted. This is a common gotcha that gives a false sense of security. Verify your CNI supports network policies (Calico, Cilium, Weave) before relying on them.

## 6. Difference between troubleshooting tools

| Tool | Purpose | Use Case |
|---|---|---|
| kubectl exec + curl | Test HTTP connectivity | Service reachability |
| nslookup / dig | DNS resolution testing | DNS troubleshooting |
| nc (netcat) | TCP/UDP port testing | Port connectivity |
| tcpdump | Packet capture | Deep packet inspection |
| ip route | Routing table inspection | Route verification |
| iptables -L | Firewall rule inspection | kube-proxy rules |
| traceroute | Path discovery | Network path analysis |

## 7. Important Commands

Deploy debug Pod:

```bash
kubectl run netshoot --image=nicolaka/netshoot --rm -it -- bash
```

Test Pod-to-Pod connectivity:

```bash
kubectl exec netshoot -- ping <pod-ip>
```

Test Service connectivity:

```bash
kubectl exec netshoot -- curl -s --max-time 3 http://<service-name>:<port>
```

Test DNS:

```bash
kubectl exec netshoot -- nslookup <service-name>.<namespace>.svc.cluster.local
```

Check CNI Pods:

```bash
kubectl get pods -n kube-system -o wide | grep -E "calico|flannel|cilium|weave"
```

View node routes:

```bash
kubectl debug node/<node-name> -it --image=busybox -- ip route
```

Capture traffic:

```bash
kubectl exec netshoot -- tcpdump -i eth0 -n port 80
```

## 8. Interview Questions

**Q1. What is a systematic approach to Kubernetes network troubleshooting?**
Start from the Pod (check status, IP assignment), test Pod-to-Pod connectivity, test Service routing, check DNS resolution, verify CNI health, check kube-proxy rules, and examine network policies. Work from inner to outer layers.

**Q2. How do you troubleshoot a Pod that cannot reach a Service?**
Verify the Service exists and has endpoints (kubectl get endpoints). Check DNS resolution of the service name. Try connecting by ClusterIP directly. Check kube-proxy rules and network policies that might block traffic.

**Q3. What tools are available in a network debug Pod?**
nicolaka/netshoot provides curl, wget, nslookup, dig, ping, traceroute, tcpdump, netcat, ip, iptables, and many other network diagnostic tools.

**Q4. How do you check if kube-proxy is correctly routing traffic?**
Check iptables rules (iptables -t nat -L KUBE-SERVICES), verify endpoints exist for the service, check kube-proxy logs for errors, and test Service ClusterIP connectivity directly.

**Q5. What is the most common cause of "connection refused" to a Service?**
No backend Pods are running or no endpoints match the Service selector. Verify with kubectl get endpoints <service-name>. If endpoints are empty, check that Pod labels match the Service selector.
