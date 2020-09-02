
## Introduction
For this guide we will set up a cross-node Kafka cluster on 3 Photon VMs, each running single-node Docker Swarm.
On each VM we will have 1 zookeeper and 1 kafka broker containers.

## Assumptions
* Photon3.0 VM1 192.168.3.151
* Photon3.0 VM2 192.168.3.152
* Photon3.0 VM3 192.168.3.153

## Prepare your VMs
```bash
tdnf update
# so that you can copy and paste into files
tdnf install nano
# we will need to untar kafka binary files for testing
tdnf install tar
# the kafka binaries will need Java in order to run
tdnf install openjre8
```

## Enable Docker
Photon OS minimal already comes with Docker installed.
Enable Docker
```bash
systemctl enable docker
```
Optional: If you are using your own private image registry, you will need to edit `daemon.json` accordingly.
`insecure-registries` is for allowing docker to connect to your private registry.
`allow-nondistributable-artifacts` is for allowing docker to push/pull nondistributable image layers (such as official Microsoft base images) to/from your private registry.
```bash
nano /etc/docker/daemon.json
```
```yaml
{ "insecure-registries" : ["yourprivateregistry.com:443"], "allow-nondistributable-artifacts": ["yourprivateregistry.com:443"] }
```

Start Docker Service
```bash
systemctl start docker
```

Create your project folder
```bash
mkdir -p /opt/dockerswarm/kafka
cd /opt/dockerswarm/kafka
```

Photon OS comes with strict iptables rules. You will need to allow ingress to ports manually with iptables.
```bash
iptables -I INPUT 4 -p tcp --dport 2181 -j ACCEPT
iptables -I INPUT 4 -p tcp --dport 2888 -j ACCEPT
iptables -I INPUT 4 -p tcp --dport 3888 -j ACCEPT
iptables -I INPUT 4 -p tcp --dport 9091 -j ACCEPT
```