---
aliases:
  - "List、Set、Queue、Map 四者的區別"
group: "Java"
subGroup: "Java 集合"
scope: "概念題"
tags: ["Java", "集合", "List", "Set", "Queue", "Map"]
level: "Junior"
status: "未驗證"
date: 2023-12-13
---

# 問題

> 說說 List, Set, Queue, Map 四者的區別？

# 出題意圖

考察對 Java 集合框架中各個核心接口特性的精確理解。這是開發者根據數據訪問需求挑選合適容器的必備基礎知識。

# 答案

| 接口 | 元素順序 | 唯一性 | 存儲結構 | 典型實現 |
| :--- | :--- | :--- | :--- | :--- |
| **List** | **有序**（插入順序） | **可重複** | 單個元素序列 | ArrayList, LinkedList |
| **Set** | **無序**（通常情況） | **不可重複**（唯一） | 單個元素集合 | HashSet, TreeSet |
| **Queue** | **有序**（排隊規則） | **可重複** | 隊列結構 | PriorityQueue, ArrayDeque |
| **Map** | **無序**（Key 的 Hash 決定）| **Key 唯一**，Value 可重複 | 鍵值對（Key-Value） | HashMap, TreeMap |

### 詳細區別說明：

1. **List (列表)**：
   - 強調 **順序**。可以通過精確的整數索引（位置）來訪問元素。
   - 允許存儲多個 `null` 值及重複元素。

2. **Set (集)**：
   - 強調 **唯一性**。主要用於去重。
   - `HashSet` 不保證順序；`TreeSet` 則按自然順序或自定義比較器排序。

3. **Queue (隊列)**：
   - 強調 **流轉規則**。除了基本的 `Collection` 操作外，提供額外的插入、提取、檢查操作（如 `poll()`, `peek()`）。
   - 通常為 FIFO（先進先出），但 `PriorityQueue` 會根據優先級排序。

4. **Map (映射)**：
   - 它是 **雙列集合**（Key-Value）。
   - **Key**：就像 Set 一樣，必須唯一且無序。
   - **Value**：就像 List 一樣，可以重複。
   - 核心用途是透過 Key 快速檢索 Value。

# 思路

## 核心問題

這四者分別對應現實世界中的什麼場景？

## 核心思路

- **List** $\rightarrow$ **清單**：如購物清單，買兩次蘋果沒關係，順序很重要。
- **Set** $\rightarrow$ **身份證庫**：不允許重複，沒人在意你是第幾個錄入的。
- **Queue** $\rightarrow$ **銀行排隊**：先來的先辦業務。
- **Map** $\rightarrow$ **字典**：根據單詞（Key）查釋義（Value）。

# 衍生問題

1. [[20231213-java-集合有哪些有什么区别|Java 集合體系有哪些？]]
2. **存儲性能**：為什麼 ArrayList 查找快而 LinkedList 增刪快？
3. **Map 遍歷**：如何高效遍歷一個 Map？（推薦使用 `entrySet()`）。
4. **選型建議**：如果需要保持插入順序的 Set，該選哪一個實現？（LinkedHashSet）。
