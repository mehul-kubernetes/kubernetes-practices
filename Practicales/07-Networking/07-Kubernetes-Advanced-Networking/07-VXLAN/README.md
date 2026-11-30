# VXLAN

## 1. What is VXLAN?

VXLAN (Virtual Extensible LAN) is a network virtualization overlay protocol that encapsulates Layer 2 Ethernet frames inside Layer 3 UDP packets (default destination port `4789`).

In Kubernetes, CNI plugins such as Flannel, Calico, and Cilium use VXLAN to build an overlay network so Pods on different nodes can communicate over an existing Layer 3 underlay network without requiring the physical network to know about Pod CIDRs.

Key components of VXLAN include:
- VTEP (VXLAN Tunnel Endpoint) on each node that encapsulates and decapsulates packets
- VNI (VXLAN Network Identifier), a 24-bit identifier that segments virtual overlay networks
- Underlay IP network that routes the encapsulated UDP packets between node IPs

## 2. Why do we need VXLAN?

Suppose a Kubernetes cluster has multiple worker nodes connected across different subnets or cloud VPCs where the physical routers do not have routes for each node's Pod CIDR.

Without an overlay network, packets destined for a Pod IP on another node would be dropped by the underlay router.

| Scenario | Without VXLAN | With VXLAN |
|---|---|---|
| Cross-subnet Pod communication | Requires underlay router entries for every Pod CIDR | Works over standard L3 IP connectivity between nodes |
| Network isolation | Limited to 4,094 VLANs (12-bit ID) | Supports up to 16 million segments (24-bit VNI) |
| Cloud/VPC portability | Tightly coupled to underlying network routing | Decoupled from physical/cloud L2 constraints |

## 3. YAML Configuration

Example Flannel `ConfigMap` (`net-conf.json`) configuring VXLAN as the overlay backend:

```yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: kube-flannel-cfg
  namespace: kube-flannel
data:
  net-conf.json: |
    {
      "Network": "10.244.0.0/16",
      "Backend": {
        "Type": "vxlan",
        "Port": 8472,
        "VNI": 1
      }
    }
```

Example Calico `IPPool` resource enabling VXLAN encapsulation (`vxlanMode: Always`):

```yaml
apiVersion: crd.projectcalico.org/v1
kind: IPPool
metadata:
  name: default-ipv4-ippool
spec:
  cidr: 192.168.0.0/16
  vxlanMode: Always
  natOutgoing: true
  nodeSelector: all()
```

## 4. How does it work?

1. Pod A (`10.244.1.5`) on Node 1 sends an IP packet to Pod B (`10.244.2.8`) on Node 2.
2. The packet leaves Pod A's network namespace via its `veth` pair into Node 1's root network namespace.
3. Node 1's routing table sends the packet to the local VXLAN interface (VTEP, e.g., `flannel.1` or `vxlan.calico`).
4. The VTEP encapsulates the original Layer 2 Ethernet frame with a VXLAN header (containing the VNI), a UDP header (destination port `4789` or Flannel's `8472`), and an outer IP header (source = Node 1 IP, destination = Node 2 IP).
5. The physical underlay network routes the UDP packet from Node 1 to Node 2.
6. Node 2's VTEP receives the UDP packet, strips the outer headers, and forwards the original frame to Pod B via its `veth` interface.

## 5. What happens if MTU is not adjusted for VXLAN?

VXLAN encapsulation adds extra headers (typically 50 bytes: 14-byte outer Ethernet + 20-byte outer IP + 8-byte UDP + 8-byte VXLAN).

Suppose the physical network interface has an MTU of `1500` bytes and the VXLAN interface is also left at `1500` bytes.

- Large packets (e.g., `1500` bytes from a Pod) become `1550` bytes after encapsulation.
- The underlay network either fragments the packet (hurting performance) or drops it if the Don't Fragment (`DF`) bit is set.
- Connections may hang on large HTTP payloads or TLS handshakes even though small ICMP pings succeed.

**Important:** Set the VXLAN/Pod MTU to at least 50 bytes lower than the underlay MTU (for example, `1450` on a `1500`-byte underlay).

## 6. Difference between VXLAN, Host-Gateway, and BGP

| Feature | VXLAN | Host-Gateway (host-gw) | BGP Routing |
|---|---|---|---|
| Encapsulation | Yes (L2 over UDP) | No (native IP routing) | No (unless IPIP/VXLAN is also enabled) |
| Cross-subnet support | Yes | No (requires L2 adjacency) | Yes (via BGP peers/route reflectors) |
| CPU / Header overhead | Moderate (50-byte overhead) | Very low | Very low |
| Scalability | High | Limited to single L2 domain | Very high (large clusters) |

## 7. Important Commands

Inspect VXLAN interfaces on a node:

```bash
ip -d link show type vxlan
```

Check routing table entries pointing to the VXLAN interface:

```bash
ip route show
```

Inspect listening VXLAN UDP sockets on a node:

```bash
ss -ulnp | grep -E "4789|8472"
```

Check CNI DaemonSet and Pod logs in Kubernetes:

```bash
kubectl get pods -n kube-system -o wide
kubectl logs -n kube-flannel -l app=flannel
```

Capture encapsulated VXLAN traffic on the physical interface:

```bash
tcpdump -i eth0 -nn udp port 4789 or udp port 8472
```

## 8. Interview Questions

**Q1. What is VXLAN in Kubernetes networking?**

VXLAN is an overlay encapsulation protocol that wraps Layer 2 Pod frames inside Layer 3 UDP packets so Pods on different nodes can communicate over any Layer 3 underlay network.

**Q2. What is the role of a VTEP?**

A VTEP (VXLAN Tunnel Endpoint) is the virtual interface on each node responsible for encapsulating outgoing Pod traffic into UDP packets and decapsulating incoming VXLAN packets.

**Q3. Why should Pod MTU be lower than the node physical interface MTU when using VXLAN?**

Because VXLAN adds 50 bytes of outer headers; lowering the Pod/VXLAN MTU (e.g., to `1450` on a `1500`-byte underlay) prevents packet fragmentation and black-holing.

**Q4. Which ports are commonly used by VXLAN in Kubernetes?**

Standard VXLAN (used by Calico and Cilium) uses UDP port `4789`, while Flannel defaults to UDP port `8472`.

**Q5. When should you choose VXLAN over host-gw or native BGP?**

Use VXLAN when nodes span multiple Layer 3 subnets or cloud VPCs where underlay routers cannot learn or route Pod CIDRs directly.
