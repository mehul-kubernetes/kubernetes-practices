# Network Namespaces

## 1. What is a Network Namespace?

A network namespace (`netns`) is a Linux kernel feature that isolates network resources so each namespace gets its own independent network stack.

Each network namespace has its own:
- Network interfaces (`lo`, `eth0`, `veth` pairs)
- IP addresses and MAC addresses
- Routing tables
- Firewall rules (`iptables` / `nftables`)
- Socket port bindings (port 80 in one namespace does not conflict with port 80 in another)

## 2. Why do we need Network Namespaces?

Containers running on the same Linux host must be isolated from the host network and from each other unless explicitly connected.

Without network namespaces:
- Two containers could not bind to the same port (such as `80` or `443`) on the same host.
- One container could sniff or manipulate another container's routing tables or interfaces.
- Kubernetes Pods could not each have their own private IP address and `eth0` interface.

In Kubernetes, every Pod gets its own network namespace (created by the container runtime via the `pause` container), and all containers inside that Pod share the same network namespace so they can talk over `localhost`.

## 3. Configuration / Example

The following bash example creates two network namespaces (`red` and `blue`), connects them with a `veth` pair, assigns IP addresses, and tests connectivity:

```bash
# Create two network namespaces
ip netns add red
ip netns add blue

# Create a virtual Ethernet (veth) cable pair
ip link add veth-red type veth peer name veth-blue

# Attach each end of the veth pair to a namespace
ip link set veth-red netns red
ip link set veth-blue netns blue

# Assign IP addresses inside each namespace
ip netns exec red ip addr add 192.168.15.1/24 dev veth-red
ip netns exec blue ip addr add 192.168.15.2/24 dev veth-blue

# Bring up the interfaces and loopback
ip netns exec red ip link set veth-red up
ip netns exec red ip link set lo up
ip netns exec blue ip link set veth-blue up
ip netns exec blue ip link set lo up

# Test connectivity from red to blue
ip netns exec red ping -c 2 192.168.15.2
```

To connect multiple namespaces to a Linux bridge (`v-net-0`), each namespace's `veth` peer is attached to the bridge instead of directly to another namespace.

## 4. How does it work?

1. When you run `ip netns add <name>`, Linux creates an isolated network stack and mounts a handle under `/var/run/netns/<name>`.
2. Newly created namespaces only contain a `lo` (loopback) interface in the `DOWN` state and have an empty routing table.
3. A `veth` pair acts like a virtual network cable: packets entering one end immediately exit the other end.
4. Assigning one `veth` end to a namespace and the other end to a bridge (or another namespace) enables L2/L3 communication.
5. In Kubernetes, the kubelet asks the container runtime to create a sandbox (`pause` container) with a new network namespace, and then the CNI plugin moves a `veth` interface into that namespace, assigns a Pod IP, and adds routes.

## 5. What happens if a Pod uses `hostNetwork: true`?

Suppose you deploy a Pod with `spec.hostNetwork: true`.

- Kubernetes does not isolate the Pod in a separate Pod network namespace; the Pod shares the host node's root network namespace.
- The Pod sees all host network interfaces and binds directly to the node's IP address and ports.
- If two `hostNetwork: true` Pods on the same node try to bind to the same port (e.g., port 80), the second Pod will fail with a port conflict.
- Infrastructure Pods such as `kube-proxy`, `kube-apiserver`, and CNI DaemonSets commonly use `hostNetwork: true`.

## 6. Difference between Host Network Namespace, Pod Network Namespace, and Linux Bridge

| Component | Scope | Purpose | Key Interfaces |
|---|---|---|---|
| Host Network Namespace | Entire Linux node | Manages physical NICs, node IP, and host ports | `eth0`, `ens33`, `lo` |
| Pod Network Namespace | Single Kubernetes Pod | Isolates Pod IP, ports, and routing shared by its containers | `lo`, `eth0` (veth peer) |
| Linux Bridge (e.g., `cni0`) | Virtual L2 switch on host | Connects multiple Pod `veth` pairs to the host network | `cni0`, `veth*` |

## 7. Important Commands

List all network namespaces:

```bash
ip netns list
```

Execute a command inside a specific network namespace:

```bash
ip netns exec red ip addr
ip netns exec red ip route
```

Inspect ARP table inside a namespace:

```bash
ip netns exec red arp
```

View `veth` interfaces on the host:

```bash
ip link show type veth
```

Delete a network namespace:

```bash
ip netns delete red
```

Find the network namespace of a container/Pod on a node (using `crictl`):

```bash
crictl pods
crictl inspectp <pod-id> | grep -i netns
```

## 8. Interview Questions

**Q1. What is a network namespace in Linux?**

It is a kernel isolation mechanism that gives a process or container its own network interfaces, IP addresses, routing table, and port space.

**Q2. How do containers inside the same Kubernetes Pod communicate over localhost?**

All containers in a Pod share the same network namespace created by the Pod's `pause` container, so they share the same `lo` interface and IP address.

**Q3. What is a veth pair and why is it used with network namespaces?**

A `veth` (virtual Ethernet) pair is a pair of connected virtual interfaces where traffic sent into one interface appears on the other, allowing a network namespace to connect to a bridge or another namespace.

**Q4. Where does `ip netns` store namespace references on disk?**

Under `/var/run/netns/` (or `/run/netns/`). Note that container runtimes often store Pod network namespaces under `/var/run/netns/` or runtime-specific paths.

**Q5. What happens when `hostNetwork: true` is set in a Pod spec?**

The Pod bypasses Pod network namespace isolation and runs directly inside the host node's network namespace, sharing the node's IP address and ports.
