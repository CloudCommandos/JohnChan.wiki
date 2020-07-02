## Assumptions
* You have 2 nodes with Docker and Docker-Compose installed on both nodes.
* Node1 `kafka_a` will host one kafka cluster of 1 ZooKeeper and 3 kafka instances.
* Node2 `kafka_b` will host one kafka cluster of 1 ZooKeeper and 3 kafka instances.


## Setup
Create directories on both nodes
```bash
mkdir -p /opt/docker/kafka
mkdir -p /opt/docker/kafka/data/kafka1_data
mkdir -p /opt/docker/kafka/data/kafka2_data
mkdir -p /opt/docker/kafka/data/kafka3_data
chown 1001:root /opt/docker/kafka/data/*
```

Create file `docker-compose.yml` on both nodes
```bash
nano /opt/docker/kafka/docker-compose.yml
```
```yaml
version: '2'

services:
  zookeeper:
    image: 'bitnami/zookeeper:latest'
    ports:
     - '2181:2181'
    environment:
     - ALLOW_ANONYMOUS_LOGIN=yes
  kafka1:
    image: 'bitnami/kafka:latest'
    ports:
      - '9092'
    environment:
      - KAFKA_CFG_ZOOKEEPER_CONNECT=zookeeper:2181
      - ALLOW_PLAINTEXT_LISTENER=yes
    volumes:
      - './data/kafka1_data:/bitnami'
  kafka2:
    image: 'bitnami/kafka:latest'
    ports:
      - '9092'
    environment:
      - KAFKA_CFG_ZOOKEEPER_CONNECT=zookeeper:2181
      - ALLOW_PLAINTEXT_LISTENER=yes
    volumes:
      - './data/kafka2_data:/bitnami'
  kafka3:
    image: 'bitnami/kafka:latest'
    ports:
      - '9092'
    environment:
      - KAFKA_CFG_ZOOKEEPER_CONNECT=zookeeper:2181
      - ALLOW_PLAINTEXT_LISTENER=yes
    volumes:
      - './data/kafka3_data:/bitnami'
```

