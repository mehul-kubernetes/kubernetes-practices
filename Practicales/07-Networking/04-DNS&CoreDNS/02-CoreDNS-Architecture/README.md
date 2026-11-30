# CoreDNS Architecture

## 1. What is CoreDNS Architecture?

CoreDNS is a flexible, plugin-based DNS server written in Go that serves as the default cluster DNS in Kubernetes since v1.13. Its architecture is built around a chain of plugins where each plugin handles a specific function like caching, forwarding, logging, or serving Kubernetes records.

## 2. Why do we need to understand CoreDNS Architecture?

Understanding CoreDNS architecture helps in troubleshooting DNS issues, tuning performance, adding custom DNS rules, and extending DNS functionality. It is a common topic in CKA exams and essential for cluster administration.

| Aspect | Importance |
|---|---|
| Plugin chain | Controls DNS processing pipeline |
| Corefile | Central configuration file |
| Caching | Performance optimization |
| Health checks | Ensures DNS availability |

## 3. YAML Configuration

CoreDNS Corefile as a ConfigMap:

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
        health {
           lameduck 5s
        }
        ready
        kubernetes cluster.local in-addr.arpa ip6.arpa {
           pods insecure
           fallthrough in-addr.arpa ip6.arpa
           ttl 30
        }
        prometheus :9153
        forward . /etc/resolv.conf {
           max_concurrent 1000
        }
        cache 30
        loop
        reload
        loadbalance
    }
```

## 4. How does it work?

1. CoreDNS reads its configuration from the Corefile (stored as a ConfigMap).
2. Each server block in the Corefile defines a DNS zone and its plugin chain.
3. When a DNS query arrives, it passes through plugins in order: errors, health, kubernetes, cache, forward.
4. The kubernetes plugin watches the API server for Services and Endpoints.
5. If the query matches a cluster domain, the kubernetes plugin returns the answer.
6. If not, the forward plugin sends the query to upstream DNS servers.

## 5. What happens if the CoreDNS ConfigMap is misconfigured?

If the Corefile has syntax errors, CoreDNS Pods will crash or fail to reload. DNS resolution stops for the entire cluster. The reload plugin detects Corefile changes and applies them without restart, but syntax errors prevent loading. Always validate the Corefile before applying changes.

## 6. Difference between CoreDNS plugins

| Plugin | Purpose |
|---|---|
| kubernetes | Serves DNS records for Services and Pods |
| forward | Forwards non-cluster queries to upstream DNS |
| cache | Caches DNS responses for performance |
| errors | Logs DNS errors |
| health | Provides health check endpoint on :8080 |
| ready | Provides readiness check endpoint on :8181 |
| prometheus | Exposes DNS metrics on :9153 |
| loop | Detects and stops forwarding loops |
| reload | Auto-reloads Corefile on changes |
| loadbalance | Randomizes DNS answer order |

## 7. Important Commands

View CoreDNS configuration:

```bash
kubectl get configmap coredns -n kube-system -o yaml
```

Check CoreDNS Deployment:

```bash
kubectl get deployment coredns -n kube-system
```

View CoreDNS logs:

```bash
kubectl logs -n kube-system -l k8s-app=kube-dns
```

Check CoreDNS metrics:

```bash
kubectl port-forward -n kube-system svc/kube-dns 9153:9153
curl localhost:9153/metrics
```

Restart CoreDNS:

```bash
kubectl rollout restart deployment coredns -n kube-system
```

## 8. Interview Questions

**Q1. What is a Corefile in CoreDNS?**
The Corefile is CoreDNS's configuration file. It defines server blocks with zones and plugin chains. In Kubernetes, it is stored as a ConfigMap named coredns in the kube-system namespace.

**Q2. What plugins are essential for Kubernetes DNS?**
The kubernetes plugin (serves cluster DNS records), forward plugin (handles external queries), cache plugin (improves performance), and health/ready plugins (for liveness and readiness probes).

**Q3. How does CoreDNS handle external DNS queries?**
The forward plugin sends queries that do not match the cluster domain (cluster.local) to upstream DNS servers defined in /etc/resolv.conf on the node or explicitly configured in the Corefile.

**Q4. How can you add custom DNS entries in CoreDNS?**
Add a hosts plugin block in the Corefile to define static DNS entries, or use the rewrite plugin for query rewriting. Changes to the ConfigMap are auto-reloaded by the reload plugin.

**Q5. What is the loop plugin and why is it important?**
The loop plugin detects DNS forwarding loops where CoreDNS forwards to itself. It prevents infinite loops that would crash the DNS service and consume resources. If a loop is detected, CoreDNS shuts down.
