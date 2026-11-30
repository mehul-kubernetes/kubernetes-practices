# EndpointSlices

## 1. What is EndpointSlices?

`EndpointSlice` (`discovery.k8s.io/v1`) is a scalable, extensible Kubernetes resource that tracks network endpoints (Pod IPs, ports, readiness, and topology) backing a Service.

Instead of storing thousands of Pod IPs in a single `Endpoints` object, EndpointSlices split them across multiple smaller objects.

## 2. Why do we need EndpointSlices?

In large clusters with thousands of Pods behind a single Service, the traditional `Endpoints` object becomes very large.

Every time a single Pod starts, stops, or changes readiness, the entire `Endpoints` object must be updated and transmitted across the network to every node's `kube-proxy` and the API server/etcd. `EndpointSlices` solve this performance bottleneck by grouping endpoints into smaller slices (100 endpoints per slice by default), so only the affected slice is updated and synced.

## 3. YAML Configuration

```yaml
apiVersion: discovery.k8s.io/v1
kind: EndpointSlice
metadata:
  name: custom-svc-1
  labels:
    kubernetes.io/service-name: custom-svc
addressType: IPv4
ports:
  - name: http
    appProtocol: http
    protocol: TCP
    port: 80
endpoints:
  - addresses:
      - "10.244.1.15"
    conditions:
      ready: true
      serving: true
      terminating: false
    nodeName: worker-1
    zone: us-east-1a
```

## 4. How does it work?

1. When a Service with a selector is created, the EndpointSlice controller in `kube-controller-manager` watches matching Pods.
2. It creates one or more `EndpointSlice` objects labeled with `kubernetes.io/service-name: <service-name>`.
3. By default, each `EndpointSlice` holds up to 100 endpoints (`--max-endpoints-per-slice`).
4. Each endpoint entry records IP addresses, conditions (`ready`, `serving`, `terminating`), `nodeName`, and `zone` for topology-aware routing.
5. `kube-proxy` watches `EndpointSlices` rather than legacy `Endpoints` to program iptables/IPVS rules efficiently.

## 5. What happens if one Pod out of 500 restarts in a Service?

Suppose a Service has 500 backing Pods distributed across 5 EndpointSlices (100 endpoints each).

- Only the single `EndpointSlice` containing the restarted Pod is modified.
- The other 4 EndpointSlices remain untouched.
- `kube-proxy` on cluster nodes receives only the small delta update for that single slice instead of transferring all 500 endpoints.

**Important:** While `EndpointSlice` is the primary mechanism used by modern Kubernetes (`kube-proxy`), legacy `Endpoints` objects are still maintained for backward compatibility up to their capacity limits.

## 6. Difference between Endpoints and EndpointSlices

| Feature | Endpoints | EndpointSlices |
|---|---|---|
| API Group / Version | `v1` | `discovery.k8s.io/v1` |
| Object Granularity | One object per Service | Multiple slices per Service (default max 100 per slice) |
| Network & etcd overhead | High at scale (entire list sent on any change) | Low (only modified slice is sent) |
| Dual-stack IPv4/IPv6 | Limited | Native (`addressType: IPv4` / `IPv6` / `FQDN`) |
| Topology / Zone metadata | Limited | Built-in (`zone`, `nodeName`, `hints`) |
| Termination states | `addresses` / `notReadyAddresses` | Granular `ready`, `serving`, `terminating` conditions |

## 7. Important Commands

List all EndpointSlices in the current namespace:

```bash
kubectl get endpointslices
```

Filter EndpointSlices for a specific Service:

```bash
kubectl get endpointslices -l kubernetes.io/service-name=web-svc
```

Describe an EndpointSlice:

```bash
kubectl describe endpointslice web-svc-abcde
```

View full EndpointSlice details in YAML:

```bash
kubectl get endpointslices -l kubernetes.io/service-name=web-svc -o yaml
```

Explain the EndpointSlice API fields:

```bash
kubectl explain endpointslice.spec
kubectl explain endpointslice.endpoints
```

## 8. Interview Questions

**Q1. What problem do EndpointSlices solve compared to Endpoints?**

They eliminate the scalability and network/API server overhead caused by updating and broadcasting a single monolithic `Endpoints` object in large Services.

**Q2. How many endpoints does a single EndpointSlice hold by default?**

By default, up to 100 endpoints per slice.

**Q3. How are EndpointSlices linked to their parent Service?**

Through the label `kubernetes.io/service-name: <service-name>`.

**Q4. Which label or field in EndpointSlices enables Topology Aware Routing?**

The `zone` and `hints` fields on individual endpoint entries inside an `EndpointSlice`.

**Q5. What API group and version do EndpointSlices use?**

`discovery.k8s.io/v1`.
