# PodDisruptionBudget (PDB)

## 1. What is PodDisruptionBudget?

A `PodDisruptionBudget` (PDB) is a Kubernetes policy object (`policy/v1`) that limits the number of Pods of a replicated application that can be down simultaneously during **voluntary disruptions**.

Voluntary disruptions include:
- Node drains for maintenance or OS upgrades (`kubectl drain`)
- Cluster autoscaler scaling down nodes
- Cloud provider node pool upgrades or instance replacements

Involuntary disruptions (not blocked by a PDB) include:
- Hardware failure or kernel panic on a node
- VM deletion or network partition
- Node running out of resources (OOM / eviction by kubelet)

## 2. Why do we need PodDisruptionBudget?

When draining a worker node for maintenance, Kubernetes evicts all Pods on that node. Without a PDB, draining multiple nodes or evicting several replicas of a service at the same time could take down the entire application.

With a PDB, you define a minimum availability guarantee using either:
- `minAvailable`: Minimum number (or percentage) of Pods that must remain `Ready`.
- `maxUnavailable`: Maximum number (or percentage) of Pods that can be unavailable at once.

| Desired Replicas | PDB Setting | Allowed Evictions at Once |
|---|---|---|
| 3 | `minAvailable: 2` | At most 1 Pod |
| 3 | `maxUnavailable: 1` | At most 1 Pod |

## 3. YAML Configuration

Deployment (`pdb-pod.yml`):

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: nginx
spec:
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
```

PodDisruptionBudget (`pdb-policy.yaml`):

```yaml
apiVersion: policy/v1
kind: PodDisruptionBudget
metadata:
  name: nginx-pdb
spec:
  minAvailable: 2
  selector:
    matchLabels:
      app: nginx
```

## 4. How does it work?

1. Deploy `pdb-pod.yml` to create 3 `nginx` Pods matching label `app: nginx`.
2. Apply `pdb-policy.yaml` to create `nginx-pdb` with `minAvailable: 2`.
3. The PDB controller tracks all `Ready` Pods matching `app: nginx` and sets `ALLOWED DISRUPTIONS` to `1` (`3 current - 2 minAvailable = 1`).
4. When an administrator runs `kubectl drain worker-1 --ignore-daemonsets`, `kubectl` uses the Eviction API instead of deleting Pods directly.
5. If evicting a Pod keeps at least 2 Pods `Ready`, the Eviction API allows it and decrements `ALLOWED DISRUPTIONS` to `0`.
6. Any further eviction request is blocked until a replacement Pod is scheduled on another node and becomes `Ready`.

## 5. What happens if `ALLOWED DISRUPTIONS` is 0 during `kubectl drain`?

Suppose only 2 of the 3 `nginx` Pods are currently `Ready` (or `minAvailable` equals `replicas`).

- `ALLOWED DISRUPTIONS` in `kubectl get pdb` is `0`.
- Running `kubectl drain worker-1 --ignore-daemonsets` blocks with an error like `Cannot evict pod as it would violate the pod's disruption budget`.
- `kubectl drain` keeps retrying until another healthy replica becomes `Ready` or the operator intervenes.
- Note that `kubectl delete pod` bypasses the Eviction API and is **not** blocked by a PDB.

**Important:** You can specify either `minAvailable` or `maxUnavailable` in a single `PodDisruptionBudget`, never both in the same manifest.

## 6. Difference between minAvailable, maxUnavailable and Direct Deletion

| Mechanism | Purpose | Blocks `kubectl drain`? | Blocks `kubectl delete pod`? |
|---|---|---|---|
| `minAvailable` | Ensures at least N or X% Pods stay Ready | Yes, if violated | No |
| `maxUnavailable` | Limits unavailable Pods to at most N or X% | Yes, if violated | No |
| Hardware / Node Crash | Involuntary disruption | Not applicable | Not applicable |

## 7. Important Commands

Apply the Deployment and PDB:

```bash
kubectl apply -f pdb-pod.yml
kubectl apply -f pdb-policy.yaml
```

Check PDB status and allowed disruptions:

```bash
kubectl get pdb
```

Describe the PDB:

```bash
kubectl describe pdb nginx-pdb
```

Check Pod placement across nodes:

```bash
kubectl get pods -o wide
```

Drain a worker node safely while respecting PDBs:

```bash
kubectl drain worker-1 --ignore-daemonsets
```

## 8. Interview Questions

**Q1. What is a PodDisruptionBudget (PDB)?**

It is a Kubernetes policy resource that protects replicated workloads by limiting how many Pods can be voluntarily disrupted at the same time.

**Q2. Which API version is used for PodDisruptionBudget in modern Kubernetes?**

`policy/v1` (introduced in Kubernetes 1.21; `policy/v1beta1` was removed in 1.25).

**Q3. Can a PodDisruptionBudget prevent involuntary disruptions like a node hardware failure?**

No. PDBs only apply to voluntary disruptions initiated through the Eviction API, such as `kubectl drain` or cluster autoscaler scale-down.

**Q4. Can you set both `minAvailable` and `maxUnavailable` in the same PDB?**

No. Only one of `minAvailable` or `maxUnavailable` may be specified in a single PDB object.

**Q5. Why can `kubectl drain` hang forever if `minAvailable` equals `replicas` (for example, 3 out of 3)?**

Because `ALLOWED DISRUPTIONS` becomes `0`, so the Eviction API refuses to evict any Pod until an extra Pod is already running and `Ready`.
