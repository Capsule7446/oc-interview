---
aliases:
  - "什么是Kubernetes？它解决了什么问题？"
group: "Kubernetes"
subGroup: "容器编排"
scope: "理论考题"
tags: []
level: "Mid"
status: "未驗證"
date: 2025-11-30
---

# 問題

> 什么是Kubernetes？它解决了什么问题？

# 出題意圖

(待補充)

# 相似題目

- [[20251130-poddeploymentservice之间的关系是什么]]

# 思路

## 核心困難

(待補充)

## 核心思路

(待補充)

## 整體思路

(待補充)

# 答案

## 什么是Kubernetes

Kubernetes（K8s）是一个开源的**容器编排平台**，用于自动化部署、扩展和管理容器化应用程序。它最初由Google设计，现在由Cloud Native Computing Foundation（CNCF）维护。

**名称由来：**
- Kubernetes源于希腊语，意为"舵手"或"领航员"
- K8s是缩写（K + 8个字母 + s）

## Kubernetes解决的问题

### 1. 容器编排问题

**没有K8s的情况：**

```
手动管理容器
├── 服务器1: 运行10个容器
├── 服务器2: 运行15个容器
└── 服务器3: 运行8个容器

问题：
- 容器挂了怎么办？需要手动重启
- 如何分配容器到不同服务器？手动决策
- 如何扩容？手动启动更多容器
- 如何实现负载均衡？需要额外配置
```

**使用K8s后：**

```
声明期望状态
└── K8s自动：
    ├── 调度容器到合适的节点
    ├── 容器故障自动重启
    ├── 自动扩缩容
    ├── 自动负载均衡
    └── 滚动更新和回滚
```

### 2. 服务发现和负载均衡

**问题：**
- 容器IP地址动态变化，如何访问服务？
- 如何在多个容器实例之间分配流量？

**K8s解决方案：**
- Service：提供稳定的访问入口
- 自动负载均衡：流量分发到健康的Pod

### 3. 自动扩缩容

**问题：**
- 流量高峰时，如何快速扩容？
- 流量低谷时，如何缩容节省资源？

**K8s解决方案：**
- HPA（Horizontal Pod Autoscaler）：根据CPU/内存自动扩缩容
- VPA（Vertical Pod Autoscaler）：调整Pod资源配额
- Cluster Autoscaler：自动增减节点

### 4. 自我修复

**问题：**
- 容器崩溃了怎么办？
- 节点故障了怎么办？

**K8s解决方案：**
- 自动重启失败的容器
- 将Pod重新调度到健康节点
- 健康检查（Liveness/Readiness Probe）

### 5. 配置和密钥管理

**问题：**
- 如何管理应用配置？
- 如何安全存储密码、API密钥？

**K8s解决方案：**
- ConfigMap：管理配置
- Secret：管理敏感信息

### 6. 滚动更新和回滚

**问题：**
- 如何实现零停机部署？
- 新版本有问题如何快速回滚？

**K8s解决方案：**
- 滚动更新：逐步替换旧版本
- 一键回滚到之前的版本

## Kubernetes架构

### 核心组件

```
┌────────────────── Kubernetes集群 ──────────────────┐
│                                                    │
│  ┌─────────── 控制平面（Master节点） ────────────┐ │
│  │                                               │ │
│  │  ┌──────────────┐  ┌────────────────────┐   │ │
│  │  │ API Server   │  │ etcd（存储）       │   │ │
│  │  └──────┬───────┘  └────────────────────┘   │ │
│  │         │                                    │ │
│  │  ┌──────▼───────┐  ┌────────────────────┐   │ │
│  │  │ Scheduler    │  │ Controller Manager │   │ │
│  │  │（调度器）     │  │（控制器管理器）     │   │ │
│  │  └──────────────┘  └────────────────────┘   │ │
│  └───────────────────────────────────────────────┘ │
│                          │                         │
│                          ▼                         │
│  ┌─────────────── 工作节点（Node） ───────────────┐ │
│  │                                                │ │
│  │  ┌──────────────┐  ┌──────────────┐          │ │
│  │  │  Kubelet     │  │ Kube-proxy   │          │ │
│  │  └──────┬───────┘  └──────────────┘          │ │
│  │         │                                     │ │
│  │  ┌──────▼───────────────────────────────┐    │ │
│  │  │  Container Runtime（Docker/containerd）│   │ │
│  │  └──────┬───────────────────────────────┘    │ │
│  │         │                                     │ │
│  │  ┌──────▼──────┐  ┌─────────┐  ┌─────────┐  │ │
│  │  │    Pod      │  │  Pod    │  │  Pod    │  │ │
│  │  │ ┌────────┐  │  └─────────┘  └─────────┘  │ │
│  │  │ │Container│ │                             │ │
│  │  │ └────────┘  │                             │ │
│  │  └─────────────┘                             │ │
│  └────────────────────────────────────────────────┘ │
└────────────────────────────────────────────────────┘
```

### 控制平面组件

#### 1. API Server
- K8s的前端，所有组件都通过它通信
- 提供RESTful API
- 验证和配置API对象（Pod、Service等）

#### 2. etcd
- 分布式键值存储
- 存储集群的所有数据
- 高可用、一致性强

#### 3. Scheduler（调度器）
- 为新创建的Pod选择合适的Node
- 考虑资源需求、硬件/软件限制、亲和性等

#### 4. Controller Manager（控制器管理器）
- 运行各种控制器
- **Node Controller**：监控节点状态
- **Replication Controller**：维护Pod副本数
- **Endpoints Controller**：填充Endpoints对象
- **Service Account Controller**：为新命名空间创建默认账户

### 工作节点组件

#### 1. Kubelet
- 每个Node上运行的代理
- 确保容器在Pod中运行
- 向API Server报告节点和Pod状态

#### 2. Kube-proxy
- 维护网络规则
- 实现Service的负载均衡

#### 3. Container Runtime
- 运行容器的软件
- 支持Docker、containerd、CRI-O等

## Kubernetes核心概念

### 1. Pod

**定义：** K8s最小部署单元，可包含一个或多个容器

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: nginx-pod
spec:
  containers:
  - name: nginx
    image: nginx:1.21
    ports:
    - containerPort: 80
```

**特点：**
- 共享网络和存储
- 生命周期短暂
- 通常不直接创建，而是通过Deployment等控制器

### 2. Deployment

**定义：** 管理Pod的控制器，提供声明式更新

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: nginx-deployment
spec:
  replicas: 3  # 运行3个副本
  selector:
    matchLabels:
      app: nginx
  template:
    metadata:
      labels:
        app: nginx
    spec:
      containers:
      - name: nginx
        image: nginx:1.21
```

**功能：**
- 管理Pod副本数
- 滚动更新
- 回滚

### 3. Service

**定义：** 将一组Pod暴露为网络服务

```yaml
apiVersion: v1
kind: Service
metadata:
  name: nginx-service
spec:
  selector:
    app: nginx
  ports:
  - protocol: TCP
    port: 80
    targetPort: 80
  type: LoadBalancer
```

**类型：**
- **ClusterIP**：集群内部访问（默认）
- **NodePort**：通过节点IP+端口访问
- **LoadBalancer**：云厂商负载均衡器
- **ExternalName**：CNAME记录

### 4. ConfigMap 和 Secret

**ConfigMap（配置）：**
```yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: app-config
data:
  database_url: "mysql://db:3306"
  log_level: "info"
```

**Secret（密钥）：**
```yaml
apiVersion: v1
kind: Secret
metadata:
  name: db-secret
type: Opaque
data:
  password: cGFzc3dvcmQxMjM=  # base64编码
```

### 5. Namespace

**定义：** 资源隔离和组织

```yaml
apiVersion: v1
kind: Namespace
metadata:
  name: production
```

**用途：**
- 多租户环境
- 环境隔离（dev、test、prod）
- 资源配额管理

## Kubernetes工作流程

### 部署应用的完整流程

```
1. 用户提交Deployment
   kubectl apply -f deployment.yaml
        │
        ▼
2. API Server接收请求
   - 验证YAML格式
   - 验证权限
   - 存储到etcd
        │
        ▼
3. Deployment Controller检测到新Deployment
   - 创建ReplicaSet
   - ReplicaSet创建Pod
        │
        ▼
4. Scheduler调度Pod
   - 选择合适的Node
   - 更新Pod的nodeName字段
        │
        ▼
5. Kubelet检测到新Pod
   - 拉取镜像
   - 创建容器
   - 启动容器
        │
        ▼
6. Service暴露应用
   - Kube-proxy配置网络规则
   - 实现负载均衡
```

## Kubernetes优势

1. **自动化**：自动化部署、扩缩容、自愈
2. **可移植**：跨云平台、跨环境
3. **可扩展**：水平扩展、垂直扩展
4. **声明式配置**：描述期望状态，K8s自动实现
5. **生态丰富**：大量插件和工具

## 实际应用场景

1. **微服务架构**
   - 部署和管理数百个微服务
   - 服务发现和负载均衡

2. **CI/CD流水线**
   - 自动化测试和部署
   - 蓝绿部署、金丝雀发布

3. **大数据和机器学习**
   - 运行Spark、Hadoop等
   - GPU调度和管理

4. **混合云和多云**
   - 统一管理不同云平台的资源
   - 应用跨云迁移

## 扩展问题

**Q1: Kubernetes与Docker Swarm的区别？**
A:
- K8s：功能强大、生态丰富、学习曲线陡峭
- Docker Swarm：简单易用、功能较少、适合小规模

**Q2: 是否所有应用都需要K8s？**
A: 不是。
- 适合：微服务、大规模应用、多环境部署
- 不适合：单体应用、小规模应用、学习成本大于收益

## 实际应用

- Google：K8s的创造者，管理数十亿容器
- 阿里云：ACK（阿里云容器服务）
- 腾讯云：TKE（腾讯云容器服务）
- 京东、美团、字节跳动等都在使用K8s

# 衍生問題

- (待補充)
