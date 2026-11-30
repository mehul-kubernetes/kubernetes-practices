# RestartPolicy: OnFailure

## 1. What is RestartPolicy: OnFailure?

`restartPolicy: OnFailure` is a Pod specification setting in Kubernetes that instructs the kubelet to restart a container only when it exits with a non-zero exit code (failure). If the container exits with code `0` (success), it is not restarted.

It is mainly used for workloads that must run to completion, such as:
- Kubernetes Jobs and CronJobs
- Data migration scripts
- Batch processing tasks
- Report generation or cleanup scripts

## 2. Why do we need RestartPolicy: OnFailure?

For finite tasks, we want Kubernetes to retry if the command fails due to a transient error, but stop once the task succeeds.

| Exit Condition | Exit Code | Behavior with `OnFailure` |
|---|---|---|
| Container succeeds | `0` | Container stops; Pod status becomes `Completed` |
| Container fails | Non-zero (e.g., `1`) | Container is restarted |

Using `Always` for a finite task would cause an infinite restart loop even after success, while `Never` would prevent retrying after a failure.

## 3. YAML Configuration

File: `pod-restart-onfailure.yaml`

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: pod-restart-onfailure
spec:
  restartPolicy: OnFailure
  containers:
    - name: demo-container
      image: busybox
      command: ["sh", "-c", "echo task failed; exit 1"]
```

## 4. How does it work?

1. Apply `pod-restart-onfailure.yaml` to create the Pod `pod-restart-onfailure`.
2. The kubelet starts `demo-container` using the `busybox` image.
3. The container runs `echo task failed; exit 1`, which exits with a non-zero exit code (`1`).
4. Because `restartPolicy` is `OnFailure` and the exit code is non-zero, the kubelet restarts `demo-container`.
5. The `RESTARTS` counter increases each time the container fails and restarts.
6. If the command later exits with code `0`, the kubelet does not restart the container and the Pod transitions to `Completed`.

## 5. What happens if the container keeps exiting with code 1?

In `pod-restart-onfailure.yaml`, the command always executes `exit 1`.

- The container runs, prints `task failed`, and exits with status `1`.
- The kubelet restarts the container repeatedly inside `pod-restart-onfailure`.
- After repeated consecutive failures, the kubelet applies exponential backoff and the Pod status enters `CrashLoopBackOff`.
- If the command were changed to `exit 0`, the container would run once and the Pod would stay in the `Completed` phase with `0` restarts.

**Important:** `restartPolicy: OnFailure` is allowed in standalone Pods, `Job`, and `CronJob` templates, but not in `Deployment`, `ReplicaSet`, `StatefulSet`, or `DaemonSet`.

## 6. Difference between Always, OnFailure and Never

| Policy | Restart on Exit Code `0` (Success) | Restart on Non-Zero Exit Code (Failure) | Typical Use Case |
|---|---|---|---|
| `Always` | Yes | Yes | Long-running services (Deployments, web apps) |
| `OnFailure` | No | Yes | Finite tasks and Jobs that should retry on error |
| `Never` | No | No | One-off tasks or debugging without restarts |

## 7. Important Commands

Apply the Pod manifest:

```bash
kubectl apply -f pod-restart-onfailure.yaml
```

Watch Pod status and restarts:

```bash
kubectl get pod pod-restart-onfailure -w
```

Describe the Pod to check exit code, termination reason, and events:

```bash
kubectl describe pod pod-restart-onfailure
```

Check container logs:

```bash
kubectl logs pod-restart-onfailure
```

Check logs from the previous crashed container:

```bash
kubectl logs pod-restart-onfailure --previous
```

Delete the Pod:

```bash
kubectl delete -f pod-restart-onfailure.yaml
```

## 8. Interview Questions

**Q1. When does `restartPolicy: OnFailure` restart a container?**

It restarts the container only when it terminates with a non-zero exit code.

**Q2. What happens when a container with `restartPolicy: OnFailure` exits with code 0?**

The container is not restarted, and the Pod transitions to the `Succeeded` phase (displayed as `Completed` in `kubectl get pods`).

**Q3. Can we use `restartPolicy: OnFailure` in a Deployment?**

No. Deployments manage long-running Pods and require `restartPolicy: Always`.

**Q4. Does `OnFailure` create a new Pod when a container fails?**

No. The kubelet restarts the failed container inside the existing Pod on the same node.

**Q5. How is `OnFailure` different from `Never` in a Kubernetes Job?**

With `OnFailure`, failed containers are restarted inside the same Pod; with `Never`, the failed Pod stays in `Error` state and the Job controller creates a new Pod to retry.
