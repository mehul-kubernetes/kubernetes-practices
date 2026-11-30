# Service for a Deployment

## 1. What is a Service for a Deployment?

A `Service` for a `Deployment` provides a single, stable virtual IP (`ClusterIP`) and DNS name that automatically load-balances traffic across all Ready Pod replicas managed by that Deployment.

It is mainly used for:
- Load-balancing traffic across multiple stateless Pod replicas
- Providing high availability when individual Pods restart or scale
- Exposing frontend or backend microservices inside the cluster

## 2. Why do we need a Service for a Deployment?

A Deployment manages multiple Pod replicas (for example, `replicas: 3`), each with its own changing IP address. Clients cannot track individual Pod IPs when Pods scale up, scale down, or undergo rolling updates.

| Scenario | Without Service | With Service (`nginx-service`) |
|---|---|---|
| 3 Pod replicas running | Client only talks to one known IP | Traffic load-balanced across all 3 Pods |
| Pod restarts or scales | Client breaks on stale Pod IP | Endpoints list updates dynamically |
| Rolling update occurs | Manual endpoint updates required | Zero-downtime routing to Ready Pods |

## 3. YAML Configuration

Deployment manifest (`1-deployment.yaml`):

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: nginx-deployment
spec:
  replicas: 3

  selector:
    matchLabels:
      app: frontend

  template:
    metadata:
      labels:
        app: frontend

    spec:
      containers:
        - name: nginx
          image: nginx
          ports:
            - containerPort: 80
```

Service manifest (`2-deployment-services.yaml`):

```yaml
apiVersion: v1
kind: Service
metadata:
  name: nginx-service

spec:
  selector:
    app: frontend

  ports:
    - port: 80
      targetPort: 80

  type: ClusterIP
```

## 4. How does it work?

1. Apply `1-deployment.yaml` to create `nginx-deployment`, which launches 3 Nginx Pods labeled `app: frontend`.
2. Apply `2-deployment-services.yaml` to create `nginx-service` of type `ClusterIP`.
3. `nginx-service` uses `spec.selector` (`app: frontend`) to discover all Pods created by `nginx-deployment`.
4. Kubernetes adds all 3 Ready Pod IPs to the `nginx-service` Endpoints object.
5. `kube-proxy` configures network rules (iptables or IPVS) on every node to distribute incoming requests to `nginx-service:80` across the 3 backend Pods.

## 5. What happens if a Pod crashes or the Deployment scales?

Suppose one of the 3 Pods in `nginx-deployment` is deleted, or you scale the Deployment to 5 replicas.

- If a Pod is deleted, the ReplicaSet immediately creates a replacement Pod while `nginx-service` routes traffic to the remaining healthy Pods.
- Once the new Pod becomes `Ready`, its IP is added back into `nginx-service` Endpoints.
- If you scale `nginx-deployment` to 5 replicas, all 5 Pod IPs are automatically registered under `nginx-service` without editing `2-deployment-services.yaml`.

**Important:** The Service `spec.selector` (`app: frontend`) must match the Pod template labels (`spec.template.metadata.labels`) in the Deployment, not the Deployment's own metadata labels.

## 6. Difference between Service for a Pod and Service for a Deployment

| Feature | Service for a Standalone Pod | Service for a Deployment |
|---|---|---|
| Backend Replicas | Typically 1 Pod | Multiple Pod replicas (e.g., `replicas: 3`) |
| Self-Healing | No (Pod is not recreated if deleted) | Yes (Deployment/ReplicaSet maintains desired count) |
| Load Balancing | Routes to a single Pod | Distributes traffic across all Ready replicas |
| Scaling | Manual Pod creation required | Automatic with `kubectl scale deployment` |
| Rolling Updates | Manual replacement causes downtime | Supported seamlessly with zero downtime |

## 7. Important Commands

Create the Deployment and Service:

```bash
kubectl apply -f 1-deployment.yaml
kubectl apply -f 2-deployment-services.yaml
```

Check Deployment, Pods, and their IPs:

```bash
kubectl get deployment nginx-deployment
kubectl get pods -l app=frontend -o wide
```

Check the Service and verify all 3 Pod endpoints are registered:

```bash
kubectl get svc nginx-service
kubectl get endpoints nginx-service
```

Scale the Deployment and observe Endpoints update:

```bash
kubectl scale deployment nginx-deployment --replicas=5
kubectl get endpoints nginx-service
```

Test load-balanced connectivity from inside the cluster:

```bash
kubectl run test-curl --image=curlimages/curl --rm -it --restart=Never -- curl http://nginx-service
```

Delete the Deployment and Service:

```bash
kubectl delete -f 2-deployment-services.yaml
kubectl delete -f 1-deployment.yaml
```

## 8. Interview Questions

**Q1. How does a Service load balance traffic across Deployment Pods?**

The Service selects all Ready Pods matching its label selector, and `kube-proxy` programs iptables or IPVS rules on each node to distribute connections across those Pod endpoints.

**Q2. Which labels in a Deployment must match the Service selector?**

The Pod template labels under `spec.template.metadata.labels` (`app: frontend`) must match `spec.selector` in the Service.

**Q3. What happens to `nginx-service` during a rolling update of `nginx-deployment`?**

As new Pods become `Ready` and old Pods terminate, the Service's Endpoints update dynamically so traffic only goes to healthy, Ready Pods.

**Q4. Can a Service select Pods from more than one Deployment?**

Yes. Any Ready Pod in the same namespace whose labels match the Service's `spec.selector` will receive traffic, regardless of which Deployment created it.

**Q5. How do other Pods in a different namespace reach `nginx-service`?**

By using its FQDN: `nginx-service.<namespace>.svc.cluster.local` (or `nginx-service.<namespace>`).
