# Kubernetes Service Types

## 1. What is a Kubernetes Service Type?

A Kubernetes `Service` exposes a logical set of Pods over the network, and `spec.type` defines **how** and **where** that Service is reachable—whether only inside the cluster, on each node's IP, through an external cloud load balancer, or by mapping to an external DNS name.

The four main Service types in Kubernetes are:
- `ClusterIP` (default)
- `NodePort`
- `LoadBalancer`
- `ExternalName`

## 2. Why do we need different Service Types?

Different applications have different network exposure requirements. Internal databases should never be exposed directly to the public internet, whereas frontend web applications must be reachable by external users.

| Use Case | Recommended Service Type |
|---|---|
| Internal microservice-to-microservice communication | `ClusterIP` |
| Exposing an app on node IPs for testing or on-prem ingress | `NodePort` |
| Exposing an app to external traffic in a cloud environment | `LoadBalancer` |
| Mapping an in-cluster Service name to an external domain | `ExternalName` |

## 3. YAML Configuration

Example showing `spec.type` in a Service manifest:

```yaml
apiVersion: v1
kind: Service
metadata:
  name: my-service
spec:
  type: ClusterIP   # Options: ClusterIP, NodePort, LoadBalancer, ExternalName
  selector:
    app: my-app
  ports:
    - protocol: TCP
      port: 80
      targetPort: 8080
```

## 4. How does it work?

1. Each Service type builds on top of the lower network layers (except `ExternalName`, which uses DNS CNAME records).
2. `ClusterIP` allocates an internal virtual IP reachable only from inside the cluster.
3. `NodePort` creates a `ClusterIP` and also opens a static port (`30000-32767`) on every cluster node, forwarding `<NodeIP>:<NodePort>` to the `ClusterIP`.
4. `LoadBalancer` creates both a `NodePort` and a `ClusterIP`, and instructs the cloud provider to provision an external load balancer pointing to the nodes' `NodePort`.
5. `kube-proxy` watches Service and EndpointSlice objects via the API server and updates routing rules on every node.

## 5. What happens if you change a Service Type?

Suppose an existing `ClusterIP` Service is updated to `NodePort` or `LoadBalancer`.

- Changing `ClusterIP` to `NodePort` preserves the existing `ClusterIP` and assigns a node port (`30000-32767`) on all nodes.
- Changing `NodePort` to `LoadBalancer` triggers the cloud controller manager to provision an external load balancer IP while keeping the `NodePort` and `ClusterIP`.
- Changing `LoadBalancer` back to `ClusterIP` releases the external cloud load balancer and closes the allocated `NodePort`.

**Important:** `ExternalName` Services do not have selectors or Endpoints; they return a DNS `CNAME` record instead of proxying traffic through `kube-proxy`.

## 6. Difference between ClusterIP, NodePort, LoadBalancer and ExternalName

| Service Type | Reachable From | Allocates ClusterIP | Opens NodePort (`30000-32767`) | Provisions External LB |
|---|---|---|---|---|
| `ClusterIP` | Inside cluster only | Yes (unless `None`) | No | No |
| `NodePort` | Inside cluster + `<NodeIP>:<NodePort>` | Yes | Yes | No |
| `LoadBalancer` | External internet / VPC + internal | Yes | Yes | Yes (cloud provider) |
| `ExternalName` | Inside cluster (DNS `CNAME` alias) | No | No | No |

## 7. Important Commands

List all Services and their types:

```bash
kubectl get services
```

Quickly expose a Deployment using `kubectl expose`:

```bash
kubectl expose deployment nginx-deployment --type=ClusterIP --port=80
kubectl expose deployment nginx-deployment --type=NodePort --port=80
kubectl expose deployment nginx-deployment --type=LoadBalancer --port=80
```

Inspect Service details, ports, and endpoints:

```bash
kubectl describe svc my-service
```

Check Endpoints for all Services:

```bash
kubectl get endpoints
```

Edit a Service type live:

```bash
kubectl edit svc my-service
```

## 8. Interview Questions

**Q1. What is the default Service type if `spec.type` is omitted?**

`ClusterIP` is the default Service type in Kubernetes.

**Q2. What is the default port range for `NodePort` Services?**

`30000` to `32767` by default.

**Q3. Does a `LoadBalancer` Service still allocate a `ClusterIP` and `NodePort`?**

Yes. By default, a `LoadBalancer` Service builds on top of a `NodePort` and a `ClusterIP`.

**Q4. How does `ExternalName` differ from the other three Service types?**

`ExternalName` has no `selector`, no `ClusterIP`, and no `Endpoints`; CoreDNS simply returns a `CNAME` record pointing to `spec.externalName`.

**Q5. How do you create a Headless Service in Kubernetes?**

By setting `type: ClusterIP` and `clusterIP: None`, which disables virtual IP allocation and lets DNS return the backend Pod IPs directly.
