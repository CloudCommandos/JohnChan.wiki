All pods are run with service accounts. As of now (06-08-2019) each pod can only run with one service account. If a service account is not specified for a pod, the default service account of the pod's namespace will be used. All namespaces have default service accounts that are created along with the namespaces.

### Creating a Service Account
Creating a service account is easy. However, most likely you'll need to give specific permissions to the new service account for it to serve its purpose. Create Role, ClusterRole, RoleBinding, and/or ClusterRoleBinding based on your needs. The declaration below shows a ClusterRole that includes some of the permissions already granted by the Role just as an example.

```yaml
apiVersion: v1
kind: ServiceAccount
metadata:
  name: your-service-account-name
  namespace: your-namespace
---
kind: Role
apiVersion: rbac.authorization.k8s.io/v1
metadata:
  namespace: your-namespace
  name: pod-access
rules:
- apiGroups: ["extensions"] # "" indicates the core API group
  resources: ["deployments", "deployments/scale", "replicasets"]
  verbs: ["*"]
- apiGroups: [""] # "" indicates the core API group
  resources: ["pods", "pods/log", "pods/exec", "services", "secrets"]
  verbs: ["*"]
---
kind: RoleBinding
apiVersion: rbac.authorization.k8s.io/v1
metadata:
  name: access-pods
  namespace: your-namespace
subjects:
- kind: ServiceAccount
  name: your-service-account-name
roleRef:
  kind: Role #this must be Role or ClusterRole
  name: pod-access # this must match the name of the Role or ClusterRole you wish to bind to
  apiGroup: rbac.authorization.k8s.io
---
kind: ClusterRole
apiVersion: rbac.authorization.k8s.io/v1
metadata:
  name: pod-access
rules:
- apiGroups: [""] # "" indicates the core API group
  resources: ["nodes/proxy"]
  verbs: ["get", "watch", "list"]
- apiGroups: ["extensions"] # "" indicates the core API group
  resources: ["deployments", "deployments/scale", "replicasets"]
  verbs: ["*"]
- apiGroups: [""] # "" indicates the core API group
  resources: ["pods", "pods/log", "pods/exec", "services"]
  verbs: ["*"]
---
kind: ClusterRoleBinding
apiVersion: rbac.authorization.k8s.io/v1
metadata:
  name: access-pods
subjects:
- kind: ServiceAccount
  name: your-service-account-name
  namespace: your-namespace
roleRef:
  kind: ClusterRole #this must be Role or ClusterRole
  name: pod-access # this must match the name of the Role or ClusterRole you wish to bind to
  apiGroup: rbac.authorization.k8s.io
```

### Specifying Service Account for a Pod
Use the `serviceAccountName` property to specify which service account to use. Kubernetes will use the service account matching the specified name under the pod's namespace.

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: nginx
  namespace: your-namespace
spec:
  replicas: 1
  selector:
    matchLabels:
      app: nginx
  strategy:
    type: Recreate
  template:
    metadata:
      labels:
        app: nginx
    spec:
      containers:
        - name: nginx
          image: nginx:1.7.9
          imagePullPolicy: IfNotPresent
      serviceAccountName: your-service-account-name
```


