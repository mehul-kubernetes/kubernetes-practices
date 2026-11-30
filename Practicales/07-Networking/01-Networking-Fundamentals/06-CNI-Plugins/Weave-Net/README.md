# Weave Net

## 1. What is Weave Net?

Weave Net is a Container Network Interface (CNI) plugin for Kubernetes that creates a virtual overlay network connecting Pods across all nodes in a cluster.

It deploys a peer-to-peer mesh of agents across nodes using a DaemonSet and handles:
- Pod IP address allocation (built-in IPAM)
- Cross-node Pod-to-Pod routing and encapsulation
- Optional network encryption using IPsec/NaCl
- Kubernetes NetworkPolicy enforcement via `weave-npc`

## 2. Why do we need Weave Net?

By default, Kubernetes requires every Pod to have a unique IP address and communicate with every other Pod across nodes without NAT.

Without a CNI plugin like Weave Net:
- Nodes cannot route Pod traffic to Pods on other nodes.
- Pods remain in `Pending` or `ContainerCreating` state when networking is not ready.
- NetworkPolicy rules have no enforcement engine.

Weave Net solves this with minimal configuration by creating a virtual bridge (`weave`) on each node and interconnecting nodes automatically.

## 3. Configuration / Example

Weave Net runs as a `DaemonSet` in the `kube-system` namespace. You can customize the Pod CIDR using the `IPALLOC_RANGE` environment variable in the DaemonSet manifest:

```yaml
apiVersion: apps/v1
kind: DaemonSet
metadata:
  name: weave-net
  namespace: kube-system
spec:
  selector:
    matchLabels:
      name: weave-net
  template:
    metadata:
      labels:
        name: weave-net
    spec:
      containers:
        - name: weave
          image: ghcr.io/weaveworks/launcher/weave-kube:latest
          env:
            - name: IPALLOC_RANGE
              value: 10.32.0.0/12
          securityContext:
            privileged: true
        - name: weave-npc
          image: ghcr.io/weaveworks/launcher/weave-npc:latest
          securityContext:
            privileged: true
      hostNetwork: true
```

## 4. How does it work?

1. Weave Net runs one `weave-net` Pod per node using a `DaemonSet` with `hostNetwork: true`.
2. On each node, Weave creates a virtual bridge named `weave` and attaches Pod `veth` interfaces to it.
3. Each node's Weave agent discovers peers via the Kubernetes API and forms a mesh network.
4. By default, Weave uses `fastdp` (kernel Open vSwitch datapath with VXLAN) for fast packet forwarding and falls back to `sleeve` (user-space encapsulation) if needed.
5. Its built-in IPAM splits the `IPALLOC_RANGE` CIDR dynamically among peers so each node allocates non-overlapping Pod IPs.
6. The `weave-npc` container programs `iptables` rules to enforce Kubernetes `NetworkPolicy` objects.

## 5. What happens if the Weave Net Pod on a node restarts or fails?

Suppose the `weave-net` Pod on `worker-1` crashes or is deleted.

- Existing Pods on `worker-1` may temporarily lose cross-node connectivity or fail to get new IP allocations for newly scheduled Pods.
- Because Weave Net is managed by a `DaemonSet`, Kubernetes automatically recreates the `weave-net` Pod on `worker-1`.
- Once the `weave` and `weave-npc` containers become `Running`, the node rejoins the peer mesh and Pod networking recovers.
- If `weave-net` stays in `CrashLoopBackOff`, newly created Pods on that node remain stuck in `ContainerCreating` due to CNI errors.

## 6. Difference between Weave Net, Flannel, and Calico

| Feature | Weave Net | Flannel | Calico |
|---|---|---|---|
| Networking Model | Mesh overlay (VXLAN/fastdp or sleeve) | Simple overlay (VXLAN/host-gw) | L3 BGP routing or overlay (IPIP/VXLAN) |
| Built-in IPAM | Yes (distributed consensus) | Yes (per-node subnet via kube-controller) | Yes (block-based IPAM) |
| NetworkPolicy Support | Yes (`weave-npc`) | No (requires another engine) | Yes (native eBPF/iptables) |
| Encryption | Built-in (`WEAVE_PASSWORD`) | No native data-plane encryption | WireGuard support |
| Complexity | Low (auto-mesh) | Very low | Moderate to high |

## 7. Important Commands

Check Weave Net DaemonSet and Pods:

```bash
kubectl get daemonset -n kube-system weave-net
kubectl get pods -n kube-system -l name=weave-net -o wide
```

Check logs of the `weave` and `weave-npc` containers:

```bash
kubectl logs -n kube-system <weave-pod-name> -c weave
kubectl logs -n kube-system <weave-pod-name> -c weave-npc
```

Inspect Weave status and peers from inside a Weave Pod:

```bash
kubectl exec -n kube-system <weave-pod-name> -c weave -- /home/weave/weave --local status
```

Inspect CNI configuration files on a node:

```bash
ls -la /etc/cni/net.d/
cat /etc/cni/net.d/10-weave.conflist
```

Check Pod IPs and node network bridges on a node:

```bash
ip addr show weave
```

## 8. Interview Questions

**Q1. What containers run inside a Weave Net Pod?**

Typically two containers: `weave` (manages the mesh overlay, routing, and IPAM) and `weave-npc` (enforces Kubernetes NetworkPolicies).

**Q2. What is the default IP range used by Weave Net?**

By default, Weave Net uses `10.32.0.0/12`, which can be overridden with the `IPALLOC_RANGE` environment variable.

**Q3. What is the difference between fastdp and sleeve in Weave Net?**

`fastdp` forwards packets directly in the Linux kernel using Open vSwitch VXLAN for higher throughput, while `sleeve` encapsulates packets in user space as a fallback when `fastdp` cannot be used.

**Q4. Does Weave Net support Kubernetes NetworkPolicy?**

Yes. The `weave-npc` (Weave Network Policy Controller) container watches NetworkPolicy resources and updates `iptables` rules on each node.

**Q5. How do you troubleshoot Pods stuck in ContainerCreating with Weave Net?**

Check `kubectl describe pod <pod>` for CNI errors, inspect `kubectl get pods -n kube-system -l name=weave-net`, review `weave` container logs, and verify `/etc/cni/net.d/10-weave.conflist` exists on the node.
