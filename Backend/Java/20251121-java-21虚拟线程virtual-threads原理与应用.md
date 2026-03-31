---
aliases:
  - "Java 21虚拟线程（Virtual Threads）原理与应用？"
group: "Java"
subGroup: "Java21新特性"
scope: "理论考题"
tags: []
level: "Senior"
status: "未驗證"
date: 2025-11-21
---

# 問題

> Java 21虚拟线程（Virtual Threads）原理与应用？

# 出題意圖

(待補充)

# 相似題目

- [[20251121-工厂模式详解简单工厂工厂方法抽象工厂]]
- [[20251121-hashmap底层原理详解jdk7-vs-jdk8]]
- [[20251124-concurrenthashmap的实现原理jdk7-vs-jdk8]]

# 思路

## 核心困難

(待補充)

## 核心思路

(待補充)

## 整體思路

(待補充)

# 答案

## 一、什么是虚拟线程？

### 背景

在Java 21之前，Java的线程模型是**1:1映射**，即一个Java线程对应一个操作系统线程（平台线程）。

**传统线程的问题**：
```java
// 创建10000个线程
for (int i = 0; i < 10000; i++) {
    new Thread(() -> {
        // 执行任务
        doWork();
    }).start();
}
// 问题：创建10000个OS线程，消耗大量内存（每个线程约1MB栈空间）
// 结果：系统可能OOM或性能急剧下降
```

**资源消耗**：
- 每个平台线程：约1MB栈内存
- 10000个线程：约10GB内存
- 线程创建和上下文切换开销大

### 虚拟线程的定义

**Virtual Threads**（虚拟线程）是Java 21正式发布的轻量级线程实现，由JVM管理和调度，而非操作系统。

**特点**：
- **极轻量**：每个虚拟线程仅占用约2KB内存
- **海量并发**：可以创建数百万个虚拟线程
- **简化编程**：使用传统的同步编程模型，无需回调
- **JVM调度**：由JVM而非OS负责调度

```java
// Java 21创建虚拟线程
Thread.ofVirtual().start(() -> {
    // 执行任务
    doWork();
});

// 创建100万个虚拟线程，内存占用仅约2GB
for (int i = 0; i < 1_000_000; i++) {
    Thread.ofVirtual().start(() -> {
        doWork();
    });
}
```

## 二、虚拟线程的实现原理

### M:N调度模型

虚拟线程采用**M:N调度模型**：
- M个虚拟线程映射到N个平台线程（载体线程，Carrier Thread）
- N远小于M（如100万虚拟线程可能只需要几十个平台线程）

```
虚拟线程（百万级）
    VT1  VT2  VT3  VT4  VT5  VT6  VT7  VT8  ...
    │    │    │    │    │    │    │    │
    └────┴────┼────┼────┼────┼────┴────┘
              │    │    │    │
              ▼    ▼    ▼    ▼
    平台线程（几十个）
    Carrier1  Carrier2  Carrier3  Carrier4
         │         │         │         │
         └─────────┴─────────┴─────────┘
                     ▼
              操作系统线程
```

### 核心概念

#### 1. Carrier Thread（载体线程）

**定义**：运行虚拟线程的平台线程。

```java
// 虚拟线程在Carrier线程上执行
VirtualThread vt = Thread.ofVirtual().unstarted(() -> {
    System.out.println("Virtual thread on carrier: "
        + Thread.currentThread());
});
vt.start();

// 输出：Virtual thread on carrier: ForkJoinPool-1-worker-1
```

**特点**：
- 虚拟线程运行时，必须挂载（mount）到Carrier线程上
- Carrier线程通常来自ForkJoinPool
- 一个Carrier可以运行多个虚拟线程（分时复用）

#### 2. Mount和Unmount（挂载与卸载）

**挂载（Mount）**：虚拟线程被分配到Carrier线程上运行

**卸载（Unmount）**：虚拟线程遇到阻塞时，从Carrier线程上移除

```
虚拟线程执行流程：

1. VirtualThread创建
     ↓
2. Mount到Carrier线程
     ↓
3. 执行业务代码
     ↓
4. 遇到阻塞操作（如I/O）
     ↓
5. Unmount，释放Carrier
     ↓
6. 阻塞结束，等待重新Mount
     ↓
7. Mount到空闲的Carrier
     ↓
8. 继续执行
```

**示例**：
```java
Thread.ofVirtual().start(() -> {
    System.out.println("1. 开始执行");

    // 阻塞操作（如网络请求）
    try {
        Thread.sleep(1000);  // 虚拟线程会Unmount
    } catch (InterruptedException e) {
        e.printStackTrace();
    }

    System.out.println("2. 继续执行");  // 重新Mount后继续
});
```

#### 3. Continuation（延续）

**定义**：虚拟线程的执行状态保存机制。

```java
// 简化的Continuation概念
class VirtualThread {
    private Continuation continuation;  // 保存执行状态

    void run() {
        continuation.run();  // 执行

        // 遇到阻塞
        continuation.yield();  // 保存状态，释放Carrier

        // 阻塞结束
        continuation.run();  // 从保存点恢复
    }
}
```

**工作原理**：
- 虚拟线程Unmount时，JVM保存其执行状态（栈帧、局部变量等）到堆内存
- 重新Mount时，恢复执行状态
- 对应用代码透明，无需修改

### 调度流程图

```
┌─────────────────────────────────────────────┐
│          Virtual Thread Pool                │
│  VT1(Ready)  VT2(Running)  VT3(Blocked)     │
└─────────────────────────────────────────────┘
         │            │            │
         │ ┌──────────┘            │
         │ │                       │
         ▼ ▼                       ▼
┌──────────────────┐     ┌─────────────────┐
│  Carrier Thread1 │     │ Wait for I/O    │
│   (ForkJoinPool) │     │  completion     │
└──────────────────┘     └─────────────────┘
         │                       │
         │                       │ I/O完成
         │                       ▼
         │              VT3 → Ready Queue
         │                       │
         └───────────────────────┘
                Mount
```

## 三、虚拟线程的使用方式

### 1. 基本创建方式

```java
// 方式1：Thread.ofVirtual()
Thread thread = Thread.ofVirtual().start(() -> {
    System.out.println("Hello from virtual thread!");
});

// 方式2：Thread.Builder
Thread thread = Thread.ofVirtual()
    .name("my-virtual-thread")
    .unstarted(() -> {
        System.out.println("Virtual thread");
    });
thread.start();

// 方式3：使用Executors
ExecutorService executor = Executors.newVirtualThreadPerTaskExecutor();
executor.submit(() -> {
    System.out.println("Task in virtual thread");
});
```

### 2. 虚拟线程 vs 平台线程对比

```java
public class ComparisonDemo {

    public static void main(String[] args) throws Exception {
        // 平台线程：创建10000个线程会很慢且消耗大量内存
        testPlatformThreads();

        // 虚拟线程：创建100万个线程几乎没有压力
        testVirtualThreads();
    }

    // 平台线程测试
    static void testPlatformThreads() {
        long start = System.currentTimeMillis();

        for (int i = 0; i < 10000; i++) {
            Thread.ofPlatform().start(() -> {
                try {
                    Thread.sleep(1000);
                } catch (InterruptedException e) {
                    e.printStackTrace();
                }
            });
        }

        long end = System.currentTimeMillis();
        System.out.println("平台线程耗时: " + (end - start) + "ms");
        // 输出：平台线程耗时: 约5000ms
    }

    // 虚拟线程测试
    static void testVirtualThreads() {
        long start = System.currentTimeMillis();

        for (int i = 0; i < 1_000_000; i++) {
            Thread.ofVirtual().start(() -> {
                try {
                    Thread.sleep(1000);
                } catch (InterruptedException e) {
                    e.printStackTrace();
                }
            });
        }

        long end = System.currentTimeMillis();
        System.out.println("虚拟线程耗时: " + (end - start) + "ms");
        // 输出：虚拟线程耗时: 约2000ms
    }
}
```

### 3. Structured Concurrency（结构化并发）

Java 21引入的结构化并发API，与虚拟线程配合使用：

```java
public class StructuredConcurrencyDemo {

    record UserInfo(String name, int age) {}
    record OrderInfo(String orderId, double amount) {}

    public void fetchUserData(String userId) throws Exception {
        // 使用StructuredTaskScope管理并发任务
        try (var scope = new StructuredTaskScope.ShutdownOnFailure()) {

            // 并发执行多个任务
            Supplier<UserInfo> userTask = scope.fork(() -> fetchUser(userId));
            Supplier<OrderInfo> orderTask = scope.fork(() -> fetchOrder(userId));

            // 等待所有任务完成
            scope.join();
            scope.throwIfFailed();

            // 获取结果
            UserInfo user = userTask.get();
            OrderInfo order = orderTask.get();

            System.out.println("User: " + user + ", Order: " + order);
        }
    }

    private UserInfo fetchUser(String userId) throws Exception {
        Thread.sleep(100);  // 模拟I/O操作
        return new UserInfo("张三", 25);
    }

    private OrderInfo fetchOrder(String userId) throws Exception {
        Thread.sleep(200);  // 模拟I/O操作
        return new OrderInfo("ORDER-001", 99.9);
    }
}
```

## 四、虚拟线程的优势与限制

### 优势

#### 1. 极高的并发能力

```java
// 传统线程池：受限于核心数
ExecutorService executor = Executors.newFixedThreadPool(
    Runtime.getRuntime().availableProcessors()
);
// 最多并发8-16个任务（根据CPU核心数）

// 虚拟线程：可以并发百万级任务
ExecutorService executor = Executors.newVirtualThreadPerTaskExecutor();
// 可以并发100万+任务
```

#### 2. 简化异步编程

```java
// 传统异步编程（回调地狱）
fetchUserAsync(userId, user -> {
    fetchOrderAsync(user.getId(), order -> {
        processPaymentAsync(order, payment -> {
            sendNotificationAsync(payment, result -> {
                // 回调嵌套，难以维护
            });
        });
    });
});

// 虚拟线程（同步写法）
Thread.ofVirtual().start(() -> {
    User user = fetchUser(userId);      // 同步调用，但不阻塞Carrier
    Order order = fetchOrder(user.getId());
    Payment payment = processPayment(order);
    sendNotification(payment);
    // 代码清晰，易于维护
});
```

#### 3. 提升吞吐量

**I/O密集型场景**：
```java
// 处理10000个HTTP请求

// 平台线程池（线程数=核心数）
ExecutorService executor = Executors.newFixedThreadPool(10);
// 每次只能处理10个请求，其他请求在队列中等待
// 吞吐量：约100 req/s

// 虚拟线程
ExecutorService executor = Executors.newVirtualThreadPerTaskExecutor();
// 可以同时处理10000个请求
// 吞吐量：约1000+ req/s（提升10倍）
```

### 限制与注意事项

#### 1. synchronized会导致Pinning

**问题**：虚拟线程在synchronized块中无法Unmount

```java
// 不推荐：使用synchronized
synchronized (lock) {
    // I/O操作
    readFromSocket();  // 虚拟线程无法Unmount，Carrier被阻塞
}

// 推荐：使用ReentrantLock
ReentrantLock lock = new ReentrantLock();
lock.lock();
try {
    readFromSocket();  // 虚拟线程可以Unmount
} finally {
    lock.unlock();
}
```

**原因**：
- synchronized是JVM内置锁，实现在JVM层
- 虚拟线程Unmount需要修改synchronized的语义
- 未来版本可能会优化

#### 2. 不适合CPU密集型任务

```java
// CPU密集型任务：计算素数
public boolean isPrime(int n) {
    for (int i = 2; i <= Math.sqrt(n); i++) {
        if (n % i == 0) return false;
    }
    return true;
}

// 不推荐：使用虚拟线程
Thread.ofVirtual().start(() -> {
    isPrime(100000007);  // CPU计算，无I/O阻塞
    // 虚拟线程无法Unmount，浪费Carrier线程
});

// 推荐：使用平台线程或ForkJoinPool
ForkJoinPool.commonPool().submit(() -> {
    isPrime(100000007);
});
```

#### 3. ThreadLocal的使用

```java
// 虚拟线程支持ThreadLocal，但需谨慎使用
ThreadLocal<String> threadLocal = new ThreadLocal<>();

// 问题：100万个虚拟线程，100万个ThreadLocal变量
for (int i = 0; i < 1_000_000; i++) {
    Thread.ofVirtual().start(() -> {
        threadLocal.set("value");  // 占用内存
        // ...
        threadLocal.remove();  // 必须手动清理
    });
}

// 推荐：使用Scoped Values（Java 21 Preview）
private static final ScopedValue<String> CONTEXT = ScopedValue.newInstance();

ScopedValue.where(CONTEXT, "value").run(() -> {
    // 自动清理，无内存泄漏
    String value = CONTEXT.get();
});
```

## 五、实际应用场景

### 场景1：高并发Web服务

```java
@RestController
public class UserController {

    @GetMapping("/users/{id}")
    public User getUser(@PathVariable String id) {
        // Spring Boot 3.2+支持虚拟线程
        // 每个请求使用一个虚拟线程处理

        // 调用数据库
        User user = userRepository.findById(id);

        // 调用第三方API
        UserDetails details = thirdPartyService.fetchDetails(id);

        return mergeUserData(user, details);
    }
}

// 配置虚拟线程（Spring Boot 3.2+）
// application.properties
// spring.threads.virtual.enabled=true
```

### 场景2：批量数据处理

```java
public class DataProcessor {

    public void processBatch(List<String> ids) {
        ExecutorService executor = Executors.newVirtualThreadPerTaskExecutor();

        // 并发处理100万条数据
        List<Future<Result>> futures = ids.stream()
            .map(id -> executor.submit(() -> processData(id)))
            .toList();

        // 等待所有任务完成
        for (Future<Result> future : futures) {
            Result result = future.get();
            // 处理结果
        }

        executor.shutdown();
    }

    private Result processData(String id) {
        // 读取数据（I/O操作）
        Data data = fetchFromDatabase(id);

        // 调用API（I/O操作）
        Result result = callExternalApi(data);

        return result;
    }
}
```

### 场景3：WebSocket连接管理

```java
@ServerEndpoint("/chat")
public class ChatWebSocket {

    private static final Set<Session> sessions = new ConcurrentHashSet<>();

    @OnOpen
    public void onOpen(Session session) {
        sessions.add(session);

        // 为每个连接创建虚拟线程处理心跳
        Thread.ofVirtual().start(() -> {
            while (session.isOpen()) {
                try {
                    Thread.sleep(30000);  // 30秒心跳
                    session.getBasicRemote().sendText("PING");
                } catch (Exception e) {
                    break;
                }
            }
        });
    }

    @OnMessage
    public void onMessage(String message, Session session) {
        // 广播消息给所有连接（虚拟线程并发处理）
        ExecutorService executor = Executors.newVirtualThreadPerTaskExecutor();
        sessions.forEach(s -> {
            executor.submit(() -> {
                try {
                    s.getBasicRemote().sendText(message);
                } catch (IOException e) {
                    e.printStackTrace();
                }
            });
        });
    }
}
```

## 六、性能对比与最佳实践

### 性能测试

```java
public class PerformanceTest {

    public static void main(String[] args) throws Exception {
        int numTasks = 100_000;

        // 测试1：平台线程池
        long start1 = System.currentTimeMillis();
        testWithThreadPool(numTasks);
        long end1 = System.currentTimeMillis();
        System.out.println("线程池耗时: " + (end1 - start1) + "ms");

        // 测试2：虚拟线程
        long start2 = System.currentTimeMillis();
        testWithVirtualThreads(numTasks);
        long end2 = System.currentTimeMillis();
        System.out.println("虚拟线程耗时: " + (end2 - start2) + "ms");
    }

    static void testWithThreadPool(int numTasks) throws Exception {
        ExecutorService executor = Executors.newFixedThreadPool(200);
        CountDownLatch latch = new CountDownLatch(numTasks);

        for (int i = 0; i < numTasks; i++) {
            executor.submit(() -> {
                try {
                    Thread.sleep(100);  // 模拟I/O
                } catch (InterruptedException e) {
                    e.printStackTrace();
                } finally {
                    latch.countDown();
                }
            });
        }

        latch.await();
        executor.shutdown();
    }

    static void testWithVirtualThreads(int numTasks) throws Exception {
        CountDownLatch latch = new CountDownLatch(numTasks);

        for (int i = 0; i < numTasks; i++) {
            Thread.ofVirtual().start(() -> {
                try {
                    Thread.sleep(100);  // 模拟I/O
                } catch (InterruptedException e) {
                    e.printStackTrace();
                } finally {
                    latch.countDown();
                }
            });
        }

        latch.await();
    }
}

// 结果：
// 线程池耗时: 约50000ms
// 虚拟线程耗时: 约1000ms
// 性能提升：50倍
```

### 最佳实践

#### 1. 抛弃线程池思维

```java
// 传统方式：复用线程池
ExecutorService executor = Executors.newFixedThreadPool(100);
executor.submit(task);

// 虚拟线程：用完即扔
Thread.ofVirtual().start(task);
// 虚拟线程创建成本极低，无需池化
```

#### 2. 避免synchronized

```java
// 不推荐
synchronized (this) {
    doIoOperation();
}

// 推荐
ReentrantLock lock = new ReentrantLock();
lock.lock();
try {
    doIoOperation();
} finally {
    lock.unlock();
}
```

#### 3. 适用场景选择

```
I/O密集型 → 虚拟线程
CPU密集型 → 平台线程/ForkJoinPool
混合型 → 根据比例选择
```

## 扩展问题

**Q1: 虚拟线程和协程的区别？**
A:
- 虚拟线程：JVM实现，对应用透明，使用Thread API
- 协程（Kotlin）：语言级实现，需要suspend关键字

**Q2: 虚拟线程会完全替代平台线程吗？**
A: 不会。CPU密集型任务仍需平台线程。虚拟线程更适合I/O密集型场景。

**Q3: 如何监控虚拟线程？**
A:
```java
// JFR（Java Flight Recorder）支持虚拟线程
// 可以查看虚拟线程的创建、挂载、卸载等事件
jcmd <pid> JFR.start name=virtual-threads settings=profile
```

**Q4: Spring Boot如何启用虚拟线程？**
A:
```properties

# 衍生問題

- (待補充)
