# CNI Plugins

## 1. What are CNI Plugins?

CNI Plugins are executable binaries that implement the Container Network Interface specification. They handle the actual work of configuring Pod networking including IP allocation, interface creation, routing, and optionally network policy enforcement. Kubernetes supports a wide range of CNI plugins such as Calico, Flannel, Cilium, and Weave Net.

## 2. Why do we need CNI Plugins?

Kubernetes delegates all networking to CNI plugins. Without a CNI plugin installed, the cluster cannot assign IPs to Pods or enable any network communication. Different plugins offer different features such as network policies, encryption, observability, and performance characteristics, allowing administrators to choose based on their requirements.

| Requirement | Recommended Plugin |
|---|---|
| Simple setup, no network policies | Flannel |
| Network policies + BGP routing | Calico |
| eBPF-based high performance | Cilium |
| Easy encryption built-in | Weave Net |

## 3. YAML Configuration

Installing a CNI plugin is usually done via kubectl apply. Example Flannel installation:

```yaml
apiVersion: apps/v1
kind: DaemonSet
metadata:
  name: kube-flannel-ds
  namespace: kube-flannel
spec:
  selector:
    matchLabels:
      app: flannel
  template:
    metadata:
      labels:
        app: flannel
    spec:
      hostNetwork: true
      containers:
        - name: kube-flannel
          image: flannel/flannel:v0.22.0
          args:
            - --ip-masq
            - --kube-subnet-mgr
```

## 4. How does it work?

1. The CNI plugin is installed as a DaemonSet so it runs on every node.
2. It places its binary in /opt/cni/bin/ and configuration in /etc/cni/net.d/.
3. When kubelet creates a Pod, it invokes the CNI binary with ADD command.
4. The plugin creates a veth pair, assigns an IP, and sets up routing.
5. When a Pod is deleted, kubelet calls the CNI binary with DEL command to clean up.

## 5. What happens if you install two CNI plugins?

If two CNI plugins are installed, the kubelet uses the configuration file that comes first alphabetically in /etc/cni/net.d/. This can cause conflicts, inconsistent networking, or Pods getting IPs from the wrong plugin. Only one CNI plugin should be active at a time.

## 6. Difference between major CNI Plugins

| Feature | Calico | Flannel | Cilium | Weave Net |
|---|---|---|---|---|
| Network Policy | Full support | None | Advanced (L3-L7) | Basic |
| Routing | BGP, VXLAN, IPIP | VXLAN only | VXLAN, native, eBPF | VXLAN |
| Performance | High | Moderate | Highest (eBPF) | Moderate |
| Observability | Basic | None | Hubble UI | Basic |
| Encryption | WireGuard | None | IPsec, WireGuard | IPsec |
| Complexity | Medium | Low | High | Low |

## 7. Important Commands

Install Calico CNI:

```bash
kubectl apply -f https://raw.githubusercontent.com/projectcalico/calico/v3.26.0/manifests/calico.yaml
```

Install Flannel CNI:

```bash
kubectl apply -f https://raw.githubusercontent.com/flannel-io/flannel/master/Documentation/kube-flannel.yml
```

Check installed CNI Pods:

```bash
kubectl get pods -n kube-system | grep -E "calico|flannel|cilium|weave"
```

View CNI config on a node:

```bash
cat /etc/cni/net.d/*.conflist
```

## 8. Interview Questions

**Q1. What is the difference between CNI and CNI Plugin?**
CNI is the specification that defines how container runtimes should configure networking. A CNI plugin is the actual binary that implements that specification, such as Calico, Flannel, or Cilium.

**Q2. Can Kubernetes work without a CNI plugin?**
No. Without a CNI plugin, Pods cannot get IP addresses, nodes show NetworkNotReady, and new Pods remain in ContainerCreating state. The cluster is non-functional for workloads.

**Q3. How do you choose a CNI plugin?**
Consider requirements: Flannel for simplicity, Calico for network policies and BGP routing, Cilium for eBPF performance and L7 policies, Weave Net for easy encryption. Production clusters typically use Calico or Cilium.

**Q4. Where does the CNI plugin store its binaries?**
CNI plugin binaries are stored in /opt/cni/bin/ on each node. The kubelet is configured with --cni-bin-dir to point to this location.

**Q5. How do you troubleshoot CNI issues?**
Check CNI Pod logs with kubectl logs, verify configuration files in /etc/cni/net.d/, ensure binaries exist in /opt/cni/bin/, check node conditions for NetworkNotReady, and verify Pod CIDR allocation.
