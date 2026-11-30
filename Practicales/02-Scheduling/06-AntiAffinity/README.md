# Pod Anti-Affinity

## 1. What is Anti-Affinity?

Pod Anti-Affinity (`podAntiAffinity`) is a Kubernetes scheduling rule that prevents Pods from being scheduled onto nodes that already run Pods matching specific labels within a defined topology domain.

It is commonly used for:
- Spreading replicas across different nodes for high availability
- Separating workloads across availability zones
- Isolating resource-intensive or noisy-neighbor applications
- Preventing single points of failure

## 2. Why do we need Anti-Affinity?

By default, the Kubernetes scheduler may place multiple replicas of a Deployment on the same node if that node has sufficient resources. If that node fails, all those replicas go down together.

With `podAntiAffinity`, you can instruct the scheduler to spread Pods across nodes or zones:

| Pod Name | Node Assigned | Topology Key |
|---|---|---|
| web-1 | worker-1 | kubernetes.io/hostname |
| web-2 | worker-2 | kubernetes.io/hostname |
| web-3 | worker-3 | kubernetes.io/hostname |

There are two rule types:
- `requiredDuringSchedulingIgnoredDuringExecution`: Hard requirement; the Pod stays `Pending` if no matching node satisfies the rule.
- `preferredDuringSchedulingIgnoredDuringExecution`: Soft preference; the scheduler tries to avoid matching nodes, but still schedules the Pod if no other node is available.

## 3. YAML Configuration

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: web-app
spec:
  replicas: 3
  selector:
    matchLabels:
      app: web
  template:
    metadata:
      labels:
        app: web
    spec:
      affinity:
        podAntiAffinity:
          requiredDuringSchedulingIgnoredDuringExecution:
            - labelSelector:
                matchExpressions:
                  - key: app
                    operator: In
                    values:
                      - web
              topologyKey: kubernetes.io/hostname
      containers:
        - name: nginx
          image: nginx:latest
```

## 4. How does it work?

1. Create the Deployment with 3 replicas and a `podAntiAffinity` rule targeting `app: web`.
2. The first Pod (`web-1`) is scheduled onto an available node, such as `worker-1`.
3. When scheduling `web-2`, `kube-scheduler` checks the `topologyKey` (`kubernetes.io/hostname`) on each node.
4. Since `worker-1` already hosts a Pod with `app: web`, `worker-1` is excluded from placement.
5. `web-2` is placed on `worker-2`, and `web-3` is placed on `worker-3`.
6. Each replica runs on a distinct node.

## 5. What happens if there are fewer nodes than replicas?

Suppose a cluster has 2 worker nodes and the Deployment requests 3 replicas with `requiredDuringSchedulingIgnoredDuringExecution`.

- The first 2 Pods are scheduled on `worker-1` and `worker-2`.
- The 3rd Pod remains in the `Pending` state because no node exists without an `app: web` Pod.
- Running `kubectl describe pod <pod-name>` shows a `FailedScheduling` event explaining that `podAntiAffinity` rules prevented placement.
- If `preferredDuringSchedulingIgnoredDuringExecution` was used instead, the 3rd Pod would still be scheduled onto one of the existing nodes.

**Important:** `IgnoredDuringExecution` means that if labels on existing Pods change after scheduling, already-running Pods are not evicted.

## 6. Difference between nodeAffinity, podAffinity and podAntiAffinity

| Feature | Target | Purpose | Typical Topology |
|---|---|---|---|
| nodeAffinity | Node labels | Schedule Pods onto specific nodes | Node attributes |
| podAffinity | Pod labels | Co-locate Pods together in the same domain | Node or zone |
| podAntiAffinity | Pod labels | Separate Pods across different domains | Node or zone |
| Topology Spread Constraints | Pod labels | Evenly distribute Pods with configurable skew | Node, zone, or custom key |

## 7. Important Commands

Apply the Anti-Affinity Deployment:

```bash
kubectl apply -f anti-affinity.yaml
```

Check which nodes Pods are scheduled on:

```bash
kubectl get pods -o wide
```

Check node labels used for `topologyKey`:

```bash
kubectl get nodes --show-labels
```

Inspect scheduling failure events for Pending Pods:

```bash
kubectl describe pod <pod-name>
```

Check cluster events:

```bash
kubectl get events --sort-by=.metadata.creationTimestamp
```

## 8. Interview Questions

**Q1. What is podAntiAffinity in Kubernetes?**

It is a scheduling rule that instructs `kube-scheduler` not to place a Pod in a topology domain (such as a node or zone) that already runs Pods matching a specified label selector.

**Q2. What is the purpose of `topologyKey` in podAntiAffinity?**

`topologyKey` specifies the node label key (such as `kubernetes.io/hostname` or `topology.kubernetes.io/zone`) that defines the boundary for spreading Pods.

**Q3. What is the difference between required and preferred podAntiAffinity?**

`requiredDuringSchedulingIgnoredDuringExecution` is a strict rule that leaves the Pod `Pending` if unmet, whereas `preferredDuringSchedulingIgnoredDuringExecution` is a soft preference weighted by `weight` (1 to 100).

**Q4. Does podAntiAffinity evict already running Pods if labels change?**

No. The `IgnoredDuringExecution` suffix means the rule is only evaluated during initial scheduling.

**Q5. How does podAntiAffinity differ from Pod Topology Spread Constraints?**

`podAntiAffinity` provides binary attract/repel rules per topology domain, while `topologySpreadConstraints` gives fine-grained control over maximum skew (`maxSkew`) across domains.
