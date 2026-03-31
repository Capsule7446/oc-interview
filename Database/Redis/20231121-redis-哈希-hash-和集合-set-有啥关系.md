---
aliases:
  - "Redis 哈希 (Hash) 和集合 (Set) 有啥关系"
group: "Redis"
subGroup: ""
scope: "理论考题"
tags: []
level: "Junior"
status: "未驗證"
date: 2023-11-21
---

# 問題

> Redis 哈希 (Hash) 和集合 (Set) 有啥关系

# 出題意圖

(待補充)

# 相似題目

- [[20260318-秒杀促销设计]]
- [[20260318-redis-哨兵集群中有服务挂掉哨兵会做哪些事]]
- [[20231121-redis-内存很多碎片导致内存居高不下如何解决]]

# 思路

## 核心困難

(待補充)

## 核心思路

(待補充)

## 整體思路

(待補充)

# 答案

Redis 中的 Hash 和 Set 是两种不同的数据结构，它们在底层实现和使用场景上有明显区别。

## 一、基本定义

| 特性 | Hash | Set |
|------|------|-----|
| 数据模型 | 键值对集合（field-value） | 无序不重复元素集合 |
| 结构类似 | Java 的 HashMap | Java 的 HashSet |
| 元素类型 | field 和 value 都是字符串 | 只有 member（字符串）|

## 二、底层实现对比

### Hash 的底层实现

```
小数据量：ziplist（压缩列表）
大数据量：hashtable（哈希表）

触发条件：
- 元素数量 > hash-max-ziplist-entries (默认512)
- 任意 value 长度 > hash-max-ziplist-value (默认64字节)
```

### Set 的底层实现

```
纯整数且数量少：intset（整数集合）
其他情况：hashtable（哈希表）

触发条件：
- 元素都是整数且数量 < set-max-intset-entries (默认512)
```

## 三、命令对比

| 操作 | Hash 命令 | Set 命令 |
|------|----------|---------|
| 添加 | HSET key field value | SADD key member |
| 获取 | HGET key field | SMEMBERS key |
| 删除 | HDEL key field | SREM key member |
| 判断存在 | HEXISTS key field | SISMEMBER key member |
| 获取数量 | HLEN key | SCARD key |

## 四、使用场景

### Hash 适用场景

```bash

# 衍生問題

- (待補充)
