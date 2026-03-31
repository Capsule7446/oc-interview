---
aliases:
  - "pod 中 penging 状态，代表了什么？"
group: "K8s"
subGroup: "云原生"
scope: "面试题库"
tags: []
level: "Mid"
status: "未驗證"
date: 2026-03-18
---

# 問題

> pod 中 penging 状态，代表了什么？

# 出題意圖

(待補充)

# 相似題目

- [[20260318-k8s-内部都有哪些证书是一样的么]]
- [[20260318-kube-proxy-在-iso-7-层中的那一层]]
- [[20260318-说下-pod-跨主机通信的过程]]

# 答案

scheduler 正在给 pod 指定 node 节点，如果长期如此可能节点资源不足，或者不满足 nodeselector 节点选择器和 affinity 亲和性导致。
超哥解释：
https://jimmysong.io/kubernetes-handbook/concepts/pod-lifecycle.html
挂起（Pending）：Pod 已被 Kubernetes 系统接受，但有一个或者多个容器镜像尚未创建。等待时间包括调度 Pod 的时间和通过网络下载镜像的时间，这可能需要花点时间。

# 衍生問題

- (待補充)
