# Scaling and Autoscaling

## 1. What is Scaling and Autoscaling?

Scaling in Kubernetes adjusts the compute capacity or replica count of a workload to match demand. It can be done manually or automatically:

- **Manual Scaling**: Changing `replicas` directly with `kubectl scale` or editing the manifest.
- **Horizontal Pod Autoscaler (HPA)**: Automatically scales the number of Pod replicas based on CPU, memory, or custom metrics.
- **Vertical Pod Autoscaler (VPA)**: Adjusts CPU and memory requests/limits for existing Pods.
- **Cluster Autoscaler**: Adds or removes worker nodes in the cluster when Pods cannot be scheduled or nodes are underutilized.

## 2. Why do we need Scaling and Autoscaling?

Application traffic changes over time. Fixed replica counts lead to either wasted resources during low traffic or degraded performance and outages during traffic spikes.

| Mechanism | What Scales | Trigger |
|---|---|---|
| `kubectl scale` | Pod replicas | Manual operator command |
| HPA | Pod replicas | Metrics (CPU, memory, custom) |
| VPA | Pod CPU/Memory requests | Historical and current resource usage |
| Cluster Autoscaler | Cluster Nodes | Unschedulable Pods or underutilized nodes |

## 3. YAML Configuration

Deployment with resource requests (required by HPA for CPU-based scaling):

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: php-apache
spec:
  replicas: 1
  selector:
    matchLabels:
      app: php-apache
  template:
    metadata:
      labels:
        app: php-apache
    spec:
      containers:
        - name: php-apache
          image: registry.k8s.io/hpa-example
          ports:
            - containerPort: 80
          resources:
            requests:
              cpu: 200m
            limits:
              cpu: 500m
```

HorizontalPodAutoscaler manifest (`autoscaling/v2`):

```yaml
apiVersion: autoscaling/v2
kind: HorizontalPodAutoscaler
metadata:
  name: php-apache-hpa
spec:
  scaleTargetRef:
    apiVersion: apps/v1
    kind: Deployment
    name: php-apache
  minReplicas: 1
  maxReplicas: 10
  metrics:
    - type: Resource
      resource:
        name: cpu
        target:
          type: Utilization
          averageUtilization: 50
```

## 4. How does it work?

1. Deploy the target workload (`Deployment`, `ReplicaSet`, or `StatefulSet`) with container `resources.requests` defined.
2. Ensure `metrics-server` is running in the cluster so CPU and memory metrics are collected from kubelets.
3. Create the `HorizontalPodAutoscaler` pointing to the Deployment via `scaleTargetRef`.
4. The HPA controller queries metrics periodically (default every 15 seconds).
5. It calculates desired replicas using the ratio between current metric value and target value: `desiredReplicas = ceil[currentReplicas * (currentMetricValue / desiredMetricValue)]`.
6. If average CPU utilization exceeds `50%`, HPA scales up the Deployment up to `maxReplicas: 10`. When load drops, it scales down after a stabilization window (default 5 minutes) to avoid thrashing.

## 5. What happens if resource requests or metrics-server are missing?

Suppose you create an HPA targeting CPU utilization without `metrics-server` installed or without `resources.requests.cpu` set on the container.

- Running `kubectl get hpa` shows `<unknown>/50%` under the `TARGETS` column.
- `kubectl describe hpa` displays events such as `FailedGetResourceMetric` or `missing request for cpu`.
- HPA cannot compute utilization percentages and will not scale the Deployment.

**Important:** HPA cannot scale a `DaemonSet` because a DaemonSet runs one Pod per matching node rather than using a `replicas` field.

## 6. Difference between Manual Scaling, HPA, VPA and Cluster Autoscaler

| Feature | Manual Scaling | HPA | VPA | Cluster Autoscaler |
|---|---|---|---|---|
| Scaling Type | Horizontal | Horizontal | Vertical | Infrastructure (Nodes) |
| Target | Replicas | Replicas | Container CPU/Memory | Worker Nodes |
| Requires Metrics Server | No | Yes | Yes | No (watches Pending Pods / node utilization) |
| Pod Restart Needed | Only new Pods created | Only new Pods created | Yes, to apply new requests | Only when draining underutilized nodes |

## 7. Important Commands

Scale a Deployment manually:

```bash
kubectl scale deployment php-apache --replicas=5
```

Create an HPA imperatively:

```bash
kubectl autoscale deployment php-apache --cpu-percent=50 --min=1 --max=10
```

Check HPA status:

```bash
kubectl get hpa
```

Describe HPA details and scaling events:

```bash
kubectl describe hpa php-apache-hpa
```

Check Pod and Node resource usage (requires metrics-server):

```bash
kubectl top pods
kubectl top nodes
```

## 8. Interview Questions

**Q1. What are the prerequisites for CPU-based Horizontal Pod Autoscaling?**

`metrics-server` must be running in the cluster, and the target Pod containers must define `resources.requests.cpu`.

**Q2. What happens when `kubectl get hpa` shows `<unknown>` in the TARGETS column?**

It usually means `metrics-server` is unavailable or not yet reporting metrics, or the target containers do not have resource `requests` configured.

**Q3. How does HPA avoid rapid scale-up and scale-down oscillation (thrashing)?**

HPA uses a stabilization window (default 300 seconds for scale-down in `autoscaling/v2`) and tolerance thresholds before reducing replicas.

**Q4. Can HPA and VPA be used together on the same CPU/memory metric?**

No. Using both HPA and VPA on the same CPU or memory metric causes conflicting scaling decisions.

**Q5. Which Kubernetes workloads can HPA scale?**

HPA scales workloads that implement the scale subresource, such as `Deployment`, `ReplicaSet`, and `StatefulSet`, but not `DaemonSet`.
