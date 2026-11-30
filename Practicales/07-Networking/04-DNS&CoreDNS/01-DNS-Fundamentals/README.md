# DNS Fundamentals in Kubernetes

## 1. What is DNS in Kubernetes?

DNS (Domain Name System) in Kubernetes provides name resolution for Services and Pods within the cluster. Instead of using IP addresses, Pods can reach Services by their DNS name such as my-service.my-namespace.svc.cluster.local. CoreDNS is the default DNS server in Kubernetes.

## 2. Why do we need DNS in Kubernetes?

Pod and Service IPs are ephemeral and change frequently. DNS provides stable, human-readable names that automatically resolve to current IPs. Without DNS, applications would need to hard-code IP addresses, making the system fragile and difficult to manage.

| Without DNS | With DNS |
|---|---|
| Must use IP addresses | Use service names |
| Breaks when Pods restart | Automatically updates |
| Hard-coded configurations | Dynamic resolution |
| No cross-namespace discovery | Full service discovery |

## 3. YAML Configuration

Pod DNS configuration example:

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: dns-test
spec:
  containers:
    - name: test
      image: busybox
      command: ["sleep", "3600"]
  dnsPolicy: ClusterFirst
  dnsConfig:
    nameservers:
      - 10.96.0.10
    searches:
      - default.svc.cluster.local
      - svc.cluster.local
      - cluster.local
```

## 4. How does it work?

1. CoreDNS runs as a Deployment in kube-system namespace.
2. A Service named kube-dns exposes CoreDNS on a ClusterIP (typically 10.96.0.10).
3. Each Pod's /etc/resolv.conf is configured to use this ClusterIP as nameserver.
4. When a Pod looks up a service name, the query goes to CoreDNS.
5. CoreDNS looks up the Service in the Kubernetes API and returns the ClusterIP.
6. For headless Services, CoreDNS returns individual Pod IPs.

## 5. What happens if CoreDNS is down?

If CoreDNS Pods are down, DNS resolution fails for all new queries. Pods cannot resolve Service names to IPs, causing application connectivity failures. Cached DNS entries may continue working temporarily. External DNS resolution also fails unless dnsPolicy is set to Default. The cluster effectively becomes non-functional for service discovery.

## 6. Difference between DNS record types in Kubernetes

| Record Type | Format | Resolves To |
|---|---|---|
| Service A record | my-svc.ns.svc.cluster.local | ClusterIP |
| Headless Service | my-svc.ns.svc.cluster.local | Pod IPs directly |
| Pod A record | pod-ip.ns.pod.cluster.local | Pod IP |
| SRV record | _port._proto.my-svc.ns.svc.cluster.local | Port and hostname |

## 7. Important Commands

Check CoreDNS Pods:

```bash
kubectl get pods -n kube-system -l k8s-app=kube-dns
```

Test DNS resolution from a Pod:

```bash
kubectl exec -it dns-test -- nslookup kubernetes.default
```

Check Pod DNS configuration:

```bash
kubectl exec -it dns-test -- cat /etc/resolv.conf
```

View CoreDNS ConfigMap:

```bash
kubectl get configmap coredns -n kube-system -o yaml
```

Check CoreDNS logs:

```bash
kubectl logs -n kube-system -l k8s-app=kube-dns
```

## 8. Interview Questions

**Q1. What DNS naming format does Kubernetes use for Services?**
Services are accessible as <service-name>.<namespace>.svc.cluster.local. Within the same namespace, just the service name is sufficient.

**Q2. What is the default dnsPolicy for Pods?**
The default dnsPolicy is ClusterFirst, which means DNS queries are first sent to CoreDNS. If the query does not match a cluster domain, it is forwarded to the upstream nameserver configured on the node.

**Q3. What is the difference between ClusterFirst and Default dnsPolicy?**
ClusterFirst sends queries to CoreDNS first for cluster service discovery. Default uses the DNS settings from the node's /etc/resolv.conf, bypassing CoreDNS entirely.

**Q4. How does DNS work for headless Services?**
For headless Services (clusterIP: None), DNS returns the IP addresses of all Pods backing the Service instead of a single ClusterIP. This enables direct Pod-to-Pod communication.

**Q5. What happens to DNS when a Service is deleted?**
The DNS record is removed from CoreDNS. Any Pod trying to resolve that service name will get an NXDOMAIN response. Existing connections using the old IP may continue until they time out.
