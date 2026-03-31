---
aliases:
  - "Kafka的架构组成？Partition、Replica的作用？"
group: "Java"
subGroup: "消息队列"
scope: "理论考题"
tags: []
level: "Senior"
status: "未驗證"
date: 2025-11-21
---

# 問題

> Kafka的架构组成？Partition、Replica的作用？

# 出題意圖

(待補充)

# 相似題目

- [[20251121-工厂模式详解简单工厂工厂方法抽象工厂]]
- [[20251121-java-21虚拟线程virtual-threads原理与应用]]
- [[20251121-hashmap底层原理详解jdk7-vs-jdk8]]

# 思路

## 核心困難

(待補充)

## 核心思路

(待補充)

## 整體思路

(待補充)

# 答案

## 一、Kafka简介

### 什么是Kafka？

Apache Kafka是一个分布式流处理平台，主要用于：
- **消息队列**：异步处理、削峰填谷
- **日志收集**：收集分布式系统的日志
- **流处理**：实时数据处理

### Kafka的特点

1. **高吞吐量**：单机支持百万级TPS
2. **低延迟**：毫秒级延迟
3. **持久化**：消息持久化到磁盘
4. **可扩展**：支持集群横向扩展
5. **容错性**：通过副本机制保证高可用

## 二、Kafka架构组成

### 整体架构图

```
Producer1 ─┐
Producer2 ─┼─→ ┌─────────────────────────────────┐
Producer3 ─┘   │        Kafka Cluster            │
               │                                 │
               │  ┌─────────┐  ┌─────────┐       │
               │  │ Broker1 │  │ Broker2 │ ...   │
               │  └─────────┘  └─────────┘       │
               │       │            │            │
               │  Topic1       Topic2            │
               │  P0 P1 P2    P0 P1              │
               └─────────────────────────────────┘
                       │
                       ↓
               ┌──────────────┐
               │  ZooKeeper   │  (协调管理)
               └──────────────┘
                       ↑
                       │
Consumer1 ─┐           │
Consumer2 ─┼───────────┘
Consumer3 ─┘
```

### 核心组件

#### 1. Producer（生产者）

**职责**：向Kafka发送消息

```java
// 创建生产者
Properties props = new Properties();
props.put("bootstrap.servers", "localhost:9092");
props.put("key.serializer", "org.apache.kafka.common.serialization.StringSerializer");
props.put("value.serializer", "org.apache.kafka.common.serialization.StringSerializer");

KafkaProducer<String, String> producer = new KafkaProducer<>(props);

// 发送消息
ProducerRecord<String, String> record =
    new ProducerRecord<>("my-topic", "key", "value");
producer.send(record);
```

#### 2. Consumer（消费者）

**职责**：从Kafka消费消息

```java
// 创建消费者
Properties props = new Properties();
props.put("bootstrap.servers", "localhost:9092");
props.put("group.id", "test-group");
props.put("key.deserializer", "org.apache.kafka.common.serialization.StringDeserializer");
props.put("value.deserializer", "org.apache.kafka.common.serialization.StringDeserializer");

KafkaConsumer<String, String> consumer = new KafkaConsumer<>(props);

// 订阅主题
consumer.subscribe(Arrays.asList("my-topic"));

// 拉取消息
while (true) {
    ConsumerRecords<String, String> records = consumer.poll(Duration.ofMillis(100));
    for (ConsumerRecord<String, String> record : records) {
        System.out.printf("offset = %d, key = %s, value = %s%n",
            record.offset(), record.key(), record.value());
    }
}
```

#### 3. Broker（服务器）

**职责**：
- 接收生产者的消息
- 存储消息
- 响应消费者的拉取请求
- 管理Topic和Partition

**特点**：
- 一个Kafka集群由多个Broker组成
- 每个Broker可以存储多个Topic的数据
- Broker之间通过ZooKeeper协调

#### 4. Topic（主题）

**定义**：消息的逻辑分类，类似于数据库中的表。

```bash

# 衍生問題

- (待補充)
