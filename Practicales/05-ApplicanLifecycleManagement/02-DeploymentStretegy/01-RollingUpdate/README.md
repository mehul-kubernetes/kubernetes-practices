# RollingUpdate Deployment Strategy

## 1. What is RollingUpdate?

`RollingUpdate` is the default Deployment update strategy in Kubernetes. It updates Pods incrementally by replacing old ReplicaSet Pods with new ReplicaSet Pods in controlled batches, avoiding application downtime.

It is mainly used for:
- Zero-downtime application releases
- Production web services and APIs
- Safe rollouts with readiness probe verification
- Instant rollback support when a release fails

## 2. Why do we need RollingUpdate?

When updating an application image or configuration, terminating all Pods at once causes an outage. `RollingUpdate` keeps the service available throughout the deployment using two key parameters:

- `maxUnavailable`: Maximum number or percentage of Pods that can be unavailable during the update (default `25%`).
- `maxSurge`: Maximum number or percentage of Pods that can be created above the desired `replicas` count (default `25%`).

| Setting | Example (`replicas: 4`) | Effect |
|---|---|---|
| `maxSurge: 1` | Up to 5 total Pods | One extra new Pod can be created before deleting an old one |
| `maxUnavailable: 1` | At least 3 ready Pods | At most one old Pod can be terminated at a time |

## 3. YAML Configuration

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: nginx-deploy
spec:
  replicas: 4
  strategy:
    type: RollingUpdate
    rollingUpdate:
      maxSurge: 1
      maxUnavailable: 1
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
          image: nginx:1.25
          ports:
            - containerPort: 80
          readinessProbe:
            httpGet:
              path: /
              port: 80
            initialDelaySeconds: 5
            periodSeconds: 5
```

## 4. How does it work?

1. Create the Deployment with `replicas: 4` and image `nginx:1.25`; Kubernetes creates ReplicaSet v1 with 4 Pods.
2. Update the container image to `nginx:1.26`.
3. The Deployment controller creates ReplicaSet v2.
4. Respecting `maxSurge: 1` and `maxUnavailable: 1`, it scales up ReplicaSet v2 while scaling down ReplicaSet v1 gradually.
5. Kubernetes waits for each new Pod to pass its `readinessProbe` before continuing to replace remaining old Pods.
6. Once all 4 Pods run `nginx:1.26` and are `Ready`, ReplicaSet v1 is scaled to 0 and kept for rollback history.

## 5. What happens if a new Pod fails its readiness check?

Suppose `nginx:1.26` is broken or has a failing `readinessProbe`.

- The new Pod in ReplicaSet v2 never reaches the `Ready` state.
- The RollingUpdate pauses automatically so `maxUnavailable` is not violated.
- Existing healthy Pods in ReplicaSet v1 remain running and continue serving traffic.
- If `progressDeadlineSeconds` (default 600s) expires, the Deployment condition reports `ProgressDeadlineExceeded`, and you can roll back to the previous revision.

**Important:** `maxSurge` and `maxUnavailable` cannot both be `0` at the same time, otherwise no Pods can be created or deleted.

## 6. Difference between RollingUpdate and Recreate

| Feature | RollingUpdate | Recreate |
|---|---|---|
| Default Strategy | Yes | No |
| Downtime | Zero downtime (with readiness probes) | Downtime occurs while old Pods terminate |
| Old and New Versions | Run side by side temporarily | Never run simultaneously |
| Resource Usage | Temporarily higher (when `maxSurge > 0`) | Lower (old Pods deleted before new ones start) |
| Key Parameters | `maxSurge`, `maxUnavailable` | None |

## 7. Important Commands

Update the Deployment image:

```bash
kubectl set image deployment/nginx-deploy nginx=nginx:1.26 --record
```

Watch rollout progress:

```bash
kubectl rollout status deployment/nginx-deploy
```

View rollout history:

```bash
kubectl rollout history deployment/nginx-deploy
```

Pause and resume a rollout:

```bash
kubectl rollout pause deployment/nginx-deploy
kubectl rollout resume deployment/nginx-deploy
```

Roll back to the previous revision:

```bash
kubectl rollout undo deployment/nginx-deploy
```

Roll back to a specific revision:

```bash
kubectl rollout undo deployment/nginx-deploy --to-revision=1
```

## 8. Interview Questions

**Q1. What is the default Deployment strategy in Kubernetes?**

`RollingUpdate` is the default strategy, with default `maxSurge: 25%` and `maxUnavailable: 25%`.

**Q2. What do `maxSurge` and `maxUnavailable` control?**

`maxSurge` limits how many extra Pods above desired `replicas` can exist during an update, while `maxUnavailable` limits how many Pods can be unavailable during the update.

**Q3. Can `maxSurge` and `maxUnavailable` both be set to 0?**

No. Setting both to `0` prevents Kubernetes from either adding a new Pod or removing an old Pod.

**Q4. Why is a `readinessProbe` important during a RollingUpdate?**

Without a `readinessProbe`, Kubernetes considers a Pod ready as soon as its container starts, which can cause traffic to be routed to an uninitialized application and result in dropped requests.

**Q5. How do you roll back a failed RollingUpdate?**

Run `kubectl rollout undo deployment/<name>` to revert to the previous ReplicaSet, or specify `--to-revision=<n>` for an earlier revision.
