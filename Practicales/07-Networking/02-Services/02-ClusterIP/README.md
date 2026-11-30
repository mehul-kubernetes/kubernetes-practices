# ClusterIP Service

## 1. What is a ClusterIP Service?

`ClusterIP` is the default Kubernetes Service type that exposes an application on an internal virtual IP address reachable only from within the cluster.

It is mainly used for internal communication between components such as:
- Backend APIs
- Databases (MySQL, PostgreSQL, Redis)
- Internal microservices and message queues

## 2. Why do we need ClusterIP?

Applications inside a cluster often consist of multiple tiers (for example, a frontend Deployment talking to a backend Deployment and a database).

Without `ClusterIP`:
- Frontend Pods would have to connect directly to unstable Pod IPs.
- Internal databases would have to be exposed externally or manually load-balanced.

With `ClusterIP`, Kubernetes allocates an internal virtual IP from the cluster service CIDR (e.g., `10.96.0.0/12`) that stays constant for the lifetime of the Service.

## 3. YAML Configuration

```yaml
apiVersion: v1
kind: Service
metadata:
  name: backend-service
spec:
  type: ClusterIP
  selector:
    app: backend
  ports:
    - name: http
      protocol: TCP
      port: 80
      targetPort: 8080
```

## 4. How does it work?

1. You create `backend-service` with `type: ClusterIP` (or omit `type`, since `ClusterIP` is the default).
2. `kube-apiserver` allocates an unused virtual IP from `--service-cluster-ip-range` (for example, `10.96.10.25`).
3. CoreDNS maps `backend-service.<namespace>.svc.cluster.local` to `10.96.10.25`.
4. The Endpoints controller adds all `Ready` Pods with label `app: backend` to the Service's `Endpoints`.
5. `kube-proxy` configures node `iptables` or `IPVS` rules to intercept packets sent to `10.96.10.25:80` and forward them to one of the backend Pods on port `8080`.

## 5. What happens if you try to reach a ClusterIP from outside the cluster?

Suppose you try to curl `10.96.10.25:80` from your laptop or an external machine outside the cluster nodes.

- The request times out or fails to route because `ClusterIP` is a virtual IP that only exists inside the cluster's `kube-proxy` rules and is not routable from outside networks.
- To access a `ClusterIP` Service temporarily from your workstation for debugging, you must use `kubectl port-forward`.
- For permanent external access, use `NodePort`, `LoadBalancer`, or an `Ingress` backed by the `ClusterIP` Service.

## 6. Difference between ClusterIP, NodePort, and LoadBalancer

| Feature | ClusterIP | NodePort | LoadBalancer |
|---|---|---|---|
| Default Service Type | Yes | No | No |
| External Access | No (cluster-internal only) | Yes (`<NodeIP>:<NodePort>`) | Yes (external cloud/LB IP) |
| Allocates ClusterIP | Yes | Yes | Yes |
| Opens Node Port (`30000-32767`) | No | Yes | Yes |
| Cloud LB Provisioned | No | No | Yes |

## 7. Important Commands

Create a ClusterIP Service imperatively for a Deployment:

```bash
kubectl expose deployment backend --name=backend-service --port=80 --target-port=8080
```

Create a ClusterIP Service using `kubectl create`:

```bash
kubectl create service clusterip backend-service --tcp=80:8080
```

Inspect the ClusterIP Service and its endpoints:

```bash
kubectl get svc backend-service
kubectl describe svc backend-service
kubectl get endpoints backend-service
```

Forward a local port to the ClusterIP Service for testing:

```bash
kubectl port-forward svc/backend-service 8080:80
```

Test from inside the cluster:

```bash
kubectl run test-curl --image=curlimages/curl --rm -it --restart=Never -- curl -s http://backend-service
```

## 8. Interview Questions

**Q1. Can a ClusterIP address be pinged using ICMP `ping`?**

Usually no. `ClusterIP` is a virtual IP implemented by `kube-proxy` (`iptables`/`IPVS`) rules for TCP/UDP/SCTP ports, not a real network interface that responds to ICMP echo requests.

**Q2. Can you assign a specific ClusterIP manually in YAML?**

Yes, by setting `spec.clusterIP` to an available IP within the cluster's service CIDR range (or `None` for a Headless Service).

**Q3. Is a ClusterIP reachable across different namespaces in the same cluster?**

Yes. Any Pod in any namespace can reach it via `<service-name>.<namespace>.svc.cluster.local` or its ClusterIP unless blocked by a `NetworkPolicy`.

**Q4. Does `ClusterIP` work with `kubectl port-forward`?**

Yes. `kubectl port-forward svc/<name> <local-port>:<service-port>` tunnels traffic from your local machine to a Pod backing the Service.

**Q5. Where is the ClusterIP IP range configured in Kubernetes?**

Via the `--service-cluster-ip-range` flag on `kube-apiserver` (and `--cluster-cidr` / `--service-cluster-ip-range` where applicable).
