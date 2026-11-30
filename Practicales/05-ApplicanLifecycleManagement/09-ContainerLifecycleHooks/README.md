# Container Lifecycle Hooks

## 1. What are Container Lifecycle Hooks?

Container Lifecycle Hooks allow Kubernetes to execute specific actions at key moments in a container's lifecycle:

- `postStart`: Runs immediately after a container is created.
- `preStop`: Runs immediately before a container is terminated due to Pod deletion, API request, liveness/startup probe failure, preemption, or resource contention.

Hooks can execute using:
- `exec`: Runs a command inside the container.
- `httpGet`: Sends an HTTP GET request to a specific endpoint on the container.
- `sleep`: Pauses for a specified duration (available in newer Kubernetes versions).

## 2. Why do we need Container Lifecycle Hooks?

Containers often need setup or cleanup logic without modifying the base container image entrypoint.

Common use cases include:
- **postStart**: Registering an instance in a service registry, warming up caches, or creating initial directories.
- **preStop**: Draining active connections, flushing buffered logs, removing the instance from an upstream pool, or pausing briefly before `SIGTERM` so `kube-proxy` and endpoints finish updating.

| Hook | Trigger Point | Blocking Behavior |
|---|---|---|
| `postStart` | Immediately after container creation | Pod stays `ContainerCreating` until it succeeds |
| `preStop` | Before `SIGTERM` is sent during termination | Blocks `SIGTERM` until hook completes or grace period nears expiry |

## 3. YAML Configuration

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: lifecycle-demo
spec:
  containers:
    - name: nginx
      image: nginx:latest
      lifecycle:
        postStart:
          exec:
            command: ["/bin/sh", "-c", "echo Container started > /usr/share/nginx/html/status.txt"]
        preStop:
          exec:
            command: ["/bin/sh", "-c", "nginx -s quit; while killall -0 nginx 2>/dev/null; do sleep 1; done"]
```

## 4. How does it work?

1. Create the Pod `lifecycle-demo`.
2. When kubelet creates the `nginx` container, it executes the `postStart` hook asynchronously alongside the container entrypoint (there is no guarantee it runs before the entrypoint).
3. If `postStart` succeeds, the container transitions to `Running`.
4. When the Pod is deleted, kubelet runs the `preStop` hook before sending `SIGTERM` to PID 1.
5. In the example above, `nginx -s quit` gracefully drains active HTTP connections instead of abruptly dropping them.
6. After `preStop` completes (or if `terminationGracePeriodSeconds` is reached), kubelet proceeds with termination.

## 5. What happens if a lifecycle hook fails?

Suppose the `postStart` command returns a non-zero exit code, or the `preStop` command hangs indefinitely.

- **If `postStart` fails**: Kubelet kills the container and restarts it according to the Pod's `restartPolicy` (`Always` or `OnFailure`). The Pod never reaches `Running` until `postStart` succeeds.
- **If `preStop` fails**: Kubelet logs a `FailedPreStopHook` event and still sends `SIGTERM` to terminate the container.
- **If `preStop` hangs**: Kubelet waits until `terminationGracePeriodSeconds` (default 30s) expires, sends `SIGTERM` with a brief final window (2s), and then sends `SIGKILL`.

**Important:** Container lifecycle hooks are guaranteed to be delivered at least once, so hook handlers should be idempotent.

## 6. Difference between Lifecycle Hooks, Init Containers and Probes

| Feature | Lifecycle Hooks (`postStart` / `preStop`) | Init Containers | Probes (`liveness` / `readiness` / `startup`) |
|---|---|---|---|
| Purpose | Run setup or cleanup actions on container start/stop | Run setup tasks before main app containers start | Monitor container health and readiness |
| Execution Timing | At main container start or before termination | Sequentially before any app container starts | Periodically during container lifetime |
| Separate Image | No (runs against main container) | Yes (can use its own image) | No (targets main container) |
| Failure Impact | `postStart` restarts container; `preStop` continues termination | Pod stays in `Init` state until succeeded | Restarts container or removes Pod from Service endpoints |

## 7. Important Commands

Apply the Pod with lifecycle hooks:

```bash
kubectl apply -f lifecycle-pod.yaml
```

Verify the `postStart` file inside the running container:

```bash
kubectl exec lifecycle-demo -- cat /usr/share/nginx/html/status.txt
```

Inspect Pod events (including `FailedPostStartHook` or `FailedPreStopHook`):

```bash
kubectl describe pod lifecycle-demo
```

Delete the Pod and watch `preStop` execution:

```bash
kubectl delete pod lifecycle-demo
kubectl get pods -w
```

## 8. Interview Questions

**Q1. What are the two container lifecycle hooks in Kubernetes?**

`postStart` (executed immediately after container creation) and `preStop` (executed immediately before container termination).

**Q2. Does `postStart` guarantee execution before the container's ENTRYPOINT?**

No. `postStart` runs asynchronously with the container entrypoint, though the container is not marked `Running` until `postStart` finishes.

**Q3. What happens if a `postStart` hook fails?**

Kubelet terminates the container and follows the Pod's `restartPolicy` to restart it.

**Q4. Why do many production Pods use `preStop: sleep 5` before termination?**

Because Pod removal from Service endpoints (`kube-proxy` / Ingress) happens asynchronously with Pod deletion; a short `preStop` sleep lets in-flight traffic drain before the app stops accepting connections.

**Q5. Which handlers can be used inside `postStart` and `preStop`?**

`exec` (run a command inside the container), `httpGet` (perform an HTTP GET request), and `sleep` (pause for a configured duration).
