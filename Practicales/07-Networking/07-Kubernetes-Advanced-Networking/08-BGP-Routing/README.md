# BGP Routing in Kubernetes

## 1. What is BGP Routing?

BGP (Border Gateway Protocol) is a standard routing protocol used to exchange routing information between networks. In Kubernetes, CNI plugins like Calico use BGP to advertise Pod network routes directly to the physical network infrastructure, enabling native routing without encapsulation overhead.

## 2. Why do we need BGP Routing?

BGP routing eliminates the need for overlay encapsulation, providing the best possible network performance. Pod IPs are directly routable on the network, simplifying troubleshooting and enabling integration with existing network infrastructure.

| With Overlay | With BGP |
|---|---|
| Encapsulation overhead | No encapsulation |
| Reduced MTU | Full MTU |
| Harder to debug | Standard IP routing |
| Works anywhere | Requires BGP-capable routers |

## 3. YAML Configuration

Calico BGP configuration:

```yaml
apiVersion: projectcalico.org/v3
kind: BGPConfiguration
metadata:
  name: default
spec:
  logSeverityScreen: Info
  nodeToNodeMeshEnabled: true
  asNumber: 64512

---
apiVersion: projectcalico.org/v3
kind: BGPPeer
metadata:
  name: rack-tor-switch
spec:
  peerIP: 10.0.0.1
  asNumber: 64513
  nodeSelector: rack == "rack-1"
```

## 4. How does it work?

1. Each node runs a BGP agent (BIRD in Calico).
2. Nodes peer with each other (node-to-node mesh) or with top-of-rack switches.
3. Each node advertises its Pod CIDR via BGP.
4. Network routers learn routes to Pod networks and program their routing tables.
5. Pod traffic is routed natively through the network without encapsulation.
6. Return traffic follows the same native routes back.

## 5. What happens if BGP peering is lost between nodes?

If BGP peering is lost, routes to Pod CIDRs on the disconnected node are withdrawn. Pods on that node become unreachable from other nodes. Services routing to those Pods fail. BGP re-establishes peering automatically when connectivity is restored, and routes are re-advertised.

## 6. Difference between BGP mesh and external peering

| Feature | Node-to-Node Mesh | External BGP Peers |
|---|---|---|
| Scale | Small clusters (<100 nodes) | Large clusters |
| Configuration | Automatic | Manual peer setup |
| Route reflectors | Not needed | Recommended |
| Infrastructure | No external setup | BGP-capable switches |
| Complexity | Low | Medium |

## 7. Important Commands

Check BGP peering status:

```bash
calicoctl node status
```

View BGP configuration:

```bash
calicoctl get bgpconfiguration -o yaml
```

List BGP peers:

```bash
calicoctl get bgppeer -o wide
```

Check routes advertised:

```bash
ip route | grep bird
```

View BIRD logs:

```bash
kubectl logs -n kube-system -l k8s-app=calico-node | grep BGP
```

## 8. Interview Questions

**Q1. What is a BGP AS number?**
An Autonomous System (AS) number identifies a network under a single administrative control. In Kubernetes, each cluster or node group gets an AS number. Private AS numbers (64512-65534) are typically used.

**Q2. What is a BGP route reflector?**
In large clusters, full node-to-node BGP mesh does not scale (n^2 connections). A route reflector is a node that receives routes from peers and redistributes them, reducing the number of BGP sessions needed.

**Q3. When should you use BGP instead of overlay?**
When nodes are on the same L2 network or connected via BGP-capable routers, when maximum network performance is needed, and when you want Pod IPs to be directly routable from outside the cluster.

**Q4. What is the node-to-node mesh in Calico?**
Node-to-node mesh is the default BGP configuration where every node peers with every other node. It works well for small clusters but does not scale beyond approximately 100 nodes due to the O(n^2) peering connections.

**Q5. How does BGP integrate with MetalLB?**
MetalLB can operate in BGP mode, advertising Service LoadBalancer IPs via BGP to network routers. This provides true load balancing for bare-metal clusters without cloud provider integration.
