---
aliases: ["Java 21 Sequenced Collections（有序集合）詳解"]
group: "Java"
subGroup: "Java 集合"
scope: "概念題"
tags: ["Java 21", "Sequenced Collections", "List", "Map", "Set"]
level: "Mid"
complexity: "Complex"
status: "未驗證"
date: 2025-11-21
---

# 問題

> Java 21 Sequenced Collections（有序集合）詳解

# 出題意圖

考察面試者對 Java 21 新特性的關注程度，特別是針對集合框架長期以來 API 不統一（獲取首尾元素方式各異）的痛點。這反映了面試者是否具備跟進語言演進、優化代碼可讀性與統一性的意識。

# 答案

## 一、 為什麼需要 Sequenced Collections？

在 Java 21 之前，Java 集合框架雖然有「有序」的概念（如 `List`、`Deque`、`LinkedHashSet`），但缺乏統一的 API 來訪問首尾元素：
- **List**: `list.get(0)`, `list.get(list.size() - 1)`
- **Deque**: `deque.getFirst()`, `deque.getLast()`
- **SortedSet**: `set.first()`, `set.last()`
- **LinkedHashMap**: 獲取最後一個元素極其繁瑣（需要遍歷或利用 Iterator）。

這種不一致性增加了學習成本，且在處理泛型集合時難以編寫通用的有序操作代碼。

## 二、 核心接口體系

Java 21 引入了三個核心接口來統一有序集合的操作：

### 1. SequencedCollection
定義了對有序集合的首尾操作：
- `addFirst(E)`, `addLast(E)`
- `getFirst()`, `getLast()`
- `removeFirst()`, `removeLast()`
- `reversed()`: 返回集合的反轉視圖（View）。

### 2. SequencedSet
繼承自 `Set` 和 `SequencedCollection`。確保元素唯一的同時維護順序（如 `LinkedHashSet`）。

### 3. SequencedMap
定義了對有序 Map 的首尾 Entry 操作：
- `putFirst(K, V)`, `putLast(K, V)`
- `firstEntry()`, `lastEntry()`
- `pollFirstEntry()`, `pollLastEntry()`
- `sequencedKeySet()`, `sequencedValues()`, `sequencedEntrySet()`
- `reversed()`: 返回 Map 的反轉視圖。

## 三、 反轉視圖 (Reversed View)

`reversed()` 方法是 Java 21 集合框架的一大亮點。它返回的是原集合的一個**視圖**，而非副本：
- **性能高**：不需要重新分配內存或複製數據。
- **雙向同步**：對視圖的修改會反映到原集合，反之亦然。
- **類型安全**：保留了原集合的接口特性。

## 四、 實際應用示範

### 1. 統一的首尾訪問
```java
SequencedCollection<String> list = new ArrayList<>(List.of("A", "B", "C"));
System.out.println(list.getFirst()); // "A"
System.out.println(list.getLast());  // "C"
```

### 2. 簡化 LRU 緩存邏輯
利用 `LinkedHashMap`（現在實現了 `SequencedMap`）：
```java
SequencedMap<String, String> cache = new LinkedHashMap<>();
cache.putLast("key1", "val1");
cache.putLast("key2", "val2");
// 獲取並移動到末尾（最新訪問）
String val = cache.remove("key1");
cache.putLast("key1", val);
// 移除最舊的元素
cache.pollFirstEntry();
```

# 思路

## 核心問題

理解新接口層次結構（SequencedCollection, SequencedSet, SequencedMap）如何與舊集合兼容；反轉視圖（reversed()）的實現原理（視圖 vs 副本）。

## 核心思路

現狀問題 -> 新接口架構 -> 核心 API 演示 -> 反轉視圖特性 -> 實際場景。

## 完整思路

分析 Java 21 之前獲取首尾元素的混亂現狀。介紹新引入的接口體系及其與 List, Deque, LinkedHashMap 的關係。演示 getFirst/addFirst 等統一 API。重點解釋 reversed() 是原集合的「視圖」，修改會雙向同步。最後展示在 LRU 緩存與歷史記錄管理中的應用簡化。

# 相似題

- [[20251121-java-21虚拟线程virtual-threads原理与应用|Java 21 虛擬線程 (Virtual Threads) 原理與應用]]
- [[20231213-java-集合有哪些有什么区别|Java 集合有哪些？有什麼區別？]]
- [[20231213-list-和-set-的区别是什么|List 和 Set 的區別是什麼？]]

# 衍生問題

- `ArrayList` 的 `addFirst()` 時間複雜度是多少？（提示：O(n)）
- `reversed()` 返回的視圖在多線程環境下是否安全？
- 為什麼 `HashSet` 沒有實現 `SequencedSet`？
- 如何在舊項目中模擬 Sequenced Collections 的功能？
