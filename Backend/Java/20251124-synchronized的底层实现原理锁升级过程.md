---
aliases:
  - "synchronized的底层实现原理？锁升级过程？"
group: "Java"
subGroup: "并发编程"
scope: "理论考题"
tags: []
level: "Senior"
status: "未驗證"
date: 2025-11-24
---

# 問題

> synchronized的底层实现原理？锁升级过程？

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

## synchronized 的使用方式

```java
// 1. 修饰实例方法 - 锁当前对象
public synchronized void method() { }

// 2. 修饰静态方法 - 锁类的Class对象
public static synchronized void staticMethod() { }

// 3. 修饰代码块 - 锁指定对象
public void blockMethod() {
    synchronized (this) { }
    synchronized (SomeClass.class) { }
}
```

## 底层实现原理

### Monitor（管程/监视器）

synchronized 是基于 Monitor 实现的，每个对象都关联一个 Monitor。

**字节码层面：**
- 同步代码块：`monitorenter` 和 `monitorexit` 指令
- 同步方法：`ACC_SYNCHRONIZED` 标志

```
// 同步代码块字节码
monitorenter  // 获取锁
...           // 同步代码
monitorexit   // 释放锁
monitorexit   // 异常时释放锁
```

### 对象头（Object Header）

在 HotSpot 虚拟机中，对象头包含 Mark Word，存储锁信息：

**64位 JVM 的 Mark Word 结构：**

| 锁状态 | 25bit | 31bit | 1bit | 4bit | 1bit偏向锁 | 2bit锁标志 |
|-------|-------|-------|------|------|-----------|-----------|
| 无锁 | unused | hashCode | unused | 分代年龄 | 0 | 01 |
| 偏向锁 | ThreadID(54bit) | Epoch(2bit) | unused | 分代年龄 | 1 | 01 |
| 轻量级锁 | 指向栈中锁记录的指针(62bit) | | | | | 00 |
| 重量级锁 | 指向Monitor的指针(62bit) | | | | | 10 |
| GC标记 | | | | | | 11 |

## 锁升级过程

JDK 1.6 引入了锁优化机制，锁可以升级但不能降级：

```
无锁 → 偏向锁 → 轻量级锁 → 重量级锁
```

### 1. 偏向锁（Biased Locking）

**适用场景**：只有一个线程访问同步块

**原理**：
- 第一次获取锁时，将线程ID记录到Mark Word
- 同一线程再次进入时，无需任何同步操作
- 当其他线程尝试获取锁时，偏向锁撤销

```java
// 偏向锁适合的场景
public void singleThreadAccess() {
    synchronized (lock) {
        // 只有一个线程反复进入
    }
}
```

### 2. 轻量级锁（Lightweight Locking）

**适用场景**：多线程交替执行同步块，竞争不激烈

**原理**：
- 在当前线程栈帧中创建锁记录（Lock Record）
- 使用 CAS 将 Mark Word 复制到锁记录
- 成功则获取锁，失败则自旋或升级

```
线程栈帧               对象头
┌──────────┐         ┌──────────┐
│Lock Record│ ←────→ │Mark Word │
│ (Displaced│        │(指向Lock │
│  Mark Word)│       │  Record) │
└──────────┘         └──────────┘
```

### 3. 重量级锁（Heavyweight Locking）

**适用场景**：多线程同时竞争，自旋消耗过大

**原理**：
- 依赖操作系统的 Mutex Lock
- 线程阻塞和唤醒需要用户态和内核态切换
- 开销较大

```
┌─────────────────────────────────┐
│           Monitor               │
├─────────────────────────────────┤
│ Owner: 当前持有锁的线程          │
│ EntryList: 阻塞等待的线程队列    │
│ WaitSet: 调用wait()的线程队列   │
└─────────────────────────────────┘
```

## 锁升级流程图

```
                    ┌─────────────┐
                    │    无锁     │
                    └──────┬──────┘
                           │ 线程A访问
                           ▼
                    ┌─────────────┐
                    │   偏向锁    │ ← 记录线程A的ID
                    └──────┬──────┘
                           │ 线程B尝试获取
                           ▼
                    ┌─────────────┐
                    │  轻量级锁   │ ← CAS竞争
                    └──────┬──────┘
                           │ 自旋失败/竞争激烈
                           ▼
                    ┌─────────────┐
                    │  重量级锁   │ ← 操作系统Mutex
                    └─────────────┘
```

## JVM 相关参数

```bash

# 衍生問題

- (待補充)
