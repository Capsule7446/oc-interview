---
aliases:
  - "select count(*) from stu offset 10 limit 10, 如果表中有一百条数据，能查出多少条数据。"
group: "MySQL"
subGroup: ""
scope: "面试题库"
tags: []
level: "Mid"
status: "未驗證"
date: 2026-03-18
---

# 問題

> select count(*) from stu offset 10 limit 10, 如果表中有一百条数据，能查出多少条数据。

# 出題意圖

(待補充)

# 相似題目

- [[20260318-innodb-支持表行-默认-级锁而-myisam]]
- [[20260318-创建订单是一个数据库创建库存是一个数据库你怎么保证他们的]]
- [[20260318-数据库什么情况下走索引什么情况下不走索引]]

# 答案

```mysql
这个查询语句无法按预期工作，因为"count(*)"函数返回表中的总行数，将"offset"和"limit"应用于"count"函数是没有意义的。
```

# 衍生問題

- (待補充)
