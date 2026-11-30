# Kyverno Policies

## 1. What is Kyverno?

Kyverno is a Kubernetes-native policy engine that validates, mutates, and generates Kubernetes resources using policies written as YAML manifests. Unlike OPA/Gatekeeper which requires Rego language, Kyverno policies are written in familiar Kubernetes YAML format, making them easier to adopt.

## 2. Why do we need Kyverno Policies?

Kyverno enforces best practices and security standards automatically. It can prevent deploying containers with the latest tag, enforce resource limits, add default labels, require non-root containers, and generate default resources like NetworkPolicies for new namespaces.

| Policy Type | Purpose | Example |
|---|---|---|
| Validate | Block non-compliant resources | Deny Pods without resource limits |
| Mutate | Auto-modify resources | Add default labels |
| Generate | Create additional resources | Create NetworkPolicy for new namespace |
| Verify Images | Check image signatures | Require signed container images |

## 3. YAML Configuration

```yaml
apiVersion: kyverno.io/v1
kind: ClusterPolicy
metadata:
  name: require-resource-limits
spec:
  validationFailureAction: Enforce
  rules:
    - name: require-limits
      match:
        any:
          - resources:
              kinds:
                - Pod
      validate:
        message: "CPU and memory limits are required."
        pattern:
          spec:
            containers:
              - resources:
                  limits:
                    cpu: "?*"
                    memory: "?*"

---
apiVersion: kyverno.io/v1
kind: ClusterPolicy
metadata:
  name: add-default-labels
spec:
  rules:
    - name: add-labels
      match:
        any:
          - resources:
              kinds:
                - Pod
      mutate:
        patchStrategicMerge:
          metadata:
            labels:
              managed-by: kyverno
              environment: production
```

## 4. How does it work?

1. Kyverno runs as an admission controller in the cluster.
2. When a resource is created or updated, the API server sends it to Kyverno via webhook.
3. Kyverno evaluates all matching policies against the resource.
4. Validate rules check if the resource meets requirements and reject if not.
5. Mutate rules modify the resource before it is persisted.
6. Generate rules create additional resources based on triggers.

## 5. What happens if Kyverno is down?

If Kyverno is unavailable, the behavior depends on the webhook's failurePolicy. With failurePolicy: Fail (default for security), all resource creation/updates are blocked. With failurePolicy: Ignore, resources are created without policy checks. High availability Kyverno deployment with multiple replicas is recommended.

## 6. Difference between Kyverno and OPA Gatekeeper

| Feature | Kyverno | OPA Gatekeeper |
|---|---|---|
| Policy language | Kubernetes YAML | Rego |
| Learning curve | Low | High |
| Mutation support | Yes | Limited |
| Generation | Yes | No |
| Image verification | Built-in | External |
| CRDs for policies | ClusterPolicy, Policy | ConstraintTemplate, Constraint |
| Community | Growing rapidly | Established |

## 7. Important Commands

Install Kyverno:

```bash
kubectl create -f https://github.com/kyverno/kyverno/releases/latest/download/install.yaml
```

Apply a policy:

```bash
kubectl apply -f require-resource-limits.yaml
```

List policies:

```bash
kubectl get clusterpolicy
kubectl get policy -n <namespace>
```

Check policy reports:

```bash
kubectl get policyreport -A
kubectl get clusterpolicyreport
```

Test a policy (dry-run):

```bash
kyverno apply policy.yaml --resource resource.yaml
```

View Kyverno logs:

```bash
kubectl logs -n kyverno -l app.kubernetes.io/name=kyverno
```

## 8. Interview Questions

**Q1. What are the three types of Kyverno policies?**
Validate (check resource compliance and reject violations), Mutate (automatically modify resources), and Generate (create new resources when triggered). There is also Verify Images for container image signature verification.

**Q2. What is the difference between Enforce and Audit modes?**
Enforce blocks non-compliant resources from being created. Audit allows creation but reports violations in PolicyReport resources. Audit is useful for evaluating policy impact before enforcing.

**Q3. What is the difference between ClusterPolicy and Policy?**
ClusterPolicy applies across all namespaces. Policy is namespace-scoped and applies only within its namespace. Both use the same syntax for rules.

**Q4. How does Kyverno mutate resources?**
Kyverno uses either patchStrategicMerge (Kubernetes-style merge) or patchesJson6902 (JSON Patch) to modify resources. Mutations happen before validation and before the resource is stored.

**Q5. How does Kyverno compare to Pod Security Standards?**
Kyverno can implement all Pod Security Standards (baseline, restricted) and go beyond with custom rules. It is more flexible than Pod Security Admission and can also mutate resources to fix issues automatically.
