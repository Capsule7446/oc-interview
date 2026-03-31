---
aliases:
  - "如何使用 Explain 优化 SQL 和索引？"
group: "数据库"
subGroup: ""
scope: "理论考题"
tags: []
level: "Mid"
status: "未驗證"
date: 2023-12-12
---

# 問題

> 如何使用 Explain 优化 SQL 和索引？

# 出題意圖

(待補充)

# 相似題目

- [[20231212-什么是乐观锁悲观锁以及如何实现]]
- [[20231212-数据库崩溃时事务的恢复机制]]
- [[20231212-最左匹配规则]]

# 思路

## 核心困難

(待補充)

## 核心思路

(待補充)

## 整體思路

(待補充)

# 答案

>[!tip]
>语法 `EXPLAIN SELECT * FROM your_table;`

  

|id|select_type|table|type|possible_keys|key|key_len|ref|rows|filtered|Extra|
|---|---|---|---|---|---|---|---|---|---|---|
|1|SIMPLE|users|range|age_index|age_index|5|NULL|1000|100|Using where|



1. **id**: 查询的标识符。如果有多个 `SELECT`，每个 `SELECT` 会被赋予不同的 id。
2. **select_type**: 查询的类型
	1. `SIMPLE` 查询语句只有一个 Select
	2. `PRIMARY` 复杂查询最前面的查询，最外层的查询语句
	3. `SUBQUERY` from 关键词前的子查询
	4. `DERIVED` from 关键词后的子查询，也称作派生查询
	5. `UNION` 在 `union` 查询中，第二个及其后面的 `select` 语句，都是 `UNION` 类型
3. **table**: 正在访问的表名。
4. **partitions**: 正在使用的分区。
5. **type**: 连接类型，显示了 MySQL 如何找到所需的行
	1. **system**：这是最好的`type`值，意味着表只有一行数据（系统表或包含单行的静态表）。
    2. **const**：表示通过索引一次就找到了一行数据。通常发生在对主键或唯一索引的等值查询中。由于只返回一行数据，因此非常快。
    3. **eq_ref**：一般出现在多表 JOIN 操作中，对于每个来自前表的行，只从当前表中读取一行数据。通常用于主键或唯一索引的查找。
    4. **ref**：这个访问类型用于非唯一索引或唯一索引的非唯一部分。它返回所有匹配某个单个值的行，但可能有多行符合条件。
    5. **fulltext**：专门用于全文索引的搜索。
    6. **ref_or_null**：类似于`ref`，但 MySQL 会额外搜索包含 NULL 值的行。
    7. **index_merge**：表示使用了索引合并优化策略，即合并了多个索引的结果集。
    8. **unique_subquery** / **index_subquery**：这些类型用于 IN 查询的子查询中，它们可以利用索引来查找值。
    9. **range**：用于索引范围扫描，只检索给定范围内的行。通常出现在使用比较运算符（如`<`、`>`、`BETWEEN`等）的查询中。
    10. **index**：这个访问类型表示全索引扫描，比全表扫描要好，因为它只需要扫描索引树。
    11. **ALL**：表示全表扫描，MySQL 将遍历整个表以查找匹配的行。
6. **possible_keys**: 显示可能应用于此表的索引。
7. **key**: 实际使用的索引。
8. **key_len**: 使用的索引的长度。
9. **ref**: 显示索引的哪一部分被使用了。
10. **rows**: MySQL 认为必须检查的行数。
11. **filtered**: 表示返回结果的行数百分比。
12. **Extra**: 包含不适合放在其他列中的重要信息，如“Using index”。

# 衍生問題

- (待補充)
