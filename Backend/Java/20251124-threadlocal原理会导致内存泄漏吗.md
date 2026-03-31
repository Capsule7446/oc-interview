---
aliases:
  - "ThreadLocal原理？会导致内存泄漏吗？"
group: "Java"
subGroup: "并发编程"
scope: "理论考题"
tags: []
level: "Mid"
status: "未驗證"
date: 2025-11-24
---

# 問題

> ThreadLocal原理？会导致内存泄漏吗？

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

## ThreadLocal 是什么

ThreadLocal 提供线程本地变量，每个线程都有独立的变量副本，实现线程隔离。

```java
// 基本使用
ThreadLocal<String> threadLocal = new ThreadLocal<>();

// 设置值
threadLocal.set("Hello");

// 获取值
String value = threadLocal.get();

// 移除值
threadLocal.remove();

// 带初始值
ThreadLocal<Integer> counter = ThreadLocal.withInitial(() -> 0);
```

## 实现原理

### 数据结构

```
Thread
  │
  └── ThreadLocalMap threadLocals
          │
          └── Entry[] table
                │
                ├── Entry(ThreadLocal<?> key, Object value)
                │
                ├── Entry(ThreadLocal<?> key, Object value)
                │
                └── ...
```

### 核心源码

```java
public class ThreadLocal<T> {

    public T get() {
        Thread t = Thread.currentThread();
        ThreadLocalMap map = getMap(t);  // 获取当前线程的 ThreadLocalMap
        if (map != null) {
            ThreadLocalMap.Entry e = map.getEntry(this);
            if (e != null) {
                return (T) e.value;
            }
        }
        return setInitialValue();
    }

    public void set(T value) {
        Thread t = Thread.currentThread();
        ThreadLocalMap map = getMap(t);
        if (map != null) {
            map.set(this, value);  // key 是 ThreadLocal 对象本身
        } else {
            createMap(t, value);
        }
    }

    ThreadLocalMap getMap(Thread t) {
        return t.threadLocals;  // 每个线程持有自己的 Map
    }
}
```

### Entry 的设计（弱引用）

```java
static class Entry extends WeakReference<ThreadLocal<?>> {
    Object value;

    Entry(ThreadLocal<?> k, Object v) {
        super(k);  // key 是弱引用
        value = v; // value 是强引用
    }
}
```

## 内存泄漏问题

### 为什么会内存泄漏？

```
强引用链：
Thread → ThreadLocalMap → Entry → value
                              ↓
                          key (弱引用) → ThreadLocal

当 ThreadLocal 对象被回收后：
Thread → ThreadLocalMap → Entry → value (无法被回收！)
                              ↓
                          key = null
```

**场景：**
1. ThreadLocal 对象被置为 null
2. 由于 key 是弱引用，GC 时 key 被回收
3. Entry 变成 (null, value)，称为"脏 Entry"
4. value 无法被访问，但强引用链存在，无法被 GC
5. 线程如果长期存活（如线程池），value 一直无法释放

### 解决方案

**1. 使用完毕后调用 remove()**

```java
ThreadLocal<User> userContext = new ThreadLocal<>();

try {
    userContext.set(currentUser);
    // 业务逻辑
} finally {
    userContext.remove();  // 必须移除！
}
```

**2. ThreadLocalMap 的自清理机制**

ThreadLocal 在 get/set 时会清理脏 Entry：

```java
// 探测式清理
private int expungeStaleEntry(int staleSlot) {
    Entry[] tab = table;
    // 清理当前脏 Entry
    tab[staleSlot].value = null;
    tab[staleSlot] = null;
    size--;
    // 继续向后清理
    ...
}
```

## 使用场景

### 1. 用户上下文传递

```java
public class UserContext {
    private static final ThreadLocal<User> userHolder = new ThreadLocal<>();

    public static void setUser(User user) {
        userHolder.set(user);
    }

    public static User getUser() {
        return userHolder.get();
    }

    public static void clear() {
        userHolder.remove();
    }
}
```

### 2. 数据库连接管理

```java
public class ConnectionManager {
    private static final ThreadLocal<Connection> connectionHolder =
        ThreadLocal.withInitial(() -> {
            try {
                return DriverManager.getConnection(URL, USER, PASSWORD);
            } catch (SQLException e) {
                throw new RuntimeException(e);
            }
        });

    public static Connection getConnection() {
        return connectionHolder.get();
    }
}
```

### 3. SimpleDateFormat（非线程安全）

```java
// SimpleDateFormat 不是线程安全的
// 使用 ThreadLocal 为每个线程创建独立实例
private static final ThreadLocal<SimpleDateFormat> dateFormat =
    ThreadLocal.withInitial(() -> new SimpleDateFormat("yyyy-MM-dd"));

public String formatDate(Date date) {
    return dateFormat.get().format(date);
}
```

## InheritableThreadLocal

用于父子线程间传递值：

```java
InheritableThreadLocal<String> inheritableLocal = new InheritableThreadLocal<>();

inheritableLocal.set("父线程的值");

new Thread(() -> {
    System.out.println(inheritableLocal.get());  // 输出: 父线程的值
}).start();
```

**注意：** 在线程池中使用时可能出现问题，因为线程是复用的。

## 最佳实践

```java
public class ThreadLocalBestPractice {
    // 1. 声明为 static final
    private static final ThreadLocal<Object> LOCAL = new ThreadLocal<>();

    public void doSomething() {
        try {
            LOCAL.set(new Object());
            // 业务逻辑
        } finally {
            // 2. 一定要在 finally 中 remove
            LOCAL.remove();
        }
    }
}
```

# 衍生問題

- (待補充)
