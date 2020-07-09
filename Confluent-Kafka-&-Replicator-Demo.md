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
## Test Confluent Kafka
Install Java dependency on `test_producer`, `test_consumer1`, and `test_consumer2`
```bash
apt install openjdk-8-jre-headless
```
Download Kafka binaries into `test_producer`, `test_consumer1`, and `test_consumer2`
```bash
cd ~
wget https://apachemirror.sg.wuchna.com/kafka/2.5.0/kafka_2.13-2.5.0.tgz
tar -zxvf kafka_2.13-2.5.0.tgz
```

### Event (Topic)

For this demo, topics are already created.
Subscribe to the first broker
```bash
~/kafka_2.13-2.5.0/bin/kafka-console-consumer.sh --property print.timestamp=true --bootstrap-server 10.0.1.43:9091 --topic topic2
```
From another SSH session, subscribe to the second broker
```bash
~/kafka_2.13-2.5.0/bin/kafka-console-consumer.sh --property print.timestamp=true --bootstrap-server 10.0.1.43:9092 --topic topic2.replica
```