---
aliases:
  - "Read Preference 的种类和使用场景"
group: "MongoDB"
subGroup: "高可用"
scope: "理论考题"
tags: []
level: "Senior"
status: "未驗證"
date: 2025-11-23
---

# 問題

> Read Preference 的种类和使用场景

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
// Read Preference 模式
// 1. primary（默认）- 只从主节点读取
// 2. primaryPreferred - 优先主节点，不可用时读从节点
// 3. secondary - 只从从节点读取
// 4. secondaryPreferred - 优先从节点
// 5. nearest - 选择网络延迟最低的节点

// 使用示例
db.collection.find().readPref("secondary")

// 驱动程序设置
const client = new MongoClient(uri, {
  readPreference: 'secondaryPreferred'
})

// 带标签的 Read Preference
db.collection.find().readPref(
  "secondary",
  [{ dc: "east" }, { dc: "west" }, {}]  // 优先级从高到低
)
```

**使用场景：**
- **primary**: 强一致性要求
- **secondary**: 分析查询、报表、读取延迟不敏感的场景
- **nearest**: 地理分布式部署，最低延迟需求

# 衍生問題

- (待補充)
