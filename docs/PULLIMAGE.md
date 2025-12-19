## 1. Prerequisites
- Docker installed
- Docker Compose (v2+)

Verify:

```bash
docker --version
docker compose version
```

---

## 2. Clean Existing Kafka Setup (Important)
If Kafka was attempted earlier, clean all containers and volumes to avoid stale metadata.

```bash
docker compose down -v
```

---

## 3. Pull Apache Kafka Image
Pull the official Apache Kafka image:

```bash
docker pull apache/kafka:latest
```

---

## 4. Verify Kafka Installation Layout (Optional but Useful)
To understand where Kafka binaries and configs live inside the container:

```bash
docker run --rm -it apache/kafka:latest bash
```

Inside the container:

```bash
ls /opt/kafka/bin
ls /opt/kafka/config
```

Exit:

```bash
exit
```

---

## 5. Generate Kafka Cluster ID (Required for KRaft)
Kafka in KRaft mode requires a cluster ID to initialize metadata.

Generate one:

```bash
docker run --rm apache/kafka:latest \
/opt/kafka/bin/kafka-storage.sh random-uuid
```

Example output:
```bash
e40f5132a7e2B9K7FQ3X0W
```

Save this value — it will be used in the next step.

---

## 6. Format Kafka Storage (CRITICAL STEP)
This initializes Kafka metadata for single-node KRaft mode.

```bash
docker compose run --rm kafka \
/opt/kafka/bin/kafka-storage.sh format \
--cluster-id <PASTE_CLUSTER_ID_HERE> \
--config /opt/kafka/config/server.properties \
--standalone
```

Why this is required
- KRaft does not auto-initialize metadata
- This step creates meta.properties
- Without this, Kafka will fail with cluster.id is required

---

## 7. Start Kafka Broker

```bash
docker compose up -d
```

---

## 8. Verify Kafka is Running
Check container status:

```bash
docker ps
```

Expected:

```bash
kafka   Up
```

Check logs:

```bash
docker logs kafka | tail -20
```

Look for:

```bash
Kafka Server started
```

---

## 9. (Optional) Stop Kafka
docker compose down

To remove data completely:

```bash
docker compose down -v
```

---

## 10. Key Notes
- Kafka is running in KRaft mode (no ZooKeeper)
- Single-node setup using --standalone
- Metadata is stored internally by Kafka

---