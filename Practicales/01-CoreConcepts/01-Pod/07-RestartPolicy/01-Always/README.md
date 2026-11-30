# RestartPolicy: Always

## 1. What is RestartPolicy: Always?

`restartPolicy: Always` is a Pod specification setting in Kubernetes that instructs the kubelet to automatically restart a container whenever it exits, regardless of whether it exited with a success code (`0`) or a failure code (non-zero).

`Always` is the default `restartPolicy` for Kubernetes Pods when the field is not explicitly specified.

It is mainly used for long-running workloads such as:
- Web servers (Nginx, Apache)
- REST APIs and microservices
- Databases and message brokers
- Background worker daemons

## 2. Why do we need RestartPolicy: Always?

Long-running services are expected to stay running continuously. If an application crashes due to an unhandled exception, out-of-memory error, or transient dependency issue, Kubernetes needs to bring the container back up automatically.

| Exit Condition | Exit Code | Behavior with `Always` |
|---|---|---|
| Container succeeds | `0` | Container is restarted |
| Container fails | Non-zero (e.g., `1`, `137`) | Container is restarted |

This ensures high availability at the container level without manual intervention.

## 3. YAML Configuration

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: pod-restart-always
spec:
  restartPolicy: Always
  containers:
    - name: demo-container
      image: busybox
      command: ["sh", "-c", "echo running task; sleep 5; exit 0"]
```

## 4. How does it work?

1. Create the Pod with `restartPolicy: Always` (or omit `restartPolicy`, since `Always` is the default).
2. The kubelet starts `demo-container` on the scheduled node.
3. After printing `running task` and sleeping for 5 seconds, the container exits with code `0`.
4. Because `restartPolicy` is `Always`, the kubelet restarts the container inside the same Pod.
5. The `RESTARTS` counter in `kubectl get pods` increments with each restart.
6. If the container keeps exiting repeatedly in a short window, the kubelet applies an exponential backoff delay (`10s`, `20s`, `40s`, up to `5m`) and reports the Pod status as `CrashLoopBackOff`.

## 5. What happens if a container keeps crashing?

Suppose the container fails immediately on startup with exit code `1`.

- The kubelet restarts the container repeatedly.
- After rapid consecutive failures, the Pod enters `CrashLoopBackOff`.
- The Pod itself is **not** recreated with a new IP or name; only the container inside the Pod is restarted.
- You can inspect the previous failed container logs using `kubectl logs --previous`.

**Important:** `restartPolicy: Always` is the only allowed `restartPolicy` for Pods managed by a `Deployment`, `ReplicaSet`, `StatefulSet`, or `DaemonSet`.

## 6. Difference between Always, OnFailure and Never

| Policy | Restart on Exit Code `0` (Success) | Restart on Non-Zero Exit Code (Failure) | Typical Use Case |
|---|---|---|---|
| `Always` | Yes | Yes | Long-running services (Deployments, web apps) |
| `OnFailure` | No | Yes | Batch Jobs that must succeed |
| `Never` | No | No | One-off tasks, debugging failed Pods |

## 7. Important Commands

Apply the Pod manifest:

```bash
kubectl apply -f pod-restart-always.yaml
```

Watch Pod status and restart count:

```bash
kubectl get pods -w
```

Check detailed Pod events and container state:

```bash
kubectl describe pod pod-restart-always
```

View current container logs:

```bash
kubectl logs pod-restart-always
```

View logs from the previous terminated container instance:

```bash
kubectl logs pod-restart-always --previous
```

Delete the Pod:

```bash
kubectl delete pod pod-restart-always
```

## 8. Interview Questions

**Q1. What is the default restartPolicy for a Kubernetes Pod?**

`Always` is the default `restartPolicy` if none is specified in `spec.restartPolicy`.

**Q2. Does `restartPolicy: Always` recreate the Pod or restart the container?**

It restarts the container in-place within the same Pod on the same node, keeping the Pod name and IP address unchanged.

**Q3. What happens when a container with `restartPolicy: Always` exits with code 0?**

The kubelet still restarts the container because `Always` restarts on every exit regardless of the exit code.

**Q4. Can you use `restartPolicy: Always` in a Kubernetes Job?**

No. A `Job` only supports `OnFailure` or `Never` because a Job is expected to finish and reach a `Completed` state.

**Q5. What causes `CrashLoopBackOff` with `restartPolicy: Always`?**

When a container repeatedly exits or crashes shortly after starting, the kubelet delays subsequent restarts using an exponential backoff timer (up to 5 minutes) and displays `CrashLoopBackOff`.
