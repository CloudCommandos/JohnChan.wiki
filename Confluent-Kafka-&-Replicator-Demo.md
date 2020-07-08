## Install Docker and Docker-Compose
Install Docker
```bash
sudo apt-get update
sudo apt-get install \
    apt-transport-https \
    ca-certificates \
    curl \
    gnupg-agent \
    software-properties-common
curl -fsSL https://download.docker.com/linux/ubuntu/gpg | sudo apt-key add -
sudo add-apt-repository \
   "deb [arch=amd64] https://download.docker.com/linux/ubuntu \
   $(lsb_release -cs) \
   stable"
sudo apt-get update
sudo apt-get install docker-ce docker-ce-cli containerd.io
sudo docker run hello-world
```

Install Docker-Compose
```bash
sudo curl -L "https://github.com/docker/compose/releases/download/1.26.2/docker-compose-$(uname -s)-$(uname -m)" -o /usr/local/bin/docker-compose
sudo chmod +x /usr/local/bin/docker-compose
docker-compose --version
```

## Get Confluent Kafka Demo
Git clone Confluent examples repository and checkout `5.5.1-post` branch
```bash
git clone https://github.com/confluentinc/examples
cd examples
git checkout 5.5.1-post
```

You may need to install `jq`
```bash
apt install jq
```

Start the cluster setup
```bash
cd multi-datacenter
./start.sh
```
