# NodePort Service

## 1. What is a NodePort Service?

`NodePort` is a Kubernetes Service type that exposes an application on a static port on every node's IP address across the cluster.

By default, Kubernetes allocates a `NodePort` from the range `30000-32767`. External clients can reach the application at `<Any-Node-IP>:<NodePort>`.

## 2. Why do we need NodePort?

A `ClusterIP` Service can only be accessed from inside the cluster.

We need `NodePort` when:
- Developing or testing applications on Minikube, kubeadm, or bare-metal clusters without a cloud LoadBalancer.
- Exposing a Service directly on node IPs so an external load balancer or firewall can forward traffic to the nodes.
- Allowing external traffic into an Ingress controller on bare-metal clusters.

## 3. YAML Configuration

```yaml
apiVersion: v1
kind: Service
metadata:
  name: web-nodeport
spec:
  type: NodePort
  selector:
    app: web
  ports:
    - name: http
      protocol: TCP
      port: 80
      targetPort: 8080
      nodePort: 30080
```

Here:
- `targetPort: 8080` is the port the container listens on inside the Pod.
- `port: 80` is the port exposed internally on the Service's `ClusterIP`.
- `nodePort: 30080` is the port opened on every node in the cluster.

## 4. How does it work?

1. When you create a `NodePort` Service, Kubernetes automatically creates both a `ClusterIP` and a `NodePort` (either the one you specified or a random one in `30000-32767`).
2. `kube-proxy` on every node listens/programs rules on port `30080`—even on nodes that are not currently running a matching Pod.
3. An external request arrives at `<Node-IP>:30080`.
4. `kube-proxy` intercepts the packet and routes it to one of the healthy backend Pods on `targetPort` (`8080`), even if that Pod runs on a different node (in which case an extra network hop occurs via `Cluster` traffic policy).
5. If `externalTrafficPolicy: Local` is set, the node only routes traffic to Pods running locally on that same node, preserving the client source IP.

## 5. What happens if you specify a `nodePort` outside `30000-32767` or already in use?

Suppose you create a Service with `nodePort: 80` or reuse `30080` when another Service already owns it.

- The Kubernetes API server immediately rejects the manifest with an `Invalid` error: `provided port is not in the valid range. The range of valid ports is 30000-32767` (unless `--service-node-port-range` was changed on `kube-apiserver`).
- If the port is already allocated to another Service, creation fails with `provided port is already allocated`.
- If you omit `nodePort` in the YAML, Kubernetes automatically assigns an unused port from the valid range.

## 6. Difference between `port`, `targetPort`, and `nodePort`

| Field | Layer | Description |
|---|---|---|
| `port` | Service (`ClusterIP`) | Port used by internal cluster clients calling the Service IP |
| `targetPort` | Pod (`Container`) | Port where the application container is actually listening |
| `nodePort` | Cluster Nodes | External port (`30000-32767`) opened on every node's IP |

## 7. Important Commands

Expose a Deployment as a NodePort Service:

```bash
kubectl expose deployment web --name=web-nodeport --type=NodePort --port=80 --target-port=8080
```

Create a NodePort Service YAML with a specific port using dry-run:

```bash
kubectl create service nodeport web-nodeport --tcp=80:8080 --node-port=30080 --dry-run=client -o yaml
```

Inspect the assigned NodePort and ClusterIP:

```bash
kubectl get svc web-nodeport
kubectl describe svc web-nodeport
```

Get Node IPs to test the NodePort:

```bash
kubectl get nodes -o wide
curl http://<node-ip>:30080
```

## 8. Interview Questions

**Q1. What is the default port range for Kubernetes NodePort Services?**

`30000` to `32767` (configurable via `--service-node-port-range` on `kube-apiserver`).

**Q2. Does a NodePort Service open the port only on nodes running the Pod?**

No. It opens the `nodePort` on every node in the cluster, and `kube-proxy` routes traffic to nodes where healthy Pods are running.

**Q3. Does a NodePort Service still get a ClusterIP?**

Yes. Every `NodePort` Service automatically allocates a `ClusterIP` as well.

**Q4. What does `externalTrafficPolicy: Local` do on a NodePort Service?**

It prevents cross-node forwarding so a node only sends traffic to matching Pods on that exact node, avoiding an extra network hop and preserving the client's source IP.

**Q5. Can two NodePort Services use the same `nodePort` number?**

No (for the same protocol). Each Service requires a unique `nodePort` across the cluster.
