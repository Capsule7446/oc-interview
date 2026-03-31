---
aliases:
  - "设计一个用户行为日志系统的 MongoDB Schema"
group: "MongoDB"
subGroup: "实战场景"
scope: "理论考题"
tags: []
level: "Senior"
status: "未驗證"
date: 2025-11-23
---

# 問題

> 如何设计一个用户行为日志系统的 MongoDB Schema？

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

**方案1: 单文档存储**
```javascript
{
  _id: ObjectId(),
  userId: "user123",
  date: ISODate("2024-01-15"),
  events: [
    {
      type: "page_view",
      page: "/home",
      timestamp: ISODate("2024-01-15T10:00:00Z"),
      metadata: { referrer: "google.com" }
    },
    // ... 更多事件
  ],
  eventCount: 150
}

// 索引设计
db.userLogs.createIndex({ userId: 1, date: -1 })
db.userLogs.createIndex({ "events.type": 1 })
```

**方案2: 每个事件独立文档（写入密集）**
```javascript
{
  _id: ObjectId(),
  userId: "user123",
  type: "page_view",
  page: "/home",
  timestamp: ISODate("2024-01-15T10:00:00Z"),
  metadata: { referrer: "google.com" }
}

// 索引设计
db.events.createIndex({ userId: 1, timestamp: -1 })
db.events.createIndex({ type: 1, timestamp: -1 })
db.events.createIndex(
  { timestamp: 1 },
  { expireAfterSeconds: 7776000 }  // 90天过期
)

// 统计每日 PV
db.events.aggregate([
  { $match: {
      type: "page_view",
      timestamp: { $gte: ISODate("2024-01-01") }
  }},
  { $group: {
      _id: { $dateToString: { format: "%Y-%m-%d", date: "$timestamp" } },
      pv: { $sum: 1 },
      uv: { $addToSet: "$userId" }
  }},
  { $project: {
      date: "$_id",
      pv: 1,
      uv: { $size: "$uv" }
  }}
])
```

# 衍生問題

- (待補充)
