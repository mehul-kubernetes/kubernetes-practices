# Kubernetes Networking Model

## 1. What is the Kubernetes Networking Model?

The Kubernetes Networking Model is a set of core architectural guarantees that require every Pod in a cluster to have a unique IP address and communicate directly with other Pods without Network Address Translation (NAT).

It is defined by three primary requirements:
- Every Pod gets its own IP address (IP-per-Pod model)
- Pods on any Node can communicate with Pods on any other Node without NAT
- Agents on a Node (such as `kubelet` and system daemons) can communicate with all Pods on that Node

## 2. Why do we need the Kubernetes Networking Model?

Traditional container networking often relies on host port mapping (`-p 8080:80`) and NAT, which causes port conflicts and complicates service discovery.

With the Kubernetes IP-per-Pod model, every Pod behaves like a standalone host on a flat network:

| Requirement | Problem Solved |
|---|---|
| Unique Pod IP | Eliminates port collisions between containers on the same Node |
| No Pod-to-Pod NAT | Pods see each other's real IP addresses for logging, auth, and clustering |
| Flat Address Space | Applications do not need dynamic port discovery across Nodes |

## 3. YAML Configuration

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: net-model-demo
  labels:
    app: net-demo
spec:
  containers:
    - name: web
      image: nginx:1.25
      ports:
        - containerPort: 80
    - name: sidecar
      image: curlimages/curl:8.5.0
      command: ["sleep", "3600"]
```

## 4. How does it work?

1. When a Pod is scheduled, the container runtime creates a pause (sandbox) container that owns the Pod network namespace.
2. `kubelet` invokes the configured CNI plugin to assign a unique IP from the Node's Pod CIDR block.
3. A `veth` pair connects the Pod network namespace (`eth0`) to the host network namespace.
4. All containers inside the Pod join the same network namespace and share the Pod IP and `localhost` interface.
5. Routing tables, bridges, or overlay tunnels ensure packets from any Pod IP reach any other Pod IP unmodified (no source or destination NAT).

## 5. What happens if two containers in the same Pod bind to the same port?

Suppose both `web` and a second container in `net-model-demo` try to listen on port `80`.

- Because both containers share the same Pod network namespace, they share the same IP address and port space.
- The second container fails to bind with an `address already in use` error and enters `CrashLoopBackOff`.
- Containers in separate Pods do not conflict because each Pod has its own network namespace and IP address.

**Important:** Port uniqueness is required per Pod, not per Node.

## 6. Difference between Docker Bridge Networking and the Kubernetes Networking Model

| Feature | Docker Default Bridge | Kubernetes Networking Model |
|---|---|---|
| IP Assignment | Container gets private bridge IP; NAT for external hosts | Every Pod gets a cluster-routable unique IP |
| Cross-Host Communication | Requires port mapping (`-p`) or Swarm overlay | Direct Pod-to-Pod IP routing without NAT |
| Port Conflicts | Common on host ports | Avoided per Pod via unique Pod IPs |
| Container Coupling | Separate network namespaces by default | Containers in one Pod share one network namespace |

## 7. Important Commands

Inspect Pod IP addresses across namespaces:

```bash
kubectl get pods -o wide
```

Verify that two containers in one Pod share the same IP and loopback:

```bash
kubectl exec net-model-demo -c sidecar -- curl -s http://localhost:80
```

Check the cluster Pod CIDR configured on the controller manager or Node:

```bash
kubectl get nodes -o jsonpath='{range .items[*]}{.metadata.name}{"\t"}{.spec.podCIDR}{"\n"}{end}'
```

Inspect the Pod network interface inside a container:

```bash
kubectl exec net-model-demo -c sidecar -- ip addr show eth0
```

Check routes inside the Pod:

```bash
kubectl exec net-model-demo -c sidecar -- ip route
```

## 8. Interview Questions

**Q1. What are the core rules of the Kubernetes Networking Model?**

Pods communicate with all other Pods across Nodes without NAT, Nodes can communicate with all Pods without NAT, and the IP a Pod sees for itself is the same IP others see for it.

**Q2. What is the role of the pause container in Kubernetes networking?**

The pause container holds the Pod's shared network namespace open so all application containers in the Pod share the same IP, network interfaces, and port space, even if an application container restarts.

**Q3. Can two Pods on the same Node listen on port 80?**

Yes. Each Pod has its own network namespace and unique IP address, so both can bind to port 80 independently.

**Q4. Does Kubernetes itself implement the Pod network?**

No. Kubernetes defines the networking model requirements and delegates the implementation to CNI plugins such as Calico, Cilium, or Flannel.

**Q5. What is a PodCIDR?**

It is the IP address range assigned to a Node from the overall cluster CIDR so that every Pod scheduled on that Node receives a non-overlapping IP address.
