# Overlay vs Underlay Networking

## 1. What is Overlay vs Underlay Networking?

Overlay networking encapsulates Pod traffic in tunnels (VXLAN, IPIP, Geneve) over the existing physical network. Underlay networking uses the physical network directly, routing Pod traffic natively using protocols like BGP. The choice affects performance, complexity, and infrastructure requirements.

## 2. Why do we need to understand this difference?

Choosing between overlay and underlay networking impacts cluster performance, operational complexity, and infrastructure requirements. The right choice depends on the network environment, scale, and performance needs.

| Factor | Overlay | Underlay |
|---|---|---|
| Performance | Encapsulation overhead | Native speed |
| Infrastructure | Works on any network | Requires L3/BGP support |
| Complexity | Easier to deploy | More infrastructure setup |
| MTU impact | Reduced (encap headers) | Full MTU available |

## 3. YAML Configuration

Calico with overlay (VXLAN):

```yaml
apiVersion: projectcalico.org/v3
kind: IPPool
metadata:
  name: default-pool
spec:
  cidr: 192.168.0.0/16
  vxlanMode: Always
  natOutgoing: true
```

Calico with underlay (BGP):

```yaml
apiVersion: projectcalico.org/v3
kind: IPPool
metadata:
  name: default-pool
spec:
  cidr: 192.168.0.0/16
  vxlanMode: Never
  ipipMode: Never
  natOutgoing: true
```

## 4. How does it work?

Overlay:
1. Pod sends a packet to a Pod on another node.
2. The CNI plugin encapsulates the packet (adds VXLAN/IPIP header).
3. The encapsulated packet travels over the physical network.
4. The destination node decapsulates and delivers to the target Pod.

Underlay:
1. Pod sends a packet to a Pod on another node.
2. The CNI plugin has programmed routes on the physical network (via BGP).
3. The packet travels natively through the physical network.
4. No encapsulation or decapsulation is needed.

## 5. What happens if the MTU is not adjusted for overlay?

If the MTU is not reduced to account for encapsulation headers, oversized packets are either fragmented (causing performance degradation) or dropped silently (causing mysterious connection failures, especially for large payloads). VXLAN adds 50 bytes and IPIP adds 20 bytes of overhead.

## 6. Difference between Overlay and Underlay

| Feature | Overlay | Underlay |
|---|---|---|
| Encapsulation | VXLAN, IPIP, Geneve | None |
| MTU overhead | 20-50 bytes | None |
| Performance | Slight overhead | Best |
| Infrastructure needs | Any network | BGP/L3 routing |
| Cross-subnet | Easy | Requires BGP peering |
| Troubleshooting | Harder (encap) | Easier (native packets) |
| Examples | Flannel, Calico VXLAN | Calico BGP, Cilium native |

## 7. Important Commands

Check current encapsulation mode (Calico):

```bash
calicoctl get ippool -o yaml
```

View tunnel interfaces:

```bash
ip link show type vxlan
ip link show type ipip
```

Check MTU settings:

```bash
ip link show | grep mtu
```

View BGP peering status:

```bash
calicoctl node status
```

Check routes:

```bash
ip route | grep -E "bird|calico|cilium"
```

## 8. Interview Questions

**Q1. When should you use overlay networking?**
When nodes are across different subnets or cloud providers, when you cannot control the underlying network infrastructure, or when simplicity of deployment is more important than maximum performance.

**Q2. When should you use underlay networking?**
When all nodes are on the same L2 network or BGP routing is available, when maximum performance is required, and when you have control over the network infrastructure to configure route propagation.

**Q3. What is the MTU impact of overlay networking?**
VXLAN adds 50 bytes of overhead, IPIP adds 20 bytes. The Pod MTU must be reduced accordingly (e.g., 1450 for VXLAN with 1500 MTU physical network) to prevent fragmentation or packet drops.

**Q4. What is CrossSubnet mode in Calico?**
CrossSubnet uses native routing (no encapsulation) for Pods on the same subnet and overlay (VXLAN/IPIP) only for cross-subnet traffic. This provides optimal performance within subnets and connectivity across subnets.

**Q5. Can you change from overlay to underlay on a running cluster?**
Yes, but it requires careful planning. Update the IP pool configuration, ensure BGP peering is established, and perform a rolling restart of CNI Pods. Brief connectivity disruption may occur during the transition.
