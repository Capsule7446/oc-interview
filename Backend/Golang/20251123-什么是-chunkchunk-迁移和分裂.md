---
aliases:
  - "什么是 Chunk？Chunk 迁移和分裂"
group: "MongoDB"
subGroup: "分片"
scope: "理论考题"
tags: []
level: "Senior"
status: "未驗證"
date: 2025-11-23
---

# 問題

> 什么是 Chunk？Chunk 迁移和分裂是如何工作的？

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
// Chunk: 连续范围的分片键数据，默认大小 128MB

// 查看 chunk 分布
sh.status()
db.chunks.find({ ns: "mydb.users" })

// Chunk 分裂（Split）
// 当 chunk 超过大小限制时自动分裂
// 手动分裂
sh.splitAt("mydb.users", { userId: 5000 })

// Chunk 迁移（Migration）
// Balancer 自动进行均衡
// 手动迁移
sh.moveChunk("mydb.users", { userId: 5000 }, "shard2")

// 配置 Balancer
sh.setBalancerState(true)  // 启用
sh.setBalancerState(false) // 禁用

// 设置均衡时间窗口
db.settings.update(
  { _id: "balancer" },
  { $set: { activeWindow: { start: "02:00", stop: "06:00" } } },
  { upsert: true }
)
```

# 衍生問題

- (待補充)
