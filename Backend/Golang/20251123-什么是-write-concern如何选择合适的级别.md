---
aliases:
  - "什么是 Write Concern？如何选择合适的级别？"
group: "MongoDB"
subGroup: "性能优化"
scope: "理论考题"
tags: []
level: "Senior"
status: "未驗證"
date: 2025-11-23
---

# 問題

> 什么是 Write Concern？如何选择合适的级别？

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

Write Concern 决定 MongoDB 在确认写入成功前需要等待的确认级别。

```javascript
// Write Concern 级别
{
  w: <value>,      // 需要确认的节点数
  j: <boolean>,    // 是否等待 journal
  wtimeout: <ms>   // 超时时间
}

// 常见配置
// 1. 最低延迟（可能丢数据）
{ w: 0 }

// 2. 默认（主节点确认）
{ w: 1 }

// 3. 主节点 + journal（单节点安全）
{ w: 1, j: true }

// 4. 多数节点确认（推荐生产环境）
{ w: "majority" }

// 5. 所有节点确认
{ w: <副本集节点数> }
```

**选择建议：**
- 日志数据、临时数据：w: 1
- 重要业务数据：w: "majority"
- 金融交易等关键数据：w: "majority", j: true

# 衍生問題

- (待補充)
