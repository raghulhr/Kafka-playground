## 1. Access to Kafka Container

```bash
docker exec -it <Container_Name> bash
```

---

# 2. Create Kafka Topic

First, go to the correct directory
Inside the container, run:

```bash
cd /opt/kafka/bin
ls
```

```bash
./kafka-topics.sh \
  --create \
  --topic my-topic \
  --bootstrap-server localhost:9092 \
  --partitions 3 \
  --replication-factor 1
```

Verify the topic exists
Still inside the container:

```bash
./kafka-topics.sh \
--list \
--bootstrap-server localhost:9092
```

Expected output:

```bash
my-topic
```

---

## 3. Produce messages to a topic

```bash
./kafka-console-producer.sh \
--topic my-topic \
--bootstrap-server localhost:9092
```

---
## 4. Listen messages from a topic

```bash
./kafka-console-consumer.sh \
 --topic my-topic \
 --bootstrap-server localhost:9092 \
 --from-beginning
```

---

---
## 5. Listen message from a topic on an consumer group

```bash
./kafka-console-consumer.sh \
 --topic my-topic \
 --bootstrap-server localhost:9092 \
 --group my-group
 --from-beginning
```

---
## 6. Parse Keys for Partitions (Useful for Consumer Groups)

```bash
./kafka-console-producer.sh --topic my-topic \
 --bootstrap-server localhost:9092 \
 --property "parse.key=true" \
 --property "key.separator=:"
```

---
## 7. Offsets

```bash
./kafka-consumer-groups \
 --bootstrap-server localhost:9092 \
 --describe --group my-group
```

---