---
aliases: ["ConcurrentHashMap 的實現原理 (JDK 7 vs JDK 8)"]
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

> ConcurrentHashMap 的實現原理 (JDK 7 vs JDK 8)

# 出題意圖

考察面試者對併發容器設計進化的理解。這不僅涉及數據結構（鏈表轉紅黑樹），還涉及併發控制策略從「重量級分段鎖」到「細粒度 CAS + synchronized」的演進。這能體現面試者對底層性能優化和 JVM 鎖優化機制的掌握。

# 答案

## 一、核心演進對比

| 特性 | JDK 1.7 | JDK 1.8 |
| :--- | :--- | :--- |
| **數據結構** | Segment 數組 + HashEntry 數組 + 鏈表 | Node 數組 + 鏈表 / 紅黑樹 |
| **並發控制** | **Segment 分段鎖**（繼承 ReentrantLock） | **CAS + synchronized** |
| **鎖粒度** | Segment 級別（默認並發度 16） | Node 級別（數組桶位），並發度隨數組長度擴展 |
| **查詢效率** | 鏈表遍歷 O(n) | 紅黑樹 O(log n) |
| **size 計算** | 兩次不加鎖嘗試，失敗則全表加鎖 | 類似 LongAdder，利用 CounterCell 累加 |

---

## 二、JDK 7：Segment 分段鎖

### 原理
將 Map 分為 N 個 Segment（默認 16），每個 Segment 擁有一把鎖。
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

### 為什麼選擇 synchronized 而非 ReentrantLock？
1.  **JVM 優化**：JVM 對 `synchronized` 有偏向鎖、輕量級鎖等優化，在特定場景下性能甚至優於 `ReentrantLock`。
2.  **節省空間**：不需要像 `ReentrantLock` 那樣為每個桶創建大量的 `Sync` 對象，節省內存。

---

## 四、關鍵特性：多線程協作擴容

在 JDK 8 中，當某個線程發現數組正在擴容（遇到 `ForwardingNode`），它會主動參與到擴容過程中，通過協助數據遷移（Transfer）來縮短擴容時間，這極大地提升了高併發下的吞吐量。

---

## 五、為什麼 get() 不需要加鎖？

1.  **volatile**：`Node` 節點的 `val` 和 `next` 都被聲明為 `volatile`，保證了多線程間的可見性。
2.  **不變性**：在查詢過程中，節點結構不會被破壞，即使在擴容時，讀操作也會通過 `ForwardingNode` 跳轉到新表繼續讀取。

# 思路

## 核心問題
如何平衡線程安全與併發性能，以及如何從「粗粒度」向「細粒度」鎖設計演進。

## 核心思路
1.  **為什麼需要**：簡述 HashMap 線程不安全與 Hashtable 性能差（全局鎖）。
2.  **JDK 7 方案**：**Segment 分段鎖**。
3.  **JDK 8 方案**：**Node 數組 + CAS + synchronized**。
4.  **鎖優化動機**：減少對象開銷、利用 JVM 對 synchronized 的優化、提升並發度。

## 完整思路
面試時，應先從 `Segment` 的數據結構談起，指出其並發度受限的缺點。隨後重點轉向 JDK 8 的 `Node` 數組設計，強調 `CAS` 與 `synchronized` 的配合使用。最後補充多線程協作擴容和 `size()` 計算的優化（CounterCell），展現深厚的底層功底。

# 相似題

- [[20251121-hashmap底层原理详解jdk7-vs-jdk8|HashMap 底層原理詳解：JDK 7 vs JDK 8]]
- [[20251124-concurrenthashmap的实现原理jdk7-vs-jdk8|ConcurrentHashMap 的實現原理：JDK 7 vs JDK 8]]
- [[20231213-map-的常用实现方式以及区别|Map 的常用實現方式以及區別]]
- [[20231213-java-集合有哪些有什么区别|Java 集合有哪些？有什麼區別？]]

# 衍生問題

- 為什麼 `ConcurrentHashMap` 不支持 Key 或 Value 為 `null`？（二義性問題）
- 在 JDK 8 中，當鏈表長度大於 8 時，一定會轉為紅黑樹嗎？（需數組長度 ≥ 64）
- `ConcurrentHashMap` 的 `size()` 是強一致性的嗎？（是最終一致性）
- 描述一下 JDK 8 的 `transfer` 過程是如何實現多線程協作的？
