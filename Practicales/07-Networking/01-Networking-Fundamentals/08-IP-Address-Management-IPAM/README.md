# IP Address Management (IPAM)

## 1. What is IPAM in Kubernetes?

IP Address Management (IPAM) is the mechanism responsible for allocating, tracking, and releasing IP addresses for Pods and Nodes in a Kubernetes cluster.

In Kubernetes, IPAM operates at two main levels:
- **Node/Cluster Pod CIDR allocation** (assigning a Pod CIDR block to each Node, typically via `kube-controller-manager`)
- **CNI IPAM plugins** (assigning an individual IP address from the node's subnet or pool to each Pod when it is created, and freeing it when the Pod is deleted)

## 2. Why do we need IPAM?

Every Pod in a Kubernetes cluster requires a unique IP address within the cluster network.

Without proper IPAM:
- Multiple Pods on the same or different nodes could receive duplicate IP addresses, breaking routing.
- Exhausted IP pools would block new Pods from starting.
- Deleted Pods would leak IP addresses instead of returning them to the available pool.

IPAM ensures conflict-free IP assignment and automatic reclamation across dynamic Pod lifecycles.

## 3. Configuration / Example

A CNI configuration file in `/etc/cni/net.d/` delegates IP allocation to an IPAM plugin such as `host-local`:

```json
{
  "cniVersion": "0.4.0",
  "name": "mynet",
  "type": "bridge",
  "bridge": "cni0",
  "isGateway": true,
  "ipMasq": true,
  "ipam": {
    "type": "host-local",
    "subnet": "10.244.1.0/24",
    "routes": [
      { "dst": "0.0.0.0/0" }
    ]
  }
}
```

In `kube-controller-manager`, cluster-wide Pod CIDR allocation per node is configured with:

```yaml
spec:
  containers:
    - name: kube-controller-manager
      command:
        - kube-controller-manager
        - --allocate-node-cidrs=true
        - --cluster-cidr=10.244.0.0/16
        - --node-cidr-mask-size=24
```

## 4. How does it work?

1. When a Node joins the cluster and `--allocate-node-cidrs=true` is enabled, `kube-controller-manager` assigns a slice (e.g., `10.244.1.0/24` from `10.244.0.0/16`) to `node.spec.podCIDR`.
2. When a Pod is scheduled onto a node, `kubelet` invokes the CNI plugin specified in `/etc/cni/net.d/`.
3. The CNI plugin calls its configured `ipam` plugin (such as `host-local`, `calico-ipam`, or `weave-ipam`).
4. For `host-local`, the plugin checks local state files (under `/var/lib/cni/networks/<network-name>/`), picks an unused IP from the node's subnet, and records the container ID.
5. The CNI plugin assigns that IP to the Pod's `eth0` interface and returns the result to `kubelet`.
6. When the Pod is deleted, CNI `DEL` is invoked and the IPAM plugin releases the IP back into the pool.

## 5. What happens if the IPAM IP pool on a node is exhausted?

Suppose a node has a `/24` Pod CIDR (about 254 usable IPs) or a small IPAM block, and all IPs are allocated or leaked.

- Existing running Pods continue to work normally.
- Any new Pod scheduled onto that node fails during network setup and stays in `ContainerCreating`.
- `kubectl describe pod <name>` reports a CNI IPAM error such as `failed to allocate for range 0: no IP addresses available in range set`.
- Recovery requires deleting unused Pods, cleaning up stale CNI IP lease files if leaked, or expanding the node/cluster Pod CIDR configuration.

## 6. Difference between IPAM Plugins

| IPAM Type | Scope | State Storage | Common Use Case |
|---|---|---|---|
| `host-local` | Single node | Local files on node (`/var/lib/cni/networks/`) | Bridge / Flannel CNI with per-node `podCIDR` |
| `dhcp` | External LAN/subnet | External DHCP server | Bare-metal / `macvlan` where external DHCP assigns IPs |
| `calico-ipam` | Cluster-wide dynamic blocks | Kubernetes API / etcd datastore | Calico clusters needing flexible block borrowing |
| `weave-ipam` | Cluster-wide consensus | Distributed ring among Weave peers | Weave Net clusters without static `podCIDR` |

## 7. Important Commands

Check the Pod CIDR assigned to each node:

```bash
kubectl get nodes -o custom-columns=NAME:.metadata.name,PODCIDR:.spec.podCIDR
```

Inspect detailed node CIDR and IP addresses:

```bash
kubectl describe node <node-name>
```

Check Pod IPs across all namespaces:

```bash
kubectl get pods -A -o wide
```

Check the CNI and IPAM configuration on a node:

```bash
cat /etc/cni/net.d/*.conf*
```

Check `host-local` allocated IPs on a node:

```bash
ls -la /var/lib/cni/networks/
```

Check `kube-controller-manager` CIDR flags:

```bash
kubectl get pod -n kube-system -l component=kube-controller-manager -o yaml | grep -E "cluster-cidr|node-cidr-mask-size|allocate-node-cidrs"
```

## 8. Interview Questions

**Q1. What is the role of IPAM in Kubernetes networking?**

IPAM allocates unique IP addresses to Pods when they are created and reclaims those IP addresses when Pods are deleted.

**Q2. What is the difference between `host-local` and `dhcp` CNI IPAM plugins?**

`host-local` manages a static local IP range per node on disk, whereas `dhcp` requests IP leases from an external DHCP server on the network.

**Q3. Which Kubernetes component assigns `podCIDR` to each node?**

`kube-controller-manager` assigns per-node Pod CIDRs when `--allocate-node-cidrs=true` and `--cluster-cidr` are configured.

**Q4. Where does `host-local` IPAM store allocated Pod IPs on a node?**

Under `/var/lib/cni/networks/<network-name>/` as files named after each allocated IP containing the container ID.

**Q5. What error symptom appears if a node runs out of Pod IPs in IPAM?**

New Pods on that node remain in `ContainerCreating` and `kubectl describe pod` shows a `FailedCreatePodSandBox` event indicating no IP addresses are available.
