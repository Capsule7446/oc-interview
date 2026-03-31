---
aliases:
  - "happens-before原则是什么？"
group: "Java"
subGroup: "并发编程"
scope: "理论考题"
tags: []
level: "Mid"
status: "未驗證"
date: 2025-11-24
---

# 問題

> happens-before原则是什么？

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

## 什么是 happens-before

happens-before 是 Java 内存模型（JMM）定义的一种偏序关系，用于描述两个操作之间的内存可见性。

**定义：** 如果操作 A happens-before 操作 B，那么 A 的执行结果对 B 可见，且 A 的执行顺序在 B 之前。

**注意：** happens-before 不是时间上的先后，而是可见性的保证。

## 八大 happens-before 规则

### 1. 程序顺序规则（Program Order Rule）

同一个线程中，前面的操作 happens-before 后面的操作。

```java
int a = 1;     // 操作1
int b = 2;     // 操作2
int c = a + b; // 操作3

// 操作1 happens-before 操作2
// 操作2 happens-before 操作3
```

### 2. 监视器锁规则（Monitor Lock Rule）

对一个锁的解锁 happens-before 后续对这个锁的加锁。

```java
synchronized (lock) {
    x = 1;  // 操作1
}  // 解锁

// 另一个线程
synchronized (lock) {  // 加锁
    int y = x;  // 操作2，能看到 x = 1
}
```

### 3. volatile 变量规则（Volatile Variable Rule）

对 volatile 变量的写操作 happens-before 后续对该变量的读操作。

```java
volatile boolean flag = false;
int a = 0;

// 线程1
a = 1;           // 操作1
flag = true;     // 操作2（volatile 写）

// 线程2
if (flag) {      // 操作3（volatile 读）
    int b = a;   // 操作4，能看到 a = 1
}
```

### 4. 线程启动规则（Thread Start Rule）

Thread.start() happens-before 被启动线程中的任何操作。

```java
int x = 10;

Thread t = new Thread(() -> {
    int y = x;  // 能看到 x = 10
});

t.start();  // start() happens-before 线程内的操作
```

### 5. 线程终止规则（Thread Termination Rule）

线程中的所有操作 happens-before 其他线程检测到该线程终止。

```java
Thread t = new Thread(() -> {
    x = 1;  // 操作1
});
t.start();
t.join();  // 等待线程终止

int y = x;  // 操作2，能看到 x = 1
```

### 6. 线程中断规则（Thread Interruption Rule）

对线程 interrupt() 的调用 happens-before 被中断线程检测到中断。

```java
Thread t = new Thread(() -> {
    while (!Thread.currentThread().isInterrupted()) {
        // 能检测到中断
    }
});
t.start();
t.interrupt();  // 中断 happens-before isInterrupted() 返回 true
```

### 7. 对象终结规则（Finalizer Rule）

对象的构造函数执行完成 happens-before finalize() 方法的开始。

```java
public class MyObject {
    private int value;

    public MyObject() {
        value = 42;  // 构造完成
    }

    @Override
    protected void finalize() {
        // 能看到 value = 42
    }
}
```

### 8. 传递性规则（Transitivity）

如果 A happens-before B，B happens-before C，那么 A happens-before C。

```java
int a = 0;
volatile int b = 0;

// 线程1
a = 1;       // 操作1
b = 1;       // 操作2（volatile 写）

// 线程2
if (b == 1) {     // 操作3（volatile 读）
    int c = a;    // 操作4
    // 由于：操作1 → 操作2（程序顺序）
    //       操作2 → 操作3（volatile规则）
    //       操作3 → 操作4（程序顺序）
    // 传递：操作1 → 操作4，所以 c = 1
}
```

## 图示说明

```
┌─────────────────────────────────────────────────────────┐
│                  happens-before 关系                    │
├─────────────────────────────────────────────────────────┤
│                                                         │
│   线程1                          线程2                  │
│   ┌─────┐                       ┌─────┐                │
│   │ A=1 │                       │     │                │
│   └──┬──┘                       │     │                │
│      │ 程序顺序                  │     │                │
│      ▼                          │     │                │
│   ┌─────┐     volatile写        │     │                │
│   │flag │ ─────────────────────▶│     │                │
│   │=true│                       │     │                │
│   └─────┘                       └──┬──┘                │
│                                    │                   │
│                                    ▼                   │
│                               ┌─────────┐              │
│                               │if(flag) │              │
│                               └────┬────┘              │
│                                    │ 程序顺序           │
│                                    ▼                   │
│                               ┌─────┐                  │
│                               │B = A│ (B能看到A=1)     │
│                               └─────┘                  │
│                                                         │
└─────────────────────────────────────────────────────────┘
```

## 实际应用

### 安全发布对象

```java
// 不安全的发布
public class UnsafePublish {
    private int value;
    private static UnsafePublish instance;

    public UnsafePublish() {
        value = 42;
    }

    public static void publish() {
        instance = new UnsafePublish();  // 可能被重排序！
    }
}

// 安全的发布（使用 volatile）
public class SafePublish {
    private int value;
    private static volatile SafePublish instance;

    public SafePublish() {
        value = 42;
    }

    public static void publish() {
        instance = new SafePublish();
        // volatile 写保证构造完成 happens-before 赋值
    }
}
```

# 衍生問題

- (待補充)
