---
aliases: ["Java 21 Record Patterns 和 Pattern Matching 詳解"]
group: "Java"
subGroup: "Java 基礎"
scope: "概念題"
tags: ["Java21", "LTS", "Pattern Matching", "Record Patterns", "解構"]
level: "Mid"
complexity: "Complex"
status: "未驗證"
date: 2025-11-21
---

# 問題

> Java 21 Record Patterns 和 Pattern Matching 詳解

# 出題意圖

考察候選人對 Java 現代語法特性的掌握程度，特別是如何利用 Pattern Matching 與 Record 結合來編寫更簡潔、類型安全且易於維護的代碼。

# 答案

Java 21 引入了 **Record Patterns**（記錄模式，JEP 440），並顯著增強了 `switch` 表達式的 **Pattern Matching**（模式匹配，JEP 441）。這兩者結合，徹底改變了 Java 處理複雜數據結構的方式。

## 一、Record Patterns：優雅的解構

Record Patterns 允許我們直接在模式匹配中「解構」Record，提取其內部的組件，而無需手動調用訪問器（Accessor）。

### 傳統方式 vs Record Patterns
```java
record Point(int x, int y) {}

// 傳統方式
if (obj instanceof Point p) {
    int x = p.x();
    int y = p.y();
    System.out.println(x + ", " + y);
}

// Java 21 Record Pattern
if (obj instanceof Point(int x, int y)) {
    System.out.println(x + ", " + y); // 直接使用解構後的變量
}
```

## 二、Pattern Matching for switch

在 Java 21 中，`switch` 可以直接針對對象類型進行匹配，並支持更細粒度的邏輯。

### 1. 類型匹配與 Record 解構結合
```java
public String formatShape(Object shape) {
    return switch (shape) {
        case Circle(double r)    -> "圓形，半徑: " + r;
        case Rect(double w, double h) -> "矩形，面積: " + (w * h);
        case String s            -> "這是一個字符串: " + s;
        case null                -> "空值";
        default                  -> "未知類型";
    };
}
```

### 2. 守衛語句（Guard Clauses - `when`）
使用 `when` 關鍵字可以進一步細化匹配條件。
```java
return switch (obj) {
    case Point(int x, int y) when x > 0 && y > 0 -> "第一象限";
    case Point(int x, int y) when x < 0 && y > 0 -> "第二象限";
    case Point p -> "其他位置";
    default -> "未知";
};
```

## 三、嵌套模式（Nested Patterns）

Record Patterns 支持深度嵌套，非常適合處理層次化的數據結構。
```java
record Window(Point topLeft, Point bottomRight) {}

if (obj instanceof Window(Point(int x1, int y1), Point(int x2, int y2))) {
    System.out.println("寬度: " + (x2 - x1));
}
```

## 四、核心優勢

1. **簡潔性**：消除重複的強制類型轉換與變量賦值（解構）。
2. **類型安全**：配合 `sealed classes` 使用時，編譯器可以進行**窮盡性檢查（Exhaustiveness Check）**，確保所有情況都被處理，無需 `default` 分支。
3. **可讀性**：代碼更貼近數據的邏輯結構，而非其物理存儲。

# 思路

## 核心問題

理解 Java 如何從傳統的命令式類型檢查（`instanceof` + cast）轉化為現代的模式匹配聲明（Match + Extract）。

## 核心思路

1. **由淺入深**：先解釋 Record 的特性，再引出解構（Deconstruction）的概念。
2. **對比說明**：通過代碼演示 Pattern Matching 之前與之後的寫法差異。
3. **生態關聯**：強調 `sealed interface`、`record` 與 `pattern matching` 是 Java 「代數數據類型 (ADT)」的三位一體。

## 完整思路

從 Java 語言現代化的背景切入，解釋 Record Patterns 如何解決「提取數據」時的代碼噪聲。接著詳細介紹 `switch` 增強特性，包括 null 處理、類型模式、以及 `when` 子句。最後，討論嵌套模式與窮盡性檢查，展示這套語法在複雜業務模型（如表達式解析、API 響應處理）中的強大威力。

# 相似題

- [[20260401-jdk25-new-features|JDK 25 最新特性]]
- [[20251121-java-21虚拟线程virtual-threads原理与应用|Java 21 虛擬線程原理與應用]]

# 衍生問題

- Record Patterns 可以用於普通類（Class）嗎？為什麼？
- 為什麼 `switch` 匹配 `sealed interface` 時不需要 `default`？
- 模式匹配中的「變量陰影（Variable Shadowing）」規則是什麼？
