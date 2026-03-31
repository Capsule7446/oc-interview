---
aliases:
  - "MongoDB 和 Redis 的区别和选型？"
group: "MongoDB"
subGroup: "高频问答"
scope: "理论考题"
tags: []
level: "Mid"
status: "未驗證"
date: 2025-11-23
---

# 問題

> MongoDB 和 Redis 的区别和选型？

# 出題意圖

(待補充)

# 相似題目

- [[20251123-如何处理-mongodb-中的大文档更新问题]]
- [[20251123-什么是覆盖查询covered-query]]
- [[20251123-如何处理-mongodb-慢查询问题]]

# 答案

| 特性 | MongoDB | Redis |
|------|---------|-------|
| 数据模型 | 文档型 | 键值/多种数据结构 |
| 持久化 | 默认持久化 | 可选（RDB/AOF） |
| 内存使用 | 磁盘存储+缓存 | 全内存 |
| 查询能力 | 丰富查询、聚合 | 简单查询 |
| 事务 | 支持多文档事务 | 支持简单事务 |
| 适用场景 | 复杂业务数据 | 缓存、会话、排行榜 |

**选型建议：**
- 主数据存储：MongoDB
- 缓存层：Redis
- 会话存储：Redis
- 消息队列：Redis（简单）/ Kafka（复杂）
- 搜索：Elasticsearch

# 衍生問題

- (待補充)
