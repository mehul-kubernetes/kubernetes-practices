# Probe Configuration

## 1. What is Probe Configuration?

Probe configuration defines how kubelet monitors the health and lifecycle state of containers inside a Pod. Kubernetes supports three probe types:

- `startupProbe`: Checks whether the application inside the container has finished starting.
- `readinessProbe`: Checks whether the container is ready to receive network traffic from Services.
- `livenessProbe`: Checks whether the container is still alive and healthy; if it fails, kubelet restarts the container.

Each probe can use one of four check mechanisms:
- `httpGet`: Sends an HTTP GET request and expects a status code between `200` and `399`.
- `tcpSocket`: Attempts to open a TCP connection on a specified port.
- `exec`: Executes a command inside the container and checks for exit code `0`.
- `grpc`: Performs a gRPC health check.

## 2. Why do we need Probe Configuration?

Without probes, kubelet only checks whether the container process (PID 1) is running. An application can be running as a process while deadlocked, still initializing, or unable to serve requests.

Proper probe timing parameters prevent false restarts and dropped traffic:

| Parameter | Default | Description |
|---|---|---|
| `initialDelaySeconds` | `0` | Seconds to wait after container start before first probe |
| `periodSeconds` | `10` | How often (in seconds) to perform the probe |
| `timeoutSeconds` | `1` | Seconds after which the probe times out |
| `successThreshold` | `1` | Consecutive successes required to mark healthy (must be `1` for liveness/startup) |
| `failureThreshold` | `3` | Consecutive failures before marking failed or restarting |

## 3. YAML Configuration

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: probe-demo
  labels:
    app: probe-demo
spec:
  containers:
    - name: app
      image: nginx:latest
      ports:
        - containerPort: 80
      startupProbe:
        httpGet:
          path: /
          port: 80
        failureThreshold: 30
        periodSeconds: 5
      readinessProbe:
        httpGet:
          path: /
          port: 80
        initialDelaySeconds: 5
        periodSeconds: 5
        timeoutSeconds: 2
        successThreshold: 1
        failureThreshold: 3
      livenessProbe:
        tcpSocket:
          port: 80
        initialDelaySeconds: 10
        periodSeconds: 10
        timeoutSeconds: 2
        failureThreshold: 3
```

## 4. How does it work?

1. When `probe-demo` starts, kubelet executes `startupProbe` every `5` seconds (up to `30 * 5 = 150` seconds).
2. While `startupProbe` is running, `livenessProbe` and `readinessProbe` are disabled so slow-starting apps are not prematurely killed.
3. Once `startupProbe` succeeds, kubelet activates `readinessProbe` and `livenessProbe`.
4. `readinessProbe` checks `HTTP GET /` on port `80` every `5` seconds; once passing, the Pod is marked `Ready` and added to Service endpoints.
5. `livenessProbe` checks TCP port `80` every `10` seconds; if it fails `3` consecutive times, kubelet restarts the container.

## 5. What happens if a probe fails?

The impact depends on which probe fails:

- **startupProbe fails** (`failureThreshold` exceeded): Kubelet kills and restarts the container according to `restartPolicy`.
- **readinessProbe fails** (`failureThreshold` exceeded): The container stays running, its `READY` column changes to `0/1`, and the Pod IP is removed from Service Endpoints/EndpointSlices so no traffic is routed to it.
- **livenessProbe fails** (`failureThreshold` exceeded): Kubelet kills the container and restarts it, incrementing the `RESTARTS` counter.

**Important:** Avoid setting `livenessProbe` to depend on external services (such as a database); if the database goes down temporarily, restarting all application Pods will not fix it and can cause cascading outages.

## 6. Difference between startupProbe, readinessProbe and livenessProbe

| Feature | startupProbe | readinessProbe | livenessProbe |
|---|---|---|---|
| Purpose | Detect when slow-starting app has initialized | Control whether Pod receives Service traffic | Detect deadlocked or broken containers |
| Runs When | Only until first success | Continuously after startup | Continuously after startup |
| Action on Failure | Restarts container | Removes Pod from Service endpoints (no restart) | Restarts container |
| `successThreshold` | Must be `1` | Can be `>= 1` | Must be `1` |

## 7. Important Commands

Apply the Pod with probes configured:

```bash
kubectl apply -f probe-demo.yaml
```

Check Pod readiness and restart count:

```bash
kubectl get pods
```

Inspect probe failures and events:

```bash
kubectl describe pod probe-demo
```

Check Service endpoints to see if an unready Pod was removed:

```bash
kubectl get endpoints
```

Check container logs if a liveness probe caused a restart:

```bash
kubectl logs probe-demo --previous
```

## 8. Interview Questions

**Q1. What is the difference between `readinessProbe` and `livenessProbe`?**

`readinessProbe` removes an unready Pod from Service endpoints without restarting it, whereas `livenessProbe` restarts the container when it fails.

**Q2. Why do we use `startupProbe` instead of just a large `initialDelaySeconds` on `livenessProbe`?**

`startupProbe` disables liveness and readiness checks until the app finishes booting, allowing slow apps plenty of startup time while still catching post-startup deadlocks quickly once running.

**Q3. Which probe mechanisms are supported in Kubernetes?**

`httpGet`, `tcpSocket`, `exec`, and `grpc`.

**Q4. What are the default values of `periodSeconds` and `failureThreshold`?**

`periodSeconds` defaults to `10` seconds and `failureThreshold` defaults to `3`.

**Q5. How do you view logs from a container that was restarted by a failing `livenessProbe`?**

Run `kubectl logs <pod-name> --previous` (and `kubectl describe pod <pod-name>` to inspect the `Liveness probe failed` event).
