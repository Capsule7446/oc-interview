---
aliases:
  - "MongoDB 的基本 CRUD 操作语法"
group: "MongoDB"
subGroup: "基础知识"
scope: "理论考题"
tags: []
level: "Junior"
status: "未驗證"
date: 2025-11-23
---

# 問題

> MongoDB 的基本 CRUD 操作语法是什么？

# 出題意圖

(待補充)

# 相似題目

- [[20251123-如何处理-mongodb-中的大文档更新问题]]
- [[20251123-什么是覆盖查询covered-query]]
- [[20251123-如何处理-mongodb-慢查询问题]]

# 思路

## 核心困難

(待補充)

## 核心思路

(待補充)

## 整體思路

(待補充)

# 答案

```javascript
// Create - 插入文档
db.users.insertOne({ name: "张三", age: 25 })
db.users.insertMany([
  { name: "李四", age: 30 },
  { name: "王五", age: 28 }
])

// Read - 查询文档
db.users.find({ age: { $gte: 25 } })
db.users.findOne({ name: "张三" })

// Update - 更新文档
db.users.updateOne(
  { name: "张三" },
  { $set: { age: 26 } }
)
db.users.updateMany(
  { age: { $lt: 30 } },
  { $inc: { age: 1 } }
)

// Delete - 删除文档
db.users.deleteOne({ name: "张三" })
db.users.deleteMany({ age: { $lt: 20 } })
```

# 衍生問題

- (待補充)
