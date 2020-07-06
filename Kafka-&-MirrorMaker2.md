## Assumptions
* You have 2 nodes with Docker and Docker-Compose installed on both nodes.
* You have 1 node to act as the producer to test Kafka
* You have 1 node to act as the consumer to test Kafka
* Node1 `kafka_a` 10.0.1.41 will host one Kafka cluster of 1 ZooKeeper and 3 Kafka instances.
* Node2 `kafka_b` 10.0.1.42 will host one Kafka cluster of 1 ZooKeeper and 3 Kafka instances.
* Node3 `test_producer` 10.0.1.43.
* Node4 `test_consumer`10.0.1.44.

## Setup Kafka Clusters
Create directories on `kafka_a` and `kafka_b` nodes
```bash
mkdir -p /opt/docker/kafka
mkdir -p /opt/docker/kafka/data/kafka1_data
mkdir -p /opt/docker/kafka/data/kafka2_data
mkdir -p /opt/docker/kafka/data/kafka3_data
chown 1001:root /opt/docker/kafka/data/*
```

Create file `docker-compose.yml` on `kafka_a` and `kafka_b` nodes.
Remember to change `10.0.1.41` to `10.0.1.42` for `kafka_b`.
```bash
nano /opt/docker/kafka/docker-compose.yml
```
```yaml
version: '2'

services:
  zookeeper:
    image: 'docker.io/bitnami/zookeeper:3-debian-10'
    ports:
     - '2181:2181'
    environment:
      - ALLOW_ANONYMOUS_LOGIN=yes

  kafka1:
    image: 'docker.io/bitnami/kafka:2.5.0'
    ports:
      - '32780:9092'
    environment:
      - KAFKA_CFG_ZOOKEEPER_CONNECT=zookeeper:2181
      - ALLOW_PLAINTEXT_LISTENER=yes
      - KAFKA_LISTENERS=PLAINTEXT://0.0.0.0:9092
      - KAFKA_ADVERTISED_LISTENERS=PLAINTEXT://10.0.1.41:32780
      - KAFKA_HEAP_OPTS=-Xmx1024m -Xms1024m
    volumes:
      - './data/kafka1_data:/bitnami'
    depends_on:
      - zookeeper

  kafka2:
    image: 'docker.io/bitnami/kafka:2.5.0'
    ports:
      - '32781:9092'
    environment:
      - KAFKA_CFG_ZOOKEEPER_CONNECT=zookeeper:2181
      - ALLOW_PLAINTEXT_LISTENER=yes
      - KAFKA_LISTENERS=PLAINTEXT://0.0.0.0:9092
      - KAFKA_ADVERTISED_LISTENERS=PLAINTEXT://10.0.1.41:32781
      - KAFKA_HEAP_OPTS=-Xmx1024m -Xms1024m
    volumes:
      - './data/kafka2_data:/bitnami'
    depends_on:
      - zookeeper

  kafka3:
    image: 'docker.io/bitnami/kafka:2.5.0'
    ports:
      - '32782:9092'
    environment:
      - KAFKA_CFG_ZOOKEEPER_CONNECT=zookeeper:2181
      - ALLOW_PLAINTEXT_LISTENER=yes
      - KAFKA_LISTENERS=PLAINTEXT://0.0.0.0:9092
      - KAFKA_ADVERTISED_LISTENERS=PLAINTEXT://10.0.1.41:32782
      - KAFKA_HEAP_OPTS=-Xmx1024m -Xms1024m
    volumes:
      - './data/kafka3_data:/bitnami'
    depends_on:
      - zookeeper
```

Start the containers
```bash
cd /opt/docker/kafka
docker-compose up -d
```

## Test the Kafka Instances
Install Java dependency
```bash
apt install openjdk-8-jre-headless
```
Download Kafka binaries into `test_node1` and `test_node2`
```bash
cd ~
wget https://apachemirror.sg.wuchna.com/kafka/2.5.0/kafka_2.13-2.5.0.tgz
tar -zxvf kafka_2.13-2.5.0.tgz
```

On `kafka_a`, run `docker ps` and get the exposed ports that are mapped to the Kafka containers. For this example, ports 32780, 32781, and 32782 are used.
On `test_consumer` node, start a consumer subscription to `kafka_a`
```bash
~/kafka_2.13-2.5.0/bin/kafka-console-consumer.sh --bootstrap-server 10.0.1.41:32780 --topic test_a
```
On `test_producer` node, start a producer connection to `kafka_a` and test with any message. The subscribed consumer should receive the message.
```bash
~/kafka_2.13-2.5.0/bin/kafka-console-producer.sh --broker-list 10.0.1.41:32780 --topic test_a
```
You can repeat this test for any combination of ports, then for `kafka_b` as well.

## Set up Kafka MirrorMaker2
For this guide we will be setting up active-passive replication from `kafka_a` cluster to `kafka_b`. Consequently, Kafka MirrorMaker2 containers will reside in `kafka_b` (the passive site).

On `kafka_b` node, build a custom Kafka MirrorMaker2 container image.
Create a new directory
```bash
mkdir -p /opt/docker/kafka-mirrormaker2
```

Create Dockerfile
```bash
nano /opt/docker/kafka-mirrormaker2/Dockerfile
```
```yaml
FROM docker.io/bitnami/kafka:2.5.0

# Default MM2 config file path
ENV MM2_CONFIG_PATH /opt/bitnami/kafka/config/mm2.properties

COPY run.sh /run.sh

ENTRYPOINT ["/bin/bash", "-c"]
CMD ["/run.sh"]
```

Create script `run.sh`
```bash
nano /opt/docker/kafka-mirrormaker2/run.sh
```
```yaml
#!/bin/bash
/opt/bitnami/kafka/bin/connect-mirror-maker.sh $(echo "${MM2_CONFIG_PATH}")
```
Configure script ownership and permission
```bash
chown 1001:root /opt/docker/kafka-mirrormaker2/run.sh
chmod 770 /opt/docker/kafka-mirrormaker2/run.sh
```

Build the image
```bash
cd /opt/docker/kafka-mirrormaker2
docker build -t custom-kafka-mm2 .
```

Create your MirrorMaker2 config file
```bash
cd /opt/docker/kafka-mirrormaker2
nano mm2.properties
```
```yaml

```