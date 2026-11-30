# resolv.conf in Kubernetes

## 1. What is resolv.conf?

`/etc/resolv.conf` is the standard Linux DNS resolver configuration file that tells a container or host which DNS servers (`nameserver`), search suffixes (`search`), and resolver options (`options`) to use when resolving domain names.

In Kubernetes, `kubelet` automatically generates and mounts `/etc/resolv.conf` into every Pod container based on the Pod's `dnsPolicy`, `dnsConfig`, and the node's kubelet settings.

Default Pod `/etc/resolv.conf` example:
```text
nameserver 10.96.0.10
search default.svc.cluster.local svc.cluster.local cluster.local
options ndots:5
```

## 2. Why do we need resolv.conf?

Applications inside containers do not directly know about Kubernetes Services or the `cluster.local` domain. They rely on the OS C library (`glibc` or `musl`) reading `/etc/resolv.conf` to resolve hostnames.

`/etc/resolv.conf` controls:
- Which DNS server IP receives queries (`nameserver`)
- How short names like `my-svc` expand into FQDNs (`search`)
- How many dots a hostname must contain before trying absolute resolution (`ndots`)

| Directive | Purpose | Example |
|---|---|---|
| `nameserver` | IP address of the DNS server | `10.96.0.10` |
| `search` | List of domain suffixes appended to short names | `default.svc.cluster.local svc.cluster.local cluster.local` |
| `options` | Tuning parameters like `ndots`, `timeout`, `attempts` | `options ndots:5` |

## 3. Configuration Example

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: resolv-demo
  namespace: default
spec:
  dnsPolicy: ClusterFirst
  containers:
    - name: busybox
      image: busybox:1.28
      command: ["sleep", "3600"]
```

Resulting `/etc/resolv.conf` inside `resolv-demo`:

```text
search default.svc.cluster.local svc.cluster.local cluster.local
nameserver 10.96.0.10
options ndots:5
```

## 4. How does it work?

1. When `kubelet` creates a Pod sandbox, it inspects the Pod's `dnsPolicy` and optional `dnsConfig`.
2. For `ClusterFirst` (default), kubelet sets `nameserver` to the cluster DNS IP (`10.96.0.10`).
3. Kubelet populates `search` with `<pod-namespace>.svc.cluster.local`, `svc.cluster.local`, and `cluster.local` (plus any node search domains, up to Linux limits).
4. Kubelet adds `options ndots:5`.
5. When an app queries `api.example.com` (2 dots, which is less than `ndots:5`), the resolver first tries `api.example.com.default.svc.cluster.local`, `api.example.com.svc.cluster.local`, and `api.example.com.cluster.local` before finally querying `api.example.com.` as an absolute domain.
6. If `dnsPolicy: Default` is used, kubelet copies or inherits the node's upstream `/etc/resolv.conf` (not Cluster DNS).

## 5. What happens if `ndots:5` causes excessive DNS queries?

Suppose an application makes frequent requests to an external domain like `api.stripe.com` (2 dots).

- Because `2 < 5` (`ndots:5`), every lookup triggers 3 internal search queries (`api.stripe.com.default.svc.cluster.local`, `api.stripe.com.svc.cluster.local`, `api.stripe.com.cluster.local`) returning `NXDOMAIN` before resolving `api.stripe.com.`.
- This multiplies DNS traffic to CoreDNS and adds latency.
- You can reduce this overhead by appending a trailing dot (`api.stripe.com.`) in application URLs or lowering `ndots` via `spec.dnsConfig.options` (e.g., `ndots:2`).

**Important:** Linux `/etc/resolv.conf` has system limits (historically max 3 `nameserver` entries and 6 `search` domains, or 256 characters in older glibc), so Kubernetes warns or truncates if too many entries are configured.

## 6. Difference between Node `/etc/resolv.conf` and Pod `/etc/resolv.conf`

| Feature | Node `/etc/resolv.conf` | Pod `/etc/resolv.conf` (`ClusterFirst`) |
|---|---|---|
| Managed By | OS / systemd-resolved / NetworkManager | `kubelet` |
| Nameserver | ISP, VPC, or corporate DNS (e.g. `8.8.8.8`) | Cluster DNS Service IP (e.g. `10.96.0.10`) |
| Search Domains | Host/cloud VPC domain | `<ns>.svc.cluster.local svc.cluster.local cluster.local` |
| Used By CoreDNS | Forwarded to via `forward . /etc/resolv.conf` | Pods send queries to CoreDNS, not directly to node DNS |

## 7. Important Commands

Inspect `/etc/resolv.conf` inside a running Pod:

```bash
kubectl exec resolv-demo -- cat /etc/resolv.conf
```

Inspect `/etc/resolv.conf` on a Kubernetes node (when troubleshooting CoreDNS upstream forwarding):

```bash
cat /etc/resolv.conf
```

Check systemd-resolved upstream file if the node uses `127.0.0.53`:

```bash
cat /run/systemd/resolve/resolv.conf
```

Check kubelet's `--resolv-conf` flag or config:

```bash
grep resolvConf /var/lib/kubelet/config.yaml
```

## 8. Interview Questions

**Q1. Who creates `/etc/resolv.conf` inside a Kubernetes Pod?**

The `kubelet` on the node generates it based on the Pod's `dnsPolicy`, `dnsConfig`, and kubelet's `--cluster-dns` and `--cluster-domain` settings.

**Q2. What does `options ndots:5` mean in a Pod's `/etc/resolv.conf`?**

It means any domain name with fewer than 5 dots is treated as relative first, so the resolver appends each `search` domain before trying the domain as an absolute name.

**Q3. Why does CoreDNS sometimes enter `CrashLoopBackOff` with a loop error related to `/etc/resolv.conf`?**

If the node's `/etc/resolv.conf` contains `127.0.0.53` (systemd-resolved stub) or `127.0.0.1`, CoreDNS forwarding to `/etc/resolv.conf` loops back to itself on localhost. Kubelet handles this by pointing `--resolv-conf` to `/run/systemd/resolve/resolv.conf`.

**Q4. Can you manually edit `/etc/resolv.conf` inside a running Pod?**

Even if modified inside the container, changes are ephemeral and lost on container restart. To customize it properly, use `spec.dnsPolicy` and `spec.dnsConfig` in the Pod manifest.

**Q5. How do you avoid unnecessary search-domain lookups for external domains?**

Either use a trailing dot on external FQDNs (e.g., `example.com.`) or set a lower `ndots` value (such as `ndots:2`) in the Pod's `spec.dnsConfig.options`.
