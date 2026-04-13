---
aliases: ["ConcurrentHashMap 的实现原理 (JDK 7 vs JDK 8)"]
group: "Java"
subGroup: "Java 集合"
scope: "概念題"
tags: ["Java 集合", "ConcurrentHashMap", "并发编程", "CAS", "锁优化"]
level: "Mid"
complexity: "Complex"
status: "未驗證"
date: 2025-11-21
---

# 問題

> ConcurrentHashMap 的实现原理 (JDK 7 vs JDK 8)

# 出題意圖

考察面試者對併發容器設計進化的理解。這不僅涉及數據結構（鏈表轉紅黑樹），還涉及併發控制策略從「重量級分段鎖」到「細粒度 CAS + synchronized」的演進。這能體現面試者對底層性能優化和 JVM 鎖優化機制的掌握。

# 相似題目

- [[20251121-hashmap底层原理详解jdk7-vs-jdk8|HashMap 底层原理详解 (JDK 7 vs JDK 8)]]
- [[20251121-concurrenthashmap的实现原理jdk7-vs-jdk8|ConcurrentHashMap 的实现原理 (JDK 7 vs JDK 8)]]
- [[20241124-volatile关键字的作用和实现原理|volatile 关键字的作用和实现原理]]

# 思路

## 核心困難

JDK 8 的 `put` 流程非常複雜（涉及初始化、CAS 插入、幫助擴容、synchronized 鎖定桶位、樹化等），且 `size()` 的計算（CounterCell）與 JDK 7 完全不同，需要清晰地對比這兩代的異同。

## 核心思路

1.  **為什麼需要**：簡述 HashMap 線程不安全與 Hashtable 性能差（全局鎖）。
2.  **JDK 7 方案**：**Segment 分段鎖**。繼承 `ReentrantLock`，並發度固定。
3.  **JDK 8 方案**：**Node 數組 + CAS + synchronized**。鎖粒度降低到桶（Bucket）級別，引入紅黑樹優化長鏈表。
4.  **核心對比**：
    *   **數據結構**：Segment 數組 vs Node 數組。
    *   **鎖機制**：ReentrantLock vs synchronized。
    *   **並發度**：固定 Segment 數 (16) vs 隨數組擴容動態變化。
    *   **計數方式**：遍歷 Segment vs CounterCell (類似 LongAdder)。

## 完整思路

首先，指出 `ConcurrentHashMap` 的核心目標是提供線程安全的哈希表，同時保證極高的併發性能。

在 **JDK 7** 中，它採用了「分段鎖」的概念。整個 Map 被分為多個 `Segment`（默認 16 個），每個 `Segment` 都是一個獨立的哈希表並繼承了 `ReentrantLock`。寫操作只需要鎖定對應的 `Segment`，因此理論上支持 16 個線程並發寫入。缺點是鎖粒度還是較粗，且 `size()` 計算需要跨段。

在 **JDK 8** 中，設計發生了巨大變化。它取消了 `Segment`，直接在 `Node` 數組的頭節點上加鎖。併發控制改為 **CAS + synchronized**。當桶位為空時，使用 CAS 無鎖插入；當桶位不為空時，僅鎖定該桶的頭節點。此外，引入了與 HashMap 1.8 相同的紅黑樹結構，並支持多線程協作擴容（`transfer`）。

最後，解釋為什麼 JDK 8 回歸 `synchronized`。這是因為 JVM 對 `synchronized` 做了大量優化（偏向鎖、輕量級鎖等），且其在細粒度鎖場景下比 `ReentrantLock` 節省內存。

# 答案

## 一、核心演进对比

| 特性 | JDK 7 | JDK 8 |
| :--- | :--- | :--- |
| **数据结构** | Segment 数组 + HashEntry 数组 + 链表 | Node 数组 + 链表 / 红黑树 |
| **并发控制** | **Segment 分段锁**（繼承 ReentrantLock） | **CAS + synchronized** |
| **锁粒度** | Segment 級別（默認並發度 16） | Node 級別（數組桶位），並發度隨數組長度擴展 |
| **查询效率** | 鏈表遍歷 O(n) | 紅黑樹 O(log n) |
| **size 计算** | 兩次不加鎖嘗試，失敗則全表加鎖 | 類似 LongAdder，利用 CounterCell 累加 |

---

## 二、JDK 7：Segment 分段锁

### 原理
將 Map 分為 N 個 Segment，每個 Segment 擁有一把鎖。
-   **優點**：寫操作鎖分離，不同 Segment 間互不影響。
-   **缺點**：
    1.  並發度受限於 Segment 數量（初始化後不可變）。
    2.  內存開銷大（每個 Segment 都是一個對象）。
    3.  雙重哈希（先找 Segment，再找桶位）。

---

## 三、JDK 8：CAS + synchronized

### 原理
放棄分段鎖，直接鎖定數組中的頭節點（桶位）。
-   **CAS**：當數組索引處為空時，利用 `compareAndSwapObject` 直接插入，無需加鎖。
-   **synchronized**：當發生哈希衝突時，僅鎖定當前桶的頭節點，不影響其他桶的讀寫。

### 为什么选择 synchronized 而非 ReentrantLock？
1.  **性能優化**：JVM 對 `synchronized` 有偏向鎖、輕量級鎖等優化，性能不輸 `ReentrantLock`。
2.  **節省空間**：不需要像 `ReentrantLock` 那樣為每個桶創建大量的 `Sync` 對象。

---

## 四、关键特性：多线程协作扩容

在 JDK 8 中，當某個線程發現數組正在擴容（遇到 `ForwardingNode`），它會主動參與到擴容過程中，通過協助數據遷移（Transfer）來縮短擴容時間，這極大地提升了高併發下的吞吐量。

---

## 五、为什么 get() 不需要加鎖？

1.  **volatile**：`Node` 節點的 `val` 和 `next` 都被聲明為 `volatile`，保證了多線程間的可見性。
2.  **不變性**：在查詢過程中，節點結構不會被破壞，即使在擴容時，讀操作也會通過 `ForwardingNode` 跳轉到新表繼續讀取。

# 衍生問題

- 為什麼 `ConcurrentHashMap` 不支持 Key 或 Value 為 `null`？（二義性問題）
- 在 JDK 8 中，當鏈表長度大於 8 時，一定會轉為紅黑樹嗎？（需數組長度 ≥ 64）
- `ConcurrentHashMap` 的 `size()` 是強一致性的嗎？（是最終一致性）
- 描述一下 JDK 8 的 `transfer` 過程是如何實現多線程協作的？
- 相比於 `Collections.synchronizedMap()`，`ConcurrentHashMap` 的優勢在哪裡？
