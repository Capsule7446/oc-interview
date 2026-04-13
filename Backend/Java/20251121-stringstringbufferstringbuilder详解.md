---
aliases: ["String, StringBuffer, StringBuilder 詳解"]
group: "Java"
subGroup: "Java 基礎"
scope: "概念題"
tags: ["Java", "String", "StringBuilder", "StringBuffer", "線程安全"]
level: "Mid"
complexity: "Complex"
status: "未驗證"
date: 2025-11-21
---

# 問題

> String, StringBuffer, StringBuilder 詳解

# 出題意圖

考察候選人對 Java 字符串處理機制的底層理解，包括不可變性（Immutability）、內存模型（字符串常量池）、線程安全性以及性能優化建議。

# 答案

在 Java 中，處理字符串有三種常用的類：`String`、`StringBuffer` 與 `StringBuilder`。它們的底層實現、性能特點以及適用場景有顯著區別。

## 一、String：不可變的字符序列

`String` 類是被 `final` 修飾的，其實例一旦創建，內容便不可更改。

### 不可變性的實現原理
1. **底層存儲**：在 JDK 8 之前使用 `private final char[] value`，JDK 9+ 改為 `private final byte[] value`（為了節省空間）。
2. **無修改方法**：`String` 類沒有提供任何修改內部數組的方法。

### 為什麼設計為不可變？
- **字符串常量池 (String Pool)**：節省內存，相同的字面量可以共享同一個實例。
- **線程安全**：不可變對象天然支持多線程共享，無需額外的同步機制。
- **安全與 Hash 緩存**：字符串常用於網絡連接、文件路徑或 `HashMap` 的 Key。不可變性確保了其 Hash 值在創建後保持不變，提高了集合操作效率。

## 二、StringBuilder 與 StringBuffer：可變的字符序列

當需要頻繁修改字符串（如在循環中）時，應使用可變的類以避免產生大量的臨時 `String` 對象。

### StringBuilder
- **特點**：底層同樣是數組，但提供擴容機制；方法**非線程安全**。
- **優勢**：由於沒有鎖的開銷，性能在三者中最高。
- **適用場景**：單線程環境下的字符串頻繁拼接。

### StringBuffer
- **特點**：繼承自 `AbstractStringBuilder`，大多數方法都加上了 `synchronized` 關鍵字，實現**線程安全**。
- **優勢**：保證多線程併發修改時的數據一致性。
- **適用場景**：多線程環境下共享同一個字符串緩衝區。

## 三、三者對比總結

| 特性 | String | StringBuilder | StringBuffer |
|---|---|---|---|
| **可變性** | 不可變 | 可變 | 可變 |
| **線程安全** | 是（不可變） | 否 | 是（同步方法） |
| **性能** | 最慢（拼接時產生新對象） | 最快 | 次之（鎖開銷） |
| **內存存儲** | 常量池 / 堆 | 堆 | 堆 |

## 四、代碼範例與性能陷阱

### 1. 錯誤的循環拼接（性能極差）
```java
String s = "";
for (int i = 0; i < 1000; i++) {
    s += i; // 每次循環都會創建一個新的 StringBuilder 並 toString()，產生大量對象
}
```

### 2. 正確的拼接方式
```java
StringBuilder sb = new StringBuilder();
for (int i = 0; i < 1000; i++) {
    sb.append(i);
}
String result = sb.toString();
```

# 思路

## 核心問題

三者的本質區別在於：**不可變性**與**線程安全**。理解這兩點就能推導出它們的內存佔用與性能表現。

## 核心思路

1. **底層分析**：從原始碼角度分析 `value` 數組的修飾符（`final` 與否）。
2. **內存模型**：解釋字符串常量池的作用，以及 `new String()` 與字面量創建的區別。
3. **場景演練**：對比循環拼接在三種方式下的表現，解釋為何 `String` 拼接會被編譯器優化為 `StringBuilder`，但在循環中優化失效。

## 完整思路

首先定義三者的概念與關係，重點強調 `String` 的不可變性及其帶來的安全與緩存優點。接著引入 `AbstractStringBuilder` 系列，對比 `StringBuffer`（線程安全、性能稍低）與 `StringBuilder`（非線程安全、性能最優）的實現差異。最後給出實際開發中的選擇策略：一般優先使用 `StringBuilder`；只有在多線程共享緩衝區時才考慮 `StringBuffer`；簡單常量拼接直接使用 `String`。

# 相似題

- [[20251121-java基本数据类型与包装类详解|Java 基本數據類型與包裝類詳解]]
- [[20251121-hashmap底层原理详解jdk7-vs-jdk8|HashMap 底層原理詳解 JDK 7 vs JDK 8]]

# 衍生問題

- `String s = new String("abc");` 創建了幾個對象？
- 談談 JDK 9 對 `String` 內存佈局的優化（Compact Strings）。
- 為什麼 `String` 的 `hashCode` 方法需要緩存 `hash` 值？
