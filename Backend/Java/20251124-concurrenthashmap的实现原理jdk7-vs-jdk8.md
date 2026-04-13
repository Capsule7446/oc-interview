---
aliases: ["ConcurrentHashMap 的實現原理：JDK 7 vs JDK 8"]
group: "Java"
subGroup: "並發編程"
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

考查面試者對 Java 並發容器底層實現及其演進的理解。重點在於理解如何通過「減小鎖粒度」來提升並發性能，以及 JDK 8 捨棄分段鎖改用 CAS + synchronized 的原因。

# 答案

ConcurrentHashMap 是線程安全的哈希表。它從 JDK 7 到 8 經歷了架構上的重大升級。

### 1. JDK 7 的實現：分段鎖 (Segmented Lock)
- **核心架構**：底層是由 `Segment` 數組組成，每個 `Segment` 繼承自 `ReentrantLock`。一個 `Segment` 下面管理著一個 `HashEntry` 數組。
- **並發原理**：將數據分為多段，每一段配一把鎖。當線程訪問其中一段數據時，其他段的數據仍能被並發訪問。
- **並發度**：由 `concurrencyLevel` 決定（預設 16）。一旦初始化，並發度無法動態調整。

### 2. JDK 8 的實現：CAS + synchronized (Node Lock)
- **核心架構**：捨棄了 `Segment`，回歸了類似 HashMap 的「數組 + 鏈表 + 紅黑樹」結構。
- **並發原理**：
    - **CAS (Compare-And-Swap)**：當桶 (bucket) 為空時，使用 CAS 嘗試插入第一個節點。
    - **synchronized**：如果桶不為空，則鎖住當前桶的**頭節點 (Node)**。
- **鎖粒度**：從「段 (Segment)」細化到了「桶 (Node)」，並發性能大幅提升。
- **數據結構提升**：同樣引入了紅黑樹。

### 3. 為什麼 JDK 8 捨棄分段鎖？
1.  **鎖粒度更細**：分段鎖管理的是多個桶，而 JDK 8 管理的是單個桶。
2.  **空間開銷**：`Segment` 對象本身佔用內存較多。
3.  **效能優化**：JVM 對 `synchronized` 進行了大量優化（鎖升級、鎖粗化等），在競爭激烈的場景下，`synchronized` 的性能已與 `ReentrantLock` 相當甚至更優。

### 4. get() 方法為什麼不需要加鎖？
ConcurrentHashMap 的 `Node` 中的 `value` 和 `next` 指針都使用了 `volatile` 關鍵字修飾，保證了數據的**可見性**。因此 `get()` 操作不需要加鎖即可讀取到最新的值。

# 思路

## 核心問題
如何在保證線程安全的前提下，儘可能地提高多線程環境下的吞吐量。

## 核心思路
1.  **減小鎖粒度**：儘量減少線程爭搶同一把鎖的機會。
2.  **無鎖化編程**：優先使用 CAS 操作，減少上下文切換。
3.  **可見性保證**：利用 `volatile` 實現讀操作的無鎖化。

## 完整思路
面試應對比兩者的物理結構。JDK 7 像是一組獨立的小 HashMap。JDK 8 則是單個大數組。要強調 JDK 8 在並發擴容 (Transfer) 上的巧妙設計，允許多個線程協同擴容，這也是性能提升的關鍵。

# 相似題

- [[20251121-hashmap底层原理详解jdk7-vs-jdk8|HashMap 底层原理详解：JDK 7 vs JDK 8]]
- [[20251121-cas原理及aba问题详解|CAS 原理及 ABA 问题详解]]

# 衍生問題

- ConcurrentHashMap 的並發擴容是怎麼做的？（提示：協助擴容 HelpTransfer）
- 為什麼 ConcurrentHashMap 不允許 Key 或 Value 為 null？
- `size()` 方法是如何實現的？（提示：CounterCell 累加）
