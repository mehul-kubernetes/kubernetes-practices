# Envoy Proxy

## 1. What is Envoy Proxy?

Envoy is a high-performance, open-source edge and service proxy designed for cloud-native applications. Originally developed by Lyft, it is the default data plane proxy used by Istio, AWS App Mesh, and other service meshes. It supports L3/L4 and L7 protocol handling, load balancing, and observability.

## 2. Why do we need Envoy Proxy?

Envoy provides a universal data plane that handles complex networking tasks transparently. It supports HTTP/2, gRPC, WebSockets, automatic retries, circuit breaking, rate limiting, and rich observability out of the box.

| Feature | Purpose |
|---|---|
| L7 routing | HTTP path/header-based routing |
| Load balancing | Round-robin, least-request, ring-hash |
| Health checking | Active and passive health checks |
| Circuit breaking | Prevent cascading failures |
| Observability | Stats, tracing, access logging |

## 3. YAML Configuration

Envoy static configuration:

```yaml
static_resources:
  listeners:
    - name: listener_0
      address:
        socket_address:
          address: 0.0.0.0
          port_value: 10000
      filter_chains:
        - filters:
            - name: envoy.filters.network.http_connection_manager
              typed_config:
                "@type": type.googleapis.com/envoy.extensions.filters.network.http_connection_manager.v3.HttpConnectionManager
                stat_prefix: ingress_http
                route_config:
                  name: local_route
                  virtual_hosts:
                    - name: backend
                      domains: ["*"]
                      routes:
                        - match:
                            prefix: "/"
                          route:
                            cluster: backend_service
  clusters:
    - name: backend_service
      connect_timeout: 5s
      type: STRICT_DNS
      load_assignment:
        cluster_name: backend_service
        endpoints:
          - lb_endpoints:
              - endpoint:
                  address:
                    socket_address:
                      address: backend
                      port_value: 8080
```

## 4. How does it work?

1. Envoy listens on configured ports for incoming connections.
2. Listener filters process the connection and determine the protocol.
3. The HTTP connection manager parses HTTP requests and applies routing rules.
4. Requests are forwarded to upstream clusters based on route matching.
5. Load balancing algorithms select the specific endpoint.
6. Envoy collects metrics, traces, and access logs for all traffic.

## 5. What happens if an upstream cluster becomes unhealthy?

Envoy performs active and passive health checking. If an endpoint fails health checks, it is removed from the load balancing pool. With outlier detection, Envoy ejects hosts that return too many errors. Circuit breaking prevents sending more requests when thresholds are exceeded. Traffic is rerouted to healthy endpoints.

## 6. Difference between Envoy and traditional proxies

| Feature | Envoy | NGINX | HAProxy |
|---|---|---|---|
| Dynamic config | xDS API (hot reload) | Config file reload | Config file reload |
| L7 protocols | HTTP/1.1, HTTP/2, gRPC | HTTP/1.1, HTTP/2 | HTTP/1.1, HTTP/2 |
| Service mesh | Primary choice | Limited | Not designed for |
| Observability | Built-in stats, tracing | Add-on modules | Basic stats |
| Configuration | API-driven | File-driven | File-driven |

## 7. Important Commands

Check Envoy sidecar configuration (Istio):

```bash
istioctl proxy-config clusters <pod-name>
```

View Envoy routes:

```bash
istioctl proxy-config routes <pod-name>
```

View Envoy listeners:

```bash
istioctl proxy-config listeners <pod-name>
```

Check Envoy stats:

```bash
kubectl exec <pod-name> -c istio-proxy -- curl localhost:15000/stats
```

View Envoy access logs:

```bash
kubectl logs <pod-name> -c istio-proxy
```

## 8. Interview Questions

**Q1. What is xDS in Envoy?**
xDS is a set of discovery service APIs that allow dynamic configuration of Envoy. It includes LDS (listeners), RDS (routes), CDS (clusters), EDS (endpoints), and SDS (secrets). The control plane pushes configurations via xDS.

**Q2. What load balancing algorithms does Envoy support?**
Round robin, least request, ring hash (consistent hashing), random, and Maglev. The algorithm is configured per upstream cluster.

**Q3. What is Envoy's circuit breaking?**
Circuit breaking limits the number of connections, pending requests, and retries to an upstream cluster. When thresholds are exceeded, Envoy fails requests quickly instead of overwhelming the upstream service.

**Q4. How does Envoy handle retries?**
Envoy can automatically retry failed requests based on configurable conditions (5xx errors, connection failures, timeouts). Retry budgets limit the percentage of retries to prevent retry storms.

**Q5. What is the difference between Envoy listeners and clusters?**
Listeners define where Envoy accepts connections (address, port, protocol). Clusters define the upstream services Envoy forwards traffic to, including load balancing and health check settings.
