---
aliases: ["ArrayList vs LinkedList 原理與應用"]
group: "Java"
subGroup: "Java 集合"
scope: "概念題"
tags: ["ArrayList", "LinkedList", "Java Collections", "Data Structure"]
level: "Mid"
complexity: "Complex"
status: "未驗證"
date: 2025-11-21
---

# 問題

> ArrayList vs LinkedList 原理與應用

# 出題意圖

考查面試者對 Java 集合框架中最基礎兩種 List 實現的底層數據結構、性能特徵及其適用場景的掌握。面試者需要能夠從時間複雜度、內存分配、緩存命中率等多個維度深入分析。

# 答案

ArrayList 與 LinkedList 是 Java `List` 接口的兩種主要實現，其核心區別在於底層數據結構的選擇。

### 1. 核心對比表

| 特性 | ArrayList | LinkedList |
| :--- | :--- | :--- |
| **數據結構** | **動態數組** (Object[]) | **雙向鏈表** (Node) |
| **隨機訪問 (get/set)** | **O(1)** (極快) | **O(n)** (需遍歷) |
| **尾部插入/刪除** | **O(1)** (不考慮擴容) | **O(1)** |
| **中間插入/刪除** | **O(n)** (需搬移元素) | **O(1)** (定位需 O(n)) |
| **內存效率** | **高** (連續空間，開銷小) | **低** (Node 額外指針開銷) |
| **緩存友好性** | **極佳** (局部性原理) | **差** (節點分散) |

### 2. ArrayList 原理
- **底層結構**：基於動態數組。
- **擴容機制**：初始容量通常為 10。當空間不足時，會觸發 `grow` 方法，將容量擴展為原來的 **1.5 倍**（`oldCapacity + (oldCapacity >> 1)`），並進行數組複製。
- **優點**：支持隨機訪問；順序存儲，對 CPU 緩存友好。

### 3. LinkedList 原理
- **底層結構**：基於雙向鏈表。
- **內存分配**：每個節點（Node）都封裝了數據、`prev` 指針和 `next` 指針。
- **優點**：插入和刪除時不需要搬移數據，只需修改指針。

### 4. 適用場景建議
- **ArrayList**：適用於絕大多數場景，尤其是**查詢頻繁**、**尾部增刪**的場景。它是默認首選。
- **LinkedList**：僅在需要頻繁進行**首部插入/刪除**，或者作爲**隊列/棧**使用時考慮。但在現代硬體下，`ArrayDeque` 通常是更好的棧/隊列選擇。

# 思路

## 核心問題
如何權衡「內存布局」與「操作效率」。數組提供了極致的訪問速度但缺乏動態調整的靈活性；鏈表雖然動態性強，但隨機訪問代價極高且內存碎片多。

## 核心思路
1.  **結構決定性能**：數組是連續空間，鏈表是離散空間.
2.  **性能決定場景**：根據增刪查改的頻率選擇容器.
3.  **現代硬件影響**：強調 CPU 緩存行對數組操作的加持，這使得 ArrayList 在許多場景下優於 LinkedList，即便理論複雜度相同。

## 完整思路
面試時應從數據結構出發。先定義 ArrayList 是數組，LinkedList 是鏈表。隨後展開對比：查詢（O(1) vs O(n)）、擴容開銷、搬移開銷。特別要指出一個誤區：很多人認爲 LinkedList 插入快，但實際上在中間插入時，LinkedList 需要先 O(n) 找到位置，而 ArrayList 雖然要搬移，但受惠於數組連續內存的 `System.arraycopy` 優化，往往更快。

# 相似題

- [[20251121-hashmap底层原理详解jdk7-vs-jdk8|HashMap 底層原理詳解：JDK 7 vs JDK 8]]
- [[20231213-list-和-set-的区别是什么|List 和 Set 的區別是什麼？]]
- [[20231213-list-set-queue-map-四者的区别|List、Set、Queue、Map 四者的區別]]
- [[20231213-java-集合有哪些有什么区别|Java 集合有哪些？有什麼區別？]]

# 衍生問題

- ArrayList 的擴容為什麼是 1.5 倍而不是 2 倍？
- 為什麼 LinkedList 不支持 RandomAccess 接口？
- 如果要保證線程安全，你會選用哪種 List？（CopyOnWriteArrayList 或 Collections.synchronizedList）
- 在遍歷 List 時，如果進行 remove 操作會發生什麼？（Fail-fast 機制）
