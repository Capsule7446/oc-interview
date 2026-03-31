---
aliases:
  - "什么是系统吞吐量？什么是 QPS , TPS , IOPS?"
group: "Backend/Java"
subGroup: ""
scope: "理论考题"
tags: []
level: "Junior"
status: "未驗證"
date: 2023-12-01
---

# 問題

> 什么是系统吞吐量？什么是 QPS , TPS , IOPS?

# 出題意圖

(待補充)

# 相似題目

- [[20231212-什么是互斥锁同步锁]]

# 答案

首先系统吞吐量其实就是系统的承压能力，这个对于高并发的情景下非常重要。

系统吞吐量的几个重要参数即为
- QPS(Queries Per Second):每秒查询的处理量
- TPS(Transactions Per Second):每秒事务处理量
    - 评价系统性能均以每秒钟完成的技术交易的数量来衡量。系统整体处理能力取决于处理能力最低模块的 TPS 值。
- 并发量 (系统在同时间能够并行处理的请求量)
- 响应时间 (单次响应时间的平均值)
- IOPS(每秒磁盘进行的 I/O 操作次数)

## 计算公式

QPS = (com_commit+com_rollback)/time
TPS = (com_commit)/time

# 衍生問題

- (待補充)
