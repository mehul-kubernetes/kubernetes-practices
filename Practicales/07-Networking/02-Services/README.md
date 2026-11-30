# Kubernetes Services

## 1. What is a Kubernetes Service?

A Kubernetes Service is an API abstraction (`kind: Service`) that defines a logical set of Pods and a stable network policy/endpoint to access them.

Because Pods are ephemeral and their IP addresses change whenever they are recreated, a Service provides:
- A stable virtual IP address (`ClusterIP`)
- A stable DNS name (`<service>.<namespace>.svc.cluster.local`)
- Automatic load balancing across healthy backend Pods matching a label selector

## 2. Why do we need Kubernetes Services?

In Kubernetes, Deployments scale Pods up and down and replace failed Pods with new ones that get different IPs.

Without Services:
- Clients would have to track constantly changing Pod IPs.
- Traffic could not be automatically load-balanced across multiple replicas.
- Exposing applications externally (on node ports or cloud load balancers) would require manual proxy configuration.

Services decouple frontend clients from backend Pod lifecycles.

## 3. YAML Configuration

```yaml
apiVersion: v1
kind: Service
metadata:
  name: web-service
spec:
  type: ClusterIP
  selector:
    app: web
  ports:
    - name: http
      protocol: TCP
      port: 80
      targetPort: 8080
```

## 4. How does it work?

1. You create a `Service` with a `selector` (for example, `app: web`).
2. The Kubernetes Endpoints / EndpointSlice controller watches Pods matching `app: web` whose readiness probes pass.
3. Ready Pod IPs and `targetPort` values are automatically added to an `Endpoints` / `EndpointSlice` object with the same name as the Service.
4. `kube-proxy` running on every node watches `Service` and `EndpointSlice` objects and programs `iptables` or `IPVS` rules.
5. When a client sends traffic to the Service IP or DNS name on `port`, `kube-proxy` rules DNAT and load-balance the packets directly to one of the healthy backend Pod IPs on `targetPort`.

## 5. What happens if no Pods match the Service selector?

Suppose a Service has `selector: app: web`, but no Pods have the label `app: web` (or all matching Pods are `NotReady`).

- The Service itself still exists and retains its `ClusterIP` and DNS entry.
- The corresponding `Endpoints` / `EndpointSlice` object is empty (`<none>`).
- Requests sent to the Service fail (typically connection refused or timeout) because there are no backend Pod IPs to forward traffic to.
- Once a matching Pod becomes `Ready`, its IP is added to the endpoints and traffic begins flowing automatically.

## 6. Difference between Service Types

| Service Type | Accessibility | Virtual IP (`ClusterIP`) | Common Use Case |
|---|---|---|---|
| `ClusterIP` | Inside the cluster only | Yes | Internal microservice-to-microservice communication |
| `NodePort` | Cluster + `<NodeIP>:<NodePort>` (`30000-32767`) | Yes | On-prem exposure, testing, or upstream LB targets |
| `LoadBalancer` | External cloud/metal LB + NodePort + ClusterIP | Yes | Production external exposure on cloud providers |
| `ExternalName` | Cluster DNS CNAME alias | No (`None`) | Mapping internal Service name to external DNS domain |
| Headless (`clusterIP: None`) | Direct Pod DNS records inside cluster | No (`None`) | StatefulSets, direct peer discovery |

## 7. Important Commands

List Services in the current or all namespaces:

```bash
kubectl get svc
kubectl get svc -A
```

Check Endpoints and EndpointSlices for Services:

```bash
kubectl get endpoints
kubectl get endpointslices
```

Describe a Service to verify selector, ports, and endpoints:

```bash
kubectl describe svc web-service
```

Create a Service imperatively from a Deployment:

```bash
kubectl expose deployment web --port=80 --target-port=8080 --type=ClusterIP
```

Create a ClusterIP Service YAML quickly with dry-run:

```bash
kubectl create service clusterip web-service --tcp=80:8080 --dry-run=client -o yaml
```

## 8. Interview Questions

**Q1. Why can't clients just connect directly to Pod IPs?**

Pod IPs are ephemeral and change when Pods restart, crash, or scale; a Service provides a stable IP, DNS name, and load balancing.

**Q2. How does a Service know which Pods to send traffic to?**

It uses `spec.selector` to match Pod labels, and only Pods in the `Ready` state are included in the Service's Endpoints/EndpointSlices.

**Q3. What is the difference between `port` and `targetPort`?**

`port` is the port exposed by the Service itself, while `targetPort` is the container port on the backend Pods where traffic is forwarded.

**Q4. Which Kubernetes component implements Service routing on each node?**

`kube-proxy` watches Services and EndpointSlices and programs `iptables` or `IPVS` rules on every node (unless replaced by a CNI like Cilium eBPF).

**Q5. What is the default Service type if `spec.type` is omitted?**

`ClusterIP`.
