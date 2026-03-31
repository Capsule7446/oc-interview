---
aliases:
  - "Java 21未命名模式和变量（Unnamed Patterns and Variables）详解"
group: "Java"
subGroup: "Java21新特性"
scope: "理论考题"
tags: []
level: "Mid"
status: "未驗證"
date: 2025-11-21
---

# 問題

> Java 21未命名模式和变量（Unnamed Patterns and Variables）详解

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

## 一、未命名模式和变量概述

### 什么是未命名模式和变量？

**Unnamed Patterns and Variables**（未命名模式和变量，JEP 443预览/JEP 456正式）是Java 21引入的特性，使用**下划线`_`**表示不需要使用的变量或模式，从而提高代码的可读性和简洁性。

### 为什么需要这个特性？

#### 传统方式的问题

```java
// 问题1: 必须给不使用的变量命名
try {
    int result = Integer.parseInt(input);
} catch (NumberFormatException e) {  // e从未使用，但必须声明
    System.out.println("Invalid input");
}

// 问题2: 循环中不使用的变量
for (int i = 0; i < 10; i++) {  // i从未使用，只需要循环10次
    doSomething();
}

// 问题3: Lambda中不使用的参数
map.forEach((key, value) -> {  // key从未使用
    System.out.println(value);
});

// 问题4: 解构Record时只需要部分字段
if (obj instanceof Point(int x, int y)) {  // y从未使用
    System.out.println("x = " + x);
}
```

#### 使用未命名变量的改进

```java
// 使用 _ 表示不需要的变量，意图更明确
try {
    int result = Integer.parseInt(input);
} catch (NumberFormatException _) {  // 明确表示不使用异常对象
    System.out.println("Invalid input");
}

// 循环
for (int i = 0; i < 10; i++) {  // 编译器警告：i未使用
    doSomething();
}
// 改进
for (int _ = 0; _ < 10; _++) {  // 或者更简洁：
    doSomething();
}

// Lambda
map.forEach((_, value) -> {  // 明确表示不使用key
    System.out.println(value);
});

// Record解构
if (obj instanceof Point(int x, int _)) {  // 明确表示不使用y
    System.out.println("x = " + x);
}
```

## 二、使用场景

### 1. 异常处理

#### 不需要使用异常对象

```java
// 传统方式：必须命名
try {
    return Integer.parseInt(input);
} catch (NumberFormatException e) {  // e未使用
    return 0;
}

// 使用未命名变量
try {
    return Integer.parseInt(input);
} catch (NumberFormatException _) {  // 明确表示不需要异常对象
    return 0;
}
```

#### 多个catch块

```java
try {
    performOperation();
} catch (IOException _) {
    // 不需要异常详情，统一处理
    System.err.println("IO error occurred");
} catch (SQLException _) {
    System.err.println("Database error occurred");
}
```

### 2. Lambda表达式

#### 不使用的参数

```java
// Map遍历：只需要value
map.forEach((_, value) -> System.out.println(value));

// List遍历：只需要索引
IntStream.range(0, 10).forEach(_ -> doSomething());

// BiFunction：只使用第二个参数
BiFunction<String, Integer, String> func = (_, num) -> "Number: " + num;
```

#### 多个未使用的参数

```java
// 三个参数，只使用第二个
interface TriFunction<T, U, V, R> {
    R apply(T t, U u, V v);
}

TriFunction<String, Integer, Boolean, String> func =
    (_, num, _) -> "Value: " + num;  // 第1和第3个参数不使用
```

### 3. Try-with-resources

#### 只需要自动关闭，不使用资源

```java
// 传统方式
try (var lock = acquireLock()) {  // lock未使用
    // 执行需要锁保护的操作
    performCriticalSection();
}

// 使用未命名变量
try (var _ = acquireLock()) {  // 明确表示只需要自动释放锁
    performCriticalSection();
}
```

#### 多个资源

```java
// 只使用第二个资源
try (var _ = resource1.open();
     var stream = resource2.open();
     var _ = resource3.open()) {

    stream.read();  // 只使用stream
}
```

### 4. 增强for循环

#### 只需要循环次数

```java
// 传统方式
for (int i = 0; i < 10; i++) {  // i未使用，IDE会警告
    System.out.println("Hello");
}

// 使用未命名变量（基本for）
for (int _ = 0; _ < 10; _++) {
    System.out.println("Hello");
}

// 更好的方式：使用增强for
List<String> items = Collections.nCopies(10, "");
for (String _ : items) {
    System.out.println("Hello");
}
```

#### 遍历但不使用元素

```java
List<Order> orders = getOrders();

// 只需要遍历，不需要使用元素（如：统计数量）
int count = 0;
for (Order _ : orders) {
    count++;
}

// 或者使用Stream（更好）
int count = orders.size();
```

### 5. Record模式（最重要）

#### 只使用部分字段

```java
record Point(int x, int y) {}

// 只使用x坐标
if (obj instanceof Point(int x, int _)) {
    System.out.println("x = " + x);
}

// 只检查类型，不使用字段
if (obj instanceof Point(int _, int _)) {
    System.out.println("This is a Point");
}
```

#### 嵌套Record

```java
record Point(int x, int y) {}
record Line(Point start, Point end) {}

// 只使用起点的x坐标
if (obj instanceof Line(Point(int x, int _), Point(int _, int _))) {
    System.out.println("Start x = " + x);
}
```

#### Switch模式匹配

```java
sealed interface Shape {}
record Circle(double radius) implements Shape {}
record Rectangle(double width, double height) implements Shape {}
record Triangle(double base, double height, double side) implements Shape {}

double calculateArea(Shape shape) {
    return switch (shape) {
        case Circle(double r) -> Math.PI * r * r;
        case Rectangle(double w, double h) -> w * h;
        case Triangle(double b, double h, double _) -> 0.5 * b * h;  // side未使用
    };
}
```

### 6. 复杂解构

```java
record Person(String name, int age, Address address) {}
record Address(String city, String street, String zipCode) {}

// 只使用name和city
if (person instanceof Person(String name, int _, Address(String city, String _, String _))) {
    System.out.println(name + " lives in " + city);
}
```

## 三、实际应用示例

### 示例1: 日志处理

```java
public class LogProcessor {

    public void processLogs(List<LogEntry> logs) {
        // 只需要遍历，执行副作用（计数、打印等）
        for (LogEntry _ : logs) {
            incrementCounter();
        }
    }

    public void handleLogError(LogEntry entry) {
        try {
            parseLogEntry(entry);
        } catch (ParseException _) {
            // 所有解析错误统一处理，不需要异常详情
            logError("Failed to parse log entry");
        }
    }
}
```

### 示例2: 资源管理

```java
public class DatabaseOperation {

    public void executeWithLock(Runnable operation) {
        // 只需要锁的自动释放机制
        try (var _ = acquireDistributedLock()) {
            operation.run();
        } catch (LockException _) {
            throw new RuntimeException("Failed to acquire lock");
        }
    }

    // 多个资源，只使用其中一个
    public String readData() throws IOException {
        try (var _ = openConnection();
             var reader = openReader();
             var _ = startTransaction()) {

            return reader.readLine();  // 只使用reader
        }
    }
}
```

### 示例3: 事件处理

```java
record ClickEvent(int x, int y, long timestamp) {}
record KeyEvent(String key, boolean shift, long timestamp) {}

public class EventHandler {

    public void handle(Object event) {
        switch (event) {
            // 只关心点击位置，不关心时间戳
            case ClickEvent(int x, int y, long _) ->
                System.out.println("Clicked at (" + x + ", " + y + ")");

            // 只关心按键，不关心修饰键和时间戳
            case KeyEvent(String key, boolean _, long _) ->
                System.out.println("Key pressed: " + key);

            default ->
                System.out.println("Unknown event");
        }
    }
}
```

### 示例4: 数据验证

```java
record User(String name, String email, int age, String phone) {}

public class UserValidator {

    public boolean validateEmail(Object obj) {
        // 只验证email字段，其他字段不关心
        if (obj instanceof User(String _, String email, int _, String _)) {
            return email.contains("@");
        }
        return false;
    }

    public boolean isAdult(Object obj) {
        // 只检查age字段
        return obj instanceof User(String _, String _, int age, String _) && age >= 18;
    }
}
```

### 示例5: 批处理

```java
public class BatchProcessor {

    // 重试机制：不关心具体异常类型
    public void processWithRetry(Runnable task, int maxRetries) {
        for (int _ = 0; _ < maxRetries; _++) {
            try {
                task.run();
                return;  // 成功
            } catch (Exception _) {
                // 任何异常都重试
                Thread.sleep(1000);
            }
        }
        throw new RuntimeException("Max retries exceeded");
    }

    // 批量操作：只需要遍历
    public void processBatch(List<Item> items) {
        items.stream()
            .parallel()
            .forEach(_ -> {  // 不使用item，只执行副作用
                performSideEffect();
            });
    }
}
```

## 四、与传统方式对比

### 代码可读性对比

```java
// 场景：从配置文件读取设置，不关心异常详情

// 传统方式：容易混淆
try {
    config = loadConfig();
} catch (IOException e) {  // e看起来会被使用
    config = getDefaultConfig();
}

// 使用未命名变量：意图明确
try {
    config = loadConfig();
} catch (IOException _) {  // 明确表示不使用异常
    config = getDefaultConfig();
}
```

### IDE支持

```java
// 传统方式：IDE会警告"变量未使用"
for (int i = 0; i < 10; i++) {  // ⚠️ Variable 'i' is never used
    doSomething();
}

// 使用未命名变量：无警告
for (int _ = 0; _ < 10; _++) {  // ✓ No warning
    doSomething();
}
```

## 五、限制和注意事项

### 1. 不能读取未命名变量

```java
// 错误：不能读取 _
if (obj instanceof Point(int x, int _)) {
    System.out.println(x);   // ✓ OK
    System.out.println(_);   // ✗ 编译错误
}
```

### 2. 可以声明多个未命名变量

```java
// 同一个作用域可以有多个 _
record Point3D(int x, int y, int z) {}

if (obj instanceof Point3D(int _, int _, int z)) {  // ✓ OK：两个 _
    System.out.println(z);
}
```

### 3. 下划线不是标识符

```java
// 错误：不能将 _ 作为标识符
int _ = 10;        // ✗ Java 9+禁止
String _ = "hi";   // ✗ Java 9+禁止

// 但作为未命名变量是OK的
for (int _ = 0; _ < 10; _++) {}  // ✓ Java 21+允许
```

### 4. 不适用的场景

```java
// 方法参数：不能使用未命名变量
public void method(String _) {}  // ✗ 编译错误

// 但Lambda可以
Function<String, Integer> f = _ -> 42;  // ✓ OK
```

## 六、最佳实践

### 1. 明确表达意图

```java
// 推荐：使用 _ 表示明确不需要
try {
    processData();
} catch (Exception _) {
    logError();
}

// 不推荐：使用无意义的名字
try {
    processData();
} catch (Exception ignored) {  // "ignored"是约定，但不如 _ 明确
    logError();
}
```

### 2. 简化Record解构

```java
record User(String name, String email, int age, String phone, String address) {}

// 推荐：只声明需要的字段
if (user instanceof User(String name, String email, int _, String _, String _)) {
    sendEmail(name, email);
}

// 不推荐：声明所有字段
if (user instanceof User(String name, String email, int age, String phone, String address)) {
    sendEmail(name, email);  // age, phone, address未使用
}
```

### 3. 配合模式匹配使用

```java
// 推荐：清晰地表达只关心类型
sealed interface Result {}
record Success(String data, long timestamp) implements Result {}
record Failure(String error, long timestamp) implements Result {}

String process(Result result) {
    return switch (result) {
        case Success(String data, long _) -> data;      // 只使用data
        case Failure(String error, long _) -> error;    // 只使用error
    };
}
```

## 七、编译和运行

### Java 21（预览）

```bash

# 衍生問題

- (待補充)
