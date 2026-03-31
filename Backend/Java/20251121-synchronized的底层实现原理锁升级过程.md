---
aliases:
  - "synchronized的底层实现原理？锁升级过程？"
group: "Java"
subGroup: "并发编程"
scope: "理论考题"
tags: []
level: "Senior"
status: "未驗證"
date: 2025-11-21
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

## 一、synchronized基本概念

synchronized是Java提供的内置锁机制，用于实现线程同步，保证多线程环境下的数据安全。

### 使用方式

```java
// 1. 修饰实例方法
public synchronized void method() {
    // 锁对象是this
}

// 2. 修饰静态方法
public static synchronized void staticMethod() {
    // 锁对象是当前类的Class对象
}

// 3. 修饰代码块
public void method() {
    synchronized (obj) {
        // 锁对象是obj
    }
}
```

## 二、底层实现原理

### 1. 字节码层面

synchronized通过`monitorenter`和`monitorexit`指令实现。

```java
public void syncMethod() {
    synchronized (this) {
        System.out.println("hello");
    }
}
```

**字节码**：
```
0: aload_0
1: dup
2: astore_1
3: monitorenter         // 获取锁
4: getstatic     #2     // System.out
7: ldc           #3     // "hello"
9: invokevirtual #4     // println
12: aload_1
13: monitorexit         // 释放锁
14: goto          22
17: astore_2
18: aload_1
19: monitorexit         // 异常时释放锁
20: aload_2
21: athrow
22: return
```

**关键点**：
- `monitorenter`：尝试获取对象的monitor锁
- `monitorexit`：释放monitor锁
- 编译器会确保无论正常退出还是异常退出，都会释放锁

### 2. JVM层面 - Monitor对象

每个Java对象都关联一个Monitor对象，Monitor是实现同步的基础。

```
ObjectMonitor结构（C++实现）：

ObjectMonitor() {
    _count        = 0;      // 记录锁的重入次数
    _waiters      = 0;      // 等待线程数
    _recursions   = 0;      // 锁的重入次数
    _owner        = NULL;   // 持有锁的线程
    _WaitSet      = NULL;   // 等待队列（调用wait()的线程）
    _EntryList    = NULL;   // 阻塞队列（等待获取锁的线程）
}
```

**Monitor工作流程**：

```
                   获取锁成功
         ┌──────────────────────┐
         │                      ▼
    [EntryList]  ──────>  [Owner Thread]
    等待获取锁              持有锁的线程
         ▲                      │
         │                      │ wait()
         │                      ▼
         │                 [WaitSet]
         │                 等待被notify()
         │                      │
         └──────────────────────┘
              notify()/notifyAll()
```

## 三、对象头与锁标识

### Java对象内存布局

```
┌─────────────────────────────────────┐
│          对象头（Object Header）      │
├─────────────────────────────────────┤
│     Mark Word（标记字段）             │  - 存储锁信息
│     8 bytes (64位虚拟机)              │
├─────────────────────────────────────┤
│     Klass Pointer（类型指针）         │  - 指向类元数据
│     4/8 bytes                        │
├─────────────────────────────────────┤
│          实例数据                     │
├─────────────────────────────────────┤
│          对齐填充                     │
└─────────────────────────────────────┘
```

### Mark Word结构（64位JVM）

Mark Word根据锁状态存储不同的信息：

| 锁状态 | 25bit | 31bit | 1bit | 4bit | 1bit(偏向) | 2bit(锁标志) |
|--------|-------|-------|------|------|-----------|------------|
| 无锁态 | unused | hashcode | unused | age | 0 | 01 |
| 偏向锁 | thread ID | epoch | unused | age | 1 | 01 |
| 轻量级锁 | 指向栈中锁记录的指针 | | | | | 00 |
| 重量级锁 | 指向Monitor对象的指针 | | | | | 10 |
| GC标记 | | | | | | 11 |

**关键字段**：
- **锁标志位**：00（轻量级锁）、01（无锁或偏向锁）、10（重量级锁）、11（GC标记）
- **是否偏向锁**：1表示偏向锁，0表示无锁
- **线程ID**：偏向锁模式下，记录持有锁的线程ID
- **指针**：指向锁记录（轻量级锁）或Monitor对象（重量级锁）

## 四、锁升级过程

JDK 6对synchronized进行了优化，引入了锁升级机制：**偏向锁 → 轻量级锁 → 重量级锁**

### 1. 偏向锁（Biased Locking）

**设计思想**：大多数情况下，锁不存在竞争，总是由同一个线程多次获得。

**工作原理**：
1. 线程第一次获取锁时，在对象头的Mark Word中记录线程ID
2. 该线程再次进入同步块时，检查Mark Word中的线程ID是否是自己
3. 如果是，直接获取锁，无需CAS操作

```java
// 偏向锁场景示例
public class BiasedLockDemo {
    private int count = 0;

    public synchronized void increment() {
        count++;  // 单线程反复调用，使用偏向锁
    }

    public static void main(String[] args) {
        BiasedLockDemo demo = new BiasedLockDemo();
        for (int i = 0; i < 1000000; i++) {
            demo.increment();  // 始终是同一个线程
        }
    }
}
```

**偏向锁撤销**：
- 当有其他线程尝试获取锁时，偏向锁撤销，升级为轻量级锁
- 撤销需要等待全局安全点（STW）

### 2. 轻量级锁（Lightweight Locking）

**设计思想**：线程交替执行同步块，不存在实际竞争。

**工作原理**：
1. 线程在栈帧中创建锁记录（Lock Record）
2. 使用CAS操作尝试将对象头的Mark Word替换为指向锁记录的指针
3. 成功则获取轻量级锁，失败则自旋重试
4. 自旋一定次数后，升级为重量级锁

```
线程栈                    对象头
┌──────────┐            ┌──────────┐
│Lock Record│ <─────CAS──│Mark Word │
│  (拷贝)   │            │(指向LR)  │
└──────────┘            └──────────┘
```

```java
// 轻量级锁场景示例
public class LightweightLockDemo {
    private Object lock = new Object();

    public void method() {
        synchronized (lock) {
            // 线程交替执行，很少同时竞争
        }
    }

    public static void main(String[] args) throws Exception {
        LightweightLockDemo demo = new LightweightLockDemo();

        // 线程1
        new Thread(() -> {
            for (int i = 0; i < 100; i++) {
                demo.method();
                try { Thread.sleep(10); } catch (Exception e) {}
            }
        }).start();

        // 线程2
        new Thread(() -> {
            for (int i = 0; i < 100; i++) {
                demo.method();
                try { Thread.sleep(10); } catch (Exception e) {}
            }
        }).start();
    }
}
```

**轻量级锁的自旋**：
- 自旋：线程不放弃CPU，循环等待锁释放
- JDK 6引入自适应自旋：根据历史自旋成功率动态调整自旋次数
- 自旋失败后升级为重量级锁

### 3. 重量级锁（Heavyweight Locking）

**设计思想**：存在激烈的锁竞争，线程需要阻塞等待。

**工作原理**：
1. 升级为重量级锁后，Mark Word指向Monitor对象
2. 竞争失败的线程进入Monitor的EntryList阻塞队列
3. 线程通过操作系统的互斥量（mutex）实现阻塞和唤醒
4. 涉及用户态和内核态的切换，开销较大

```java
// 重量级锁场景示例
public class HeavyweightLockDemo {
    private Object lock = new Object();

    public void method() {
        synchronized (lock) {
            try {
                Thread.sleep(100);  // 持有锁时间长
            } catch (InterruptedException e) {
                e.printStackTrace();
            }
        }
    }

    public static void main(String[] args) {
        HeavyweightLockDemo demo = new HeavyweightLockDemo();

        // 创建多个线程同时竞争锁
        for (int i = 0; i < 10; i++) {
            new Thread(() -> {
                for (int j = 0; j < 100; j++) {
                    demo.method();
                }
            }).start();
        }
    }
}
```

## 五、锁升级流程图

```
        初始状态
          │
          ▼
    ┌──────────┐
    │ 无锁状态  │
    └──────────┘
          │
          │ 第一个线程获取锁
          ▼
    ┌──────────┐
    │ 偏向锁    │  ◄─── 只有一个线程访问
    └──────────┘
          │
          │ 其他线程竞争
          ▼
    ┌──────────┐
    │ 轻量级锁  │  ◄─── 线程交替执行，无实际竞争
    └──────────┘       自旋等待
          │
          │ 自旋失败或竞争激烈
          ▼
    ┌──────────┐
    │ 重量级锁  │  ◄─── 激烈竞争，线程阻塞
    └──────────┘
```

**注意**：锁只能升级，不能降级（为了提高效率）。

## 六、锁优化技术

### 1. 锁消除（Lock Elimination）

JIT编译器在运行时，如果检测到不可能存在共享数据竞争，就会自动消除锁。

```java
public String concatString(String s1, String s2) {
    StringBuffer sb = new StringBuffer();  // 局部变量，不会逃逸
    sb.append(s1);  // StringBuffer.append()是synchronized的
    sb.append(s2);  // 但这里的sb不会被其他线程访问
    return sb.toString();
}
// JIT会消除StringBuffer内部的锁
```

### 2. 锁粗化（Lock Coarsening）

如果检测到连续的同步块锁定同一个对象，会将多个同步块合并为一个。

```java
// 优化前
public void method() {
    synchronized (lock) { operation1(); }
    synchronized (lock) { operation2(); }
    synchronized (lock) { operation3(); }
}

// 优化后
public void method() {
    synchronized (lock) {
        operation1();
        operation2();
        operation3();
    }
}
```

### 3. 自适应自旋（Adaptive Spinning）

根据前一次在同一个锁上的自旋时间和锁拥有者的状态，动态调整自旋次数。

### 4. 锁分离（Lock Splitting）

将一个锁分成多个锁，减少锁竞争。

```java
// 读写锁分离
private ReadWriteLock rwLock = new ReentrantReadWriteLock();

public void read() {
    rwLock.readLock().lock();
    try {
        // 读操作
    } finally {
        rwLock.readLock().unlock();
    }
}

public void write() {
    rwLock.writeLock().lock();
    try {
        // 写操作
    } finally {
        rwLock.writeLock().unlock();
    }
}
```

## 七、synchronized vs ReentrantLock

| 特性 | synchronized | ReentrantLock |
|------|-------------|---------------|
| 层次 | JVM层面，基于monitor | API层面，基于AQS |
| 可中断 | 不可中断 | 可中断（lockInterruptibly） |
| 公平性 | 非公平 | 可选公平/非公平 |
| 绑定多个条件 | 不支持 | 支持（Condition） |
| 释放锁 | 自动释放 | 手动释放（必须在finally中） |
| 性能 | JDK 6优化后与ReentrantLock相当 | 略高（高竞争场景） |
| 使用简便性 | 简单 | 复杂（需手动释放） |

## 扩展问题

**Q1: 为什么要引入偏向锁和轻量级锁？**
A:
- 在大多数情况下，锁不存在多线程竞争
- 重量级锁涉及操作系统互斥量，需要用户态和内核态切换，开销大
- 偏向锁和轻量级锁通过CAS避免了重量级锁的开销

**Q2: 什么情况下synchronized性能较差？**
A:
1. 锁竞争激烈，频繁升级为重量级锁
2. 锁粒度太大，持有锁时间过长
3. 在循环中频繁加锁释放锁

**Q3: 如何避免synchronized的性能问题？**
A:
1. 减小锁粒度：只锁定必要的代码
2. 减少持有锁的时间
3. 使用更细粒度的锁（如分段锁）
4. 考虑使用Lock或无锁算法

**Q4: synchronized可以被继承吗？**
A: 不可以。子类重写父类的synchronized方法，不会自动synchronized，需要显式声明。

## 实际应用

1. **单例模式**：使用synchronized实现懒汉式单例
2. **生产者消费者**：使用synchronized + wait/notify
3. **线程安全集合**：如Hashtable使用synchronized
4. **计数器**：简单的累加操作

**最佳实践**：
- 优先使用JUC包中的工具类（如ReentrantLock、CountDownLatch）
- 锁粒度尽可能小
- 避免在锁内执行耗时操作
- 尽量使用无锁算法（CAS）

# 衍生問題

- (待補充)
