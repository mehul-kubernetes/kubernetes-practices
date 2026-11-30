# Flannel

## 1. What is Flannel?

Flannel is a simple and lightweight CNI plugin for Kubernetes that provides a basic overlay network. It assigns a subnet to each node and uses VXLAN encapsulation to enable Pod-to-Pod communication across nodes. Flannel focuses solely on networking and does not support network policies.

## 2. Why do we need Flannel?

Flannel is the simplest CNI plugin to set up and is ideal for development, testing, and learning environments. It provides basic Pod networking with minimal configuration and resource overhead.

| Use Case | Suitability |
|---|---|
| Development clusters | Excellent |
| Learning Kubernetes | Excellent |
| Production with network policies | Not recommended |
| Simple production without policies | Acceptable |

## 3. YAML Configuration

Flannel is installed with a single manifest:

```yaml
apiVersion: apps/v1
kind: DaemonSet
metadata:
  name: kube-flannel-ds
  namespace: kube-flannel
spec:
  selector:
    matchLabels:
      app: flannel
  template:
    metadata:
      labels:
        app: flannel
    spec:
      hostNetwork: true
      containers:
        - name: kube-flannel
          image: flannel/flannel:v0.22.0
          command:
            - /opt/bin/flanneld
          args:
            - --ip-masq
            - --kube-subnet-mgr
          volumeMounts:
            - name: run
              mountPath: /run/flannel
```

## 4. How does it work?

1. Flannel runs as a DaemonSet on every node.
2. It watches the Kubernetes API for node subnet assignments.
3. Each node gets a /24 subnet from the cluster Pod CIDR (e.g., 10.244.0.0/16).
4. Flannel creates a VXLAN interface (flannel.1) on each node.
5. When a Pod sends traffic to a Pod on another node, the packet is encapsulated in a VXLAN UDP packet, sent to the destination node, and decapsulated.

## 5. What happens if Flannel Pod is deleted?

If the Flannel Pod is deleted on a node, the DaemonSet recreates it automatically. During the brief downtime, existing Pod connections may continue working via cached routes, but new Pods cannot get network configuration. The VXLAN interface remains until the node is rebooted or manually cleaned.

## 6. Difference between Flannel and Calico

| Feature | Flannel | Calico |
|---|---|---|
| Network Policies | Not supported | Full support |
| Routing modes | VXLAN only | BGP, VXLAN, IPIP |
| Performance | Moderate | High |
| Setup complexity | Very simple | Medium |
| Encryption | Not supported | WireGuard |
| Best for | Dev/test | Production |

## 7. Important Commands

Install Flannel:

```bash
kubectl apply -f https://raw.githubusercontent.com/flannel-io/flannel/master/Documentation/kube-flannel.yml
```

Check Flannel Pods:

```bash
kubectl get pods -n kube-flannel
```

View Flannel logs:

```bash
kubectl logs -n kube-flannel -l app=flannel
```

Check VXLAN interface on a node:

```bash
ip link show flannel.1
```

View subnet allocation:

```bash
cat /run/flannel/subnet.env
```

## 8. Interview Questions

**Q1. What networking backend does Flannel use?**
Flannel primarily uses VXLAN as its backend. It also supports host-gw (host gateway) for environments where all nodes are on the same L2 network, which provides better performance by avoiding encapsulation.

**Q2. Does Flannel support network policies?**
No. Flannel only provides networking (IP assignment and routing). For network policy support, you need to combine Flannel with Calico (known as Canal) or use a different CNI plugin.

**Q3. What is the default Pod CIDR for Flannel?**
The default Pod CIDR for Flannel is 10.244.0.0/16. This must match the --pod-network-cidr flag used during kubeadm init.

**Q4. What is Canal?**
Canal is the combination of Flannel (for networking) and Calico (for network policy). It uses Flannel's VXLAN overlay for routing and Calico's Felix for network policy enforcement.

**Q5. When should you NOT use Flannel?**
Flannel should not be used when you need network policies, encryption, high-performance routing (BGP), or advanced features like L7 filtering. Use Calico or Cilium for production environments with these requirements.
