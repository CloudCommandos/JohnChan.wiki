## Assumptions
* You have one Ubuntu 18.04 node with IP 10.0.1.61/24

## Install Docker
```bash
sudo apt update
```

```bash
sudo apt install \
    apt-transport-https \
    ca-certificates \
    curl \
    gnupg-agent \
    software-properties-common
```

```bash
curl -fsSL https://download.docker.com/linux/ubuntu/gpg | sudo apt-key add -
```

For x86_64 / amd64 systems, add docker package repository
```bash
sudo add-apt-repository \
   "deb [arch=amd64] https://download.docker.com/linux/ubuntu \
   $(lsb_release -cs) \
   stable"
```

```bash
sudo apt update
```

```bash
sudo apt install docker-ce docker-ce-cli containerd.io
```

## Docker Swarm
Initialize your Docker node as a Docker Swarm manager
```bash
sudo docker swarm init --advertise-addr 10.0.1.61
```

Check that the swarm is formed (You should only have 1 node in this case)
```bash
sudo docker node ls
```