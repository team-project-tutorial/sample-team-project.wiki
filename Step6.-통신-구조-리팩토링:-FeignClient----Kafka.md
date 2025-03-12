
![통신구조변경](https://github.com/user-attachments/assets/64533a12-fa0a-401c-9917-25d6dd0b4c6c)


```yml
services:
  zookeeper:
    image: 'bitnami/zookeeper:3.4.6'
    container_name: msa-practice-zookeeper
    ports:
      - 2181:2181
    environment:
      - ALLOW_ANONYMOUS_LOGIN=yes
    volumes:
      - ./.data/zookeeper/data:/bitnami/zookeeper/data
      - ./.data/zookeeper/datalog:/bitnami/zookeeper/datalog
      - ./.data/zookeeper/logs:/bitnami/zookeeper/logs

  broker-1:
    image: 'bitnami/kafka:latest'
    container_name: msa-practice-broker-1
    hostname: broker-1
    ports:
      - 19092
      - "9092:9092"
    environment:
      - KAFKA_BROKER_ID=1
      - KAFKA_CFG_ZOOKEEPER_CONNECT=zookeeper:2181
      - ALLOW_PLAINTEXT_LISTENER=yes
      - KAFKA_CFG_LISTENER_SECURITY_PROTOCOL_MAP=CLIENT:PLAINTEXT,EXTERNAL:PLAINTEXT
      - KAFKA_CFG_LISTENERS=CLIENT://:19092,EXTERNAL://:9092
      - KAFKA_CFG_ADVERTISED_LISTENERS=client://broker-1:19092,external://localhost:9092
      - KAFKA_INTER_BROKER_LISTENER_NAME=CLIENT
    depends_on:
      - zookeeper
    volumes:
      - ./.data/broker-1:/bitnami/kafka/data

  kafka-ui:
    image: 'provectuslabs/kafka-ui:latest'
    container_name: kafka-ui
    ports:
      - "8080:8080"
    environment:
      - KAFKA_CLUSTERS_0_NAME=local
      - KAFKA_CLUSTERS_0_BOOTSTRAPSERVERS=broker-1:19092
    depends_on:
      - zookeeper
      - broker-1
```
![kafka_1](https://github.com/user-attachments/assets/01103549-9fd4-48e0-9c47-9e7c694afc14)
![kafka2](https://github.com/user-attachments/assets/abaa953b-5a9b-4738-b94a-5d0c98a7b5bc)
![kafka3](https://github.com/user-attachments/assets/d0c738e5-84d3-49e0-bfc4-a93b9edb75f2)
![kafka4](https://github.com/user-attachments/assets/14a9b47e-abd4-4300-b02b-d7ac4beb102c)
![kafka5](https://github.com/user-attachments/assets/899a607e-4680-407d-8dde-fa1f96954d5a)
![kafka6](https://github.com/user-attachments/assets/7301d41b-5ba1-4d11-b830-0d316336dc14)




---
TOBE
// Transactional OutBox

