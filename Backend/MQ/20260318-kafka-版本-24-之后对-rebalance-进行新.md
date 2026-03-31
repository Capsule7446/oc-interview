---
aliases:
  - "kafka 版本 2.4 之后对 rebalance 进行新的机制，你了解吗？"
group: "Kafka"
subGroup: "kafka"
scope: "面试题库"
tags: []
level: "Mid"
status: "未驗證"
date: 2026-03-18
---

# 問題

> kafka 版本 2.4 之后对 rebalance 进行新的机制，你了解吗？

# 出題意圖

(待補充)

# 相似題目

- [[20260318-kafka-的分区备份等名词的概念主分区和备份分区怎么保]]
- [[20260318-kafka-系列问题]]
- [[20260318-kafka-保证时序性有哪些方式比如消费者消费要按照生产者]]

# 答案

incremental 协议允许消费者在重新平衡事件期间保留其分区，
从而尽量减少消费者组成员之间的分区迁移。
因此，通过 scaling out/down 操作触发的端到端重新平衡时间更短，这有利于重量级、有状态的消费者，比如 Kafka Streams 应用程序。

# 衍生問題

- (待補充)
