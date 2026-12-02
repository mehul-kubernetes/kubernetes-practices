# Namespace-Based DNS Resolution

## 1. What is Namespace-Based DNS Resolution?

Namespace-based DNS resolution determines how short names and qualified DNS names resolve depending on the namespace of the calling Pod and the namespace of the target Service.

Kubernetes automatically configures `/etc/resolv.conf` inside every Pod with namespace-specific `search` paths so Pods can use short names within their own namespace while still reaching Services in other namespaces.

Typical `/etc/resolv.conf` search list for a Pod in namespace `dev`:
```text
search dev.svc.cluster.local svc.cluster.local cluster.local
```

## 2. Why do we need Namespace-Based DNS Resolution?

In multi-tenant or multi-environment clusters (e.g., `dev`, `staging`, `prod`), teams often deploy Services with identical names like `api` or `db` in different namespaces.

Namespace-based DNS resolution provides:
- Environment isolation using identical short Service names (`db` in `dev` resolves to `dev`'s database, not `prod`'s)
- Convenient short-name access within the same namespace
- Explicit cross-namespace discovery using `<service>.<namespace>`

| Query from a Pod in `dev` | Resolved Target |
|---|---|
| `db` | `db.dev.svc.cluster.local` |
| `db.prod` | `db.prod.svc.cluster.local` |
| `db.prod.svc.cluster.local` | `db.prod.svc.cluster.local` |

## 3. YAML Configuration

```yaml
apiVersion: v1
kind: Namespace
metadata:
  name: frontend
---
apiVersion: v1
kind: Namespace
metadata:
  name: backend
---
apiVersion: v1
kind: Service
metadata:
  name: api-svc
  namespace: backend
spec:
  selector:
    app: api
  ports:
    - port: 80
      targetPort: 8080
---
apiVersion: v1
kind: Pod
metadata:
  name: client-pod
  namespace: frontend
spec:
  containers:
    - name: busybox
      image: busybox:1.28
      command: ["sleep", "3600"]
```
## 4. Check in NGNIX pod (service-discovery.yaml)

```yaml

apiVersion: v1
kind: Namespace
metadata:
  name: frontend
---
apiVersion: v1
kind: Namespace
metadata:
  name: backend
---
apiVersion: v1
kind: Service
metadata:
  name: api-svc
  namespace: backend
spec:
  type: ClusterIP
  selector:
    app: api
  ports:
    - protocol: TCP
      port: 80
      targetPort: 80
---
apiVersion: v1
kind: Pod
metadata:
  name: client-pod
  namespace: frontend
spec:
  containers:
    - name: busybox
      image: busybox:1.28
      command: ["sleep", "3600"]
---
apiVersion: v1
kind: Pod
metadata:
  name: nginx-pod
  namespace: backend
  labels:
    app: api
spec:
  containers:
    - name: nginx
      image: nginx:latest
      ports:
        - containerPort: 80
```
## 5. How does it work?

1. When `client-pod` is created in the `frontend` namespace, kubelet sets its `/etc/resolv.conf` search line to `frontend.svc.cluster.local svc.cluster.local cluster.local`.
2. If `client-pod` queries `api-svc` (no dots), the resolver first tries `api-svc.frontend.svc.cluster.local`. Since `api-svc` is in `backend`, this fails with NXDOMAIN.
3. Next, the resolver tries `api-svc.svc.cluster.local` and `api-svc.cluster.local`, which also fail.
4. When `client-pod` queries `api-svc.backend` (1 dot), if `ndots:5` is set, the resolver applies search suffixes and tries `api-svc.backend.frontend.svc.cluster.local` first, then `api-svc.backend.svc.cluster.local`, which succeeds.
5. Querying the FQDN `api-svc.backend.svc.cluster.local` (4 dots, or with a trailing dot `api-svc.backend.svc.cluster.local.`) resolves directly to the `backend` Service IP.

## 6. What happens if two namespaces have Services with the same name?

Suppose both `frontend` and `backend` namespaces have a Service named `redis`.

- A Pod in `frontend` querying `redis` always resolves `redis.frontend.svc.cluster.local`.
- A Pod in `backend` querying `redis` always resolves `redis.backend.svc.cluster.local`.
- To reach the `backend` Service from `frontend`, the Pod must explicitly use `redis.backend` or `redis.backend.svc.cluster.local`.

**Important:** Cross-namespace DNS resolution works by default unless restricted by a `NetworkPolicy` blocking DNS (port 53) or cross-namespace Pod traffic.

## 7. Difference between Short Name, Namespace-Qualified Name and FQDN

| Format | Example (Target in `backend`) | Works from Same Namespace (`backend`) | Works from Other Namespace (`frontend`) |
|---|---|---|---|
| Short name | `api-svc` | Yes | No |
| Service + Namespace | `api-svc.backend` | Yes | Yes |
| Service + Namespace + svc | `api-svc.backend.svc` | Yes | Yes |
| Full FQDN | `api-svc.backend.svc.cluster.local` | Yes | Yes |

## 8. Important Commands

Inspect `/etc/resolv.conf` inside `client-pod` in the `frontend` namespace:

```bash
kubectl exec -n frontend client-pod -- cat /etc/resolv.conf
```

Test cross-namespace resolution using `<service>.<namespace>`:

```bash
kubectl exec -n frontend client-pod -- nslookup api-svc.backend
```

Test cross-namespace resolution using the FQDN:

```bash
kubectl exec -n frontend client-pod -- nslookup api-svc.backend.svc.cluster.local
```

List all Services across all namespaces:

```bash
kubectl get svc --all-namespaces
```

## 9. Interview Questions

**Q1. How does a Pod in namespace `app-a` reach a Service `db` in namespace `app-b`?**

By using `db.app-b`, `db.app-b.svc`, or the full FQDN `db.app-b.svc.cluster.local`.

**Q2. Why does a short name like `db` only resolve within the Pod's own namespace?**

Because kubelet configures the first search domain in the Pod's `/etc/resolv.conf` as `<pod-namespace>.svc.cluster.local`.

**Q3. Can a NetworkPolicy block namespace-based DNS resolution?**

DNS resolution itself goes to CoreDNS in `kube-system` on UDP/TCP port 53. If an egress NetworkPolicy blocks traffic to `kube-system` port 53, DNS queries fail; otherwise, DNS resolves names, though NetworkPolicies can still block the subsequent traffic to the target namespace's Pods.

**Q4. What happens if you query `svc-name.other-namespace.` with a trailing dot?**

Because of the trailing dot, the DNS resolver treats it as an absolute FQDN and skips the `search` domains, so `svc-name.other-namespace.` will fail to resolve `svc-name.other-namespace.svc.cluster.local`.

**Q5. Which search domain allows `service.namespace` (without `.svc.cluster.local`) to work?**

The second entry in `/etc/resolv.conf`: `svc.cluster.local`, which expands `service.namespace` into `service.namespace.svc.cluster.local`.
