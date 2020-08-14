## Assumptions
* Your private Docker Registry will run on an Ubuntu 18.04 server with IP 192.168.3.12

## Install Docker
```bash

```

## Set Up Docker Registry

Create work directory
```bash
mkdir -p /opt/dockerswarm/registry
cd /opt/dockerswarm/registry
```

Create TLS certs folder
```bash
mkdir ca
mkdir certs
cd ca
```

Create CA
```bash
apt-get install -y openssl
openssl req -x509 -sha256 -nodes -days 99999 -newkey rsa:2048 -subj '/O=rootca Inc./CN=registry' -keyout registry_ca.key -out registry_ca.crt
```
Create self-signed cert (make sure that the IP SANs has the correct IP)
```bash
openssl req -out registry.csr -newkey rsa:2048 -nodes -keyout registry.key -subj "/CN=registry/O=registry"
openssl x509 -req -extfile <(printf "subjectAltName=IP:192.168.3.12") -days 99999 -CA registry_ca.crt -CAkey registry_ca.key -set_serial 0 -in registry.csr -out registry.crt
openssl x509 -in registry.crt -text -noout
```

Move self-signed cert into certs folder
```bash
mv registry.* /opt/dockerswarm/registry/certs
```

Create Docker config to trust private registry
```bash
nano /etc/docker/daemon.json
```
```yaml
{ "insecure-registries" : ["192.168.3.12:5443"] }
```

Create Docker Stack