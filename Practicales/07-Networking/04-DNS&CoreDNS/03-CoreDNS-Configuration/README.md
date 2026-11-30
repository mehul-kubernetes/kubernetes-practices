# CoreDNS Configuration

## 1. What is CoreDNS Configuration?

CoreDNS configuration defines how the cluster DNS server resolves domain names, forwards external queries, caches responses, and handles Kubernetes service discovery.

In Kubernetes, CoreDNS is configured through a `ConfigMap` named `coredns` inside the `kube-system` namespace, using a file called `Corefile`.

Common plugins configured in the `Corefile` include:
- `errors`
- `health`
- `ready`
- `kubernetes`
- `prometheus`
- `forward`
- `cache`
- `loop`
- `reload`
- `loadbalance`

## 2. Why do we need CoreDNS Configuration?

By default, CoreDNS provides standard cluster DNS resolution for Pods and Services. However, production clusters often need custom DNS behavior.

Common reasons to modify CoreDNS configuration include:
- Forwarding external DNS queries to corporate or upstream DNS servers
- Configuring custom domain zones (such as `corp.local`)
- Adjusting cache TTL values for better performance
- Enabling query logging for debugging
- Customizing rewrite or hosts entries

| Use Case | Corefile Plugin |
|---|---|
| Cluster service discovery | `kubernetes` |
| External DNS forwarding | `forward` |
| DNS response caching | `cache` |
| Custom static DNS entries | `hosts` |
| Query debugging | `log` |

## 3. YAML Configuration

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

1. CoreDNS runs as a `Deployment` in the `kube-system` namespace.
2. The `coredns` ConfigMap is mounted into the CoreDNS Pods at `/etc/coredns/Corefile`.
3. When CoreDNS starts, it reads the `Corefile` and loads the specified plugins in order for each server block (e.g., `.:53`).
4. When a Pod queries a cluster name like `my-svc.default.svc.cluster.local`, the `kubernetes` plugin resolves it using the Kubernetes API.
5. If the query does not match `cluster.local`, the `forward` plugin sends it to the upstream DNS servers specified in `/etc/resolv.conf` (or a custom IP).
6. With the `reload` plugin enabled, CoreDNS automatically reloads changes made to the `coredns` ConfigMap without restarting the Pods (though Kubernetes ConfigMap volume sync takes around 30-60 seconds).

## 5. What happens if the Corefile has a syntax error?

Suppose you edit the `coredns` ConfigMap and introduce a typo or invalid plugin syntax.

- Existing CoreDNS Pods fail to reload the updated configuration and log errors.
- New or restarted CoreDNS Pods enter `CrashLoopBackOff` because CoreDNS cannot parse the `Corefile`.
- DNS resolution across the cluster may degrade or fail if no healthy CoreDNS Pods remain running.

**Important:** Always back up the existing `coredns` ConfigMap before editing it, and verify CoreDNS Pod logs immediately after applying changes.

## 6. Difference between CoreDNS ConfigMap, Deployment and Service

| Resource | Namespace | Purpose |
|---|---|---|
| ConfigMap (`coredns`) | `kube-system` | Stores the `Corefile` rules and plugin configuration |
| Deployment (`coredns`) | `kube-system` | Manages the CoreDNS Pod replicas that serve DNS requests |
| Service (`kube-dns`) | `kube-system` | Provides a stable ClusterIP for Pods to reach CoreDNS |

## 7. Important Commands

View the CoreDNS ConfigMap:

```bash
kubectl get configmap coredns -n kube-system -o yaml
```

Edit the CoreDNS configuration directly:

```bash
kubectl edit configmap coredns -n kube-system
```

Check CoreDNS Pods:

```bash
kubectl get pods -n kube-system -l k8s-app=kube-dns
```

View CoreDNS logs to verify configuration reload or errors:

```bash
kubectl logs -n kube-system -l k8s-app=kube-dns
```

Restart CoreDNS Pods after making changes (if immediate reload is needed):

```bash
kubectl rollout restart deployment coredns -n kube-system
```

## 8. Interview Questions

**Q1. Where is CoreDNS configuration stored in Kubernetes?**

It is stored in the `coredns` ConfigMap inside the `kube-system` namespace under the `Corefile` key.

**Q2. What does the `kubernetes` plugin in Corefile do?**

It enables CoreDNS to watch Kubernetes Services and Endpoints/EndpointSlices via the API server and resolve cluster domain names like `cluster.local`.

**Q3. What is the role of the `forward` plugin in CoreDNS?**

It forwards DNS queries that CoreDNS cannot answer locally (such as external internet domains) to upstream DNS servers like `/etc/resolv.conf`, `8.8.8.8`, or a corporate DNS server.

**Q4. Do you need to restart CoreDNS Pods after editing the `coredns` ConfigMap?**

Not necessarily, if the `reload` plugin is enabled in the `Corefile`, CoreDNS automatically detects and reloads the updated file once kubelet syncs the ConfigMap volume. However, `kubectl rollout restart deployment/coredns -n kube-system` applies changes immediately.

**Q5. What does the `loop` plugin do in CoreDNS?**

It detects simple forwarding loops (where CoreDNS forwards queries back to itself) and halts the CoreDNS process if a loop is detected to prevent infinite DNS traffic.
