---
aliases:
  - "POD 创建过程中，controller 和 scheduler 各起到了什么作用，两者的联系是什么？"
group: "K8s"
subGroup: "云原生"
scope: "面试题库"
tags: []
level: "Mid"
status: "未驗證"
date: 2026-03-18
---

# 問題

> POD 创建过程中，controller 和 scheduler 各起到了什么作用，两者的联系是什么？

# 出題意圖

(待補充)

# 相似題目

- [[20260318-k8s-内部都有哪些证书是一样的么]]
- [[20260318-kube-proxy-在-iso-7-层中的那一层]]
- [[20260318-说下-pod-跨主机通信的过程]]

# 答案

控制器：定义了 pod 的部署方式如多少副本，调度器：将未分配节点的 pod，通过调度算法计算，自动分配到对应的 pod.
scheduler 先检测到 pod 未分配节点的 pod，然后执行分配，controller 通过 watch apiservice 的对象变化，指挥在对应的 node 创建 pod.（用词可能不准确）。

# 衍生問題

- (待補充)
