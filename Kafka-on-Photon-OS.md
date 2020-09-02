
## Introduction
For this guide we will set up a Kafka cluster on 3 separate Photon VMs.
On each VM we will have 1 zookeeper and 1 kafka broker.

## Assumptions
* Photon VM1 192.168.3.151
* Photon VM2 192.168.3.152
* Photon VM3 192.168.3.153

## Enable Docker
Photon OS minimal already comes with Docker installed.
Enable Docker
```bash
systemctl enable docker
```
Optional: If you are using your own private image registry

Photon OS comes with strict iptables rules. You will need to allow ingress to ports manually with iptables.
```bash
iptables -I INPUT 4 -p tcp --dport 2181 -j ACCEPT
iptables -I INPUT 4 -p tcp --dport 2888 -j ACCEPT
iptables -I INPUT 4 -p tcp --dport 3888 -j ACCEPT
iptables -I INPUT 4 -p tcp --dport 9091 -j ACCEPT
```