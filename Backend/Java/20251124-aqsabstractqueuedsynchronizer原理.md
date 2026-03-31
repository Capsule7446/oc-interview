---
aliases:
  - "AQS（AbstractQueuedSynchronizer）原理？"
group: "Java"
subGroup: "并发编程"
scope: "理论考题"
tags: []
level: "Senior"
status: "未驗證"
date: 2025-11-24
---

# 問題

> AQS（AbstractQueuedSynchronizer）原理？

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

## 什么是 AQS

AQS（AbstractQueuedSynchronizer）是 Java 并发包的基础框架，用于构建锁和同步器。

**基于 AQS 实现的同步器：**
- ReentrantLock（可重入锁）
- ReentrantReadWriteLock（读写锁）
- Semaphore（信号量）
- CountDownLatch（倒计时门栓）
- CyclicBarrier（循环屏障）

## 核心结构

```java
public abstract class AbstractQueuedSynchronizer {
    // 同步状态
    private volatile int state;

    // CLH队列的头节点
    private transient volatile Node head;

    // CLH队列的尾节点
    private transient volatile Node tail;
}
```

### 1. state 状态变量

```java
// 获取状态
protected final int getState();

// 设置状态
protected final void setState(int newState);

// CAS 修改状态
protected final boolean compareAndSetState(int expect, int update);
```

**不同同步器对 state 的使用：**

| 同步器 | state 含义 |
|-------|-----------|
| ReentrantLock | 0=未锁定，>0=重入次数 |
| Semaphore | 可用许可数量 |
| CountDownLatch | 计数器值 |
| ReentrantReadWriteLock | 高16位=读锁数，低16位=写锁重入数 |

### 2. CLH 队列

CLH（Craig, Landin, and Hagersten）队列是一个虚拟的双向队列：

```
     ┌──────┐    ┌──────┐    ┌──────┐    ┌──────┐
head │ Node │←──→│ Node │←──→│ Node │←──→│ Node │ tail
     │(dummy)│    │ T1   │    │ T2   │    │ T3   │
     └──────┘    └──────┘    └──────┘    └──────┘
```

**Node 结构：**

```java
static final class Node {
    // 等待状态
    volatile int waitStatus;
    // CANCELLED(1): 线程取消
    // SIGNAL(-1): 后继节点需要被唤醒
    // CONDITION(-2): 在条件队列中
    // PROPAGATE(-3): 共享模式下传播

    volatile Node prev;      // 前驱节点
    volatile Node next;      // 后继节点
    volatile Thread thread;  // 关联的线程
    Node nextWaiter;         // 条件队列中的下一个节点
}
```

## 独占模式（Exclusive）

### 获取锁流程

```java
public final void acquire(int arg) {
    if (!tryAcquire(arg) &&  // 1. 尝试获取锁
        acquireQueued(addWaiter(Node.EXCLUSIVE), arg))  // 2. 入队等待
        selfInterrupt();
}
```

**流程图：**

```
          ┌─────────────────┐
          │   tryAcquire()  │
          │   尝试获取锁     │
          └────────┬────────┘
                   │
           成功 ┌──┴──┐ 失败
               │      │
               ▼      ▼
           获取锁   ┌─────────────────┐
                   │   addWaiter()   │
                   │   封装成Node入队 │
                   └────────┬────────┘
                            │
                            ▼
                   ┌─────────────────┐
                   │ acquireQueued() │
                   │ 自旋或阻塞等待   │
                   └────────┬────────┘
                            │
                 ┌──────────┴──────────┐
                 │ 前驱是head且tryAcquire │
                 │     成功？            │
                 └──────────┬──────────┘
                    是 ┌────┴────┐ 否
                       │         │
                       ▼         ▼
                   获取锁    park阻塞
```

### 释放锁流程

```java
public final boolean release(int arg) {
    if (tryRelease(arg)) {  // 1. 尝试释放
        Node h = head;
        if (h != null && h.waitStatus != 0)
            unparkSuccessor(h);  // 2. 唤醒后继节点
        return true;
    }
    return false;
}
```

## 共享模式（Shared）

用于 Semaphore、CountDownLatch 等允许多线程同时访问的场景。

```java
// 共享获取
public final void acquireShared(int arg) {
    if (tryAcquireShared(arg) < 0)
        doAcquireShared(arg);
}

// 共享释放
public final boolean releaseShared(int arg) {
    if (tryReleaseShared(arg)) {
        doReleaseShared();
        return true;
    }
    return false;
}
```

## 模板方法

AQS 使用**模板方法模式**，子类需要实现以下方法：

```java
// 独占模式
protected boolean tryAcquire(int arg);     // 尝试获取
protected boolean tryRelease(int arg);     // 尝试释放
protected boolean isHeldExclusively();     // 是否被独占

// 共享模式
protected int tryAcquireShared(int arg);   // 尝试共享获取
protected boolean tryReleaseShared(int arg); // 尝试共享释放
```

## ReentrantLock 中的实现

```java
// 非公平锁实现
static final class NonfairSync extends Sync {
    protected final boolean tryAcquire(int acquires) {
        final Thread current = Thread.currentThread();
        int c = getState();
        if (c == 0) {
            // 直接尝试CAS获取（非公平，允许插队）
            if (compareAndSetState(0, acquires)) {
                setExclusiveOwnerThread(current);
                return true;
            }
        }
        // 可重入：同一线程再次获取
        else if (current == getExclusiveOwnerThread()) {
            int nextc = c + acquires;
            setState(nextc);
            return true;
        }
        return false;
    }
}
```

# 衍生問題

- (待補充)
