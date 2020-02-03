### Install Istio
Download the latest Istio release
```bash
curl -L https://istio.io/downloadIstio | sh -
```
Move into the extracted directory
```bash
cd istio-1.4.3
```
Add istioctl client into your path
```bash
export PATH=$PWD/bin:$PATH
```
Install the default profile of Istio into the k8s cluster with tls flags
```bash
istioctl manifest apply \
  --set values.gateways.istio-ingressgateway.sds.enabled=true \
  --set values.global.k8sIngress.enabled=true \
  --set values.global.k8sIngress.enableHttps=true \
  --set values.global.k8sIngress.gatewayName=ingressgateway
```

Label namespace accordingly for the Istio sidecar injector to inject sidecar containers into the corresponding pods  
```bash
kubectl label namespace <namespace> istio-injection=enabled
```

Create Istio gateway
```bash
kubectl apply -f - <<EOF
apiVersion: networking.istio.io/v1alpha3
kind: Gateway
metadata:
  name: jay-admin-gateway
  namespace: jay-admin
spec:
  selector:
    istio: ingressgateway # use Istio default gateway implementation
  servers:
  - port:
      number: 443
      name: https
      protocol: HTTPS
    hosts:
    - "confluence.sunnyburst.com"
EOF
```

Create Virtual Service to route traffic coming into that gateway
```bash
kubectl apply -f - <<EOF
apiVersion: networking.istio.io/v1alpha3
kind: VirtualService
metadata:
  name: confluence
  namespace: jay-admin
spec:
  hosts:
  - "confluence.sunnyburst.com"
  gateways:
  - jay-admin-gateway
  http:
  - match:
    - uri:
        prefix: /
    route:
    - destination:
        port:
          number: 8090
        host: confluence
EOF
```