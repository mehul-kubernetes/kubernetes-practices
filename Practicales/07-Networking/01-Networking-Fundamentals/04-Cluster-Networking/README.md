# Cluster Networking

## 1. What is Cluster Networking?

Cluster Networking is the overall network architecture that connects all components within a Kubernetes cluster. It encompasses Pod-to-Pod, Pod-to-Service, Node-to-Node, and external-to-cluster communication, ensuring all workloads can interact as defined by the cluster configuration.

## 2. Why do we need Cluster Networking?

Kubernetes runs distributed applications across multiple nodes. A well-configured cluster network ensures that all Pods, Services, and external clients can communicate reliably, that network policies can be enforced, and that DNS resolution works across the entire cluster.

| Component | Purpose |
|---|---|
| Pod Network | Pod-to-Pod communication |
| Service Network | Stable virtual IPs for Pods |
| Node Network | Physical or VM-level connectivity |
| External Network | Traffic from outside the cluster |

## 3. YAML Configuration

Cluster networking is typically configured during cluster bootstrap. Example kubeadm init with networking parameters:

```yaml
apiVersion: kubeadm.k8s.io/v1beta3
kind: ClusterConfiguration
networking:
  podSubnet: 10.244.0.0/16
  serviceSubnet: 10.96.0.0/12
  dnsDomain: cluster.local
```

## 4. How does it work?

1. During cluster initialization, the Pod CIDR and Service CIDR are defined.
2. A CNI plugin is installed to manage the Pod network and assign IPs.
3. kube-proxy runs on each node to manage Service IP routing rules.
4. CoreDNS provides cluster-wide DNS resolution for Services and Pods.
5. Network policies can be applied to control traffic flow between Pods.

## 5. What happens if the cluster network is misconfigured?

Pods may fail to start or remain in ContainerCreating state if the CNI is not installed. Services will not route traffic if kube-proxy is not running. DNS resolution fails if CoreDNS is down. Overlapping CIDRs between Pod, Service, and node networks cause routing conflicts and unpredictable connectivity failures.

## 6. Difference between Pod Network, Service Network, and Node Network

| Feature | Pod Network | Service Network | Node Network |
|---|---|---|---|
| CIDR example | 10.244.0.0/16 | 10.96.0.0/12 | 192.168.1.0/24 |
| Managed by | CNI plugin | kube-proxy | Infrastructure |
| IP assigned to | Individual Pods | Virtual Service IPs | Node interfaces |
| Routable externally | No (by default) | No (ClusterIP) | Yes |
| Persistence | Ephemeral with Pod | Stable with Service | Stable with Node |

## 7. Important Commands

View cluster networking configuration:

```bash
kubectl cluster-info
```

Check Pod CIDR allocation per node:

```bash
kubectl get nodes -o jsonpath='{range .items[*]}{.metadata.name}{"\t"}{.spec.podCIDR}{"\n"}{end}'
```

Check Service CIDR:

```bash
kubectl get svc kubernetes -o jsonpath='{.spec.clusterIP}'
```

View all network-related Pods:

```bash
kubectl get pods -n kube-system
```

Check kube-proxy mode:

```bash
kubectl get configmap kube-proxy -n kube-system -o yaml | grep mode
```

## 8. Interview Questions

**Q1. What are the three networks in a Kubernetes cluster?**
The Pod network (assigns IPs to Pods via CNI), the Service network (virtual ClusterIPs managed by kube-proxy), and the Node network (physical or VM-level connectivity between cluster machines).

**Q2. What is the default Service CIDR in Kubernetes?**
The default Service CIDR is typically 10.96.0.0/12, configured during cluster initialization with kubeadm or the equivalent tool.

**Q3. How does Kubernetes ensure no IP conflicts between Pod and Service networks?**
By using separate, non-overlapping CIDRs for Pods (podSubnet) and Services (serviceSubnet). The cluster administrator must ensure these ranges do not conflict with each other or the node network.

**Q4. What happens if the CNI plugin is not installed?**
Pods will remain in Pending or ContainerCreating state because the kubelet cannot assign network interfaces and IPs. The node will report a NetworkNotReady condition.

**Q5. How does DNS work in cluster networking?**
CoreDNS runs as a Deployment in kube-system. Each Pod's /etc/resolv.conf points to the CoreDNS Service IP. Services are resolvable as <service>.<namespace>.svc.cluster.local.
