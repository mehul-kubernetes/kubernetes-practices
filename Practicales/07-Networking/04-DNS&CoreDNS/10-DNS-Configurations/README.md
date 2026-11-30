# DNS Configurations

## 1. What is DNS Configuration in Kubernetes?

DNS Configuration in Kubernetes refers to the settings that control how Pods resolve domain names. This includes the dnsConfig field in Pod specs, CoreDNS ConfigMap settings, and resolv.conf parameters like nameservers, search domains, and options.

## 2. Why do we need DNS Configuration?

Default DNS settings work for most workloads, but advanced scenarios require custom configuration. This includes setting specific search domains, controlling query timeouts, reducing DNS query volume with ndots tuning, or pointing to external DNS servers.

| Configuration | Purpose |
|---|---|
| nameservers | Custom DNS server IPs |
| searches | Domain search list |
| ndots | FQDN threshold |
| timeout | Query timeout setting |
| attempts | Retry count |

## 3. YAML Configuration

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: custom-dns
spec:
  dnsPolicy: ClusterFirst
  dnsConfig:
    nameservers:
      - 10.0.0.53
    searches:
      - custom.local
      - mycompany.com
    options:
      - name: ndots
        value: "2"
      - name: timeout
        value: "3"
      - name: attempts
        value: "2"
      - name: single-request-reopen
  containers:
    - name: app
      image: nginx
```

## 4. How does it work?

1. The kubelet reads dnsPolicy and dnsConfig from the Pod spec.
2. It generates /etc/resolv.conf based on the policy.
3. dnsConfig values are merged into the generated resolv.conf.
4. Additional nameservers are prepended to the nameserver list.
5. Additional search domains are appended to the search list.
6. Options are merged with existing options.

## 5. What happens if you set ndots too high or too low?

If ndots is too high (default 5), every short name query generates multiple DNS queries appending each search domain before trying the name as-is. This creates high DNS query volume and latency. If ndots is too low (like 1), Pods may not resolve short Service names correctly because queries are sent as absolute before trying search domains.

## 6. Difference between DNS Configuration options

| Option | Default | Purpose | Impact |
|---|---|---|---|
| ndots | 5 | Dots needed for FQDN | Query volume |
| timeout | 5 | Seconds before timeout | Latency tolerance |
| attempts | 2 | Retry attempts | Reliability |
| single-request-reopen | off | Separate A and AAAA queries | Fixes dual-stack issues |
| rotate | off | Round-robin nameservers | Load distribution |

## 7. Important Commands

View Pod's DNS configuration:

```bash
kubectl exec <pod-name> -- cat /etc/resolv.conf
```

Edit CoreDNS ConfigMap:

```bash
kubectl edit configmap coredns -n kube-system
```

Test DNS with specific options:

```bash
kubectl exec <pod-name> -- nslookup -timeout=2 -retry=1 my-service.default
```

Check DNS query flow:

```bash
kubectl exec <pod-name> -- nslookup -debug my-service
```

## 8. Interview Questions

**Q1. What is ndots and what is its default value in Kubernetes?**
ndots is a resolv.conf option that specifies the number of dots in a query name required for it to be treated as an absolute FQDN. The default in Kubernetes is 5. Names with fewer dots are first resolved by appending search domains.

**Q2. How do you reduce DNS query volume in Kubernetes?**
Lower the ndots value (e.g., to 2), use FQDNs with trailing dots in application code, reduce the number of search domains, and ensure DNS caching is enabled in CoreDNS.

**Q3. What does the single-request-reopen option do?**
It forces glibc to use separate sockets for A (IPv4) and AAAA (IPv6) DNS queries. This fixes issues with some DNS servers that cannot handle both queries on the same socket simultaneously.

**Q4. Can dnsConfig override the nameserver set by dnsPolicy?**
dnsConfig nameservers are prepended to the list, not replaced. The Pod will query custom nameservers first, then fall back to the policy-generated ones. With dnsPolicy: None, only dnsConfig nameservers are used.

**Q5. What is the maximum number of search domains and nameservers allowed?**
Kubernetes allows up to 3 nameservers, 6 search domains (up to 256 characters total), and the resolv.conf file size must not exceed 4096 bytes.
