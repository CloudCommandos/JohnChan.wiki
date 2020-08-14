Create CA
```bash

```
Create self-signed cert (make sure that the IP SANs has the correct IP)
```bash
openssl req -out registry.csr -newkey rsa:2048 -nodes -keyout registry.key -subj "/CN=registry/O=registry"
openssl x509 -req -extfile <(printf "subjectAltName=IP:192.168.3.12") -days 99999 -CA registry_ca.crt -CAkey registry_ca.key -set_serial 0 -in registry.csr -out registry.crt
openssl x509 -in registry.crt -text -noout
```

Create Docker config to trust private registry
```bash
nano /etc/docker/daemon.json
```
```yaml
{ "insecure-registries" : ["192.168.3.12:5443"] }
```