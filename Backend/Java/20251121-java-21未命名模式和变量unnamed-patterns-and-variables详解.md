---
aliases: ["Java 21 未命名模式與變量 (Unnamed Patterns and Variables) 詳解"]
group: "Java"
subGroup: "Java 基礎"
scope: "概念題"
tags: ["Java21", "LTS", "Unnamed Variables", "代碼簡化", "解構"]
level: "Mid"
complexity: "Complex"
status: "未驗證"
date: 2025-11-21
---

# 問題

> Java 21 未命名模式與變量 (Unnamed Patterns and Variables) 詳解

# 出題意圖

考察候選人對 Java 現代開發效率特性的了解，重點在於如何優化「不得不聲明但不實際使用」的代碼冗餘，提升代碼可讀性。

# 答案

Java 21 引入了 **Unnamed Patterns and Variables**（未命名模式與變量，JEP 456），使用底線 `_` 來表示一個「不需要被讀取」的變量或模式。這與 Python 或 Go 語言中的下劃線語法類似。

## 一、未命名變量 (Unnamed Variables)

在以往，即使某些變量我們完全不使用（例如異常對象、Lambda 參數），也必須賦予它一個名稱，這會增加代碼干擾。

### 1. 異常處理 (Exception Handling)
```java
// 傳統寫法：e 變量必須聲明但未使用
try {
    int i = Integer.parseInt(s);
} catch (NumberFormatException e) {
    System.out.println("Invalid input");
}

// Java 21：使用 _ 表示不關心異常具體內容
try {
    int i = Integer.parseInt(s);
} catch (NumberFormatException _) {
    System.out.println("Invalid input");
}
```

### 2. Lambda 參數 (Lambda Parameters)
```java
// 只使用 value，不關心 key
map.forEach((_, value) -> System.out.println(value));
```

### 3. Try-with-resources
```java
// 只需要鎖自動釋放，不需要使用鎖實例
try (var _ = acquireLock()) {
    doAction();
}
```

## 二、未命名模式 (Unnamed Patterns)

在使用 Record Patterns 進行解構時，如果只需要部分字段，可以使用 `_` 忽略不需要的組件。

### Record 解構示例
```java
record Point(int x, int y) {}

// 只關心 x，忽略 y
if (obj instanceof Point(int x, _)) {
    System.out.println("x 座標為: " + x);
}
```

### 嵌套 Record 示例
```java
record Point(int x, int y) {}
record ColoredPoint(Point p, String color) {}

// 只解構出 color，忽略內層的 Point 座標
if (obj instanceof ColoredPoint(_, String color)) {
    System.out.println("顏色為: " + color);
}
```

## 三、語法規則與限制

1. **不可讀取**：底線 `_` 只表示佔位符，不能在後續代碼中被讀取。
2. **多個同名**：在同一個作用域內，可以聲明多個未命名變量。
3. **編譯器支持**：與自定義名稱 `_` 不同（Java 9 之後 `_` 成為保留字），未命名變量是正式的語法特性。

## 四、核心優勢

- **意圖明確**：清晰告知閱讀者該變量是被刻意忽略的，而非遺漏。
- **減少 IDE 警告**：解決「Unused variable」的編譯警告。
- **語法統一**：讓解構模式與主流現代編程語言保持一致。

# 思路

## 核心問題

理解 `_` 的本質：它不再是一個變量名，而是一個「不綁定」的模式符號。

## 核心思路

1. **痛點分析**：列舉在 Java 21 之前，為了滿足語法要求而產生的「冗餘命名」場景。
2. **功能演示**：分兩類討論：普通變量佔位與解構模式佔位。
3. **對比說明**：對比 Java 8/11/17 的寫法。

## 完整思路

從代碼清潔（Clean Code）的角度切入，解釋為什麼「忽略不用的數據」同樣重要。重點解析底線 `_` 在 Record Patterns 中的強力解讀能力，如何減少深層嵌套解構時的繁瑣。最後，提醒面試者 `_` 不能被讀取這一物理特性，以及它如何讓 `switch` 模式匹配看起來更像聲明式語法。

# 相似題

- [[20251121-java-21-record-patterns和pattern-matching详解|Java 21 Record Patterns 和 Pattern Matching 詳解]]
- [[20260401-jdk25-new-features|JDK 25 最新特性]]

# 衍生問題

- 在 Java 8 中使用 `_` 作為變量名會發生什麼？（Java 9 成為保留字後編譯錯誤）。
- 未命名變量可以用於方法參數（Method Parameters）嗎？
- 為什麼 Java 團隊選擇 `_` 而不是其他符號？
