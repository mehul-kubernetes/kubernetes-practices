# RestartPolicy: Never

## 1. What is RestartPolicy: Never?

`restartPolicy: Never` is a Pod specification setting in Kubernetes that instructs the kubelet to never restart a container once it terminates, regardless of whether it exited with code `0` (success) or a non-zero exit code (failure).

It is mainly used for:
- One-off diagnostic or troubleshooting Pods
- Inspecting container exit states and logs without `CrashLoopBackOff`
- Kubernetes Jobs where retries should create a fresh Pod instead of restarting the same container

## 2. Why do we need RestartPolicy: Never?

Sometimes a container should run strictly once. If it fails, restarting it in-place might mask an issue, overwrite temporary state, or trigger unnecessary retry loops.

| Exit Condition | Exit Code | Behavior with `Never` |
|---|---|---|
| Container succeeds | `0` | Container stops; Pod status becomes `Completed` |
| Container fails | Non-zero (e.g., `1`) | Container stops; Pod status becomes `Error` |

This makes it easy to examine exact failure output and prevents repeated crash loops on one-time tasks.

## 3. YAML Configuration

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: pod-restart-never
spec:
  restartPolicy: Never
  containers:
    - name: demo-container
      image: busybox
      command: ["sh", "-c", "echo one-time task failed; exit 1"]
```

## 4. How does it work?

1. Create the Pod with `restartPolicy: Never`.
2. The kubelet schedules and starts `demo-container`.
3. The container runs `echo one-time task failed; exit 1` and exits with status `1`.
4. Because `restartPolicy` is `Never`, the kubelet does not restart the container.
5. The `RESTARTS` count remains `0`.
6. The Pod transitions to the `Failed` phase (shown as `Error` in `kubectl get pods`).

## 5. What happens if the container succeeds or fails?

- If the container exits with code `0`, the Pod moves to the `Succeeded` phase (`Completed` in `kubectl get pods`) with `0` restarts.
- If the container exits with a non-zero code (such as `1`), the Pod moves to the `Failed` phase (`Error` in `kubectl get pods`) with `0` restarts.
- The terminated Pod remains listed in the cluster so you can inspect its logs and status until you delete it.

**Important:** In a `Job` with `restartPolicy: Never`, if a Pod fails, the Job controller creates a brand-new Pod (up to `backoffLimit`) rather than restarting the container in the failed Pod.

## 6. Difference between Always, OnFailure and Never

| Policy | Restart on Exit Code `0` (Success) | Restart on Non-Zero Exit Code (Failure) | Typical Use Case |
|---|---|---|---|
| `Always` | Yes | Yes | Long-running services (Deployments, web apps) |
| `OnFailure` | No | Yes | Tasks that retry in-place on error |
| `Never` | No | No | Single-run tasks, debugging, or fresh-Pod retries in Jobs |

## 7. Important Commands

Apply the Pod manifest:

```bash
kubectl apply -f pod-restart-never.yaml
```

Check Pod status and `RESTARTS` count:

```bash
kubectl get pods
```

Inspect container exit code and termination reason:

```bash
kubectl describe pod pod-restart-never
```

View logs of the terminated container:

```bash
kubectl logs pod-restart-never
```

Run an interactive temporary Pod with `Never` using `kubectl run`:

```bash
kubectl run tmp-debug --image=busybox --restart=Never --rm -it -- sh
```

Delete the Pod:

```bash
kubectl delete pod pod-restart-never
```

## 8. Interview Questions

**Q1. What does `restartPolicy: Never` do when a container fails?**

The kubelet leaves the container terminated, keeps `RESTARTS` at `0`, and sets the Pod status to `Error` (`Failed` phase).

**Q2. Why use `restartPolicy: Never` when troubleshooting with `kubectl run`?**

It prevents a short-lived test command from restarting repeatedly (`CrashLoopBackOff`), allowing it to run once and exit cleanly.

**Q3. Can `restartPolicy: Never` be used in a StatefulSet or DaemonSet?**

No. Both `StatefulSet` and `DaemonSet` require `restartPolicy: Always`.

**Q4. How does a Kubernetes Job behave when `restartPolicy: Never` is set and a Pod fails?**

The failed Pod is kept in `Error` state for inspection, and the Job controller launches a new Pod until the Job succeeds or hits `backoffLimit`.

**Q5. Does a Pod with `restartPolicy: Never` get deleted automatically after completion?**

No. Completed or failed standalone Pods remain in the cluster until deleted manually or cleaned up by a controller (such as a Job TTL controller).
