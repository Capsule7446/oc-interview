---
aliases:
  - "Redis 集群有哪幾種？Redis 集群怎麼實現高可用？"
group: "Redis"
subGroup: "哨兵集群"
scope: "概念題"
tags: ["Redis集群", "高可用", "哨兵", "RedisCluster"]
level: "Mid"
status: "未驗證"
date: 2026-03-18
---

# 問題

> Redis 集群有哪幾種？Redis 集群怎麼實現高可用？

# 思路

## 核心困難
*   **架構演進**：需要區分主從、哨兵、集群三種架構的區別與適用場景。
*   **高可用機制**：理解故障檢測、主從切換、分片擴展等機制。

## 核心思路
1.  **三種架構**：主從模式、哨兵模式、Redis Cluster。
2.  **高可用實現**：
    -   主從：數據備份。
    -   哨兵：自動切換。
    -   Cluster：分片與去中心化切換。

# 答案

Redis 的集群方案主要經歷了以下三種架構的演進：

### 1. 主從模式 (Master-Slave)
-   **架構**：一個 Master 節點負責寫，多個 Slave 節點負責讀。
-   **高可用實現**：
    -   **數據冗餘**：Master 數據異步同步到 Slave，Slave 作為備份。
    -   **缺陷**：Master 宕機時，需要手動將 Slave 提升為 Master，無法自動恢復。

### 2. 哨兵模式 (Sentinel)
-   **架構**：在主從架構基礎上，引入獨立的 Sentinel 節點（通常是集群）。
-   **高可用實現**：
    -   **監控 (Monitoring)**：Sentinel 定時發送 PING 檢測 Master 和 Slave 是否在線。
    -   **故障轉移 (Failover)**：當 Master 宕機（客觀下線），Sentinel 集群會通過選舉選出一個 Leader，由 Leader 將一個 Slave 提升為新 Master，並通知其他 Slave 修改配置。
    -   **客戶端重定向**：客戶端連接 Sentinel 獲取當前 Master 地址。

### 3. Redis Cluster (官方推薦)
-   **架構**：去中心化架構，將數據分佈在多個 Master 節點上（哈希槽機制）。
-   **高可用實現**：
    -   **分片 (Sharding)**：將 16384 個槽位分佈在不同 Master，實現水平擴展。
    -   **內部探測與切換**：Master 節點之間通過 Gossip 協議互相監控。
    -   **自動切換**：如果某個 Master 宕機且其 Slave 在線，集群中的其他 Master 會投票授權該 Slave 提升為新 Master。
    -   **多從備份**：每個 Master 可以配置多個 Slave，提高容錯率。

### 總結
| 架構 | 高可用手段 | 自動恢復 | 水平擴展 | 適用場景 |
| :--- | :--- | :--- | :--- | :--- |
| **主從** | 數據備份 | ❌ | ❌ | 簡單測試 |
| **哨兵** | Sentinel 選舉切換 | ✅ | ❌ | 中小規模讀寫分離 |
| **Cluster** | 節點互監控與分片 | ✅ | ✅ | 大規模分布式存儲 |

# 衍生問題
- [[20260318-redis-哨兵原理|Redis 哨兵原理]]
- [[20260318-redis-怎么实现高可用|Redis 怎麼實現高可用？]]
- [[20231121-为啥-rediscluster-设计成-16384-个槽|為啥 RedisCluster 設計成 16384 個槽]]
- [[20260318-redis-复制延迟|Redis 複製延遲]]
