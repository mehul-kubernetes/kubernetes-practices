# eBPF in Kubernetes Networking

## 1. What is eBPF?

eBPF (extended Berkeley Packet Filter) is a Linux kernel technology that allows running sandboxed programs in the kernel without modifying kernel source code. In Kubernetes, eBPF is used by CNI plugins like Cilium to handle packet processing, load balancing, and security enforcement with high performance.

## 2. Why do we need eBPF?

eBPF bypasses traditional iptables and kube-proxy, processing packets directly in the kernel with minimal overhead. It provides better performance, lower latency, and advanced features like L7 policy enforcement and deep observability.

| Traditional (iptables) | eBPF |
|---|---|
| Sequential rule evaluation | Hash-based lookups |
| Kernel-to-userspace transitions | In-kernel processing |
| Limited to L3/L4 | L3/L4/L7 capable |
| No built-in observability | Rich observability |
| kube-proxy required | Can replace kube-proxy |

## 3. YAML Configuration

Cilium with eBPF-based kube-proxy replacement:

```yaml
apiVersion: helm.toolkit.fluxcd.io/v2beta1
kind: HelmRelease
metadata:
  name: cilium
  namespace: kube-system
spec:
  values:
    kubeProxyReplacement: true
    k8sServiceHost: <api-server-ip>
    k8sServicePort: "6443"
    bpf:
      masquerade: true
      lbExternalClusterIP: true
    loadBalancer:
      algorithm: maglev
      mode: dsr
```

## 4. How does it work?

1. eBPF programs are loaded into the kernel and attached to network hooks (TC, XDP).
2. When a packet arrives, the eBPF program processes it without leaving kernel space.
3. BPF maps store routing tables, connection state, and policy rules.
4. Service load balancing is done via hash-table lookups in BPF maps.
5. Network policies are enforced by eBPF programs inspecting packet headers.
6. Observability data is collected and exported via perf events or ring buffers.

## 5. What happens if an eBPF program has a bug?

The eBPF verifier checks every program before loading to ensure it terminates, does not access invalid memory, and follows safety rules. Programs that fail verification are rejected. If a loaded program has a logic bug, it may drop or misroute packets, but it cannot crash the kernel.

## 6. Difference between eBPF attachment points

| Attachment Point | Layer | Use Case | Performance |
|---|---|---|---|
| XDP (eXpress Data Path) | Before kernel stack | DDoS mitigation, LB | Highest |
| TC (Traffic Control) | After kernel stack | CNI, policies | High |
| Socket | Socket operations | Per-socket policies | High |
| kprobe/tracepoint | Kernel functions | Observability | Varies |

## 7. Important Commands

Check if eBPF is supported:

```bash
uname -r  # Kernel 4.19+ recommended
```

View loaded eBPF programs:

```bash
bpftool prog list
```

View BPF maps:

```bash
bpftool map list
```

Check Cilium eBPF status:

```bash
cilium status
cilium bpf lb list
```

View eBPF-based Service routing:

```bash
cilium bpf ct list global
```

## 8. Interview Questions

**Q1. What is the eBPF verifier?**
The verifier is a static analysis tool in the kernel that checks eBPF programs before they are loaded. It ensures programs terminate, do not access invalid memory, and follow safety rules, preventing kernel crashes.

**Q2. How does eBPF replace kube-proxy?**
eBPF programs handle Service load balancing directly in the kernel using BPF maps for O(1) lookups. This eliminates the need for iptables rules and the kube-proxy DaemonSet, reducing latency and CPU usage.

**Q3. What is XDP and how is it different from TC?**
XDP (eXpress Data Path) processes packets before they enter the kernel network stack, providing the highest performance. TC (Traffic Control) processes packets after the kernel stack, with more context available but slightly lower performance.

**Q4. What are BPF maps?**
BPF maps are key-value data structures shared between eBPF programs and userspace. They store routing tables, connection tracking entries, policy rules, and metrics. Types include hash maps, arrays, LRU, and ring buffers.

**Q5. What kernel version is required for eBPF in Kubernetes?**
Linux kernel 4.19+ is the minimum for basic eBPF support. Kernel 5.4+ is recommended for full Cilium features. Newer kernels provide better performance and more eBPF capabilities.
