---
aliases:
  - "3.Deployment 和 SatefulSet 的根本区别在哪里"
group: "K8s"
subGroup: "云原生"
scope: "面试题库"
tags: []
level: "Mid"
status: "未驗證"
date: 2026-03-18
---

# 問題

> 3.Deployment 和 SatefulSet 的根本区别在哪里

# 出題意圖

(待補充)

# 相似題目

- [[20260318-k8s-内部都有哪些证书是一样的么]]
- [[20260318-kube-proxy-在-iso-7-层中的那一层]]
- [[20260318-说下-pod-跨主机通信的过程]]

# 答案

有状态和无状态的区别
无状态：
deployment 认为所有的 pod 都是一样的，可以随意扩容和缩容
不用考虑顺序的要求，不用考虑在哪个 node 节点上运行
有状态：
实例之间有差别，每个实例都有自己的独特性，元数据不同，例如 etcd, zookeeper
可以实现有序，优雅的部署和扩展、删除和终止 (例如：mysql 主从关系，先启动主，再启动从)

# 衍生問題

- (待補充)
