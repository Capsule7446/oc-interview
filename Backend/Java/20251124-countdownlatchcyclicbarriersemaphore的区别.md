---
aliases:
  - "CountDownLatch、CyclicBarrier、Semaphore的区别？"
group: "Java"
subGroup: "并发编程"
scope: "理论考题"
tags: []
level: "Mid"
status: "未驗證"
date: 2025-11-24
---

# 問題

> CountDownLatch、CyclicBarrier、Semaphore的区别？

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

## 概览对比

| 特性 | CountDownLatch | CyclicBarrier | Semaphore |
|------|----------------|---------------|-----------|
| 作用 | 等待一组事件完成 | 等待一组线程到达屏障点 | 控制并发访问数量 |
| 计数方式 | 递减到0 | 递减到0后重置 | 获取/释放 |
| 重用性 | 一次性 | 可循环使用 | 可重复使用 |
| 触发方式 | countDown() | await() | acquire()/release() |

## CountDownLatch（倒计时门栓）

**场景：** 主线程等待多个子任务完成

```java
// 等待3个任务完成
CountDownLatch latch = new CountDownLatch(3);

// 工作线程
for (int i = 0; i < 3; i++) {
    final int taskId = i;
    new Thread(() -> {
        try {
            System.out.println("任务 " + taskId + " 执行中...");
            Thread.sleep(1000);
            System.out.println("任务 " + taskId + " 完成");
        } catch (InterruptedException e) {
            e.printStackTrace();
        } finally {
            latch.countDown();  // 计数减1
        }
    }).start();
}

// 主线程等待
System.out.println("主线程等待所有任务完成...");
latch.await();  // 阻塞直到计数为0
System.out.println("所有任务完成，继续执行");
```

**特点：**
- 计数只能递减，不能重置
- 一次性使用，用完即弃
- 适合"一等多"场景

## CyclicBarrier（循环屏障）

**场景：** 多个线程相互等待，到达同一点后一起继续

```java
// 3个线程到达屏障点后继续
CyclicBarrier barrier = new CyclicBarrier(3, () -> {
    System.out.println("所有线程到达屏障点，开始下一阶段");
});

for (int i = 0; i < 3; i++) {
    final int threadId = i;
    new Thread(() -> {
        try {
            System.out.println("线程 " + threadId + " 准备阶段1");
            Thread.sleep(1000 * threadId);
            System.out.println("线程 " + threadId + " 到达屏障点");
            barrier.await();  // 等待其他线程

            System.out.println("线程 " + threadId + " 执行阶段2");
            Thread.sleep(1000);
            barrier.await();  // 可重复使用

            System.out.println("线程 " + threadId + " 完成");
        } catch (Exception e) {
            e.printStackTrace();
        }
    }).start();
}
```

**特点：**
- 可循环使用（计数自动重置）
- 可指定到达屏障后的回调动作
- 适合"多等多"场景

## Semaphore（信号量）

**场景：** 限制并发访问资源的线程数

```java
// 最多允许3个线程同时访问
Semaphore semaphore = new Semaphore(3);

for (int i = 0; i < 10; i++) {
    final int threadId = i;
    new Thread(() -> {
        try {
            semaphore.acquire();  // 获取许可
            System.out.println("线程 " + threadId + " 获取许可，开始执行");
            Thread.sleep(2000);  // 模拟业务处理
            System.out.println("线程 " + threadId + " 执行完毕");
        } catch (InterruptedException e) {
            e.printStackTrace();
        } finally {
            semaphore.release();  // 释放许可
        }
    }).start();
}
```

**高级用法：**

```java
Semaphore semaphore = new Semaphore(10);

// 尝试获取，带超时
if (semaphore.tryAcquire(1, TimeUnit.SECONDS)) {
    try {
        // 业务逻辑
    } finally {
        semaphore.release();
    }
} else {
    // 获取失败处理
}

// 一次获取多个许可
semaphore.acquire(3);  // 获取3个许可
semaphore.release(3);  // 释放3个许可

// 公平信号量
Semaphore fairSemaphore = new Semaphore(10, true);
```

## 实际应用场景

### CountDownLatch 场景

```java
// 服务启动：等待所有组件初始化完成
public class ServiceStarter {
    private CountDownLatch latch = new CountDownLatch(3);

    public void start() throws InterruptedException {
        startDatabase();
        startCache();
        startMessageQueue();

        latch.await();  // 等待所有组件就绪
        System.out.println("服务启动完成");
    }

    private void startDatabase() {
        new Thread(() -> {
            // 初始化数据库连接
            latch.countDown();
        }).start();
    }
    // ...
}
```

### CyclicBarrier 场景

```java
// 多线程分段计算
public class ParallelCalculator {
    private CyclicBarrier barrier;
    private int[] partialResults;

    public int calculate(int[][] data) throws Exception {
        int threads = data.length;
        partialResults = new int[threads];
        barrier = new CyclicBarrier(threads, this::mergeResults);

        for (int i = 0; i < threads; i++) {
            final int index = i;
            new Thread(() -> {
                partialResults[index] = computePartial(data[index]);
                barrier.await();  // 等待所有计算完成
            }).start();
        }
        // ...
    }
}
```

### Semaphore 场景

```java
// 数据库连接池
public class ConnectionPool {
    private final Semaphore semaphore;
    private final List<Connection> connections;

    public ConnectionPool(int poolSize) {
        this.semaphore = new Semaphore(poolSize);
        this.connections = new ArrayList<>(poolSize);
        // 初始化连接...
    }

    public Connection getConnection() throws InterruptedException {
        semaphore.acquire();  // 获取许可
        return getAvailableConnection();
    }

    public void releaseConnection(Connection conn) {
        returnConnection(conn);
        semaphore.release();  // 释放许可
    }
}
```

## 总结图示

```
CountDownLatch:
主线程 ──────────────▶ await() ──────────▶ 继续
                         ▲
子任务1 ───▶ countDown() ─┤
子任务2 ───▶ countDown() ─┤
子任务3 ───▶ countDown() ─┘

CyclicBarrier:
线程1 ───▶ await() ───┐
线程2 ───▶ await() ───┼───▶ 回调 ───▶ 所有线程继续
线程3 ───▶ await() ───┘

Semaphore:
                  ┌── 获取许可 ──▶ 执行 ──▶ 释放许可 ──┐
线程池 ──▶ 许可数:3 ├── 获取许可 ──▶ 执行 ──▶ 释放许可 ──┤
                  ├── 获取许可 ──▶ 执行 ──▶ 释放许可 ──┤
                  └── 等待许可... ◀──────────────────┘
```

# 衍生問題

- (待補充)
