---
aliases:
  - "解释 MongoDB 中的 Document、Collection、Database 的概念"
group: "MongoDB"
subGroup: "基础知识"
scope: "理论考题"
tags: []
level: "Junior"
status: "未驗證"
date: 2025-11-23
---

# 問題

> 解释 MongoDB 中的 Document、Collection、Database 的概念

# 出題意圖

(待補充)

# 相似題目

- [[20251123-如何处理-mongodb-中的大文档更新问题]]
- [[20251123-什么是覆盖查询covered-query]]
- [[20251123-如何处理-mongodb-慢查询问题]]

# 答案

```
Database（数据库）
  └── Collection（集合，类似于表）
        └── Document（文档，类似于行）
              └── Field（字段，类似于列）
```

- **Document**: 一条记录，以 BSON 格式存储，最大 16MB
- **Collection**: 文档的集合，类似于关系数据库的表
- **Database**: 集合的容器，一个 MongoDB 实例可以有多个数据库

# 衍生問題

- (待補充)
