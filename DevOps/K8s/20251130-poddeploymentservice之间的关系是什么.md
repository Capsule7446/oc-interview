---
aliases:
  - "Pod、Deployment、Service之间的关系是什么？"
group: "Kubernetes"
subGroup: "核心概念"
scope: "理论考题"
tags: []
level: "Mid"
status: "未驗證"
date: 2025-11-30
---

# 問題

> Pod、Deployment、Service之间的关系是什么？

# 出題意圖

(待補充)

# 相似題目

- [[20251130-什么是kubernetes它解决了什么问题]]

# 思路

## 核心困難

(待補充)

## 核心思路

(待補充)

## 整體思路

(待補充)

# 答案

Pod、Deployment、Service是Kubernetes中最核心的三个概念，它们各司其职，协同工作。

## 三者关系图

```
┌─────────────────────────────────────────────────┐
│               Service（服务发现）                │
│          提供稳定的访问入口和负载均衡            │
│               nginx-service:80                  │
└────────────────────┬────────────────────────────┘
                     │ 选择器: app=nginx
                     │ 负载均衡
         ┌───────────┼───────────┐
         │           │           │
         ▼           ▼           ▼
    ┌────────┐  ┌────────┐  ┌────────┐
    │  Pod   │  │  Pod   │  │  Pod   │
    │ nginx  │  │ nginx  │  │ nginx  │
    │IP:动态 │  │IP:动态 │  │IP:动态 │
    └────────┘  └────────┘  └────────┘
         ▲           ▲           ▲
         │           │           │
         └───────────┼───────────┘
                     │ 管理（创建、更新、删除）
    ┌────────────────┴────────────────┐
    │        Deployment（部署控制器） │
    │        声明期望状态: 3个副本     │
    │        滚动更新、回滚            │
    └─────────────────────────────────┘
```

## Pod - 最小部署单元

### 定义

Pod是Kubernetes中**最小的部署单元**，可以包含一个或多个紧密相关的容器。

### 特点

1. **共享网络**
   - Pod内所有容器共享同一个IP地址
   - 容器之间可以通过localhost通信
   - 共享端口空间

2. **共享存储**
   - 可以挂载相同的Volume
   - 实现数据共享

3. **生命周期短暂**
   - Pod是临时的、可替换的
   - IP地址动态变化
   - 一般不直接创建Pod

### 示例

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: nginx-pod
  labels:
    app: nginx
    tier: frontend
spec:
  containers:
  - name: nginx
    image: nginx:1.21
    ports:
    - containerPort: 80
  - name: log-collector  # 同一Pod中的第二个容器
    image: fluent/fluentd
```

### Pod的状态

- **Pending**：等待调度
- **Running**：运行中
- **Succeeded**：成功完成
- **Failed**：失败
- **Unknown**：状态未知

## Deployment - 部署控制器

### 定义

Deployment是**管理Pod的控制器**，用于声明式地管理Pod的创建、更新和删除。

### 主要功能

#### 1. 副本管理

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: nginx-deployment
spec:
  replicas: 3  # 始终保持3个Pod运行
  selector:
    matchLabels:
      app: nginx
  template:  # Pod模板
    metadata:
      labels:
        app: nginx
    spec:
      containers:
      - name: nginx
        image: nginx:1.21
        ports:
        - containerPort: 80
```

**工作原理：**
```
期望状态: 3个Pod
当前状态: 2个Pod（1个Pod崩溃）
         ↓
Deployment Controller检测到差异
         ↓
自动创建1个新Pod
         ↓
当前状态: 3个Pod ✓
```

#### 2. 滚动更新

```bash

# 衍生問題

- (待補充)
