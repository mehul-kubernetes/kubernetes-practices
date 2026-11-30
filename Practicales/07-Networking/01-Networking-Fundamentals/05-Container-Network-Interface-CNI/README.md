# Container Network Interface (CNI)

## 1. What is Container Network Interface (CNI)?

CNI is a specification and set of libraries for configuring network interfaces in Linux containers. In Kubernetes, the CNI plugin is responsible for assigning IP addresses to Pods, setting up network routes, and enabling Pod-to-Pod communication across the cluster.

## 2. Why do we need CNI?

Kubernetes does not provide its own networking implementation. It relies on CNI plugins to implement the networking model. Without a CNI plugin, Pods cannot get IP addresses, cannot communicate with each other, and nodes report NetworkNotReady status.

| Without CNI | With CNI |
|---|---|
| Pods stuck in ContainerCreating | Pods get IPs and start normally |
| No Pod-to-Pod communication | Full mesh connectivity |
| Node shows NetworkNotReady | Node is Ready |
| No network policy support | Network policies enforced |

## 3. YAML Configuration

CNI plugins are typically installed as DaemonSets. Example Calico CNI installation:

```yaml
apiVersion: apps/v1
kind: DaemonSet
metadata:
  name: calico-node
  namespace: kube-system
spec:
  selector:
    matchLabels:
      k8s-app: calico-node
  template:
    metadata:
      labels:
        k8s-app: calico-node
    spec:
      hostNetwork: true
      containers:
        - name: calico-node
          image: calico/node:v3.26.0
          env:
            - name: CALICO_IPV4POOL_CIDR
              value: "192.168.0.0/16"
```

## 4. How does it work?

1. When a Pod is scheduled on a node, the kubelet calls the CNI plugin binary.
2. The CNI plugin creates a network namespace for the Pod.
3. It creates a veth pair connecting the Pod namespace to the host network.
4. The plugin assigns an IP address from the node's Pod CIDR range.
5. Routes and iptables rules are configured for Pod communication.
6. The CNI plugin returns the IP and interface details to the kubelet.

## 5. What happens if the CNI plugin crashes?

If the CNI plugin crashes or is removed, existing Pods continue running with their current network configuration. However, new Pods cannot be created as they will remain in ContainerCreating state. The node condition changes to NetworkNotReady. Restarting or reinstalling the CNI plugin restores networking for new Pods.

## 6. Difference between popular CNI plugins

| Feature | Calico | Flannel | Cilium | Weave Net |
|---|---|---|---|---|
| Network Policy | Yes | No | Yes (advanced) | Yes |
| Encryption | Yes (WireGuard) | No | Yes (IPsec/WireGuard) | Yes |
| Performance | High | Moderate | High (eBPF) | Moderate |
| Overlay modes | VXLAN, IPIP, BGP | VXLAN | VXLAN, native | VXLAN |
| Complexity | Medium | Low | Medium-High | Low |

## 7. Important Commands

Check CNI plugin status:

```bash
kubectl get pods -n kube-system -l k8s-app=calico-node
```

View CNI configuration on a node:

```bash
ls /etc/cni/net.d/
cat /etc/cni/net.d/10-calico.conflist
```

Check CNI binary location:

```bash
ls /opt/cni/bin/
```

Verify node network readiness:

```bash
kubectl get nodes -o wide
kubectl describe node <node-name> | grep -i network
```

## 8. Interview Questions

**Q1. What is the role of CNI in Kubernetes?**
CNI is responsible for assigning IP addresses to Pods, creating network interfaces, setting up routes, and enabling Pod-to-Pod communication. It implements the Kubernetes networking model.

**Q2. Where are CNI configuration files stored?**
CNI configuration files are stored in /etc/cni/net.d/ on each node. CNI binary plugins are stored in /opt/cni/bin/.

**Q3. Can you change the CNI plugin after cluster creation?**
Yes, but it requires careful migration. You need to remove the existing CNI plugin, clean up network configurations, and install the new one. This may cause temporary network disruption.

**Q4. What is the difference between Calico and Flannel?**
Calico supports network policies, BGP routing, and multiple overlay modes. Flannel is simpler, only supports VXLAN overlay, and does not support network policies natively. Calico is better for production while Flannel suits simple setups.

**Q5. How does CNI assign IP addresses to Pods?**
The CNI plugin uses an IPAM (IP Address Management) module. It allocates IPs from the node's assigned Pod CIDR range. Each node gets a unique subnet, and the IPAM ensures no IP conflicts within that range.
