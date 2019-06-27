Assumption:  
You are using Haproxy as your load balancer in front of Nginx Ingress Controller.

The problem with using a load balancer in front of Nginx Ingress Controller is that the client IP is replaced with the load balancer's IP. This renders the IP white-listing functionality of K8s Ingress as useless. We want to be able to white-list specific public IPs to access specific applications.

## Nginx Ingress Controller from quay.io
For the Nginx Ingress Controller from quay.io's container image, edit the nginx-configuration's ConfigMap object as such:
```yaml
kind: ConfigMap
apiVersion: v1
metadata:
  name: nginx-configuration
  namespace: ingress-nginx
  labels:
    app.kubernetes.io/name: ingress-nginx
    app.kubernetes.io/part-of: ingress-nginx
data:
  use-proxy-protocol: "true"
  proxy-real-ip-cidr: "10.0.1.100, 10.0.1.101, 10.0.1.102"
```
