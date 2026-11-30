# Service Type: NodePort

## 1. What is Service Type: NodePort?

`NodePort` is a Kubernetes Service type that exposes a Service on a static port on every cluster node's IP address (`<NodeIP>:<NodePort>`).

By default, Kubernetes allocates a port from the range `30000-32767` (unless a specific port in that range is configured in `nodePort`).

It is mainly used for:
- Accessing applications from outside the cluster in local labs (Minikube, Kind, kubeadm)
- Setting up custom external load balancers or firewalls in on-premises environments
- Quick testing and debugging from outside the cluster without a cloud LoadBalancer

## 2. Why do we need NodePort?

A `ClusterIP` Service is only reachable inside the cluster. When there is no cloud provider to provision a `LoadBalancer`, `NodePort` provides a simple way for external clients to reach Pods via any node's IP address.

| Port Field | Where It Listens | Purpose |
|---|---|---|
| `port` | Service `ClusterIP` | Port used for internal cluster access |
| `targetPort` | Pod container | Port where the application actually listens |
| `nodePort` | Every cluster node | External static port (`30000-32767`) on `<NodeIP>` |

## 3. YAML Configuration

File: `01-nodeport.yaml`

```yaml
apiVersion: v1
kind: Service
metadata:
  name: nginx-nodeport
spec:
  type: NodePort
  selector:
    app: frontend
  ports:
    - protocol: TCP
      port: 80 # ServicePort
      targetPort: 80 # ContainerPort
      nodePort: 30080 # NodePort
```

## 4. How does it work?

1. Create the `NodePort` Service from `01-nodeport.yaml`.
2. Kubernetes allocates a `ClusterIP` and opens port `30080` on **every** node in the cluster (even nodes not running the target Pod).
3. An external client sends a request to `<Any-Node-IP>:30080`.
4. `kube-proxy` on that node intercepts the traffic on port `30080` and forwards it to the Service's `ClusterIP:80`.
5. The traffic is then load-balanced across all Ready Pods matching `app: frontend` on `targetPort: 80`.

## 5. What happens if `nodePort` is omitted or a node has no matching Pod?

- If `nodePort` is omitted from the YAML, Kubernetes automatically picks an available port in the `30000-32767` range.
- If a client connects to `<NodeIP>:30080` on a node that does **not** host any backend Pod, `kube-proxy` still forwards the traffic across the cluster network to a node where a matching Pod is running (when `externalTrafficPolicy: Cluster`, which is the default).
- If `externalTrafficPolicy: Local` is set, the node only routes to Pods running locally on that same node, preserving the client source IP.

**Important:** Two Services cannot use the same `nodePort` number simultaneously across the cluster.

## 6. Difference between ClusterIP, NodePort and LoadBalancer

| Feature | ClusterIP | NodePort | LoadBalancer |
|---|---|---|---|
| External Access | No (cluster-internal only) | Yes (`<NodeIP>:<NodePort>`) | Yes (dedicated external IP/DNS) |
| Port Range | Any standard port | `30000-32767` on nodes | Standard ports (e.g., `80`, `443`) on LB |
| Cloud Provider Needed | No | No | Yes (or MetalLB on bare metal) |
| Underlying Resources | Virtual ClusterIP | `ClusterIP` + Node port | `ClusterIP` + `NodePort` + Cloud LB |

## 7. Important Commands

Apply the NodePort Service manifest (`01-nodeport.yaml`):

```bash
kubectl apply -f 01-nodeport.yaml
```

Or create a NodePort Service imperatively:

```bash
kubectl expose deployment nginx-deployment --name=nginx-nodeport --type=NodePort --port=80 --target-port=80
```

Check the assigned `PORT(S)` (`80:30080/TCP`):

```bash
kubectl get svc nginx-nodeport
```

Get node IP addresses to access the Service externally:

```bash
kubectl get nodes -o wide
```

Describe the Service to inspect `NodePort` and `Endpoints`:

```bash
kubectl describe svc nginx-nodeport
```

Test access using a node IP and the NodePort:

```bash
curl http://<NODE-IP>:30080
```

Delete the Service:

```bash
kubectl delete -f 01-nodeport.yaml
```

## 8. Interview Questions

**Q1. What is the valid default port range for a `NodePort` Service?**

`30000` to `32767` (configurable via `--service-node-port-range` on `kube-apiserver`).

**Q2. Can you reach a `NodePort` Service using the IP of a node that is not running the Pod?**

Yes, by default (`externalTrafficPolicy: Cluster`), `kube-proxy` routes traffic from any node's NodePort to the backend Pods anywhere in the cluster.

**Q3. What happens if you do not specify `nodePort` in a `NodePort` Service YAML?**

Kubernetes automatically assigns a free port from the `30000-32767` range.

**Q4. Why is `NodePort` usually not recommended directly for production public traffic?**

It exposes non-standard high ports (`30000-32767`), requires clients to know node IPs, and lacks managed single-endpoint failover compared to a `LoadBalancer` or `Ingress`.

**Q5. What is the difference between `port`, `targetPort`, and `nodePort`?**

`port` is the Service's internal ClusterIP port, `targetPort` is the Pod container's listening port, and `nodePort` is the external port opened on each cluster node.
