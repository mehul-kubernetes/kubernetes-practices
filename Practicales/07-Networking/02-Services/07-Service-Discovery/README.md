# Service Discovery

## 1. What is Service Discovery?

Service Discovery in Kubernetes is the mechanism that allows Pods and external clients to locate and communicate with Services dynamically without hardcoding Pod IP addresses.

Kubernetes provides two primary mechanisms for Service Discovery:
- CoreDNS (DNS-based discovery, the standard and recommended method)
- Environment variables (injected into Pods at startup)

## 2. Why do we need Service Discovery?

Pods in Kubernetes are ephemeral. Whenever a Pod restarts, scales, or gets rescheduled, it receives a new IP address.

Hardcoding Pod IPs in application configurations breaks communication. Service Discovery solves this by giving applications a stable DNS name (such as `my-service.default.svc.cluster.local`) or environment variable pointing to the stable ClusterIP of a Service.

## 3. YAML Configuration

```yaml
apiVersion: v1
kind: Service
metadata:
  name: backend-svc
  namespace: prod
spec:
  selector:
    app: backend
  ports:
    - protocol: TCP
      port: 80
      targetPort: 8080
---
apiVersion: v1
kind: Pod
metadata:
  name: frontend-pod
  namespace: prod
spec:
  containers:
    - name: frontend
      image: busybox:1.36
      command: ["sh", "-c", "nslookup backend-svc.prod.svc.cluster.local && sleep 3600"]
```

## 4. How does it work?

1. You create a Service (for example, `backend-svc` in namespace `prod`).
2. CoreDNS watches the Kubernetes API server for new Services and Endpoints/EndpointSlices.
3. CoreDNS creates a DNS A/AAAA record mapping `backend-svc.prod.svc.cluster.local` to the Service ClusterIP.
4. For Pods in the same namespace (`prod`), short name resolution (`backend-svc`) resolves directly.
5. For Pods in another namespace, cross-namespace DNS (`backend-svc.prod` or `backend-svc.prod.svc.cluster.local`) resolves to the Service ClusterIP.
6. Kubelet also injects `<SERVICE_NAME>_SERVICE_HOST` and `<SERVICE_NAME>_SERVICE_PORT` environment variables into newly created Pods in the same namespace.

## 5. What happens if a Service is created after a Pod starts?

Suppose `frontend-pod` is already running before `backend-svc` is created.

- **DNS discovery works immediately:** Once CoreDNS registers `backend-svc`, `frontend-pod` can resolve `backend-svc` via DNS.
- **Environment variables will be missing:** Kubelet injects Service environment variables only at Pod creation time. Existing Pods do not receive environment variables for Services created later.

**Important:** Always prefer DNS over environment variables for Service Discovery so startup order does not break connectivity.

## 6. Difference between DNS and Environment Variable Service Discovery

| Feature | DNS (CoreDNS) | Environment Variables |
|---|---|---|
| Creation order dependency | No, works anytime | Yes, Service must exist before Pod starts |
| Cross-namespace support | Yes (`svc.namespace.svc.cluster.local`) | No, same namespace only |
| Standard recommendation | Recommended default | Legacy / fallback |
| Headless Service support | Yes, returns Pod IPs directly | Not suitable for individual Pod discovery |

## 7. Important Commands

Check CoreDNS Pods in kube-system:

```bash
kubectl get pods -n kube-system -l k8s-app=kube-dns
```

Check the kube-dns Service:

```bash
kubectl get svc -n kube-system kube-dns
```

Test DNS resolution from a temporary Pod:

```bash
kubectl run dns-test --image=busybox:1.36 --rm -it --restart=Never -- nslookup backend-svc.prod.svc.cluster.local
```

Inspect `/etc/resolv.conf` inside a Pod:

```bash
kubectl exec -it frontend-pod -n prod -- cat /etc/resolv.conf
```

Inspect injected Service environment variables inside a Pod:

```bash
kubectl exec -it frontend-pod -n prod -- env | grep SERVICE
```

## 8. Interview Questions

**Q1. What is the full DNS format for a Kubernetes Service?**

`<service-name>.<namespace>.svc.cluster.local` (where `cluster.local` is the default cluster domain).

**Q2. Can a Pod in namespace `dev` access a Service named `db` in namespace `prod` using just `db`?**

No. Using the short name `db` only resolves within the same namespace. From `dev`, it must use `db.prod` or `db.prod.svc.cluster.local`.

**Q3. Why is DNS preferred over environment variables for Service Discovery?**

DNS has no dependency on Pod/Service creation order and works across namespaces.

**Q4. What happens to DNS resolution for a Headless Service (`clusterIP: None`)?**

CoreDNS returns the IP addresses of all backing Pods (A/AAAA records) instead of a single virtual ClusterIP.

**Q5. Which component inside the cluster handles Service DNS resolution?**

CoreDNS (deployed in the `kube-system` namespace and exposed via the `kube-dns` Service).
