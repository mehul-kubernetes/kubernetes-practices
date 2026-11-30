# Pod-to-Pod Communication

## 1. What is Pod-to-Pod Communication?

Pod-to-Pod communication is the direct network traffic between two Pods using their Pod IP addresses, whether both Pods run on the same Node or on different Nodes.

There are two main scenarios:
- Same-Node Pod-to-Pod communication (local traffic via host bridge or routing)
- Cross-Node Pod-to-Pod communication (routed or encapsulated traffic between Nodes)

## 2. Why do we need Pod-to-Pod Communication?

Microservices running in separate Pods need low-latency, direct connectivity without NAT altering source IP addresses.

Suppose two Pods are scheduled across the cluster:

| Pod Name | Node | Pod IP |
|---|---|---|
| frontend | node-1 | 10.244.1.5 |
| backend | node-2 | 10.244.2.8 |

`frontend` can send a packet directly to `10.244.2.8` and `backend` sees `10.244.1.5` as the source IP.

## 3. YAML Configuration

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: backend-pod
  labels:
    app: backend
spec:
  containers:
    - name: nginx
      image: nginx:1.25
      ports:
        - containerPort: 80
---
apiVersion: v1
kind: Pod
metadata:
  name: client-pod
spec:
  containers:
    - name: curl
      image: curlimages/curl:8.5.0
      command: ["sleep", "3600"]
```

## 4. How does it work?

1. **Same-Node Communication:**
   - `frontend` sends a packet from its `eth0` interface into its `veth` pair connected to the host root namespace (`cni0` bridge or host routing table).
   - The host bridge or kernel routing forwards the packet directly to the target Pod's `veth` pair and into `backend`'s `eth0`.
2. **Cross-Node Communication:**
   - `frontend` sends a packet to `10.244.2.8`; the packet leaves `frontend`'s `veth` into `node-1`'s root network namespace.
   - `node-1`'s routing table checks the destination Pod CIDR (`10.244.2.0/24`) and forwards the packet to `node-2` (either via direct BGP/L3 routing, VXLAN, or Geneve encapsulation).
   - `node-2` decapsulates (if overlay is used) and delivers the packet through its bridge/routing table to `backend`'s `veth` interface.

## 5. What happens if a NetworkPolicy blocks traffic between Pods?

Suppose a `NetworkPolicy` is applied to `backend-pod` allowing ingress only from Pods with label `role: api`.

- `client-pod` (which lacks `role: api`) attempts to connect to `backend-pod`'s IP.
- The CNI plugin's firewall/eBPF rules drop the packets at the interface.
- `client-pod` times out waiting for a connection, even though both Pod IPs are routable at the L3 layer.

**Important:** Pod-to-Pod connectivity is open by default unless restricted by a `NetworkPolicy`.

## 6. Difference between Same-Node and Cross-Node Pod-to-Pod Communication

| Aspect | Same-Node Communication | Cross-Node Communication |
|---|---|---|
| Network Path | Pod -> veth -> Host Bridge/Router -> veth -> Pod | Pod -> veth -> Node NIC -> Physical Network -> Target Node -> veth -> Pod |
| Encapsulation | None | Optional (VXLAN, IP-in-IP, Geneve) or direct L3 BGP |
| Latency | Very low (kernel memory copy) | Depends on physical network and encapsulation overhead |
| Routing Lookup | Local host bridge/ARP or host `/32` routes | Cluster-wide PodCIDR routes or tunnel endpoints |

## 7. Important Commands

Create the test Pods and get their Pod IPs:

```bash
kubectl get pods -o wide
```

Send a request directly from `client-pod` to `backend-pod` IP:

```bash
kubectl exec client-pod -- curl -s http://<BACKEND_POD_IP>:80
```

Check Pod-to-Pod reachability with ping or TCP check:

```bash
kubectl exec client-pod -- ping -c 3 <BACKEND_POD_IP>
```

Inspect network interfaces and routes on a Node (run on the Node):

```bash
ip route show
```

List `veth` interfaces on a Node:

```bash
ip link show type veth
```

## 8. Interview Questions

**Q1. What is a `veth` pair in Pod-to-Pod networking?**

A virtual ethernet pair acts like a virtual network cable with two ends: one end (`eth0`) sits inside the Pod's network namespace, and the other end sits in the Node's root network namespace.

**Q2. Does same-Node Pod-to-Pod traffic leave the physical NIC?**

No. Traffic between two Pods on the same Node stays inside the Linux kernel via the Node's bridge or local routing table.

**Q3. Why is it generally recommended to target a Service instead of a Pod IP?**

Pod IPs are ephemeral and change when a Pod is recreated, whereas a Service provides a stable virtual IP and DNS name across Pod restarts.

**Q4. How do Pods on different Nodes know where to send packets for remote Pod IPs?**

Each Node's routing table (populated by the CNI plugin) maps remote Pod CIDRs to either the remote Node's IP or an overlay tunnel interface such as `flannel.1` or `tunl0`.

**Q5. Can Pod-to-Pod traffic be encrypted across Nodes?**

Yes. CNI plugins like Cilium and Calico support transparent encryption between Nodes using WireGuard or IPsec.
