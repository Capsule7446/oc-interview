---
aliases:
  - "K8S 集群节点出现 NotReady 应该如何排查？"
group: "K8s"
subGroup: "云原生"
scope: "面试题库"
tags: []
level: "Mid"
status: "未驗證"
date: 2026-03-18
---

# 問題

> K8S 集群节点出现 NotReady 应该如何排查？

# 出題意圖

(待補充)

# 相似題目

- [[20260318-k8s-内部都有哪些证书是一样的么]]
- [[20260318-kube-proxy-在-iso-7-层中的那一层]]
- [[20260318-说下-pod-跨主机通信的过程]]

# 答案

kubectle describe node xxx 查看异常原因，可能是 node 节点的 kubelet 进程或者 kube proxy 进程等基础组件异常导致，也有可能是主机的资源不足导致（网络，磁盘，内存，cpu）

# 衍生問題

- (待補充)
