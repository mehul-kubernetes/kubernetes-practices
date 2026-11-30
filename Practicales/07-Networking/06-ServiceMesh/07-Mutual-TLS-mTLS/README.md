# Mutual TLS (mTLS)

## 1. What is Mutual TLS (mTLS)?

Mutual TLS is a security protocol where both the client and server authenticate each other using TLS certificates. In a service mesh, mTLS is automatically applied between all services, ensuring that traffic is encrypted and both parties are verified, without application code changes.

## 2. Why do we need mTLS?

By default, Pod-to-Pod traffic in Kubernetes is unencrypted. Any compromised Pod or network tap can intercept traffic. mTLS provides encryption in transit and mutual authentication, preventing eavesdropping, man-in-the-middle attacks, and unauthorized service impersonation.

| Without mTLS | With mTLS |
|---|---|
| Traffic in plain text | Encrypted traffic |
| No identity verification | Both sides authenticated |
| Vulnerable to MITM | MITM prevented |
| Any Pod can call any service | Only mesh-verified calls |

## 3. YAML Configuration

Istio PeerAuthentication for mTLS:

```yaml
apiVersion: security.istio.io/v1beta1
kind: PeerAuthentication
metadata:
  name: default
  namespace: default
spec:
  mtls:
    mode: STRICT

---
# Permissive mode (allows both mTLS and plain text)
apiVersion: security.istio.io/v1beta1
kind: PeerAuthentication
metadata:
  name: permissive-mtls
  namespace: legacy
spec:
  mtls:
    mode: PERMISSIVE
```

## 4. How does it work?

1. The mesh control plane acts as a Certificate Authority (CA).
2. Each sidecar proxy receives a unique certificate tied to its ServiceAccount.
3. When service A calls service B, their sidecars perform a TLS handshake.
4. Both sides present their certificates for mutual verification.
5. After verification, traffic is encrypted using the negotiated TLS session.
6. Certificates are automatically rotated before expiry.

## 5. What happens if mTLS is set to STRICT but a non-meshed service tries to connect?

In STRICT mode, all incoming connections must present valid mTLS certificates. A non-meshed service (without a sidecar) cannot present a mesh certificate, so the connection is rejected. Use PERMISSIVE mode during migration to allow both encrypted and unencrypted traffic.

## 6. Difference between mTLS modes

| Feature | STRICT | PERMISSIVE | DISABLE |
|---|---|---|---|
| mTLS connections | Required | Accepted | Not used |
| Plain text | Rejected | Accepted | Used |
| Security level | Highest | Medium | None |
| Use case | Production | Migration | Debugging |
| Non-meshed services | Blocked | Allowed | Allowed |

## 7. Important Commands

Enable STRICT mTLS namespace-wide:

```bash
kubectl apply -f - <<EOF
apiVersion: security.istio.io/v1beta1
kind: PeerAuthentication
metadata:
  name: default
  namespace: default
spec:
  mtls:
    mode: STRICT
EOF
```

Check mTLS status between services:

```bash
istioctl x describe pod <pod-name>
```

Verify TLS connection:

```bash
istioctl proxy-config secret <pod-name>
```

Check PeerAuthentication policies:

```bash
kubectl get peerauthentication --all-namespaces
```

## 8. Interview Questions

**Q1. What is the difference between TLS and mTLS?**
In regular TLS, only the server presents a certificate to the client. In mTLS, both client and server present certificates to each other, providing mutual authentication.

**Q2. How does Istio manage certificates for mTLS?**
Istiod acts as a Certificate Authority. It issues SPIFFE-based certificates to each sidecar proxy, tied to the Pod's ServiceAccount. Certificates are automatically rotated before expiry.

**Q3. What is PERMISSIVE mTLS mode?**
PERMISSIVE mode accepts both mTLS and plain-text connections. It is used during service mesh migration when some services have sidecars and others do not yet.

**Q4. What is SPIFFE identity in mTLS?**
SPIFFE (Secure Production Identity Framework for Everyone) provides a standard identity format. In Istio, each service gets a SPIFFE ID like spiffe://cluster.local/ns/default/sa/my-service.

**Q5. Does mTLS add latency?**
The initial TLS handshake adds minimal latency (typically <1ms). After the handshake, the symmetric encryption overhead is negligible. Certificate caching and session resumption minimize repeated handshake costs.
