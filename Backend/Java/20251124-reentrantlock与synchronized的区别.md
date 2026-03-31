---
aliases:
  - "ReentrantLock与synchronized的区别？"
group: "Java"
subGroup: "并发编程"
scope: "理论考题"
tags: []
level: "Senior"
status: "未驗證"
date: 2025-11-24
---

# 問題

> ReentrantLock与synchronized的区别？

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

## 核心区别对比

| 特性 | synchronized | ReentrantLock |
|------|-------------|---------------|
| 实现层面 | JVM 内置关键字 | JDK API（java.util.concurrent） |
| 锁获取方式 | 自动获取释放 | 手动 lock()/unlock() |
| 可中断 | 不可中断 | 可中断（lockInterruptibly） |
| 超时获取 | 不支持 | 支持（tryLock(timeout)） |
| 公平锁 | 非公平 | 可选公平/非公平 |
| 条件变量 | 单一（wait/notify） | 多个 Condition |
| 锁绑定 | 绑定对象 | 独立锁对象 |

## 详细对比

### 1. 使用方式

```java
// synchronized
public synchronized void syncMethod() {
    // 自动获取和释放锁
}

// ReentrantLock
private final ReentrantLock lock = new ReentrantLock();

public void lockMethod() {
    lock.lock();
    try {
        // 临界区代码
    } finally {
        lock.unlock();  // 必须手动释放！
    }
}
```

### 2. 可中断锁

```java
// ReentrantLock 支持可中断
public void interruptibleLock() throws InterruptedException {
    lock.lockInterruptibly();  // 等待时可被中断
    try {
        // 临界区代码
    } finally {
        lock.unlock();
    }
}
```

### 3. 超时获取锁

```java
// ReentrantLock 支持超时
public boolean tryLockWithTimeout() {
    try {
        if (lock.tryLock(5, TimeUnit.SECONDS)) {
            try {
                // 获取锁成功
                return true;
            } finally {
                lock.unlock();
            }
        }
    } catch (InterruptedException e) {
        Thread.currentThread().interrupt();
    }
    return false;  // 超时未获取到锁
}
```

### 4. 公平锁

```java
// 公平锁 - 按等待顺序获取
ReentrantLock fairLock = new ReentrantLock(true);

// 非公平锁（默认）- 允许插队，性能更好
ReentrantLock unfairLock = new ReentrantLock(false);
```

### 5. 多条件变量

```java
// synchronized 只有一个等待队列
synchronized (obj) {
    obj.wait();
    obj.notify();
}

// ReentrantLock 支持多个条件变量
ReentrantLock lock = new ReentrantLock();
Condition notFull = lock.newCondition();
Condition notEmpty = lock.newCondition();

// 生产者
lock.lock();
try {
    while (isFull()) {
        notFull.await();  // 等待"不满"条件
    }
    produce();
    notEmpty.signal();   // 通知"不空"条件
} finally {
    lock.unlock();
}

// 消费者
lock.lock();
try {
    while (isEmpty()) {
        notEmpty.await();  // 等待"不空"条件
    }
    consume();
    notFull.signal();     // 通知"不满"条件
} finally {
    lock.unlock();
}
```

## ReentrantLock 实现原理

ReentrantLock 基于 **AQS（AbstractQueuedSynchronizer）** 实现：

```
┌─────────────────────────────────────┐
│              AQS                    │
├─────────────────────────────────────┤
│ state: 0/1/n (锁状态/重入次数)       │
│ exclusiveOwnerThread: 持有锁的线程   │
│ CLH队列: 等待获取锁的线程队列        │
└─────────────────────────────────────┘
```

## 选择建议

**使用 synchronized：**
- 简单同步场景
- 不需要高级特性
- JDK 1.6+ 性能已优化

**使用 ReentrantLock：**
- 需要可中断的锁获取
- 需要超时获取锁
- 需要公平锁
- 需要多个条件变量
- 需要尝试非阻塞获取锁

```java
// 推荐写法：优先 synchronized，需要高级特性时用 ReentrantLock
public class BestPractice {
    // 简单场景
    public synchronized void simpleSync() { }

    // 复杂场景
    private final ReentrantLock lock = new ReentrantLock();

    public void complexSync() {
        if (lock.tryLock()) {
            try {
                // ...
            } finally {
                lock.unlock();
            }
        }
    }
}
```

# 衍生問題

- (待補充)
