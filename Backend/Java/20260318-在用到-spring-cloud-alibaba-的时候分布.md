---
aliases:
  - "Spring Cloud Alibaba 分佈式事務 Seata 處理過程"
group: "Java"
subGroup: "並發編程"
scope: "概念題"
tags: ["Spring Cloud Alibaba", "Seata", "分佈式事務", "AT模式"]
level: "Mid"
status: "未驗證"
date: 2026-03-18
---

# 問題

> 在用到 Spring Cloud Alibaba 的時候，分佈式事務是用的什麼？講一下事務處理的過程。

# 出題意圖

考察對微服務架構下數據一致性解決方案的掌握。重點在於對 Spring Cloud Alibaba 生態中 **Seata** 組件的理解，特別是其核心組件（TC, TM, RM）以及最常用的 AT 模式的運作流程。

# 答案

在 Spring Cloud Alibaba 生態中，解決分佈式事務的事實標準是 **Seata (Simple Extensible Autonomous Transaction Architecture)**。

### 1. 核心組件
- **TC (Transaction Coordinator) - 事務協調器**：維護全局事務的狀態，驅動全局事務提交或回滾（獨立部署的服務端）。
- **TM (Transaction Manager) - 事務管理器**：定義全局事務的範圍，負責開啟、提交或回滾全局事務（通常在微服務的業務入口端）。
- **RM (Resource Manager) - 資源管理器**：管理分支事務處理的資源，向 TC 註冊分支事務並報告其狀態（通常在每個微服務的數據訪問層）。

### 2. AT 模式（自動補償模式）的處理過程
Seata 最常用的 AT 模式分為兩個階段：

**第一階段 (Execution Phase)：**
1. **解析 SQL**：Seata 解析業務 SQL，找到受影響的數據。
2. **查詢前鏡像 (Before Image)**：在更新前，記錄數據的快照。
3. **執行 SQL**：執行業務更新操作。
4. **查詢後鏡像 (After Image)**：在更新後，記錄數據的快照。
5. **插入回滾日誌 (undo_log)**：將前後鏡像存入數據庫的 `undo_log` 表中。
6. **註冊分支事務**：向 TC 註冊分支事務，並申請全局鎖。
7. **本地提交**：業務數據和 `undo_log` 在同一個本地事務中提交。

**第二階段 (Finish Phase)：**
- **如果全局事務成功**：TC 通知 RM 異步刪除對應的 `undo_log` 記錄，清理資源（提交效率極高）。
- **如果全局事務失敗**：
    1. RM 收到 TC 的回滾請求。
    2. 通過 `XID` 和 `BranchID` 找到 `undo_log` 記錄。
    3. 校驗數據一致性（對比當前數據與 After Image）。
    4. **反向補償**：利用 Before Image 还原數據。
    5. 本地提交，完成回滾。

# 思路

## 核心問題

微服務架構中，單機事務無法跨越數據庫。如何在不入侵業務代碼的情況下，保證多個微服務之間的操作要麼全部成功，要麼全部失敗？

## 核心思路

- **無侵入性**：Seata AT 模式透過代理數據源，自動生成補償邏輯。
- **最終一致性**：利用本地事務與日誌回滾機制，在保證性能的同時實現分佈式一致性。

## 完整思路

1. **攔截與代理**：Seata 通過 `DataSourceProxy` 攔截所有 SQL 執行。
2. **日誌管理**：核心在於 `undo_log` 的維護，它是回滾的唯一依據。
3. **鎖機制**：為了防止併發衝突，Seata 在 TC 端維護全局鎖，確保事務隔離。

# 衍生問題

1. [[20251130-分布式事务有哪些解决方案各有什么优缺点|分布式事务有哪些解决方案？各有什么优缺点？]]
2. **模式對比**：TCC 模式與 AT 模式的區別是什麼？（TCC 需手動編寫 Try/Confirm/Cancel，適合非關係型數據庫或對隔離性要求極高的場景）。
3. **空回滾與懸掛**：Seata 如何處理事務的空回滾和冪等性問題？
4. **性能瓶頸**：在高併發場景下，Seata 的全局鎖可能會成為瓶頸，該如何優化？
