# StatefulSet

## 1. What is StatefulSet?

`StatefulSet` is a Kubernetes workload API object used to manage stateful applications that require stable network identities, persistent storage, and ordered deployment or scaling.

Unlike a Deployment where Pods are interchangeable, each Pod in a StatefulSet maintains a persistent identity across rescheduling.

It is mainly used for stateful applications such as:
- Relational databases (MySQL, PostgreSQL)
- Distributed NoSQL databases (MongoDB, Cassandra)
- Search engines (Elasticsearch)
- Distributed messaging and coordination systems (Kafka, ZooKeeper, etcd)

## 2. Why do we need StatefulSet?

Stateless applications can use any Pod with any name and shared or ephemeral storage. Stateful applications need predictable naming, dedicated storage per instance, and controlled startup/shutdown order.

| Feature | Benefit in StatefulSet |
|---|---|
| Stable Pod Name | Predictable ordinal names: `web-0`, `web-1`, `web-2` |
| Stable Network ID | Predictable DNS via a Headless Service: `web-0.nginx.default.svc.cluster.local` |
| Dedicated Storage | Each Pod gets its own PVC via `volumeClaimTemplates` |
| Ordered Operations | Pods start (`0` -> `1` -> `2`) and terminate (`2` -> `1` -> `0`) in order |

## 3. YAML Configuration

A StatefulSet requires a governing Headless Service (`clusterIP: None`) referenced by `spec.serviceName`:

```yaml
apiVersion: v1
kind: Service
metadata:
  name: nginx
  labels:
    app: nginx
spec:
  ports:
    - port: 80
      name: web
  clusterIP: None
  selector:
    app: nginx
---
apiVersion: apps/v1
kind: StatefulSet
metadata:
  name: web
spec:
  serviceName: "nginx"
  replicas: 3
  selector:
    matchLabels:
      app: nginx
  template:
    metadata:
      labels:
        app: nginx
    spec:
      containers:
        - name: nginx
          image: nginx
          ports:
            - containerPort: 80
              name: web
          volumeMounts:
            - name: www
              mountPath: /usr/share/nginx/html
  volumeClaimTemplates:
    - metadata:
        name: www
      spec:
        accessModes: ["ReadWriteOnce"]
        resources:
          requests:
            storage: 1Gi
```

## 4. How does it work?

1. Create the Headless Service (`clusterIP: None`) named `nginx` and the StatefulSet named `web` with `replicas: 3`.
2. The StatefulSet controller creates `web-0` first and waits until it is `Running` and `Ready`.
3. Once `web-0` is ready, it creates `web-1`, and then `web-2` in strict ordinal order.
4. For each Pod, `volumeClaimTemplates` creates a dedicated PVC (`www-web-0`, `www-web-1`, `www-web-2`).
5. The Headless Service provides individual DNS A/AAAA records for each Pod (`<pod-name>.<service-name>.<namespace>.svc.cluster.local`).
6. When scaling down from 3 to 1, Kubernetes terminates `web-2` first, waits for it to terminate, and then terminates `web-1`.

## 5. What happens if a Pod is deleted or rescheduled?

Suppose `web-1` fails or is manually deleted.

- The StatefulSet controller creates a replacement Pod with the exact same name `web-1` (never a random hash).
- The replacement Pod reattaches to its original PVC (`www-web-1`), retaining its stored data.
- Its DNS record (`web-1.nginx.default.svc.cluster.local`) updates to point to the new Pod IP.
- If the StatefulSet itself is deleted or scaled down, the PVCs are **not** deleted automatically to prevent accidental data loss.

**Important:** You must manually delete PVCs created by a StatefulSet if you want to reclaim the storage after deleting the StatefulSet (unless configured otherwise via `persistentVolumeClaimRetentionPolicy`).

## 6. Difference between StatefulSet, Deployment and DaemonSet

| Feature | StatefulSet | Deployment | DaemonSet |
|---|---|---|---|
| Pod Naming | Ordered ordinals (`app-0`, `app-1`) | Random hash (`app-7d9f8c-xyz12`) | Node-tied random suffix (`app-abcde`) |
| Storage | Dedicated PVC per Pod | Shared PVC or ephemeral | Node-local or shared |
| Startup/Shutdown Order | Sequential (`0..N-1` / `N-1..0`) | Parallel | One Pod per matching node |
| Network Identity | Stable DNS per Pod via Headless Service | Load-balanced via ClusterIP Service | Node-level agents / host networking |
| Use Case | Databases, Kafka, ZooKeeper | Stateless web apps, APIs | Log collectors, monitoring agents |

## 7. Important Commands

Apply the StatefulSet and Headless Service:

```bash
kubectl apply -f statefulset.yaml
```

Watch StatefulSet Pods start sequentially:

```bash
kubectl get pods -l app=nginx -w
```

List StatefulSets:

```bash
kubectl get statefulsets
```

Describe a StatefulSet:

```bash
kubectl describe statefulset web
```

Scale a StatefulSet:

```bash
kubectl scale statefulset web --replicas=5
```

Check PVCs created by the StatefulSet:

```bash
kubectl get pvc
```

Delete the StatefulSet (leaves PVCs intact):

```bash
kubectl delete statefulset web
```

## 8. Interview Questions

**Q1. What is the difference between a Deployment and a StatefulSet?**

A Deployment manages stateless Pods with random names and shared or ephemeral storage, whereas a StatefulSet provides ordered Pod creation/deletion, stable ordinal names, stable DNS identities, and dedicated PVCs per Pod.

**Q2. Why does a StatefulSet need a Headless Service?**

A Headless Service (`clusterIP: None`) allows DNS queries to resolve directly to each individual Pod's IP (`<pod>.<service>.<ns>.svc.cluster.local`) instead of load balancing through a single virtual ClusterIP.

**Q3. In what order does a StatefulSet create and delete Pods?**

By default (`OrderedReady`), Pods are created sequentially from `0` to `N-1` and terminated in reverse order from `N-1` down to `0`.

**Q4. Are PVCs deleted automatically when you scale down or delete a StatefulSet?**

No, by default Kubernetes preserves the PVCs so data is not accidentally lost; they must be deleted manually or managed via `persistentVolumeClaimRetentionPolicy`.

**Q5. Can a StatefulSet deploy Pods in parallel instead of sequentially?**

Yes. Setting `spec.podManagementPolicy: Parallel` launches or terminates all Pods simultaneously while still maintaining unique ordinal identities and dedicated PVCs.
