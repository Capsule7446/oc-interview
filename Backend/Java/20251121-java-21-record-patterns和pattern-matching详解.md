---
aliases:
  - "Java 21 Record Patterns和Pattern Matching详解"
group: "Java"
subGroup: "Java21新特性"
scope: "理论考题"
tags: []
level: "Mid"
status: "未驗證"
date: 2025-11-21
---

# 問題

> Java 21 Record Patterns和Pattern Matching详解

# 出題意圖

(待補充)

# 相似題目

- [[20251121-工厂模式详解简单工厂工厂方法抽象工厂]]
- [[20251121-java-21虚拟线程virtual-threads原理与应用]]
- [[20251121-hashmap底层原理详解jdk7-vs-jdk8]]

# 思路

## 核心困難

(待補充)

## 核心思路

(待補充)

## 整體思路

(待補充)

# 答案

## 一、Record Patterns概述

### 什么是Record Patterns？

**Record Patterns**（记录模式，JEP 440）是Java 21正式引入的特性，允许解构Record类型，直接提取Record的组件。

**传统方式 vs Record Patterns**：

```java
// 定义Record
record Point(int x, int y) {}

// 传统方式：使用accessor方法
Point p = new Point(10, 20);
int x = p.x();  // 调用accessor
int y = p.y();

// Record Patterns：直接解构
if (p instanceof Point(int x, int y)) {
    System.out.println("x=" + x + ", y=" + y);
    // 直接使用x和y，无需调用accessor
}
```

### Record简介（Java 14引入）

```java
// Record：不可变数据类
record Person(String name, int age) {}

// 自动生成：
// - 私有final字段
// - 公共accessor方法：name()、age()
// - equals()、hashCode()、toString()
// - 全参构造函数
```

## 二、Record Patterns的使用

### 1. 与instanceof结合

```java
record Point(int x, int y) {}

public void processPoint(Object obj) {
    // 传统方式
    if (obj instanceof Point) {
        Point p = (Point) obj;
        int x = p.x();
        int y = p.y();
        System.out.println("Point: " + x + ", " + y);
    }

    // Record Pattern
    if (obj instanceof Point(int x, int y)) {
        // 直接使用x和y
        System.out.println("Point: " + x + ", " + y);
    }
}
```

### 2. 与switch结合（Pattern Matching for switch）

```java
sealed interface Shape permits Circle, Rectangle, Triangle {}

record Circle(double radius) implements Shape {}
record Rectangle(double width, double height) implements Shape {}
record Triangle(double base, double height) implements Shape {}

public double calculateArea(Shape shape) {
    // Java 21: Pattern Matching for switch + Record Patterns
    return switch (shape) {
        case Circle(double r) -> Math.PI * r * r;
        case Rectangle(double w, double h) -> w * h;
        case Triangle(double b, double h) -> 0.5 * b * h;
    };
}
```

### 3. 嵌套Record Patterns

```java
record Point(int x, int y) {}
record Line(Point start, Point end) {}

public void processLine(Line line) {
    // 嵌套解构
    if (line instanceof Line(Point(int x1, int y1), Point(int x2, int y2))) {
        double length = Math.sqrt(
            Math.pow(x2 - x1, 2) + Math.pow(y2 - y1, 2)
        );
        System.out.println("Line length: " + length);
    }
}

// 实际使用
Line line = new Line(new Point(0, 0), new Point(3, 4));
processLine(line);
// 输出：Line length: 5.0
```

### 4. 使用var推断类型

```java
record Person(String name, int age) {}

public void process(Object obj) {
    // 使用var，编译器自动推断类型
    if (obj instanceof Person(var name, var age)) {
        System.out.println(name + " is " + age + " years old");
    }
}
```

## 三、Pattern Matching for switch详解

### switch的演进历史

```java
// Java 12之前：传统switch
switch (day) {
    case MONDAY:
    case TUESDAY:
        System.out.println("Working day");
        break;
    case SATURDAY:
    case SUNDAY:
        System.out.println("Weekend");
        break;
}

// Java 12-13: Switch表达式
String result = switch (day) {
    case MONDAY, TUESDAY -> "Working day";
    case SATURDAY, SUNDAY -> "Weekend";
    default -> "Other";
};

// Java 17: Pattern Matching for instanceof
if (obj instanceof String s) {
    System.out.println(s.toUpperCase());
}

// Java 21: Pattern Matching for switch
String result = switch (obj) {
    case String s -> s.toUpperCase();
    case Integer i -> "Number: " + i;
    case null -> "null value";
    default -> "Unknown";
};
```

### 类型模式（Type Patterns）

```java
public String formatValue(Object obj) {
    return switch (obj) {
        case null -> "null";
        case String s -> "String: " + s;
        case Integer i -> "Integer: " + i;
        case Double d -> "Double: " + d;
        case Long l -> "Long: " + l;
        default -> "Unknown type";
    };
}

// 使用
formatValue("hello");    // "String: hello"
formatValue(42);         // "Integer: 42"
formatValue(3.14);       // "Double: 3.14"
formatValue(null);       // "null"
```

### Guard条件（when子句）

```java
public String categorizeNumber(Object obj) {
    return switch (obj) {
        case Integer i when i > 0 -> "Positive integer";
        case Integer i when i < 0 -> "Negative integer";
        case Integer i -> "Zero";
        case Double d when d > 0 -> "Positive double";
        case Double d when d < 0 -> "Negative double";
        case Double d -> "Zero double";
        default -> "Not a number";
    };
}

// 使用
categorizeNumber(42);    // "Positive integer"
categorizeNumber(-5);    // "Negative integer"
categorizeNumber(0);     // "Zero"
categorizeNumber(3.14);  // "Positive double"
```

### null处理

```java
// Java 21之前：switch不能处理null，会抛NPE
String s = null;
switch (s) {  // NullPointerException
    case "hello" -> System.out.println("Hello");
}

// Java 21：支持null case
String result = switch (s) {
    case null -> "null value";
    case "hello" -> "Hello";
    default -> "Other";
};
```

## 四、实际应用场景

### 场景1：解析JSON响应

```java
// 定义响应类型
sealed interface ApiResponse {}
record Success(String data) implements ApiResponse {}
record Error(int code, String message) implements ApiResponse {}
record Loading() implements ApiResponse {}

public void handleResponse(ApiResponse response) {
    switch (response) {
        case Success(String data) -> {
            System.out.println("Data: " + data);
            processData(data);
        }
        case Error(int code, String msg) -> {
            System.err.println("Error " + code + ": " + msg);
            handleError(code, msg);
        }
        case Loading() -> {
            System.out.println("Loading...");
            showLoadingSpinner();
        }
    }
}
```

### 场景2：处理事件

```java
// 事件类型
sealed interface Event {}
record ClickEvent(int x, int y) implements Event {}
record KeyEvent(String key, boolean shift) implements Event {}
record ScrollEvent(int delta) implements Event {}

public void handleEvent(Event event) {
    switch (event) {
        case ClickEvent(int x, int y) -> {
            System.out.println("Clicked at (" + x + ", " + y + ")");
        }
        case KeyEvent(String key, boolean shift) when shift -> {
            System.out.println("Shift + " + key);
        }
        case KeyEvent(String key, boolean shift) -> {
            System.out.println("Key: " + key);
        }
        case ScrollEvent(int delta) when delta > 0 -> {
            System.out.println("Scroll up: " + delta);
        }
        case ScrollEvent(int delta) -> {
            System.out.println("Scroll down: " + delta);
        }
    }
}
```

### 场景3：表达式树求值

```java
sealed interface Expr {}
record Const(int value) implements Expr {}
record Add(Expr left, Expr right) implements Expr {}
record Mul(Expr left, Expr right) implements Expr {}
record Neg(Expr expr) implements Expr {}

public int eval(Expr expr) {
    return switch (expr) {
        case Const(int value) -> value;
        case Add(Expr left, Expr right) -> eval(left) + eval(right);
        case Mul(Expr left, Expr right) -> eval(left) * eval(right);
        case Neg(Expr e) -> -eval(e);
    };
}

// 使用：计算 (2 + 3) * 4
Expr expression = new Mul(
    new Add(new Const(2), new Const(3)),
    new Const(4)
);
int result = eval(expression);  // 20
```

### 场景4：解析命令行参数

```java
sealed interface Command {}
record HelpCommand() implements Command {}
record VersionCommand() implements Command {}
record RunCommand(String file, boolean verbose) implements Command {}
record ConfigCommand(String key, String value) implements Command {}

public void executeCommand(Command cmd) {
    switch (cmd) {
        case HelpCommand() -> printHelp();
        case VersionCommand() -> printVersion();
        case RunCommand(String file, boolean verbose) -> {
            if (verbose) {
                System.out.println("Running: " + file);
            }
            runFile(file);
        }
        case ConfigCommand(String key, String value) -> {
            setConfig(key, value);
            System.out.println("Set " + key + " = " + value);
        }
    }
}
```

## 五、Record Patterns的优势

### 1. 代码简洁

```java
// 传统方式：14行
if (obj instanceof Point) {
    Point p = (Point) obj;
    int x = p.x();
    int y = p.y();
    if (x > 0 && y > 0) {
        System.out.println("First quadrant");
    }
}

// Record Pattern：6行
if (obj instanceof Point(int x, int y) && x > 0 && y > 0) {
    System.out.println("First quadrant");
}
```

### 2. 类型安全

```java
// 传统switch：容易出错
switch (shape.getType()) {
    case "CIRCLE":
        double r = (Double) shape.getData();  // 强制类型转换，可能ClassCastException
        return Math.PI * r * r;
}

// Pattern Matching：编译期检查
return switch (shape) {
    case Circle(double r) -> Math.PI * r * r;  // 编译期保证类型正确
};
```

### 3. 可读性强

```java
// 嵌套数据结构
record Address(String city, String street) {}
record Person(String name, Address address) {}

// 传统方式
if (obj instanceof Person) {
    Person p = (Person) obj;
    Address addr = p.address();
    String city = addr.city();
    String street = addr.street();
    System.out.println(city + ", " + street);
}

// Record Pattern：一眼看出结构
if (obj instanceof Person(var name, Address(var city, var street))) {
    System.out.println(city + ", " + street);
}
```

## 六、与sealed class结合

### 穷尽性检查

```java
sealed interface Result<T> permits Success, Failure {}
record Success<T>(T data) implements Result<T> {}
record Failure<T>(String error) implements Result<T> {}

// 编译器检查所有case都被处理
public <T> void handle(Result<T> result) {
    switch (result) {
        case Success(T data) -> System.out.println("Success: " + data);
        case Failure(String error) -> System.err.println("Error: " + error);
        // 无需default，编译器知道已穷尽所有情况
    }
}

// 如果添加新的实现，编译器会报错
// record Pending<T>() implements Result<T> {}
// 需要在switch中添加case Pending
```

## 七、最佳实践

### 1. 使用sealed interface限制层次结构

```java
// 推荐：sealed interface
sealed interface Shape permits Circle, Rectangle {}
record Circle(double radius) implements Shape {}
record Rectangle(double width, double height) implements Shape {}

// 不推荐：普通接口（无法穷尽检查）
interface Shape {}
class Circle implements Shape {}
class Rectangle implements Shape {}
// 可能有其他未知实现
```

### 2. 优先使用Record Pattern

```java
// 不推荐
if (obj instanceof Point) {
    Point p = (Point) obj;
    process(p.x(), p.y());
}

// 推荐
if (obj instanceof Point(int x, int y)) {
    process(x, y);
}
```

### 3. 合理使用when子句

```java
// 推荐：逻辑清晰
switch (value) {
    case Integer i when i > 0 -> "Positive";
    case Integer i when i < 0 -> "Negative";
    case Integer i -> "Zero";
}

// 不推荐：when子句过于复杂
switch (value) {
    case Integer i when i > 0 && i < 100 && i % 2 == 0 && isPrime(i) -> "Special";
    // when子句应该简单，复杂逻辑放在case body中
}
```

## 扩展问题

**Q1: Record Patterns可以用于非Record类吗？**
A: 不可以。Record Patterns只能用于Record类。但可以通过自定义deconstruction pattern实现类似功能（Java未来版本）。

**Q2: 为什么需要sealed interface？**
A: 配合Pattern Matching实现穷尽性检查，编译器能确保所有子类型都被处理。

**Q3: Record Pattern和解构赋值的区别？**
A: Record Pattern是模式匹配的一部分，用于条件判断和提取数据。解构赋值是直接赋值，Java目前不支持。

**Q4: when子句和if有什么区别？**
A: when是模式匹配的一部分，不匹配会尝试下一个case；if在case内部，不匹配会抛出异常或执行else分支。

## 实际应用

1. **API响应处理**：解析不同类型的响应
2. **事件处理**：根据事件类型分发处理
3. **AST解析**：编译器、解释器开发
4. **状态机**：处理不同状态转换
5. **领域建模**：DDD中的值对象处理

**核心总结**：
- Record Patterns简化Record数据提取
- Pattern Matching for switch提供类型安全的分支
- 与sealed class结合实现穷尽性检查
- 代码更简洁、可读、类型安全
- 适合处理代数数据类型（ADT）

# 衍生問題

- (待補充)
