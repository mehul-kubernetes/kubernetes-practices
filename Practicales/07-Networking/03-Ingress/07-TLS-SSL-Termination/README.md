# TLS/SSL Termination

## 1. What is TLS/SSL Termination?

TLS/SSL Termination is the process where the Kubernetes Ingress Controller decrypts incoming HTTPS traffic from clients using a TLS certificate and private key stored in a Kubernetes Secret, and then forwards unencrypted HTTP (or re-encrypted) traffic to the backend Pods.

It centralizes certificate management at the cluster edge for workloads such as:
- Public web applications
- REST and GraphQL APIs
- Admin dashboards
- Internal portals requiring HTTPS

## 2. Why do we need TLS/SSL Termination?

Without Ingress TLS termination, every backend Pod would need to store certificates, renew them, and perform TLS handshakes individually.

| Component | Without TLS Termination | With Ingress TLS Termination |
|---|---|---|
| TLS Secret | Duplicated in every app | Stored once in Ingress namespace |
| Backend Pods | Handle HTTPS decryption | Serve plain HTTP internally |
| Certificate Rotation | Restart/update each app | Update one Kubernetes Secret |

Centralizing TLS at the Ingress simplifies certificate lifecycle management (especially with tools like `cert-manager`) and reduces configuration overhead on application containers.

## 3. YAML Configuration

First, create a TLS Secret containing the certificate (`tls.crt`) and private key (`tls.key`):

```bash
kubectl create secret tls app-tls-secret \
  --cert=tls.crt \
  --key=tls.key
```

Then reference the Secret in the Ingress `spec.tls` section:

```yaml
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: tls-ingress
  namespace: default
spec:
  ingressClassName: nginx
  tls:
    - hosts:
        - secure.example.com
      secretName: app-tls-secret
  rules:
    - host: secure.example.com
      http:
        paths:
          - path: /
            pathType: Prefix
            backend:
              service:
                name: web-service
                port:
                  number: 80
```

## 4. How does it work?

1. A TLS Secret (`type: kubernetes.io/tls`) holds two base64-encoded keys: `tls.crt` and `tls.key`.
2. The Ingress resource links `spec.tls[].hosts` to `spec.tls[].secretName`.
3. The Ingress Controller watches Secrets referenced by Ingress objects and loads the certificate into its proxy configuration (for example, NGINX).
4. A client connects over HTTPS on port 443 to `https://secure.example.com`.
5. Using Server Name Indication (SNI), the Ingress Controller selects the matching certificate for `secure.example.com` and completes the TLS handshake.
6. The Ingress Controller decrypts the request and forwards plain HTTP traffic to `web-service` on port 80 inside the cluster.

## 5. What happens if the TLS Secret is missing or invalid?

Suppose `app-tls-secret` does not exist in the same namespace as the Ingress, or contains an invalid certificate/key pair.

- The Ingress Controller cannot load the certificate for `secure.example.com`.
- Depending on the controller, it either serves a default self-signed fallback certificate (causing browser certificate warnings) or fails the TLS handshake.
- The Ingress Controller logs an error event indicating the Secret was not found or invalid.

**Important:** The TLS Secret must reside in the exact same namespace as the Ingress resource referencing it.

## 6. Difference between TLS Termination, TLS Passthrough and TLS Re-encryption

| Mode | Where TLS Decrypts | Traffic Between Ingress and Pod | Use Case |
|---|---|---|---|
| TLS Termination (Edge) | Ingress Controller | Plain HTTP | Standard web apps where cluster network is trusted |
| TLS Passthrough | Backend Pod | Encrypted TLS (untouched by Ingress) | Strict compliance or mTLS handled directly by the Pod |
| TLS Re-encryption | Ingress Controller, then re-encrypted | New HTTPS session to Pod | End-to-end encryption while still allowing L7 path/header routing |

## 7. Important Commands

Generate a self-signed certificate and key for testing:

```bash
openssl req -x509 -nodes -days 365 -newkey rsa:2048 \
  -keyout tls.key -out tls.crt \
  -subj "/CN=secure.example.com/O=secure.example.com"
```

Create a Kubernetes TLS Secret:

```bash
kubectl create secret tls app-tls-secret --cert=tls.crt --key=tls.key
```

Verify the TLS Secret type and keys:

```bash
kubectl get secret app-tls-secret
kubectl describe secret app-tls-secret
```

Create an Ingress with TLS imperatively:

```bash
kubectl create ingress tls-ingress --class=nginx \
  --rule="secure.example.com/=web-service:80,tls=app-tls-secret"
```

Test the HTTPS endpoint and inspect the served certificate:

```bash
curl -vk --resolve secure.example.com:443:<INGRESS-IP> https://secure.example.com/
```

## 8. Interview Questions

**Q1. What keys must be present in a Kubernetes TLS Secret used by an Ingress?**

A `kubernetes.io/tls` Secret must contain `tls.crt` (the certificate or certificate chain) and `tls.key` (the private key).

**Q2. Can an Ingress reference a TLS Secret located in a different namespace?**

No. The TLS Secret referenced by `spec.tls[].secretName` must be in the same namespace as the Ingress resource.

**Q3. What happens to HTTP traffic on port 80 when `spec.tls` is configured?**

By default, most Ingress Controllers (like ingress-nginx) automatically redirect HTTP (port 80) requests to HTTPS (port 443) with a `308 Permanent Redirect`, unless SSL redirect is disabled via annotations.

**Q4. How does the Ingress Controller support multiple HTTPS domains on a single IP address?**

It uses SNI (Server Name Indication) during the TLS handshake to inspect the requested hostname and present the corresponding certificate from `spec.tls`.

**Q5. What is the difference between TLS Termination and TLS Passthrough?**

In TLS Termination, the Ingress Controller decrypts HTTPS and sends HTTP to the backend Pod; in TLS Passthrough, the Ingress Controller forwards the encrypted TLS stream directly to the Pod without decrypting it.
