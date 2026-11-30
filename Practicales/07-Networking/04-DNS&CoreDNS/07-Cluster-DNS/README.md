# Cluster DNS

## 1. What is Cluster DNS?

Cluster DNS is the built-in Kubernetes DNS infrastructure (powered by CoreDNS) that provides authoritative name resolution for Services and Pods within a Kubernetes cluster.

By default, Cluster DNS uses the cluster domain `cluster.local`, runs CoreDNS Pods in `kube-system`, and exposes them through the `kube-dns` Service.

Key components of Cluster DNS:
- CoreDNS `Deployment` (`coredns` in `kube-system`)
- Cluster DNS `Service` (`kube-dns` in `kube-system`)
- CoreDNS `ConfigMap` (`coredns` in `kube-system`)
- RBAC permissions (`ClusterRole` and `ClusterRoleBinding` for `system:coredns`)
- Kubelet flags (`--cluster-dns` and `--cluster-domain`)

## 2. Why do we need Cluster DNS?

Without Cluster DNS, Pods would have to rely on environment variables injected at Pod startup or manual IP discovery, which breaks when Services are created after Pods or when Pods move across nodes.

Cluster DNS enables:
- Dynamic service discovery across the entire cluster
- Stable naming with default domain `cluster.local`
- Automatic Pod `/etc/resolv.conf` configuration by kubelet
- Seamless fallback to upstream DNS for external domains

| Component | Default Value |
|---|---|
| DNS Server Software | CoreDNS |
| Service Name | `kube-dns` |
| Namespace | `kube-system` |
| Cluster Domain | `cluster.local` |
| DNS Ports | `53/UDP`, `53/TCP` |

## 3. YAML Configuration

```yaml
apiVersion: v1
kind: Service
metadata:
  name: kube-dns
  namespace: kube-system
  labels:
    k8s-app: kube-dns
    kubernetes.io/cluster-service: "true"
    kubernetes.io/name: CoreDNS
spec:
  selector:
    k8s-app: kube-dns
  clusterIP: 10.96.0.10
  ports:
    - name: dns
      port: 53
      protocol: UDP
    - name: dns-tcp
      port: 53
      protocol: TCP
    - name: metrics
      port: 9153
      protocol: TCP
```

## 4. How does it work?

1. During cluster initialization (e.g., `kubeadm init`), Kubernetes deploys CoreDNS and creates the `kube-dns` Service with a fixed ClusterIP (commonly `10.96.0.10`, the 10th IP of the service CIDR).
2. On every node, `kubelet` is configured with `--cluster-dns=10.96.0.10` and `--cluster-domain=cluster.local` (often via `/var/lib/kubelet/config.yaml`).
3. When a Pod starts with the default `dnsPolicy: ClusterFirst`, kubelet populates the container's `/etc/resolv.conf` with `nameserver 10.96.0.10`.
4. Any DNS query made by the application goes to `10.96.0.10:53`, which kube-proxy forwards to one of the CoreDNS Pods.
5. CoreDNS resolves `cluster.local` queries internally and forwards external queries to upstream DNS servers.

## 5. What happens if the Cluster DNS Service or CoreDNS Pods are down?

Suppose all CoreDNS Pods are deleted or the `kube-dns` Service has no endpoints.

- Pods cannot resolve Kubernetes Service names (e.g., `my-svc.default.svc.cluster.local`).
- Pods using `dnsPolicy: ClusterFirst` also fail to resolve external domains (e.g., `google.com`), because CoreDNS handles forwarding.
- Existing network connections that already resolved IP addresses continue to work until they need a fresh DNS lookup.

**Important:** CoreDNS usually runs with at least 2 replicas and PodAntiAffinity or topology spread constraints for high availability.

## 6. Difference between kube-dns and CoreDNS

| Feature | kube-dns (Legacy) | CoreDNS (Current Default) |
|---|---|---|
| Architecture | Multiple containers (`kubedns`, `dnsmasq`, `sidecar`) | Single container, single binary |
| Configuration | Command-line flags and basic ConfigMap | Modular `Corefile` with plugins |
| Performance & Memory | Higher memory footprint | Lightweight and extensible |
| Status | Deprecated / replaced since K8s 1.13 | Default cluster DNS server |

## 7. Important Commands

Check the Cluster DNS Service (`kube-dns`) and its endpoints:

```bash
kubectl get svc,ep kube-dns -n kube-system
```

Check CoreDNS Deployment and Pods:

```bash
kubectl get deployment,pods -n kube-system -l k8s-app=kube-dns
```

Check kubelet DNS configuration on a node (if SSH access is available):

```bash
grep -E "clusterDNS|clusterDomain" /var/lib/kubelet/config.yaml
```

Test Cluster DNS resolution from a temporary Pod:

```bash
kubectl run dns-check --image=busybox:1.28 --rm -it --restart=Never -- nslookup kubernetes.default.svc.cluster.local
```

## 8. Interview Questions

**Q1. What is the name of the Kubernetes Service that exposes CoreDNS?**

`kube-dns` in the `kube-system` namespace (kept as `kube-dns` for backward compatibility even though CoreDNS replaced kube-dns).

**Q2. How does a Pod know the IP address of the Cluster DNS server?**

The `kubelet` reads `clusterDNS` from its configuration and writes that IP as the `nameserver` in each Pod's `/etc/resolv.conf`.

**Q3. What is the default cluster domain in Kubernetes?**

`cluster.local`.

**Q4. Which ports does Cluster DNS listen on?**

Port `53` on both `UDP` (standard queries) and `TCP` (large responses / zone transfers), plus port `9153/TCP` for Prometheus metrics.

**Q5. How do you verify that Cluster DNS is working properly?**

Run a test Pod and query `kubernetes.default.svc.cluster.local` using `nslookup` or `dig` to confirm it resolves to the Kubernetes API ClusterIP.
