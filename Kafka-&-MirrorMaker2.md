## Assumptions
* You have 2 nodes with Docker and Docker-Compose installed on both nodes.
* You have 1 node to act as the producer and consumer to test Kafka
* Node1 `kafka_a` will host one Kafka cluster of 1 ZooKeeper and 3 Kafka instances.
* Node2 `kafka_b` will host one Kafka cluster of 1 ZooKeeper and 3 Kafka instances.
* Node3 `test_node` will be used to test Kafka.

## Setup
Create directories on `kafka_a` and `kafka_b` nodes
```bash
mkdir -p /opt/docker/kafka
mkdir -p /opt/docker/kafka/data/kafka1_data
mkdir -p /opt/docker/kafka/data/kafka2_data
mkdir -p /opt/docker/kafka/data/kafka3_data
chown 1001:root /opt/docker/kafka/data/*
```

Create file `docker-compose.yml` on `kafka_a` and `kafka_b` nodes
```bash
nano /opt/docker/kafka/docker-compose.yml
```
```yaml
version: '2'
    image: 'docker.io/bitnami/zookeeper:3-debian-10'
    ports:
     - '2181:2181'
    environment:
      - ALLOW_ANONYMOUS_LOGIN=yes

  kafka1:
    image: 'docker.io/bitnami/kafka:2-debian-10'
    ports:
      - '9092'
    environment:
      - KAFKA_CFG_ZOOKEEPER_CONNECT=zookeeper:2181
      - ALLOW_PLAINTEXT_LISTENER=yes
    volumes:
      - './data/kafka1_data:/bitnami'
    depends_on:
      - zookeeper

  kafka2:
    image: 'docker.io/bitnami/kafka:2-debian-10'
    ports:
      - '9092'
    environment:
      - KAFKA_CFG_ZOOKEEPER_CONNECT=zookeeper:2181
      - ALLOW_PLAINTEXT_LISTENER=yes
    volumes:
      - './data/kafka2_data:/bitnami'
    depends_on:
      - zookeeper

  kafka3:
    image: 'docker.io/bitnami/kafka:2-debian-10'
    ports:
      - '9092'
    environment:
      - KAFKA_CFG_ZOOKEEPER_CONNECT=zookeeper:2181
      - ALLOW_PLAINTEXT_LISTENER=yes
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