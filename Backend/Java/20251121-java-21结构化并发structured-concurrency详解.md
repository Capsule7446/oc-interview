---
aliases:
  - "Java 21结构化并发（Structured Concurrency）详解"
group: "Java"
subGroup: "Java21新特性"
scope: "理论考题"
tags: []
level: "Senior"
status: "未驗證"
date: 2025-11-21
---

# 問題

> Java 21结构化并发（Structured Concurrency）详解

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

## 一、结构化并发概述

### 什么是结构化并发？

**Structured Concurrency**（结构化并发，JEP 453）是Java 21引入的预览特性，将运行在不同线程中的多个相关任务视为**单个工作单元**，从而简化错误处理和取消操作，提高可靠性和可观测性。

### 为什么需要结构化并发？

**传统并发的问题**：

```java
// 使用ExecutorService的传统方式
ExecutorService executor = Executors.newFixedThreadPool(3);

try {
    Future<String> future1 = executor.submit(() -> fetchUser());
    Future<String> future2 = executor.submit(() -> fetchOrders());
    Future<String> future3 = executor.submit(() -> fetchPayments());

    // 问题1: 需要手动等待所有任务完成
    String user = future1.get();
    String orders = future2.get();
    String payments = future3.get();

    // 问题2: 如果future1失败，future2和future3仍在执行（资源浪费）
    // 问题3: 异常处理复杂
    // 问题4: 容易发生线程泄漏

} catch (Exception e) {
    // 问题5: 需要手动取消其他任务
    future2.cancel(true);
    future3.cancel(true);
} finally {
    executor.shutdown();
}
```

**结构化并发的解决方案**：

```java
// 使用StructuredTaskScope
try (var scope = new StructuredTaskScope.ShutdownOnFailure()) {

    Subtask<String> userTask = scope.fork(() -> fetchUser());
    Subtask<String> ordersTask = scope.fork(() -> fetchOrders());
    Subtask<String> paymentsTask = scope.fork(() -> fetchPayments());

    scope.join();           // 等待所有任务完成
    scope.throwIfFailed();  // 如果有失败则抛出异常

    // 获取结果
    String user = userTask.get();
    String orders = ordersTask.get();
    String payments = paymentsTask.get();

} // 自动清理资源，取消未完成的任务
```

## 二、核心概念

### 1. StructuredTaskScope

**定义**：`java.util.concurrent.StructuredTaskScope`是结构化并发的核心类。

**特点**：
- 创建任务作用域，管理一组子任务
- 自动管理任务的生命周期
- 支持try-with-resources自动清理
- 强制父子任务层次结构

**任务层次结构**：

```
Main Task (StructuredTaskScope)
  ├─ Subtask 1 (fork)
  ├─ Subtask 2 (fork)
  └─ Subtask 3 (fork)
       └─ Subtask 3.1 (nested fork)
```

### 2. ShutdownOnFailure策略

**用途**：当**第一个子任务失败**时关闭作用域。

```java
try (var scope = new StructuredTaskScope.ShutdownOnFailure()) {

    Subtask<String> task1 = scope.fork(() -> {
        Thread.sleep(1000);
        return "Task 1";
    });

    Subtask<String> task2 = scope.fork(() -> {
        Thread.sleep(100);
        throw new RuntimeException("Task 2 failed");  // 立即失败
    });

    Subtask<String> task3 = scope.fork(() -> {
        Thread.sleep(2000);
        return "Task 3";
    });

    scope.join();  // 等待

    // task2失败后，task1和task3会被自动取消
    // 避免不必要的计算

    scope.throwIfFailed();  // 抛出task2的异常

} catch (ExecutionException e) {
    System.err.println("任务失败: " + e.getCause());
}
```

### 3. ShutdownOnSuccess策略

**用途**：当**第一个子任务成功**时关闭作用域（快速返回）。

```java
// 从多个API获取数据，谁先成功用谁的
try (var scope = new StructuredTaskScope.ShutdownOnSuccess<String>()) {

    scope.fork(() -> fetchFromAPI1());  // 慢
    scope.fork(() -> fetchFromAPI2());  // 快
    scope.fork(() -> fetchFromAPI3());  // 中等

    scope.join();  // 等待第一个成功

    // API2最先返回，其他任务自动取消
    String result = scope.result();  // 获取第一个成功的结果
    System.out.println("Result: " + result);

} catch (ExecutionException e) {
    // 所有任务都失败
    System.err.println("All tasks failed");
}
```

## 三、详细使用

### 基本使用步骤

```java
// 步骤1: 创建StructuredTaskScope（使用try-with-resources）
try (var scope = new StructuredTaskScope.ShutdownOnFailure()) {

    // 步骤2: 定义子任务（Callable）
    Subtask<String> subtask1 = scope.fork(() -> {
        // 子任务逻辑
        return "Result 1";
    });

    Subtask<Integer> subtask2 = scope.fork(() -> {
        return 42;
    });

    // 步骤3: 等待所有子任务完成
    scope.join();

    // 步骤4: 检查是否有失败
    scope.throwIfFailed();

    // 步骤5: 获取结果
    String result1 = subtask1.get();
    Integer result2 = subtask2.get();

} // 步骤6: 自动关闭scope，清理资源
```

### 实际应用场景

#### 场景1: 并行获取用户信息

```java
public record UserProfile(String name, List<Order> orders, String preferences) {}

public UserProfile getUserProfile(String userId) throws Exception {

    try (var scope = new StructuredTaskScope.ShutdownOnFailure()) {

        // 并行调用三个服务
        Subtask<String> nameTask = scope.fork(() ->
            userService.getUserName(userId));

        Subtask<List<Order>> ordersTask = scope.fork(() ->
            orderService.getUserOrders(userId));

        Subtask<String> preferencesTask = scope.fork(() ->
            preferencesService.getUserPreferences(userId));

        // 等待所有任务完成
        scope.join();
        scope.throwIfFailed();  // 任何失败都会抛出异常

        // 组装结果
        return new UserProfile(
            nameTask.get(),
            ordersTask.get(),
            preferencesTask.get()
        );
    }
}
```

#### 场景2: 快速失败模式

```java
public boolean validateOrder(Order order) throws Exception {

    try (var scope = new StructuredTaskScope.ShutdownOnFailure()) {

        // 多个验证并行执行
        scope.fork(() -> validateInventory(order));
        scope.fork(() -> validatePayment(order));
        scope.fork(() -> validateShipping(order));
        scope.fork(() -> validateCoupon(order));

        scope.join();
        scope.throwIfFailed();  // 任何验证失败都立即抛出

        return true;

    } catch (ExecutionException e) {
        // 记录哪个验证失败
        log.error("Order validation failed: " + e.getCause().getMessage());
        return false;
    }
}
```

#### 场景3: 最快响应模式

```java
public WeatherData getWeather(String city) throws Exception {

    try (var scope = new StructuredTaskScope.ShutdownOnSuccess<WeatherData>()) {

        // 从多个天气API获取数据，使用最快响应的
        scope.fork(() -> weatherAPI1.getWeather(city));
        scope.fork(() -> weatherAPI2.getWeather(city));
        scope.fork(() -> weatherAPI3.getWeather(city));

        scope.join();

        return scope.result();  // 返回第一个成功的结果

    } catch (ExecutionException e) {
        throw new RuntimeException("All weather APIs failed", e);
    }
}
```

#### 场景4: 嵌套任务

```java
public Report generateReport(String reportId) throws Exception {

    try (var scope = new StructuredTaskScope.ShutdownOnFailure()) {

        // 顶层任务
        Subtask<Data> dataTask = scope.fork(() -> {
            // 嵌套的结构化并发
            try (var nestedScope = new StructuredTaskScope.ShutdownOnFailure()) {

                Subtask<RawData> raw = nestedScope.fork(() -> fetchRawData());
                Subtask<Metadata> meta = nestedScope.fork(() -> fetchMetadata());

                nestedScope.join();
                nestedScope.throwIfFailed();

                return processData(raw.get(), meta.get());
            }
        });

        Subtask<Template> templateTask = scope.fork(() -> loadTemplate());

        scope.join();
        scope.throwIfFailed();

        return generateReport(dataTask.get(), templateTask.get());
    }
}
```

## 四、与传统并发对比

### 1. vs ExecutorService

| 特性 | ExecutorService | StructuredTaskScope |
|------|----------------|---------------------|
| **生命周期管理** | 手动管理shutdown | 自动管理（try-with-resources） |
| **异常处理** | Future.get()抛异常，需手动处理 | throwIfFailed()统一处理 |
| **任务取消** | 需手动调用Future.cancel() | 失败时自动取消其他任务 |
| **资源泄漏** | 容易忘记shutdown | 自动清理，不会泄漏 |
| **层次结构** | 扁平，无父子关系 | 树状，强制父子关系 |
| **可观测性** | 难以追踪任务关系 | 清晰的任务层次 |

**代码对比**：

```java
// ExecutorService：17行，容易出错
ExecutorService executor = Executors.newFixedThreadPool(3);
Future<String> f1 = null, f2 = null, f3 = null;
try {
    f1 = executor.submit(() -> task1());
    f2 = executor.submit(() -> task2());
    f3 = executor.submit(() -> task3());

    String r1 = f1.get();
    String r2 = f2.get();
    String r3 = f3.get();
} catch (Exception e) {
    if (f1 != null) f1.cancel(true);
    if (f2 != null) f2.cancel(true);
    if (f3 != null) f3.cancel(true);
} finally {
    executor.shutdown();
}

// StructuredTaskScope：10行，简洁安全
try (var scope = new StructuredTaskScope.ShutdownOnFailure()) {
    var t1 = scope.fork(() -> task1());
    var t2 = scope.fork(() -> task2());
    var t3 = scope.fork(() -> task3());

    scope.join();
    scope.throwIfFailed();

    process(t1.get(), t2.get(), t3.get());
}
```

### 2. 与虚拟线程的配合

**完美组合**：

```java
// 每个子任务运行在虚拟线程上，成本极低
try (var scope = new StructuredTaskScope.ShutdownOnFailure()) {

    // 创建10000个子任务，每个都在虚拟线程上运行
    List<Subtask<Result>> tasks = new ArrayList<>();
    for (int i = 0; i < 10000; i++) {
        tasks.add(scope.fork(() -> processItem(i)));
    }

    scope.join();
    scope.throwIfFailed();

    // 收集结果
    List<Result> results = tasks.stream()
        .map(Subtask::get)
        .toList();
}
```

## 五、自定义TaskScope

### 自定义关闭策略

```java
public class CollectAllResults<T> extends StructuredTaskScope<T> {

    private final List<T> results = Collections.synchronizedList(new ArrayList<>());
    private final List<Throwable> exceptions = Collections.synchronizedList(new ArrayList<>());

    @Override
    protected void handleComplete(Subtask<? extends T> subtask) {
        switch (subtask.state()) {
            case SUCCESS -> results.add(subtask.get());
            case FAILED -> exceptions.add(subtask.exception());
        }
    }

    public List<T> results() {
        return List.copyOf(results);
    }

    public List<Throwable> exceptions() {
        return List.copyOf(exceptions);
    }
}

// 使用自定义scope
try (var scope = new CollectAllResults<String>()) {

    scope.fork(() -> task1());  // 可能成功
    scope.fork(() -> task2());  // 可能失败
    scope.fork(() -> task3());  // 可能成功

    scope.join();

    // 获取所有成功的结果
    List<String> results = scope.results();

    // 获取所有异常
    List<Throwable> errors = scope.exceptions();

    System.out.println("成功: " + results.size());
    System.out.println("失败: " + errors.size());
}
```

## 六、启用预览特性

### 编译和运行

```bash

# 衍生問題

- (待補充)
