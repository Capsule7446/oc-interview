---
aliases:
  - "List 與 Array 的區別"
group: "Java"
subGroup: "Java 集合"
scope: "概念題"
tags: ["Java", "數組", "List", "ArrayList", "基礎對比"]
level: "Junior"
status: "未驗證"
date: 2023-12-13
---

# 問題

> List 與 Array 的區別是什麼？

# 出題意圖

考察對 Java 基礎數據容器的掌握。面試官希望了解你是否清楚原生數組（Array）的侷限性，以及為什麼在大多數業務開發場景下首選 `ArrayList`。

# 答案

在 Java 中，`Array`（數組）是語言級別提供的基本數據結構，而 `List`（如 `ArrayList`）是集合框架（Collections Framework）中的接口實現。

| 比較維度 | Array (數組) | List (以 ArrayList 為例) |
| :--- | :--- | :--- |
| **容量** | **固定大小**。創建時必須指定長度，不可更改。 | **動態擴容**。根據需要自動增加容量。 |
| **數據類型** | 支持 **基本類型** (int, double) 和對象。 | **僅支持對象**。基本類型需使用包裝類 (Integer)。 |
| **泛型** | 不支持。運行時才檢查類型安全。 | **支持泛型**。編譯時進行類型檢查。 |
| **功能 API** | 極少。僅能透過下標操作或 `length` 屬性。 | **豐富**。提供 `add`, `remove`, `contains`, `sort` 等 API。 |
| **空間效率** | 高。沒有額外的對象開銷或擴容預留空間。 | 較低。涉及對象包裝、擴容邏輯及預留空間開銷。 |

### 核心區別詳解：

1. **動態性**：`ArrayList` 底層雖然也是數組，但它封裝了自動擴容邏輯（通常按 1.5 倍擴容）。`Array` 一旦滿了就必須手動創建新數組並拷貝數據。
2. **基本類型處理**：`Array` 可以直接存儲 `int`，效率極高。`List` 存儲 `int` 時會觸發 **自動裝箱（Autoboxing）** 轉為 `Integer` 對象，這會產生額外的內存開銷。
3. **轉換方式**：
   - **Array 轉 List**：`Arrays.asList(array)`。注意返回的是固定長度的適配器 List，不支持 `add/remove`。
   - **List 轉 Array**：`list.toArray()`。

# 思路

## 核心問題

什麼時候應該堅持使用 Array 而非 List？

## 核心思路

- **性能至上**：在對性能要求極高、數據規模固定、且使用大量基本類型的算法場景中，`Array` 更有優勢。
- **靈活開發**：在業務邏輯、數據量不確定的通用開發中，`List` 的開發效率與安全性遠超 `Array`。

# 衍生問題

1. [[20251121-arraylist-vs-linkedlist原理与应用|ArrayList vs LinkedList 原理與應用]]
2. **Arrays.asList 陷阱**：為什麼對 `Arrays.asList()` 的結果執行 `add()` 會報錯？（因為返回的是 `java.util.Arrays$ArrayList` 內部類，繼承自 `AbstractList` 但未實現修改方法）。
3. **基本類型集合**：如何優化 List 存儲基本類型的內存開銷？（可參考第三方庫如 fastutil 或 Trove）。
