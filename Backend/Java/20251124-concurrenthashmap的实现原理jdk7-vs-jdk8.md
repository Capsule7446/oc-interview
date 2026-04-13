---
aliases: ["ConcurrentHashMap 的實現原理：JDK 7 vs JDK 8"]
group: "Java"
subGroup: "Java 集合"
scope: "概念題"
tags: ["ConcurrentHashMap", "Java Concurrency", "Locking", "CAS", "JDK 7", "JDK 8"]
level: "Senior"
complexity: "Complex"
status: "未驗證"
date: 2025-11-24
---

# 問題

> ConcurrentHashMap 的實現原理：JDK 7 vs JDK 8

# 出題意圖

考查面試者對 Java 並發容器底層實現及其演進的理解。重點在於理解如何通過「減小鎖粒度」來提升並發性能，以及 JDK 8 捨棄分段鎖改用 CAS + synchronized 的深層原因。這體現了對 JVM 鎖優化、JMM 可見性以及高性能數據結構設計的綜合掌握。

# 答案

ConcurrentHashMap 是線程安全的哈希表，其實現機制隨 JDK 版本演進發生了本質變化。

### 1. JDK 7 的實現：分段鎖 (Segmented Lock)
- **核心架構**：底層是由 `Segment` 數組組成，每個 `Segment` 繼承自 `ReentrantLock`。一個 `Segment` 下面管理著一個 `HashEntry` 數組。
- **並發原理**：將數據分為多段，每一段配一把鎖（分段鎖）。當線程訪問其中一段數據時，其他段的數據仍能被並發訪問。
- **限制**：並發度（Concurrency Level）在初始化後固定，無法動態調整。如果大量數據落入同一個 Segment，性能會退化。

### 2. JDK 8 的實現：CAS + synchronized (Node Lock)
- **核心架構**：捨棄了 `Segment`，回歸了類似 HashMap 的「數組 + 鏈表 + 紅黑樹」結構。
- **並發原理**：
    - **CAS (Compare-And-Swap)**：當桶 (bucket) 為空時，使用 `Unsafe` 類的 CAS 操作嘗試插入第一個節點，實現無鎖化。
    - **synchronized**：如果桶不為空（發生衝突），則鎖住該桶的**頭節點 (Node)**。
- **優勢**：鎖粒度細化到了單個桶（Node），理論上的並發度等於數組長度。

### 3. 為什麼 JDK 8 捨棄分段鎖改用 synchronized？
1.  **鎖粒度更細**：分段鎖管理多個桶，而 JDK 8 管理單個桶，減少了鎖競爭。
2.  **空間開銷**：`Segment` 作為對象佔用較多內存；而 JDK 8 直接在 Node 上加鎖，節省了大量空間。
3.  **效能優化**：JVM 對 `synchronized` 進行了大量優化（如自旋鎖、鎖消除、鎖粗化、偏向鎖等），在競爭激烈的場景下，`synchronized` 的性能已不輸 `ReentrantLock`。
4.  **擴容優化**：JDK 8 實現了多線程協作擴容（Help Transfer），這在分段鎖架構下難以優雅實現。

### 4. get() 方法為什麼能實現無鎖？
- **volatile 指針**：`Node` 中的 `value` 和 `next` 引用都聲明為 `volatile`，保證了多線程間的可見性。
- **數據一致性**：`get` 過程中不需要加鎖即可獲取最新數據。即使正在擴容，也能通過 `ForwardingNode` 跳轉到新表讀取。

# 思路

## 核心問題
如何在多線程環境下保證線程安全的同時，將競爭開銷降至最低。

## 核心思路
1.  **鎖粒度演進**：從「全局鎖 (Hashtable)」到「段鎖 (JDK 7)」再到「桶鎖 (JDK 8)」。
2.  **無鎖化優化**：利用 CAS 處理空桶插入，利用 volatile 處理讀操作。
3.  **數據結構升級**：引入紅黑樹解決長鏈表下的性能瓶頸。

## 完整思路
回答時應先界定兩代產品的物理結構差異。JDK 7 是「Map 中套 Map」，JDK 8 是「大數組」。重點講解 JDK 8 的 `put` 流程：計算 Hash -> 判斷空桶 (CAS) -> 判斷是否在擴容 (Help) -> 加鎖寫入 (synchronized) -> 樹化判斷。最後強調 `synchronized` 的回歸是基於 JVM 性能優化的考量。

# 相似題

- [[20251121-hashmap底层原理详解jdk7-vs-jdk8|HashMap 底層原理詳解：JDK 7 vs JDK 8]]
- [[20251121-concurrenthashmap的实现原理jdk7-vs-jdk8|ConcurrentHashMap 的實現原理 (JDK 7 vs JDK 8)]]
- [[20231213-map-的常用实现方式以及区别|Map 的常用實現方式以及區別]]
- [[20231213-java-集合有哪些有什么区别|Java 集合有哪些？有什麼區別？]]

# 衍生問題

- ConcurrentHashMap 的並發擴容（Transfer）具體是如何實現協作的？
- 為什麼不直接用 `synchronized` 包裹整個 `put` 方法？
- 在 JDK 8 中，什麼情況下會觸發樹化？
- 如何統計 ConcurrentHashMap 的實時大小？
