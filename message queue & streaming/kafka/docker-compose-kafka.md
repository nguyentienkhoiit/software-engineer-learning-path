# 🐳 Docker Compose - Kafka Server (KRaft Mode)

## 📌 Mô tả
Cấu hình Docker Compose để chạy:
- Apache Kafka (KRaft mode - không cần Zookeeper)
- Kafka UI để quản lý và monitor

---

## ⚙️ docker-compose.yml

```yaml
services:
  kafka:
    image: apache/kafka:3.7.0
    container_name: kafka
    ports:
      - "9092:9092"
    environment:
      KAFKA_KRAFT_CLUSTER_ID: "MkU3OEVBNTcwNTJENDM2Qk"
      KAFKA_NODE_ID: 1
      KAFKA_PROCESS_ROLES: broker,controller
      KAFKA_CONTROLLER_QUORUM_VOTERS: 1@kafka:9093

      KAFKA_LISTENERS: PLAINTEXT://0.0.0.0:9092,CONTROLLER://0.0.0.0:9093
      KAFKA_ADVERTISED_LISTENERS: PLAINTEXT://kafka:9092
      KAFKA_CONTROLLER_LISTENER_NAMES: CONTROLLER
      KAFKA_LISTENER_SECURITY_PROTOCOL_MAP: CONTROLLER:PLAINTEXT,PLAINTEXT:PLAINTEXT
      KAFKA_INTER_BROKER_LISTENER_NAME: PLAINTEXT

      KAFKA_OFFSETS_TOPIC_REPLICATION_FACTOR: 1
      KAFKA_TRANSACTION_STATE_LOG_REPLICATION_FACTOR: 1
      KAFKA_TRANSACTION_STATE_LOG_MIN_ISR: 1
      KAFKA_GROUP_INITIAL_REBALANCE_DELAY_MS: 0
      KAFKA_NUM_PARTITIONS: 1

    volumes:
      - kafka-data:/var/lib/kafka/data

    networks:
      - kafka-net

    healthcheck:
      test: ["CMD-SHELL", "/opt/kafka/bin/kafka-broker-api-versions.sh --bootstrap-server localhost:9092"]
      interval: 10s
      timeout: 10s
      retries: 10
      start_period: 40s

  kafka-ui:
    image: provectuslabs/kafka-ui:latest
    container_name: kafka-ui
    ports:
      - "8080:8080"
    environment:
      KAFKA_CLUSTERS_0_NAME: local-kafka
      KAFKA_CLUSTERS_0_BOOTSTRAPSERVERS: kafka:9092

    depends_on:
      kafka:
        condition: service_healthy

    networks:
      - kafka-net

networks:
  kafka-net:
    driver: bridge

volumes:
  kafka-data:
```

---

## 🔍 Giải thích chi tiết

### 🧱 Service: `kafka`
- `image`: dùng image chính thức của Kafka
- `container_name`: đặt tên container

### 🌐 Ports
- `9092:9092`: port để client (Spring, Python, v.v.) connect vào Kafka

---

### ⚙️ KRaft Configuration (quan trọng nhất)

- `KAFKA_KRAFT_CLUSTER_ID`: ID của cluster (bắt buộc khi dùng KRaft)
- `KAFKA_NODE_ID`: ID của broker
- `KAFKA_PROCESS_ROLES`: 
  - `broker`: xử lý message
  - `controller`: quản lý cluster
- `KAFKA_CONTROLLER_QUORUM_VOTERS`: danh sách node controller

👉 Đây là phần thay thế hoàn toàn **Zookeeper**

---

### 🔌 Listener Configuration

- `KAFKA_LISTENERS`: Kafka lắng nghe ở các port nào
- `KAFKA_ADVERTISED_LISTENERS`: địa chỉ client sẽ connect tới
- `KAFKA_CONTROLLER_LISTENER_NAMES`: chỉ định listener cho controller
- `KAFKA_LISTENER_SECURITY_PROTOCOL_MAP`: mapping protocol
- `KAFKA_INTER_BROKER_LISTENER_NAME`: giao tiếp giữa các broker

👉 Nếu config sai phần này → Kafka sẽ **không connect được từ bên ngoài**

---

### 🚀 Dev Optimizations

Dùng cho môi trường local:

- replication factor = 1 → không cần cluster
- giảm delay consumer
- chỉ tạo 1 partition

👉 giúp chạy nhẹ và nhanh hơn

---

### 💾 Volumes

- `kafka-data:/var/lib/kafka/data`

👉 lưu dữ liệu Kafka (topic, message)  
👉 tránh mất data khi restart container

---

### 🌐 Network

- `kafka-net`: network riêng cho Kafka và Kafka UI

👉 giúp container giao tiếp bằng tên (`kafka:9092`)

---

### ❤️ Healthcheck

```bash
/opt/kafka/bin/kafka-broker-api-versions.sh --bootstrap-server localhost:9092
```

👉 kiểm tra Kafka đã ready chưa  
👉 Kafka UI sẽ đợi Kafka healthy mới start

---

## 🖥️ Service: `kafka-ui`

### 📌 Mục đích
- UI để xem:
  - topic
  - message
  - consumer group

---

### ⚙️ Config

- `KAFKA_CLUSTERS_0_NAME`: tên hiển thị
- `KAFKA_CLUSTERS_0_BOOTSTRAPSERVERS`: địa chỉ Kafka

---

### 🔗 depends_on

```yaml
depends_on:
  kafka:
    condition: service_healthy
```

👉 đảm bảo Kafka chạy xong rồi UI mới start

---

## 🌐 Network

```yaml
networks:
  kafka-net:
    driver: bridge
```

👉 tạo mạng nội bộ giữa các container

---

## 💾 Volume

```yaml
volumes:
  kafka-data:
```

👉 Docker sẽ tự quản lý storage

---

## 🚀 Chạy hệ thống

```bash
docker compose up -d
```

---

## 🌍 Truy cập

- Kafka UI: http://localhost:8080

---

## ✅ Tổng kết

| Thành phần   | Vai trò |
|-------------|--------|
| Kafka       | Message broker |
| KRaft       | Thay Zookeeper |
| Kafka UI    | Monitor & debug |
| Volume      | Lưu dữ liệu |
| Network     | Kết nối container |

---

## 🔥 Note (quan trọng)

- Nếu dùng **Spring Boot**:
  ```yaml
  spring.kafka.bootstrap-servers=localhost:9092
  ```

- Nếu chạy trong Docker:
  ```yaml
  spring.kafka.bootstrap-servers=kafka:9092
  ```

👉 rất nhiều người sai chỗ này 😄