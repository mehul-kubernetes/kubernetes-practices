# Graceful Shutdown and terminationGracePeriodSeconds

## 1. What is Graceful Shutdown and terminationGracePeriodSeconds?

Graceful shutdown is the process Kubernetes uses to stop a Pod cleanly so the application can finish in-flight requests, close database connections, and flush state before exiting.

`terminationGracePeriodSeconds` is a Pod spec field (default `30` seconds) that defines the maximum time Kubernetes waits for a Pod to shut down gracefully after receiving a termination signal before forcibly killing its containers with `SIGKILL`.

## 2. Why do we need Graceful Shutdown?

If a container is killed immediately when a Pod is deleted or scaled down:
- Active user requests fail mid-flight with connection reset errors.
- Database transactions or file writes may be left incomplete.
- Traffic may still arrive briefly while Service endpoints are updating across cluster nodes.

| Phase | Action | Timing |
|---|---|---|
| 1 | Pod marked `Terminating` and removed from Service endpoints | Immediate |
| 2 | `preStop` hook runs (if configured) | Within `terminationGracePeriodSeconds` |
| 3 | `SIGTERM` sent to container PID 1 | After `preStop` completes |
| 4 | `SIGKILL` sent if container is still running | After `terminationGracePeriodSeconds` expires |

## 3. YAML Configuration

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: nginx-pod
spec:
  terminationGracePeriodSeconds: 60
  containers:
    - name: nginx
      image: nginx:latest
      ports:
        - containerPort: 80
      lifecycle:
        preStop:
          exec:
            command: ["/bin/sh", "-c", "sleep 5; nginx -s quit"]
```

## 4. How does it work?

1. Run `kubectl delete pod nginx-pod` (or trigger a scale-down / node drain).
2. The API server sets `deletionTimestamp` on `nginx-pod`, and its status becomes `Terminating`.
3. In parallel, EndpointSlice/Endpoints controllers remove the Pod IP from Services so new traffic stops routing to it, while kubelet begins shutting down the Pod.
4. Kubelet starts the `terminationGracePeriodSeconds` timer (`60` seconds in the YAML above, or `30` seconds by default).
5. If a `preStop` hook is defined, kubelet runs it first. Once `preStop` finishes, kubelet sends `SIGTERM` to each container's main process (PID 1).
6. If the container exits cleanly before the grace period ends, the Pod is removed immediately; otherwise kubelet sends `SIGKILL` when the timer expires.

## 5. What happens if a Pod ignores SIGTERM or uses `--grace-period=0 --force`?

Suppose the application inside `nginx-pod` ignores `SIGTERM` (for example, PID 1 is a shell script that does not forward signals) or an operator forces deletion.

- **If the app ignores `SIGTERM`**: The Pod stays in `Terminating` for the entire `terminationGracePeriodSeconds` (or `--grace-period=60`), and then kubelet sends `SIGKILL` to terminate it forcefully.
- **If `preStop` exceeds `terminationGracePeriodSeconds`**: Kubelet grants a small extra 2-second grace extension, sends `SIGTERM`, and then sends `SIGKILL` after 2 seconds.
- **If `--grace-period=0 --force` is used**: The API server deletes the Pod object immediately without waiting for kubelet confirmation, which can leave orphaned processes briefly or risk data corruption on stateful workloads.

**Important:** `--grace-period` on `kubectl delete pod` overrides the Pod's `terminationGracePeriodSeconds` for that deletion request.

## 6. Difference between Grace Period Options and Signals

| Mechanism | Effect | Typical Use Case |
|---|---|---|
| `terminationGracePeriodSeconds` (Pod spec) | Default wait time per Pod (default 30s) | Standard graceful shutdown window |
| `--grace-period=60` (CLI flag) | Overrides Pod grace period for one delete | Giving a Pod extra drain time during maintenance |
| `--grace-period=0 --force` (CLI flags) | Removes Pod immediately from API server | Cleaning up stuck Terminating Pods on dead nodes |
| `SIGTERM` vs `SIGKILL` | `SIGTERM` allows cleanup; `SIGKILL` kills immediately | Graceful exit vs forced termination |

## 7. Important Commands

Delete a Pod using its configured grace period:

```bash
kubectl delete pod nginx-pod
```

Delete a Pod with a custom grace period:

```bash
kubectl delete pod nginx-pod --grace-period=60
```

Forcefully delete a Pod:

```bash
kubectl delete pod nginx-pod --grace-period=0 --force
```

Watch Pod status during termination:

```bash
kubectl get pods -w
```

## 8. Interview Questions

**Q1. What is the default value of `terminationGracePeriodSeconds` in Kubernetes?**

`30` seconds.

**Q2. Does `preStop` hook time count inside `terminationGracePeriodSeconds`?**

Yes. The `terminationGracePeriodSeconds` timer starts when Pod termination begins and includes both `preStop` execution and `SIGTERM` handling.

**Q3. What happens if `preStop` takes longer than `terminationGracePeriodSeconds`?**

Kubelet extends the deadline by 2 seconds, sends `SIGTERM`, and after 2 seconds sends `SIGKILL`.

**Q4. Why might a container take the full grace period to shut down even when idle?**

Usually PID 1 inside the container is not handling or forwarding `SIGTERM` (for example, shell form `CMD` spawning a child process), so the process waits until `SIGKILL`.

**Q5. When should you avoid using `kubectl delete pod --grace-period=0 --force`?**

Avoid it for normal operations and especially for StatefulSet Pods, because deleting the API object before kubelet stops the container can cause two Pods with the same identity to access shared storage simultaneously.
