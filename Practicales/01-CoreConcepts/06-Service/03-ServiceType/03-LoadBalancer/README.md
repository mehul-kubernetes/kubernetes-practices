# Service Type: LoadBalancer

## 1. What is Service Type: LoadBalancer?

`LoadBalancer` is a Kubernetes Service type that exposes an application to external networks by automatically provisioning a dedicated external load balancer through the underlying cloud provider (AWS ELB/NLB, GCP Cloud Load Balancing, Azure Load Balancer) or a bare-metal implementation (such as MetalLB).

It is mainly used for:
- Production public-facing web applications and APIs
- Exposing an Ingress controller (e.g., NGINX Ingress, Traefik) to external traffic
- Non-HTTP TCP/UDP services that require a dedicated external IP address

## 2. Why do we need LoadBalancer?

While `NodePort` exposes an app on high ports (`30000-32767`) across individual node IPs, clients need a single stable external IP or hostname on standard ports (`80`, `443`) with health-checked traffic distribution across nodes.

| Requirement | How `LoadBalancer` Solves It |
|---|---|
| Single external entry point | Provides one external IP or DNS hostname |
| Standard ports (`80` / `443`) | External LB listens on `port` (`80`/`443`), not `30000-32767` |
| Node failure resilience | Cloud LB health checks stop routing to unhealthy nodes |
| Managed external routing | Automated via Cloud Controller Manager |

## 3. YAML Configuration

File: `03-loadbalancer.yaml`

```yaml
apiVersion: v1
kind: Service
metadata:
  name: web-loadbalancer
spec:
  type: LoadBalancer
  selector:
    app: frontend
  ports:
    - protocol: TCP
      port: 80 # ServicePort
      targetPort: 80 # ContainerPort
```

## 4. How does it work?

1. Create the `LoadBalancer` Service from `03-loadbalancer.yaml`.
2. Kubernetes automatically allocates both an internal `ClusterIP` and a `NodePort` (for example, `31234`).
3. The Cloud Controller Manager detects `type: LoadBalancer` and calls the cloud provider API to create an external load balancer.
4. Once provisioned, the external IP or hostname appears under `EXTERNAL-IP` in `kubectl get svc`.
5. External traffic flows as:
   `Client` -> `External Load Balancer (:80)` -> `Node (:NodePort)` -> `kube-proxy / ClusterIP` -> `Pod (:targetPort)`.

## 5. What happens if there is no Cloud Provider or MetalLB?

Suppose you create a `LoadBalancer` Service on a local cluster such as Minikube, Kind, or a bare-metal `kubeadm` cluster without a load-balancer controller.

- Kubernetes still creates the underlying `ClusterIP` and `NodePort`.
- However, no external load balancer is provisioned, so `EXTERNAL-IP` remains stuck in `<pending>`.
- In local or bare-metal environments, you can resolve `<pending>` by running `minikube tunnel` (for Minikube) or installing a bare-metal load balancer such as MetalLB.

**Important:** Each `LoadBalancer` Service typically provisions a separate cloud load balancer and incurs cloud billing charges; for multiple HTTP/HTTPS services, exposing a single `LoadBalancer` in front of an `Ingress` controller is more cost-effective.

## 6. Difference between ClusterIP, NodePort and LoadBalancer

| Feature | ClusterIP | NodePort | LoadBalancer |
|---|---|---|---|
| Accessibility | Cluster-internal only | External via `<NodeIP>:<NodePort>` | External via dedicated LB IP/DNS |
| External Port | N/A | `30000-32767` | Standard ports (e.g., `80`, `443`) |
| Cloud Integration | None | None | Provisions cloud/MetalLB load balancer |
| Cost & Overhead | Free (internal) | Free (uses node ports) | Cloud LB cost per Service |
| Typical Usage | Internal services | Labs, on-prem, or LB backend | Production public entry point / Ingress |

## 7. Important Commands

Apply the LoadBalancer Service manifest (`03-loadbalancer.yaml`):

```bash
kubectl apply -f 03-loadbalancer.yaml
```

Or create a LoadBalancer Service imperatively:

```bash
kubectl expose deployment nginx-deployment --name=web-loadbalancer --type=LoadBalancer --port=80 --target-port=80
```

Watch until `EXTERNAL-IP` changes from `<pending>` to an assigned IP/hostname:

```bash
kubectl get svc web-loadbalancer -w
```

Inspect provisioning events and `LoadBalancer Ingress` details:

```bash
kubectl describe svc web-loadbalancer
```

Check backend Pod endpoints:

```bash
kubectl get endpoints web-loadbalancer
```

Test connectivity using the assigned `EXTERNAL-IP`:

```bash
curl http://<EXTERNAL-IP>
```

Delete the Service (also deprovisions the cloud load balancer):

```bash
kubectl delete -f 03-loadbalancer.yaml
```

## 8. Interview Questions

**Q1. What happens under the hood when you create a `LoadBalancer` Service?**

Kubernetes creates a `ClusterIP` and a `NodePort` Service, and the Cloud Controller Manager provisions an external load balancer pointing to the cluster nodes on that `NodePort`.

**Q2. Why might a `LoadBalancer` Service stay in `<pending>` state for `EXTERNAL-IP`?**

There is no Cloud Controller Manager or bare-metal load-balancer implementation (such as MetalLB or `minikube tunnel`) available to allocate an external IP, or cloud provisioning failed due to quota/permissions.

**Q3. Can you prevent a `LoadBalancer` Service from allocating a `NodePort`?**

Yes, in modern Kubernetes versions (when supported by the cloud provider), setting `spec.allocateLoadBalancerNodePorts: false` skips `NodePort` allocation if the load balancer routes directly to Pod IPs.

**Q4. How do you restrict which client IP ranges can access a `LoadBalancer` Service?**

By specifying `spec.loadBalancerSourceRanges` with a list of allowed CIDR blocks.

**Q5. Why use an `Ingress` with one `LoadBalancer` instead of creating a `LoadBalancer` Service for every microservice?**

Each `LoadBalancer` Service provisions its own cloud load balancer and public IP (increasing cost), whereas an `Ingress` lets a single `LoadBalancer` route HTTP/HTTPS traffic by hostname and path to many internal `ClusterIP` Services.
