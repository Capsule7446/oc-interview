---
aliases:
  - "kube-proxy 在 ISO 7 层中的那一层"
group: "K8s"
subGroup: "云原生"
scope: "面试题库"
tags: []
level: "Mid"
status: "未驗證"
date: 2026-03-18
---

# 問題

> kube-proxy 在 ISO 7 层中的那一层

# 出題意圖

(待補充)

# 相似題目

- [[20260318-k8s-内部都有哪些证书是一样的么]]
- [[20260318-说下-pod-跨主机通信的过程]]
- [[20260318-k8s-集群节点出现-notready-应该如何排查]]

# 答案

传输层
StatefulSet 的滚动升级的过程是什么样的，现在我们希望只升级 StatefulSet 中的任意个节点进行测试，可以怎么做？
有序部署，有序扩展，即 Pod 是有顺序的，在部署或者扩展的时候要依据定义的顺序依次依次进行（即从 0 到 N-1，在下一个 Pod 运行之前所有之前的 Pod 必须都是 Running 和 Ready 状态），基于 init containers 来实现。
我们的做法是更新主机或者仓库的镜像，但是不更新标签，手工重启 pod.

# 衍生問題

- (待補充)
