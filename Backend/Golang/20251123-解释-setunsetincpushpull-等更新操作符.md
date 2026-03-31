---
aliases:
  - "解释 $set、$unset、$inc、$push、$pull 等更新操作符"
group: "MongoDB"
subGroup: "基础知识"
scope: "理论考题"
tags: []
level: "Mid"
status: "未驗證"
date: 2025-11-23
---

# 問題

> 解释 $set、$unset、$inc、$push、$pull 等更新操作符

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
// $set - 设置字段值
db.users.updateOne(
  { _id: 1 },
  { $set: { name: "新名字", "address.city": "北京" } }
)

// $unset - 删除字段
db.users.updateOne(
  { _id: 1 },
  { $unset: { tempField: "" } }
)

// $inc - 数值增加
db.users.updateOne(
  { _id: 1 },
  { $inc: { age: 1, score: -5 } }  // age+1, score-5
)

// $push - 向数组添加元素
db.users.updateOne(
  { _id: 1 },
  { $push: { tags: "newTag" } }
)

// $push + $each - 添加多个元素
db.users.updateOne(
  { _id: 1 },
  { $push: { tags: { $each: ["tag1", "tag2"] } } }
)

// $addToSet - 添加元素（去重）
db.users.updateOne(
  { _id: 1 },
  { $addToSet: { tags: "uniqueTag" } }
)

// $pull - 从数组删除匹配元素
db.users.updateOne(
  { _id: 1 },
  { $pull: { tags: "oldTag" } }
)

// $pop - 删除数组首/尾元素
db.users.updateOne(
  { _id: 1 },
  { $pop: { tags: 1 } }   // 1删除最后一个，-1删除第一个
)
```

# 衍生問題

- (待補充)
