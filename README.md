# Basic kafka pub/sub app

## Initialize the container
Run the command  
```bash
docker compose up -d
```

This should generate the container kafka-lab with the image named intro-kafka

# Using Kafka from shell 🧑‍💻

## Create a topic
The first thing we need to do is create a topic, this can be generated executing:
```bash
docker exec -it intro-kafka /opt/kafka/bin/kafka-topics.sh --create --topic my-events --bootstrap-server localhost:9092
```

## Producer/pub shell
Running this command, shell will be a producer shell where events can be __publish__.

```bash
docker exec -it intro-kafka /opt/kafka/bin/kafka-producer.sh --topic my-events --bootstrap-server localhost:9092
```

## Consumer/sub shell
This next command can be using to subscribe in a topic, this case use the __my_events__ topic.
```bash
docker exec -it intro-kafka /opt/kafka/bin/kafka-console-consumer.sh --topic my-events --from-beginning --bootstrap-server localhost:9092
```
