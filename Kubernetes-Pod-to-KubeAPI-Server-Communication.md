All pods are run with service accounts. As of now (06-08-2019) each pod can only run with one service account. If a service account is not specified for a pod, the default service account of the pod's namespace will be used. All namespaces have default service accounts that are created along with the namespaces.

### Specifying Service Account for a Pod
Use the `serviceAccountName` property to specify which service account to use. Kubernetes will use the service account matching the specified name under the pod's namespace.
```yaml

```

## Service Accounts
