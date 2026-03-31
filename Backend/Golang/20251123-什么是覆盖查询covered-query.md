---
aliases:
  - "什么是覆盖查询（Covered Query）？"
group: "MongoDB"
subGroup: "索引"
scope: "理论考题"
tags: []
level: "Senior"
status: "未驗證"
date: 2025-11-23
---

# 問題

> 什么是覆盖查询（Covered Query）？

# 出題意圖

(待補充)

# 相似題目

- [[20251123-如何处理-mongodb-中的大文档更新问题]]
- [[20251123-如何处理-mongodb-慢查询问题]]
- [[20251123-聚合管道常用阶段有哪些]]

# 答案

覆盖查询是指查询可以完全通过索引来满足，无需访问实际文档。

**条件：**
1. 查询字段全部在索引中
2. 返回字段全部在索引中
3. 不返回 `_id` 或 `_id` 在索引中

```javascript
// 创建索引
db.users.createIndex({ name: 1, age: 1 })

// 覆盖查询示例
db.users.find(
  { name: "张三" },
  { name: 1, age: 1, _id: 0 }  // 投影排除_id
)

// 使用 explain() 验证
db.users.find(
  { name: "张三" },
  { name: 1, age: 1, _id: 0 }
).explain("executionStats")
// 查看 totalDocsExamined: 0 表示是覆盖查询
```

# 衍生問題

- (待補充)
