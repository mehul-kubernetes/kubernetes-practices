# Ingress vs LoadBalancer

## 1. What is Ingress vs LoadBalancer?

`LoadBalancer` is a Kubernetes Service type that exposes a single Service directly to external traffic using a cloud provider's Layer 4 network load balancer and its own dedicated public IP address.

`Ingress` is a separate Kubernetes API object (backed by an Ingress Controller) that exposes HTTP and HTTPS routes from outside the cluster to multiple internal `ClusterIP` Services through a single external entry point (Layer 7 routing).

They are used for different external exposure patterns:
- `LoadBalancer`: Non-HTTP/TCP/UDP workloads (databases, MQTT, gRPC passthrough, or a single isolated service)
- `Ingress`: Multiple HTTP/HTTPS web applications and APIs sharing one IP with host/path routing and TLS

## 2. Why do we need to understand Ingress vs LoadBalancer?

Suppose you have 10 web microservices that need to be exposed externally on a cloud cluster (EKS, GKE, or AKS).

| Approach | External IPs Needed | Cloud LoadBalancers Created | Layer 7 Routing |
|---|---|---|---|
| 10 `LoadBalancer` Services | 10 public IPs | 10 cloud load balancers | No (L4 only) |
| 1 `Ingress` + 10 `ClusterIP` Services | 1 public IP (for Ingress Controller) | 1 cloud load balancer | Yes (Host, Path, TLS) |

Using Ingress avoids provisioning and paying for a separate cloud LoadBalancer per application while adding HTTP-level features like TLS termination and URL routing.

## 3. YAML Configuration

A `LoadBalancer` Service exposes one Service directly:

```yaml
apiVersion: v1
kind: Service
metadata:
  name: web-lb-service
spec:
  type: LoadBalancer
  selector:
    app: web
  ports:
    - protocol: TCP
      port: 80
      targetPort: 8080
```

An `Ingress` routes to internal `ClusterIP` Services via an Ingress Controller:

```yaml
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: web-ingress
spec:
  ingressClassName: nginx
  rules:
    - host: web.example.com
      http:
        paths:
          - path: /
            pathType: Prefix
            backend:
              service:
                name: web-clusterip-service
                port:
                  number: 80
```

## 4. How does it work?

1. With `type: LoadBalancer`:
   - Kubernetes requests an external load balancer from the cloud controller manager.
   - The cloud provider assigns a public IP and forwards TCP/UDP traffic to NodePorts on worker nodes.
   - `kube-proxy` routes traffic to matching Pods.
2. With `Ingress`:
   - One Ingress Controller (such as ingress-nginx) is typically exposed once via a single `LoadBalancer` Service (or NodePort).
   - Client HTTP/HTTPS requests reach the Ingress Controller.
   - The Ingress Controller inspects `Host`, URL path, and TLS SNI, then routes directly to the target `ClusterIP` Service's Endpoints.

## 5. What happens if you create a `LoadBalancer` Service in a bare-metal or local cluster (kubeadm / minikube)?

Suppose you create `type: LoadBalancer` in an on-premises `kubeadm` cluster without a load balancer implementation.

- The Service stays stuck in `<pending>` state for `EXTERNAL-IP` indefinitely because standard Kubernetes has no built-in cloud load balancer provisioner.
- To make `LoadBalancer` Services work on bare metal, you must install a solution like MetalLB or Cilium LB IPAM.
- Otherwise, you can expose an Ingress Controller via `NodePort` or `hostNetwork` instead.

**Important:** An Ingress itself is not a Service type; in most cloud clusters, the Ingress Controller's own Service is `type: LoadBalancer`, while all application Services behind it remain `type: ClusterIP`.

## 6. Difference between ClusterIP, NodePort, LoadBalancer and Ingress

| Feature | ClusterIP | NodePort | LoadBalancer | Ingress |
|---|---|---|---|---|
| OSI Layer | Layer 4 (TCP/UDP) | Layer 4 (TCP/UDP) | Layer 4 (TCP/UDP) | Layer 7 (HTTP/HTTPS) |
| External Access | No (cluster-internal only) | Yes (`<NodeIP>:<NodePort>`) | Yes (dedicated external IP) | Yes (shared IP/domain) |
| Host / Path Routing | No | No | No | Yes |
| TLS Termination | No | No | Cloud-dependent | Yes (`spec.tls`) |
| Cost / IP Efficiency | Free | Free (uses node IPs) | High (1 LB per Service) | High efficiency (many apps, 1 LB) |

## 7. Important Commands

Check all Services and look for `TYPE` and `EXTERNAL-IP`:

```bash
kubectl get svc -A
```

Check Ingress resources and their assigned ADDRESS:

```bash
kubectl get ingress -A
```

Expose a Deployment as a LoadBalancer Service imperatively:

```bash
kubectl expose deployment web --type=LoadBalancer --port=80 --target-port=8080
```

Inspect the Ingress Controller Service (often `LoadBalancer` in cloud environments):

```bash
kubectl get svc -n ingress-nginx
```

Describe a LoadBalancer Service to inspect provisioning events:

```bash
kubectl describe svc web-lb-service
```

## 8. Interview Questions

**Q1. Is Ingress a Kubernetes Service type like ClusterIP or LoadBalancer?**

No. Ingress is a separate API resource (`networking.k8s.io/v1`) that sits in front of Services and requires an Ingress Controller to function.

**Q2. When should you use a `LoadBalancer` Service instead of an `Ingress`?**

Use `LoadBalancer` when exposing non-HTTP protocols (such as raw TCP/UDP databases, SSH, or custom binary protocols) or when an application requires its own dedicated external IP.

**Q3. Why is Ingress more cost-effective than LoadBalancer for HTTP microservices?**

Each `LoadBalancer` Service provisions a separate cloud load balancer and public IP, whereas a single Ingress Controller can route traffic for dozens of domains and paths over one shared load balancer.

**Q4. What type of Service should backend applications use when exposed through an Ingress?**

Backend applications typically use `ClusterIP` Services, because the Ingress Controller runs inside the cluster and forwards traffic directly to their Pod Endpoints.

**Q5. How does an Ingress Controller itself receive external traffic from the internet?**

In cloud clusters, the Ingress Controller Pod is usually exposed through a single `LoadBalancer` Service; on bare metal, it is exposed via `NodePort`, `hostPort`, or MetalLB.
