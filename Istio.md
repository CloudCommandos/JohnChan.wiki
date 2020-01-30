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
Install the default profile of Istio into the k8s cluster
```bash
istioctl manifest apply
```

Label namespace accordingly for the Istio sidecar injector to inject sidecar containers into the corresponding pods  
```bash
kubectl label namespace <namespace> istio-injection=enabled
```