---
aliases: ["HashSet、LinkedHashSet、TreeSet 詳解"]
group: "Java"
subGroup: "Java 集合"
scope: "概念題"
tags: ["Java 集合", "Set", "HashSet", "LinkedHashSet", "TreeSet"]
level: "Mid"
complexity: "Complex"
status: "未驗證"
date: 2025-11-21
---

# 問題

> HashSet、LinkedHashSet、TreeSet 詳解

# 出題意圖

考察面試者對 Java Set 接口實現類的理解，包括底層數據結構、性能差異、排序特性及適用場景。這反映了開發者能否根據業務需求選擇最合適的集合類型。

# 答案

## 一、 Set 接口概述

### Set 的特點

- **不允許重複元素**：每個元素只能出現一次。
- **最多一個 null**：HashSet 和 LinkedHashSet 允許一個 null，TreeSet 不允許（需要比較）。
- **無索引**：不能通過索引訪問元素。

### Set 繼承體系

```text
        Set (接口)
         │
    ┌────┼────────────────┐
    │    │                │
 HashSet LinkedHashSet  SortedSet
    │                     │
    │                  NavigableSet
    │                     │
    └──────────────── TreeSet
```

## 二、 HashSet 詳解

### 底層原理

**HashSet 基於 HashMap 實現**，元素作為 HashMap 的 key 存儲，而 value 則是一個統一的虛擬對象（PRESENT）。

```java
public class HashSet<E> extends AbstractSet<E> {
    private transient HashMap<E,Object> map;
    private static final Object PRESENT = new Object();

    public HashSet() {
        map = new HashMap<>();
    }

    public boolean add(E e) {
        return map.put(e, PRESENT) == null;
    }
}
```

### 判斷重複的過程

HashSet 通過 `hashCode()` 和 `equals()` 方法保證元素唯一性：
1.  計算元素的 `hashCode()`。
2.  根據哈希值確定在數組中的存儲位置。
3.  如果該位置已有元素，則調用 `equals()` 進行比較。
4.  如果 `equals()` 返回 true，則視為重複元素，放棄插入；否則以鏈表或紅黑樹形式存儲（哈希衝突）。

## 三、 LinkedHashSet 詳解

### 底層原理

**LinkedHashSet 基於 LinkedHashMap 實現**。它在 HashSet 的基礎上，增加了一條雙向鏈表來維護元素的**插入順序**。

```java
// LinkedHashSet 構造方法實際上調用了 HashSet 的一個特殊構造方法
HashSet(int initialCapacity, float loadFactor, boolean dummy) {
    map = new LinkedHashMap<>(initialCapacity, loadFactor);
}
```

### 特點

- **有序性**：遍歷順序與插入順序一致。
- **性能**：性能略低於 HashSet，因為需要額外維護雙向鏈表。

## 四、 TreeSet 詳解

### 底層原理

**TreeSet 基於 TreeMap 實現**，底層數據結構是**紅黑樹**。

### 特點

- **排序性**：元素會自動進行排序（自然排序或自定義排序）。
- **不允許 null**：因為需要調用 `compareTo()` 或 `compare()` 方法進行比較，傳入 null 會拋出 `NullPointerException`。

### 排序方式

1.  **自然排序 (Comparable)**：元素類實現 `Comparable` 接口並重寫 `compareTo()`。
2.  **定制排序 (Comparator)**：創建 TreeSet 時傳入 `Comparator` 比較器。

## 五、 三者對比

| 特性 | HashSet | LinkedHashSet | TreeSet |
| :--- | :--- | :--- | :--- |
| **底層結構** | HashMap (數組+鏈表+紅黑樹) | LinkedHashMap (加上雙向鏈表) | TreeMap (紅黑樹) |
| **排序** | 無序 | 插入順序 | 排序順序 (自然或定制) |
| **null 值** | 允許 1 個 | 允許 1 個 | 不允許 |
| **查找複雜度** | O(1) | O(1) | O(log n) |
| **適用場景** | 通用去重，性能最優 | 需要保持插入順序的去重 | 需要元素自動排序 |

# 思路

## 核心問題

理解三種 Set 的底層實現（HashMap, LinkedHashMap, TreeMap）及其帶來的性能與順序特性差異；特別是 TreeSet 的排序機制與自定義比較。

## 核心思路

對比分析三者的底層原理、時間複雜度、順序保證（無序 vs 插入順序 vs 排序順序）及 null 值處理。

## 完整思路

首先概述 Set 接口特點。接著逐一深入：HashSet 基於 HashMap，強調 O(1) 性能與無序性；LinkedHashSet 基於 LinkedHashMap，強調維護插入順序；TreeSet 基於 TreeMap，強調紅黑樹實現與元素排序。最後通過表格對比三者，並給出實際應用建議。

# 相似題

- [[20231213-java-集合有哪些有什么区别|Java 集合有哪些？有什麼區別？]]
- [[20231213-list-和-set-的区别是什么|List 和 Set 的區別是什麼？]]
- [[20251121-hashmap底层原理详解jdk7-vs-jdk8|HashMap 底層原理詳解 (JDK 7 vs JDK 8)]]
- [[20251121-arraylist-vs-linkedlist原理与应用|ArrayList vs LinkedList 原理與應用]]

# 衍生問題

- HashSet 為什麼能保證元素不重複？
- TreeSet 如何處理自定義對象的排序？如果沒有實現 Comparable 會發生什麼？
- 在大數據量下，LinkedHashSet 的內存開銷比 HashSet 大多少？
