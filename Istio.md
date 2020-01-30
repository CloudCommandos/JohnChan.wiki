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