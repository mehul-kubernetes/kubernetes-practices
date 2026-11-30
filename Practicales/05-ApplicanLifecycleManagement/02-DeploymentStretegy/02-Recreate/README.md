# Recreate Deployment Strategy

## 1. What is Recreate?

`Recreate` is a Kubernetes Deployment update strategy that terminates all existing Pods before creating new Pods with the updated specification.

It is mainly used when:
- Old and new versions of an application cannot run simultaneously
- Applications share a single ReadWriteOnce (`RWO`) volume that only one Pod can mount at a time
- Database schema migrations or exclusive file locks prevent concurrent versions
- Cluster capacity is too limited to run extra surge Pods

## 2. Why do we need Recreate?

In a `RollingUpdate`, old and new versions run concurrently while traffic shifts. For certain stateful or legacy workloads, concurrent execution causes data corruption, lock conflicts, or incompatible schema access.

With `Recreate`:
- All existing Pods are guaranteed to stop before any new Pod starts.
- No extra compute capacity is needed for surge Pods.
- A brief downtime window occurs between terminating old Pods and starting new Pods.

## 3. YAML Configuration

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: legacy-app
spec:
  replicas: 3
  strategy:
    type: Recreate
  selector:
    matchLabels:
      app: legacy-app
  template:
    metadata:
      labels:
        app: legacy-app
    spec:
      containers:
        - name: app
          image: nginx:1.25
          ports:
            - containerPort: 80
```

## 4. How does it work?

1. Create the Deployment with `strategy.type: Recreate` and `replicas: 3`.
2. Kubernetes creates ReplicaSet v1 with 3 Pods running `nginx:1.25`.
3. Update the Deployment image to `nginx:1.26`.
4. The Deployment controller scales ReplicaSet v1 down to `0` and waits until all old Pods are completely terminated.
5. Once zero old Pods remain, Kubernetes creates ReplicaSet v2 and scales it up to `3`.
6. New Pods running `nginx:1.26` start and become `Ready`.

## 5. What happens if a new Pod fails after Recreate?

Suppose the new image `nginx:1.26` fails with `ImagePullBackOff` or `CrashLoopBackOff`.

- Because all old Pods in ReplicaSet v1 were already deleted, the application remains completely unavailable until fixed or rolled back.
- Unlike `RollingUpdate`, no old Pods stay behind to keep serving traffic during the failure.
- You must run `kubectl rollout undo deployment/legacy-app` or fix the manifest to restore service.

**Important:** `Recreate` does not accept `rollingUpdate` fields (`maxSurge` or `maxUnavailable`) in `spec.strategy`.

## 6. Difference between Recreate and RollingUpdate

| Feature | Recreate | RollingUpdate |
|---|---|---|
| Downtime | Yes, during Pod replacement | No, when configured with readiness probes |
| Concurrent Versions | Never | Temporarily during rollout |
| Extra Capacity Needed | None | Yes, if `maxSurge > 0` |
| Shared RWO Volume Safety | Safe (old Pods terminate first) | Can block new Pods in `ContainerCreating` |
| Rollout Speed | Fast bulk replacement with outage | Controlled incremental replacement |

## 7. Important Commands

Apply the Recreate Deployment:

```bash
kubectl apply -f recreate-deploy.yaml
```

Update the image to trigger a Recreate rollout:

```bash
kubectl set image deployment/legacy-app app=nginx:1.26
```

Watch old Pods terminate before new Pods are created:

```bash
kubectl get pods -w
```

Check rollout status:

```bash
kubectl rollout status deployment/legacy-app
```

Roll back if the new version fails:

```bash
kubectl rollout undo deployment/legacy-app
```

## 8. Interview Questions

**Q1. What does the Recreate strategy do in a Kubernetes Deployment?**

It terminates all existing Pods first and only starts the new Pods after all old Pods have been deleted.

**Q2. When should you use Recreate instead of RollingUpdate?**

Use `Recreate` when old and new application versions cannot coexist, such as applications using exclusive locks, incompatible schemas, or `ReadWriteOnce` volumes mounted across nodes.

**Q3. Does Recreate support zero-downtime deployments?**

No. There is always a period of downtime while old Pods are terminating and new Pods are starting up.

**Q4. Can `maxSurge` or `maxUnavailable` be configured with `type: Recreate`?**

No. Those parameters are only valid under `spec.strategy.rollingUpdate` when `type` is `RollingUpdate`.

**Q5. How do you verify in real time that Recreate terminated old Pods before starting new ones?**

Run `kubectl get pods -w` during an update and observe all old Pods reach `Terminating` and disappear before new Pods enter `Pending` or `ContainerCreating`.
