# Ingress Controllers

## 1. What is an Ingress Controller?

An Ingress Controller is an in-cluster application (typically a Deployment or DaemonSet running a reverse proxy such as NGINX, Traefik, HAProxy, or Envoy) that watches Kubernetes `Ingress` resources and configures traffic routing accordingly.

Unlike built-in controllers in `kube-controller-manager`, Kubernetes does not ship an active Ingress Controller by default; you must install one or use a cloud provider's managed controller.

## 2. Why do we need Ingress Controllers?

`Ingress` objects alone are passive YAML definitions in `etcd`.

Without an Ingress Controller continuously watching the API server, translating rules into proxy configs, and listening on ports 80/443, external traffic has nowhere to land and no routing takes place.

## 3. YAML Configuration

### IngressClass Linking to a Controller

```yaml
apiVersion: networking.k8s.io/v1
kind: IngressClass
metadata:
  name: nginx
  annotations:
    ingressclass.kubernetes.io/is-default-class: "true"
spec:
  controller: k8s.io/ingress-nginx
```

### Typical Ingress Controller Service (Exposing the Controller)

```yaml
apiVersion: v1
kind: Service
metadata:
  name: ingress-nginx-controller
  namespace: ingress-nginx
spec:
  type: LoadBalancer
  selector:
    app.kubernetes.io/name: ingress-nginx
  ports:
    - name: http
      port: 80
      targetPort: 80
    - name: https
      port: 443
      targetPort: 443
```

## 4. How does it work?

1. The Ingress Controller runs as Pods in its own namespace (commonly `ingress-nginx` or `kube-system`) with RBAC permissions to read `Ingress`, `Service`, `Endpoints`/`EndpointSlices`, `Secret`, and `IngressClass` objects.
2. An external `LoadBalancer` or `NodePort` Service (or `hostNetwork: true`) exposes the Ingress Controller Pods on ports 80 and 443.
3. The controller registers or watches an `IngressClass` matching its controller string (e.g., `k8s.io/ingress-nginx`).
4. Whenever an `Ingress` resource for that class is created or modified, the controller dynamically reloads its proxy configuration without dropping active connections.
5. Incoming requests hit the controller Pod and are proxied straight to the backend Pod IPs listed in `EndpointSlices`.

## 5. What happens if the Ingress Controller Pod crashes or is scaled to zero?

Suppose all Pods of the Ingress Controller Deployment crash or are scaled to `0`.

- Existing `Ingress` resources remain in `etcd`, and `ClusterIP` Services keep working internally.
- All external HTTP/HTTPS traffic entering through the Ingress endpoint fails with connection refused or 502/503/504 from the external load balancer.
- New `Ingress` changes are not applied until the controller Pod recovers.

**Important:** Always check the Ingress Controller Pod logs (`kubectl logs`) when debugging `404`, `502`, `503`, or TLS errors on an Ingress.

## 6. Difference between Popular Ingress Controllers

| Controller | Proxy Engine | Deployment Model | Key Strength |
|---|---|---|---|
| `ingress-nginx` | NGINX | In-cluster Deployment/DaemonSet | Widely used standard, rich annotations, CKA common |
| Traefik | Traefik | In-cluster Deployment | Auto-discovery, built-in dashboard, Gateway API support |
| HAProxy Ingress | HAProxy | In-cluster Deployment | High-performance TCP/HTTP proxying |
| AWS ALB / GKE Ingress | Cloud L7 Load Balancer | Cloud-managed (controller in cluster) | Native cloud WAF/IAM integration, no in-cluster proxy hop |

## 7. Important Commands

List IngressClasses to see which controller is installed:

```bash
kubectl get ingressclass
```

Check Ingress Controller Pods across namespaces:

```bash
kubectl get pods -A | grep -i ingress
```

Check the Service exposing the Ingress Controller:

```bash
kubectl get svc -n ingress-nginx
```

View Ingress Controller logs for routing or reload errors:

```bash
kubectl logs -n ingress-nginx -l app.kubernetes.io/component=controller
```

Verify ServiceAccount / RBAC permissions used by the controller:

```bash
kubectl get clusterrole,clusterrolebinding | grep -i ingress
```

## 8. Interview Questions

**Q1. Is an Ingress Controller built into `kube-controller-manager` by default?**

No. You must deploy an Ingress Controller (such as `ingress-nginx` or Traefik) or use a cloud provider's Ingress implementation.

**Q2. Can multiple Ingress Controllers run in the same Kubernetes cluster?**

Yes. Each controller is distinguished by its own `IngressClass`, and each `Ingress` selects a controller via `spec.ingressClassName`.

**Q3. How is an Ingress Controller itself exposed to external traffic?**

Typically via a `LoadBalancer` Service, a `NodePort` Service, or `hostNetwork: true` on the controller Pods.

**Q4. Does the Ingress Controller send traffic to the backend Service ClusterIP or directly to Pod IPs?**

Most Ingress Controllers (including `ingress-nginx`) read `Endpoints`/`EndpointSlices` and proxy traffic directly to backend Pod IPs to support sticky sessions and avoid extra NAT/kube-proxy hops.

**Q5. How do you make an `IngressClass` the cluster default?**

By adding the annotation `ingressclass.kubernetes.io/is-default-class: "true"` to the `IngressClass` metadata.
