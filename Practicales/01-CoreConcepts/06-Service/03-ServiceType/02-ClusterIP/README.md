# Service Type: ClusterIP

## 1. What is Service Type: ClusterIP?

`ClusterIP` is the default Kubernetes Service type that exposes a Service on a cluster-internal virtual IP address.

A `ClusterIP` Service is reachable **only** from within the Kubernetes cluster (Pods and nodes) and is not accessible directly from the public internet.

It is mainly used for:
- Internal microservice-to-microservice communication
- Backend APIs consumed only by frontend Pods in the cluster
- Internal databases (MySQL, PostgreSQL, Redis) that must stay private

## 2. Why do we need ClusterIP?

Individual Pods have ephemeral IP addresses that change whenever Pods are replaced or rescheduled. `ClusterIP` gives internal consumers a single stable IP and DNS name without exposing internal workloads externally.

| Requirement | How `ClusterIP` Solves It |
|---|---|
| Internal-only access | Virtual IP is routed only inside the cluster |
| Ephemeral Pod IPs | Abstracts changing Pod IPs behind one static virtual IP |
| Service Discovery | CoreDNS resolves `<service-name>` to the `ClusterIP` |
| Load Balancing | `kube-proxy` distributes traffic across all matching Ready Pods |

## 3. YAML Configuration

File: `02-clusterip.yaml`

```yaml
apiVersion: v1
kind: Service
metadata:
  name: backend-clusterip
spec:
  type: ClusterIP
  selector:
    app: backend
  ports:
    - protocol: TCP
      port: 80 # SevicePort
      targetPort: 80 # ContainerPort
```

## 4. How does it work?

1. Create the Service from `02-clusterip.yaml` (or omit `spec.type`, since `ClusterIP` is the default).
2. The Kubernetes API server assigns a virtual IP from the cluster's Service CIDR (for example, `10.96.0.15`).
3. CoreDNS creates a DNS A record mapping `backend-clusterip.<namespace>.svc.cluster.local` to that `ClusterIP`.
4. `kube-proxy` creates iptables or IPVS rules on every node mapping `<ClusterIP>:80` to the Ready backend Pods' `<PodIP>:8080`.
5. When another Pod connects to `http://backend-clusterip:80`, the request is transparently load-balanced across matching Pods.

## 5. What happens if `clusterIP: None` is set or backend Pods restart?

- If backend Pods restart and receive new IPs, the `ClusterIP` stays identical and `kube-proxy` updates the forwarding rules automatically.
- If `spec.clusterIP: None` is explicitly configured, Kubernetes creates a **Headless Service**: no virtual IP is allocated, and CoreDNS returns the individual IP addresses of all Ready Pods directly (commonly used with `StatefulSet`).
- Because `ClusterIP` is a virtual IP managed by `kube-proxy`, you cannot normally `ping` it (ICMP is not routed); test it using TCP/HTTP tools such as `curl` or `nc`.

**Important:** Once assigned, the `ClusterIP` of an existing Service is immutable; changing it requires deleting and recreating the Service.

## 6. Difference between ClusterIP, Headless ClusterIP, NodePort and LoadBalancer

| Feature | ClusterIP | Headless (`clusterIP: None`) | NodePort | LoadBalancer |
|---|---|---|---|---|
| Virtual IP Assigned | Yes | No | Yes | Yes |
| DNS Resolution | Returns Service ClusterIP | Returns Pod IPs directly | Returns Service ClusterIP | Returns Service ClusterIP |
| External Access | No | No | Yes (`<NodeIP>:<NodePort>`) | Yes (External LB IP) |
| Load Balancing | Handled by `kube-proxy` | Handled by client/DNS | Handled by `kube-proxy` | External LB + `kube-proxy` |

## 7. Important Commands

Apply the ClusterIP Service manifest (`02-clusterip.yaml`):

```bash
kubectl apply -f 02-clusterip.yaml
```

Or create a ClusterIP Service imperatively:

```bash
kubectl expose deployment backend --name=backend-clusterip --port=80 --target-port=8080
```

View the Service and its assigned ClusterIP:

```bash
kubectl get svc backend-clusterip
```

Inspect Service selectors and Endpoints:

```bash
kubectl describe svc backend-clusterip
kubectl get endpoints backend-clusterip
```

Test DNS resolution and connectivity from inside the cluster:

```bash
kubectl run test-curl --image=curlimages/curl --rm -it --restart=Never -- curl http://backend-clusterip
```

Forward a local port to the ClusterIP Service for temporary local debugging:

```bash
kubectl port-forward svc/backend-clusterip 8080:80
```

Delete the Service:

```bash
kubectl delete -f 02-clusterip.yaml
```

## 8. Interview Questions

**Q1. What is the default Service type in Kubernetes?**

`ClusterIP` is the default Service type when `spec.type` is not specified.

**Q2. Can external traffic outside the cluster directly reach a `ClusterIP` Service?**

No. A `ClusterIP` is only routable from within the cluster network (unless accessed temporarily via `kubectl port-forward`, `kubectl proxy`, or exposed through an `Ingress`).

**Q3. How do Pods discover a `ClusterIP` Service?**

Through CoreDNS using the Service name (same namespace) or FQDN `<service>.<namespace>.svc.cluster.local`, or via environment variables injected at Pod startup.

**Q4. Why does `ping <cluster-ip>` usually fail even when the Service is healthy?**

A `ClusterIP` is a virtual IP backed by `kube-proxy` rules for specific TCP/UDP/SCTP ports rather than a real network interface responding to ICMP echo requests.

**Q5. What is `clusterIP: None` used for?**

It creates a Headless Service without a virtual IP so DNS resolves directly to backend Pod IPs, which is essential for StatefulSets and client-side load balancing.
