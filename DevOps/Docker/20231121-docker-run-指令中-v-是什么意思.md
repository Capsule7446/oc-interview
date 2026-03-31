---
aliases:
  - "docker run 指令中 -v 是什么意思？"
group: "Docker"
subGroup: ""
scope: "理论考题"
tags: []
level: "Junior"
status: "未驗證"
date: 2023-11-21
---

# 問題

> `Docker run -v` 是什么意思？

# 出題意圖

(待補充)

# 相似題目

- [[20260318-docker-映像image是什么]]
- [[20231121-docker-中心hub什么概念]]
- [[20260318-什么类型的应用无状态性或有状态性更适合-docker-容]]

# 答案

`docker run -v [主机目录]:[容器目录]:[可选的访问模式] image`

`docker run -v` 是 Docker 命令行中用来在运行容器时挂载卷（Volume）的参数。
`-v` 或 `--volume` 参数允许将主机上的文件或目录挂载到容器中。

# 衍生問題

- (待補充)
