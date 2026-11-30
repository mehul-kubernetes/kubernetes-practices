# CoreDNS Troubleshooting

## 1. What is CoreDNS Troubleshooting?

CoreDNS troubleshooting involves diagnosing and fixing DNS resolution issues in a Kubernetes cluster. Common problems include Pods unable to resolve Service names, high DNS latency, CoreDNS crashes, and misconfigured Corefile settings.

## 2. Why do we need CoreDNS Troubleshooting?

DNS failures affect the entire cluster since almost all inter-service communication relies on DNS resolution. Quick identification and resolution of DNS issues is critical for maintaining cluster health and application availability.

| Symptom | Possible Cause |
|---|---|
| Pod cannot resolve service name | CoreDNS down or misconfigured |
| Slow DNS resolution | Cache disabled, high load |
| CoreDNS CrashLoopBackOff | Corefile syntax error, loop detected |
| Intermittent DNS failures | Resource limits too low |
| External DNS not working | Forward plugin misconfigured |

## 3. YAML Configuration

Enable debug logging in CoreDNS:

```yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: coredns
  namespace: kube-system
data:
  Corefile: |
    .:53 {
        log
        errors
        health
        ready
        kubernetes cluster.local in-addr.arpa ip6.arpa {
           pods insecure
           fallthrough in-addr.arpa ip6.arpa
        }
        forward . /etc/resolv.conf
        cache 30
        loop
        reload
        loadbalance
    }
```

## 4. How does it work?

1. Check if CoreDNS Pods are running and healthy.
2. Verify the Corefile ConfigMap for syntax errors.
3. Test DNS resolution from a debug Pod using nslookup or dig.
4. Check CoreDNS logs for error messages.
5. Verify network connectivity between Pods and CoreDNS Service.
6. Check resource usage and limits on CoreDNS Pods.

## 5. What happens if CoreDNS enters CrashLoopBackOff?

CoreDNS enters CrashLoopBackOff typically due to Corefile syntax errors, a detected forwarding loop, or resource exhaustion. All DNS resolution in the cluster stops. New Pods may start but cannot communicate via Service names. Check logs with kubectl logs to identify the specific error.

## 6. Difference between common CoreDNS issues

| Issue | Symptom | Fix |
|---|---|---|
| Corefile syntax error | CrashLoopBackOff | Fix ConfigMap syntax |
| Loop detected | Crash with loop message | Fix forward target, avoid self-referencing |
| OOM killed | Restart with OOMKilled | Increase memory limits |
| Upstream DNS unreachable | External names fail | Fix forward plugin or /etc/resolv.conf |
| Service not found | NXDOMAIN for valid service | Check namespace and service name spelling |

## 7. Important Commands

Check CoreDNS Pod status:

```bash
kubectl get pods -n kube-system -l k8s-app=kube-dns
```

View CoreDNS logs:

```bash
kubectl logs -n kube-system -l k8s-app=kube-dns --tail=100
```

Test DNS from a debug Pod:

```bash
kubectl run dns-test --image=busybox --rm -it -- nslookup kubernetes.default
```

Check CoreDNS Service:

```bash
kubectl get svc kube-dns -n kube-system
```

Check CoreDNS endpoints:

```bash
kubectl get endpoints kube-dns -n kube-system
```

Verify DNS connectivity:

```bash
kubectl exec -it <pod-name> -- nslookup kubernetes.default.svc.cluster.local 10.96.0.10
```

## 8. Interview Questions

**Q1. How do you troubleshoot DNS resolution failures in Kubernetes?**
Check if CoreDNS Pods are running, verify the kube-dns Service has endpoints, test from a debug Pod with nslookup, check CoreDNS logs, verify Pod /etc/resolv.conf, and check network policies that might block DNS traffic on port 53.

**Q2. What causes the CoreDNS loop detection crash?**
The loop plugin detects when CoreDNS forwards queries to itself, creating an infinite loop. This happens when /etc/resolv.conf on the node points to a local DNS that forwards back to CoreDNS, or when the forward plugin is misconfigured.

**Q3. How do you scale CoreDNS for large clusters?**
Increase CoreDNS replicas, enable DNS autoscaling with dns-autoscaler, increase memory and CPU limits, tune cache TTL, and consider using NodeLocal DNSCache to reduce load on CoreDNS Pods.

**Q4. What is NodeLocal DNSCache?**
NodeLocal DNSCache runs a DNS caching agent on each node as a DaemonSet. It reduces DNS latency, eliminates conntrack issues with UDP, and reduces load on CoreDNS Pods by handling cached queries locally.

**Q5. How do you enable DNS query logging in CoreDNS?**
Add the log plugin to the Corefile. This logs every DNS query including the client IP, query name, and type. Use this for debugging but disable in production as it generates significant log volume.
