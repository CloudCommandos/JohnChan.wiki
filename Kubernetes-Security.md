## Tools for K8s security
1. Kubernetes security  
   1. Kube-Bench: Opensource tool to check on your Kubernetes configuration settings against CIS benchmark  
   1. Kube-Hunter: Opensource tool for penetration assessment on Kubernetes against CIS benchmark
 
1. Container scanning  
   1. Trivy: Opensource tool for container image scanning  
   1. Microscanner: Commercially free tool for container image scanning (with limited functions as compared to what we have in our product)

## Security measures based on Nessus scan results
Recommended TLS Cipher Suites
```yaml
TLS_ECDHE_ECDSA_WITH_CHACHA20_POLY1305_SHA256
TLS_ECDHE_ECDSA_WITH_AES_256_GCM_SHA384
TLS_ECDHE_ECDSA_WITH_AES_128_GCM_SHA256
TLS_ECDHE_ECDSA_WITH_AES_128_CBC_SHA256 
```

Use this command to check the cipher suites supported by the service listening at the specified port
```bash
# kubelet
docker run --network=host --rm -it nablac0d3/sslyze --regular 127.0.0.1:10250
# api-server
docker run --network=host --rm -it nablac0d3/sslyze --regular 127.0.0.1:6443
```