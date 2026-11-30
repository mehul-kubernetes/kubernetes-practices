# ClusterRoleBinding

## 1. What is ClusterRoleBinding?

ClusterRoleBinding binds a ClusterRole to subjects (users, groups, or ServiceAccounts) at the cluster scope. Unlike RoleBinding which is namespace-scoped, ClusterRoleBinding grants permissions across all namespaces and for cluster-scoped resources like nodes, PersistentVolumes, and namespaces.

## 2. Why do we need ClusterRoleBinding?

Some permissions need to span the entire cluster. For example, a monitoring system needs to read Pods in all namespaces, or a cluster admin needs full access everywhere. ClusterRoleBinding provides this cluster-wide permission grant.

| Scope | RoleBinding | ClusterRoleBinding |
|---|---|---|
| Namespace resources | Within one namespace | All namespaces |
| Cluster resources | Cannot access | Full access |
| Nodes, PVs | Cannot access | Can access |
| Use case | App-level access | Cluster admin, monitoring |

## 3. YAML Configuration

```yaml
apiVersion: rbac.authorization.k8s.io/v1
kind: ClusterRoleBinding
metadata:
  name: cluster-admin-binding
subjects:
  - kind: User
    name: admin@example.com
    apiGroup: rbac.authorization.k8s.io
  - kind: ServiceAccount
    name: monitoring-sa
    namespace: monitoring
roleRef:
  kind: ClusterRole
  name: cluster-admin
  apiGroup: rbac.authorization.k8s.io

---
apiVersion: rbac.authorization.k8s.io/v1
kind: ClusterRole
metadata:
  name: pod-reader-global
rules:
  - apiGroups: [""]
    resources: ["pods"]
    verbs: ["get", "list", "watch"]

---
apiVersion: rbac.authorization.k8s.io/v1
kind: ClusterRoleBinding
metadata:
  name: global-pod-reader
subjects:
  - kind: Group
    name: developers
    apiGroup: rbac.authorization.k8s.io
roleRef:
  kind: ClusterRole
  name: pod-reader-global
  apiGroup: rbac.authorization.k8s.io
```

## 4. How does it work?

1. A ClusterRole defines permissions (verbs on resources).
2. A ClusterRoleBinding links the ClusterRole to subjects.
3. When a subject makes an API request, the API server checks all ClusterRoleBindings.
4. If any binding grants the needed permission, the request is allowed.
5. ClusterRoleBindings are additive; they can only grant permissions, never deny them.

## 5. What happens if you delete a ClusterRoleBinding?

If a ClusterRoleBinding is deleted, all subjects bound by it immediately lose the permissions it granted. If a ServiceAccount was using those permissions, its Pods will get 403 Forbidden errors for the previously allowed operations. The ClusterRole itself remains unchanged.

## 6. Difference between RoleBinding and ClusterRoleBinding

| Feature | RoleBinding | ClusterRoleBinding |
|---|---|---|
| Scope | Single namespace | Entire cluster |
| Namespace field | Required | Not applicable |
| Cluster resources | Cannot grant | Can grant |
| Can reference | Role or ClusterRole | ClusterRole only |
| Use case | App permissions | Cluster-wide access |
| Example | Dev access in staging | Admin access everywhere |

## 7. Important Commands

Create ClusterRoleBinding:

```bash
kubectl create clusterrolebinding admin-binding --clusterrole=cluster-admin --user=admin@example.com
```

List ClusterRoleBindings:

```bash
kubectl get clusterrolebindings
```

Describe a ClusterRoleBinding:

```bash
kubectl describe clusterrolebinding admin-binding
```

Check if a user has permission:

```bash
kubectl auth can-i list pods --all-namespaces --as admin@example.com
```

Delete a ClusterRoleBinding:

```bash
kubectl delete clusterrolebinding admin-binding
```

## 8. Interview Questions

**Q1. What is the difference between RoleBinding and ClusterRoleBinding?**
RoleBinding grants permissions within a single namespace. ClusterRoleBinding grants permissions across all namespaces and for cluster-scoped resources. RoleBinding can reference a ClusterRole but only applies it within its namespace.

**Q2. Can a RoleBinding reference a ClusterRole?**
Yes. A RoleBinding can reference a ClusterRole, but the permissions are limited to the RoleBinding's namespace. This is useful for reusing common ClusterRoles across multiple namespaces.

**Q3. What are the default ClusterRoleBindings in Kubernetes?**
Key defaults include cluster-admin (full access), system:node (kubelet permissions), system:kube-controller-manager, system:kube-scheduler, and system:discovery (unauthenticated users can discover API).

**Q4. How do you grant read-only access to all namespaces?**
Create a ClusterRole with get, list, watch verbs on the needed resources, then create a ClusterRoleBinding linking it to the user or group.

**Q5. Is it safe to give cluster-admin ClusterRole via ClusterRoleBinding?**
No, it should be highly restricted. cluster-admin grants full access to everything in the cluster. Only cluster administrators should have this binding. Use least-privilege ClusterRoles for other users.
