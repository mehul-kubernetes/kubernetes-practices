# DNS and CoreDNS in Kubernetes

## 1. What is DNS and CoreDNS in Kubernetes?

In Kubernetes, Cluster DNS provides internal name resolution so Pods and Services can discover and communicate with each other using human-readable DNS names instead of ephemeral IP addresses.

**CoreDNS** is the default, flexible, plugin-based DNS server deployed in Kubernetes clusters (usually in the `kube-system` namespace) to handle all in-cluster Service and Pod DNS queries and forward external queries upstream.

It enables automatic discovery for:
- `ClusterIP` Services
- Headless Services and StatefulSet Pods
- ExternalName Services
- External internet domains via upstream resolvers

## 2. Why do we need DNS and CoreDNS in Kubernetes?

Pod IP addresses in Kubernetes are ephemeral—every time a Pod restarts or is rescheduled, it receives a new IP address. Hardcoding IP addresses inside applications breaks communication.

| Target | DNS Record Format | Resolves To |
|---|---|---|
| Service (same namespace) | `<service-name>` | Service ClusterIP |
| Service (FQDN) | `<service-name>.<namespace>.svc.cluster.local` | Service ClusterIP |
| Headless Service | `<service>.<ns>.svc.cluster.local` | All backend Pod IPs |
| StatefulSet Pod | `<pod>.<headless-svc>.<ns>.svc.cluster.local` | Specific Pod IP |

CoreDNS watches the Kubernetes API Server and dynamically creates DNS records as Services and Pods are created or deleted.

## 3. YAML Configuration

CoreDNS is configured via a `ConfigMap` named `coredns` in the `kube-system` namespace containing a `Corefile`:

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

1. When kubelet starts a Pod, it writes `/etc/resolv.conf` inside the container pointing `nameserver` to the `kube-dns` Service IP (typically `10.96.0.10`), along with `search` domains such as `<ns>.svc.cluster.local svc.cluster.local cluster.local`.
2. An application inside a Pod queries a short name like `db-service` or FQDN like `db-service.prod.svc.cluster.local`.
3. The query travels to the `kube-dns` Service, which load-balances across the `coredns` Pods in `kube-system`.
4. CoreDNS processes the query through its `kubernetes` plugin for `cluster.local` domains.
5. If the name does not belong to `cluster.local`, the `fallthrough` or `forward` plugin forwards it to the node's upstream DNS servers (`/etc/resolv.conf`).
6. CoreDNS caches responses (default 30 seconds) and returns the resolved IP to the Pod.

## 5. What happens if CoreDNS Pods are down or misconfigured?

Suppose the `coredns` Deployment in `kube-system` has 0 ready Pods or its `Corefile` has a syntax error.

- Pods cannot resolve Service names (such as `api-service` or `kubernetes.default.svc.cluster.local`).
- Application calls fail with errors like `Could not resolve host` or `Temporary failure in name resolution`.
- External domain lookups from inside Pods also fail because CoreDNS is the Pod's configured nameserver.
- Existing connections using already-cached or direct IP addresses continue working, while new name-based connections fail.

**Important:** Even though CoreDNS replaced `kube-dns` as the default DNS server, the Kubernetes Service in `kube-system` is still named `kube-dns` for backward compatibility.

## 6. Difference between DNS Fundamentals, CoreDNS Architecture and Pod DNS Policies

| Topic | Focus | Key Components |
|---|---|---|
| DNS Fundamentals | How Kubernetes resolves Services, Pods, and search domains | A/AAAA, SRV, CNAME records, `/etc/resolv.conf`, `cluster.local` |
| CoreDNS Architecture | How the DNS server itself runs and is configured | `coredns` Deployment, `kube-dns` Service, `Corefile` plugins |
| Pod `dnsPolicy` | How a Pod decides which DNS server to query | `ClusterFirst` (default), `Default`, `ClusterFirstWithHostNet`, `None` |

## 7. Important Commands

Check CoreDNS Pods and Deployment in `kube-system`:

```bash
kubectl get pods -n kube-system -l k8s-app=kube-dns
kubectl get deploy -n kube-system coredns
```

Check the `kube-dns` Service and its Endpoints:

```bash
kubectl get svc -n kube-system kube-dns
kubectl get endpoints -n kube-system kube-dns
```

View the CoreDNS `Corefile` configuration:

```bash
kubectl get configmap coredns -n kube-system -o yaml
```

Inspect CoreDNS logs for errors or query issues:

```bash
kubectl logs -n kube-system -l k8s-app=kube-dns
```

Test DNS resolution from a temporary Pod:

```bash
kubectl run dns-test --image=busybox:1.28 --rm -it --restart=Never -- nslookup kubernetes.default
```

## 8. Interview Questions

**Q1. What is the default cluster domain suffix in Kubernetes?**

The default cluster domain is `cluster.local`, so Services follow `<service>.<namespace>.svc.cluster.local`.

**Q2. Which Service name and namespace do Pods use to reach CoreDNS?**

Pods send DNS queries to the `kube-dns` Service IP in the `kube-system` namespace (configured in each Pod's `/etc/resolv.conf`).

**Q3. Why does `/etc/resolv.conf` inside a Pod have multiple `search` entries?**

Search paths (`<namespace>.svc.cluster.local`, `svc.cluster.local`, `cluster.local`) allow Pods to resolve Services using short names like `my-svc` (same namespace) or `my-svc.other-ns` (cross-namespace) without typing the full FQDN.

**Q4. Which CoreDNS plugin enables resolution of Kubernetes Services and Pods?**

The `kubernetes` plugin in the `Corefile` connects to the Kubernetes API Server and translates Services and Pods into DNS records.

**Q5. What is the default `dnsPolicy` for a regular Kubernetes Pod?**

The default `dnsPolicy` is `ClusterFirst`, which sends DNS queries to CoreDNS first and forwards non-cluster domains upstream.
