# Custom DNS Entries

## 1. What are Custom DNS Entries?

Custom DNS Entries allow you to add static DNS records to CoreDNS that resolve to specific IP addresses. This is useful for mapping external services, legacy systems, or custom hostnames that are not Kubernetes Services but need to be resolvable from within the cluster.

## 2. Why do we need Custom DNS Entries?

Sometimes Pods need to reach external databases, APIs, or legacy systems by hostname. These systems are not Kubernetes Services so CoreDNS cannot resolve them automatically. Custom DNS entries provide a way to add these mappings without modifying Pod configurations.

| Scenario | Solution |
|---|---|
| External database by hostname | Custom DNS entry |
| Legacy system IP mapping | hosts plugin |
| Internal name aliasing | rewrite plugin |
| Conditional forwarding | forward plugin with zones |

## 3. YAML Configuration

Add custom entries to the CoreDNS ConfigMap using the hosts plugin:

```yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: coredns
  namespace: kube-system
data:
  Corefile: |
    .:53 {
        errors
        health
        ready
        kubernetes cluster.local in-addr.arpa ip6.arpa {
           pods insecure
           fallthrough in-addr.arpa ip6.arpa
        }
        hosts {
           10.0.0.100 database.mycompany.com
           10.0.0.101 api.legacy.internal
           10.0.0.102 cache.internal
           fallthrough
        }
        forward . /etc/resolv.conf
        cache 30
        loop
        reload
        loadbalance
    }
```

## 4. How does it work?

1. The hosts plugin is added to the CoreDNS Corefile.
2. Static hostname-to-IP mappings are defined within the hosts block.
3. When a Pod queries one of these hostnames, CoreDNS matches it in the hosts plugin.
4. The fallthrough directive ensures unmatched queries continue to the next plugin.
5. The reload plugin automatically detects ConfigMap changes and applies them.

## 5. What happens if fallthrough is not set in the hosts plugin?

Without fallthrough, the hosts plugin will return NXDOMAIN for any query that does not match a custom entry, preventing the query from reaching subsequent plugins like kubernetes or forward. This breaks regular Service DNS resolution and external DNS. Always include fallthrough in the hosts plugin.

## 6. Difference between methods for custom DNS

| Method | Scope | Persistence | Use Case |
|---|---|---|---|
| hosts plugin | Cluster-wide | In ConfigMap | Static external hosts |
| ExternalName Service | Per Service | Kubernetes resource | CNAME to external DNS |
| Pod dnsConfig | Per Pod | Pod spec | Pod-specific DNS |
| Stub domains (forward) | Per zone | In ConfigMap | Forwarding to external DNS |

## 7. Important Commands

Edit CoreDNS ConfigMap to add entries:

```bash
kubectl edit configmap coredns -n kube-system
```

Verify custom DNS entry resolves:

```bash
kubectl exec -it test-pod -- nslookup database.mycompany.com
```

Reload CoreDNS after changes:

```bash
kubectl rollout restart deployment coredns -n kube-system
```

Check CoreDNS logs for query:

```bash
kubectl logs -n kube-system -l k8s-app=kube-dns | grep "database.mycompany.com"
```

## 8. Interview Questions

**Q1. How do you add custom DNS records in Kubernetes?**
Add a hosts plugin block in the CoreDNS Corefile (stored as a ConfigMap in kube-system). Define hostname-to-IP mappings and include fallthrough. The reload plugin auto-detects changes.

**Q2. What is the difference between custom DNS entries and ExternalName Services?**
Custom DNS entries in CoreDNS are cluster-wide static A records. ExternalName Services create CNAME records pointing to external DNS names and are managed as Kubernetes resources with namespace scope.

**Q3. What is the fallthrough directive?**
fallthrough tells a plugin to pass unmatched queries to the next plugin in the chain. Without it, unmatched queries return NXDOMAIN and never reach other plugins like kubernetes or forward.

**Q4. Can you forward specific domains to a custom DNS server?**
Yes. Add a separate server block in the Corefile for that domain with its own forward plugin pointing to the custom DNS server. This is called stub domain configuration.

**Q5. How do you verify custom DNS entries are working?**
Run nslookup or dig from a Pod inside the cluster targeting the custom hostname. Check CoreDNS logs for the query. Enable the log plugin in the Corefile for detailed query logging.
