# kube-proxy

## 1. What is kube-proxy?

kube-proxy is a network component that runs on every node in a Kubernetes cluster as a DaemonSet. It maintains network rules that allow network communication to Pods from inside or outside the cluster. It implements the Kubernetes Service concept by routing traffic to backend Pods.

## 2. Why do we need kube-proxy?

Kubernetes Services provide stable virtual IPs (ClusterIPs) that abstract over ephemeral Pod IPs. kube-proxy is responsible for making these virtual IPs actually work by programming network rules (iptables, IPVS) that redirect traffic from Service IPs to actual Pod endpoints.

| Without kube-proxy | With kube-proxy |
|---|---|
| ClusterIP does not route | ClusterIP works |
| NodePort unavailable | NodePort routes to Pods |
| LoadBalancer non-functional | External traffic reaches Pods |
| Must use Pod IPs directly | Service abstraction works |

## 3. YAML Configuration

```yaml
apiVersion: kubeproxy.config.k8s.io/v1alpha1
kind: KubeProxyConfiguration
mode: "iptables"
iptables:
  syncPeriod: 30s
  minSyncPeriod: 1s
clusterCIDR: "10.244.0.0/16"
conntrack:
  maxPerCore: 32768
  min: 131072
```

## 4. How does it work?

1. kube-proxy watches the Kubernetes API for Service and Endpoints/EndpointSlice changes.
2. When a Service is created, kube-proxy programs iptables rules (or IPVS entries).
3. These rules intercept traffic destined for the Service ClusterIP.
4. Traffic is DNATed (Destination NAT) to one of the backend Pod IPs.
5. For NodePort Services, kube-proxy adds rules to listen on the node's IP.
6. Rules are periodically synced to handle changes in Endpoints.

## 5. What happens if kube-proxy falls behind in syncing rules?

If kube-proxy cannot sync rules quickly enough (during rapid scaling or frequent deployments), there is a window where traffic may be routed to Pods that no longer exist (causing connection errors) or new Pods may not receive traffic. The syncPeriod and minSyncPeriod settings control how often rules are updated.

## 6. Difference between kube-proxy modes

| Feature | iptables | IPVS | userspace |
|---|---|---|---|
| Performance | Good (up to ~5K services) | Excellent (10K+ services) | Poor |
| Load balancing | Random | rr, lc, dh, sh, sed, nq | Round-robin |
| Implementation | NAT rules | Hash table | Proxy process |
| Latency | Low | Lower | Higher |
| Default | Yes | No (must configure) | Deprecated |

## 7. Important Commands

Check kube-proxy Pods:

```bash
kubectl get pods -n kube-system -l k8s-app=kube-proxy
```

View kube-proxy logs:

```bash
kubectl logs -n kube-system -l k8s-app=kube-proxy
```

Check kube-proxy configuration:

```bash
kubectl get configmap kube-proxy -n kube-system -o yaml
```

View iptables rules created by kube-proxy:

```bash
iptables -t nat -L KUBE-SERVICES -n
```

Switch to IPVS mode:

```bash
kubectl edit configmap kube-proxy -n kube-system
# Change mode to "ipvs"
kubectl rollout restart daemonset kube-proxy -n kube-system
```

## 8. Interview Questions

**Q1. What is the role of kube-proxy in Kubernetes?**
kube-proxy implements the Service abstraction by programming network rules (iptables or IPVS) on each node that redirect traffic from Service virtual IPs to actual Pod endpoints.

**Q2. What is the default mode of kube-proxy?**
The default mode is iptables. It creates NAT rules for each Service and Endpoint. For large clusters, IPVS mode is recommended for better performance.

**Q3. How does kube-proxy handle session affinity?**
When sessionAffinity is set to ClientIP on a Service, kube-proxy creates iptables rules with the --persistent flag or IPVS with timeout, ensuring the same client IP is always routed to the same backend Pod.

**Q4. What is the relationship between kube-proxy and EndpointSlices?**
EndpointSlices replaced Endpoints for better scalability. kube-proxy watches EndpointSlice resources to learn which Pods back a Service and updates its routing rules accordingly.

**Q5. How do you troubleshoot kube-proxy issues?**
Check kube-proxy Pod logs, verify the ConfigMap configuration, inspect iptables or IPVS rules on the node, verify EndpointSlices exist for the Service, and ensure kube-proxy has API server connectivity.
