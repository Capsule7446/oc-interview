---
aliases:
  - "解释 MongoDB 聚合管道（Aggregation Pipeline）"
group: "MongoDB"
subGroup: "聚合框架"
scope: "理论考题"
tags: []
level: "Mid"
status: "未驗證"
date: 2025-11-23
---

# 問題

> 解释 MongoDB 聚合管道（Aggregation Pipeline）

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

聚合管道是 MongoDB 的数据处理框架，通过多个阶段处理文档流。

```javascript
db.orders.aggregate([
  // $match - 过滤
  { $match: { status: "completed" } },

  // $group - 分组聚合
  { $group: {
      _id: "$customerId",
      totalAmount: { $sum: "$amount" },
      orderCount: { $sum: 1 },
      avgAmount: { $avg: "$amount" }
  }},

  // $sort - 排序
  { $sort: { totalAmount: -1 } },

  // $limit - 限制数量
  { $limit: 10 },

  // $project - 投影
  { $project: {
      customerId: "$_id",
      totalAmount: 1,
      orderCount: 1,
      _id: 0
  }}
])
```

# 衍生問題

- (待補充)
