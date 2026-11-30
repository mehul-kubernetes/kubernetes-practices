# Service for a Pod

## 1. What is a Service for a Pod?

A Kubernetes `Service` is an abstraction that exposes an application running on one or more Pods as a stable network endpoint.

When applied to a single Pod, a Service provides a fixed virtual IP (`ClusterIP`) and a stable DNS name so other components in the cluster do not have to rely on the Pod's ephemeral IP address.

It is mainly used for:
- Decoupling clients from changing Pod IP addresses
- Providing internal DNS discovery (`service-to-check-pod`)
- Exposing a backend Pod's container port consistently

## 2. Why do we need a Service for a Pod?

Every Pod in Kubernetes gets an IP address, but Pod IPs are ephemeral. If a Pod is deleted or recreated, it receives a new IP address.

| Without Service | With Service (`service-to-check-pod`) |
|---|---|
| Clients connect directly to the Pod IP | Clients connect to the Service name or ClusterIP |
| Connection breaks when Pod IP changes | Service updates its Endpoints automatically |
| No built-in stable DNS name for the Pod | Stable DNS name inside the cluster |

A Service matches Pods using `spec.selector` labels rather than hardcoded Pod IPs.

## 3. YAML Configuration

Pod manifest (`1-pod.yaml`):

```yaml
---
apiVersion: v1
kind: Pod
metadata:
  name: pod-to-check-service
  labels:
    app: backend
spec:
  containers:
    - name: nginx
      image: nginx
      ports:
        - containerPort: 80
```

Service manifest (`2-pod-service.yaml`):

```yaml
---
apiVersion: v1
kind: Service
metadata:
  name: service-to-check-pod
spec:
  selector:
    app: backend
  ports:
    - port: 80
      targetPort: 80
  type: ClusterIP
```

## 4. How does it work?

1. Apply `1-pod.yaml` to create the Pod `pod-to-check-service` with label `app: backend` listening on container port `80`.
2. Apply `2-pod-service.yaml` to create the `ClusterIP` Service `service-to-check-pod`.
3. The Service's `spec.selector` (`app: backend`) continuously watches for Pods with matching labels.
4. Kubernetes records `pod-to-check-service`'s IP and port `80` in the `Endpoints` (and `EndpointSlice`) object for `service-to-check-pod`.
5. Any Pod in the cluster sending traffic to `service-to-check-pod:80` (or its ClusterIP) is routed by `kube-proxy` to `pod-to-check-service` on `targetPort: 80`.

## 5. What happens if the Pod label changes or the Pod is deleted?

Suppose `pod-to-check-service` has its label `app: backend` removed or the Pod is deleted.

- The Pod no longer matches `spec.selector` (`app: backend`).
- Kubernetes immediately removes the Pod IP from the `service-to-check-pod` Endpoints list.
- Traffic sent to `service-to-check-pod` will fail until another Ready Pod with label `app: backend` exists.
- If a new Pod with label `app: backend` is created, the Service automatically adds it to Endpoints without modifying the Service manifest.

**Important:** A standalone Pod is not self-healing; if `pod-to-check-service` is deleted, Kubernetes will not recreate it automatically unless it is managed by a controller such as a `Deployment`.

## 6. Difference between Pod IP and Service (ClusterIP)

| Feature | Pod IP | Service (`ClusterIP`) |
|---|---|---|
| Lifespan | Ephemeral (changes on Pod recreation) | Persistent until the Service is deleted |
| Discovery | Must query Pod IP manually | Stable DNS (`<service-name>.<namespace>.svc.cluster.local`) |
| Coupling | Tightly coupled to a single Pod instance | Loosely coupled via label `selector` |
| Multi-Pod Support | Single Pod only | Automatically load-balances across all matching Pods |

## 7. Important Commands

Create the Pod and Service:

```bash
kubectl apply -f 1-pod.yaml
kubectl apply -f 2-pod-service.yaml
```

Check Pod status and IP:

```bash
kubectl get pod pod-to-check-service -o wide --show-labels
```

Check the Service and its ClusterIP:

```bash
kubectl get svc service-to-check-pod
```

Verify that the Service selected the Pod IP in Endpoints:

```bash
kubectl get endpoints service-to-check-pod
```

Describe the Service:

```bash
kubectl describe svc service-to-check-pod
```

Test connectivity from a temporary Pod inside the cluster:

```bash
kubectl run test-curl --image=curlimages/curl --rm -it --restart=Never -- curl http://service-to-check-pod
```

Delete the Service and Pod:

```bash
kubectl delete -f 2-pod-service.yaml
kubectl delete -f 1-pod.yaml
```

## 8. Interview Questions

**Q1. How does a Service know which Pod to forward traffic to?**

Through `spec.selector`, which matches the `metadata.labels` defined on the target Pod (`app: backend` in this example).

**Q2. What is the difference between `port` and `targetPort` in a Service?**

`port` is the port exposed by the Service itself (`ClusterIP`), while `targetPort` is the port on the backend Pod container (`containerPort`) receiving the traffic.

**Q3. How can you verify whether a Service has found its target Pod?**

Run `kubectl get endpoints <service-name>` or `kubectl describe svc <service-name>` and check that the Pod's IP and port appear under `Endpoints`.

**Q4. What happens if a Pod is not in the `Ready` state?**

Kubernetes removes unready Pod IPs from the Service's active Endpoints so traffic is not routed to containers that are not ready.

**Q5. Why is exposing a Deployment via a Service preferred over a standalone Pod in production?**

A standalone Pod is not recreated if it crashes or if its node fails, whereas a Deployment maintains the desired number of healthy replicas behind the Service.
