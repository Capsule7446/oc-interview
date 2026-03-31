---
aliases:
  - "Java 21作用域值（Scoped Values）详解"
group: "Java"
subGroup: "Java21新特性"
scope: "理论考题"
tags: []
level: "Senior"
status: "未驗證"
date: 2025-11-21
---

# 問題

> Java 21作用域值（Scoped Values）详解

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

## 一、Scoped Values概述

### 什么是Scoped Values？

**Scoped Values**（作用域值，JEP 506）是Java 21引入的预览特性，提供一种**安全且高效**的方式在方法之间共享不可变数据，而无需使用方法参数。

**官方定义**：
> A scoped value is a container object that allows a data value to be safely and efficiently shared by a method with its direct and indirect callees within the same thread, and with child threads, without resorting to method parameters.

### 为什么需要Scoped Values？

#### ThreadLocal的问题

```java
// ThreadLocal的传统用法
public class UserContext {
    private static final ThreadLocal<String> currentUser = new ThreadLocal<>();

    public static void setUser(String user) {
        currentUser.set(user);  // 可变，不安全
    }

    public static String getUser() {
        return currentUser.get();
    }

    public static void clear() {
        currentUser.remove();  // 容易忘记清理，导致内存泄漏
    }
}

// 使用
UserContext.setUser("alice");
try {
    processRequest();  // 内部方法可以访问用户信息
} finally {
    UserContext.clear();  // 必须手动清理
}
```

**ThreadLocal的缺点**：
1. **可变性**：可以通过`set()`方法修改，不安全
2. **生命周期不明确**：需要手动`remove()`，容易忘记
3. **内存泄漏风险**：忘记清理会导致内存泄漏
4. **虚拟线程不友好**：每个虚拟线程都有副本，百万虚拟线程会占用大量内存

#### Scoped Values的解决方案

```java
// ScopedValue的用法
public class UserContext {
    public static final ScopedValue<String> CURRENT_USER = ScopedValue.newInstance();
}

// 使用
ScopedValue.where(UserContext.CURRENT_USER, "alice")
    .run(() -> {
        processRequest();  // 内部方法可以访问
        // 作用域结束后自动清理，无需手动remove
    });
```

**Scoped Values的优势**：
1. **不可变性**：一旦绑定无法修改（没有`set()`方法）
2. **明确的生命周期**：仅在`run()`或`call()`方法体内有效
3. **自动清理**：作用域结束后自动解绑
4. **内存高效**：虚拟线程共享父线程的值，不创建副本

## 二、基本使用

### 1. 创建ScopedValue

```java
// 创建ScopedValue（通常作为静态常量）
public class RequestContext {
    // 用户ID
    public static final ScopedValue<String> USER_ID = ScopedValue.newInstance();

    // 请求ID
    public static final ScopedValue<String> REQUEST_ID = ScopedValue.newInstance();

    // 租户ID
    public static final ScopedValue<Long> TENANT_ID = ScopedValue.newInstance();
}
```

### 2. 绑定和读取值

#### 单个值绑定

```java
// 绑定值并执行
ScopedValue.where(RequestContext.USER_ID, "user-12345")
    .run(() -> {
        // 在这个作用域内可以读取值
        String userId = RequestContext.USER_ID.get();
        System.out.println("Current user: " + userId);  // user-12345

        // 调用其他方法
        processRequest();  // processRequest内部也能访问USER_ID
    });

// 作用域外无法访问
// RequestContext.USER_ID.get();  // 抛出NoSuchElementException
```

#### 多个值绑定

```java
// 链式绑定多个值
ScopedValue.where(RequestContext.USER_ID, "user-12345")
    .where(RequestContext.REQUEST_ID, "req-67890")
    .where(RequestContext.TENANT_ID, 100L)
    .run(() -> {
        // 所有值都可以访问
        String userId = RequestContext.USER_ID.get();
        String requestId = RequestContext.REQUEST_ID.get();
        Long tenantId = RequestContext.TENANT_ID.get();

        System.out.println("User: " + userId);
        System.out.println("Request: " + requestId);
        System.out.println("Tenant: " + tenantId);
    });
```

### 3. 返回值（使用call）

```java
// 使用call返回结果
String result = ScopedValue.where(RequestContext.USER_ID, "user-12345")
    .call(() -> {
        String userId = RequestContext.USER_ID.get();
        return fetchUserData(userId);
    });

System.out.println("Result: " + result);
```

### 4. 检查是否绑定

```java
ScopedValue.where(RequestContext.USER_ID, "user-12345")
    .run(() -> {
        // 检查是否绑定
        if (RequestContext.USER_ID.isBound()) {
            String userId = RequestContext.USER_ID.get();
            System.out.println("User ID: " + userId);
        }

        // orElse提供默认值
        String requestId = RequestContext.REQUEST_ID.orElse("unknown");
        System.out.println("Request ID: " + requestId);  // unknown
    });
```

## 三、实际应用场景

### 场景1: Web请求上下文

```java
public class WebRequestContext {
    public static final ScopedValue<String> USER_ID = ScopedValue.newInstance();
    public static final ScopedValue<String> REQUEST_ID = ScopedValue.newInstance();
    public static final ScopedValue<String> TRACE_ID = ScopedValue.newInstance();
}

// 在过滤器中绑定请求上下文
public class RequestContextFilter implements Filter {

    @Override
    public void doFilter(ServletRequest request, ServletResponse response, FilterChain chain)
            throws IOException, ServletException {

        HttpServletRequest httpRequest = (HttpServletRequest) request;

        // 提取请求信息
        String userId = extractUserId(httpRequest);
        String requestId = UUID.randomUUID().toString();
        String traceId = httpRequest.getHeader("X-Trace-ID");

        // 绑定到作用域
        ScopedValue.where(WebRequestContext.USER_ID, userId)
            .where(WebRequestContext.REQUEST_ID, requestId)
            .where(WebRequestContext.TRACE_ID, traceId)
            .run(() -> {
                try {
                    chain.doFilter(request, response);
                } catch (Exception e) {
                    throw new RuntimeException(e);
                }
            });
    }
}

// 在Service层直接访问
@Service
public class OrderService {

    public Order createOrder(OrderRequest request) {
        // 无需通过参数传递，直接获取用户ID
        String userId = WebRequestContext.USER_ID.get();
        String requestId = WebRequestContext.REQUEST_ID.get();

        log.info("Creating order for user {} in request {}",
            userId, requestId);

        Order order = new Order();
        order.setUserId(userId);
        order.setRequestId(requestId);
        // ...

        return orderRepository.save(order);
    }
}

// 在Dao层也能访问
@Repository
public class AuditLogRepository {

    public void saveAuditLog(String action) {
        // 直接获取上下文信息
        String userId = WebRequestContext.USER_ID.get();
        String traceId = WebRequestContext.TRACE_ID.get();

        AuditLog log = new AuditLog();
        log.setUserId(userId);
        log.setTraceId(traceId);
        log.setAction(action);
        log.setTimestamp(Instant.now());

        // 保存审计日志
        jdbcTemplate.update(...);
    }
}
```

### 场景2: 事务上下文

```java
public class TransactionContext {
    public static final ScopedValue<String> TRANSACTION_ID = ScopedValue.newInstance();
    public static final ScopedValue<Instant> START_TIME = ScopedValue.newInstance();
}

@Service
public class TransactionManager {

    public <T> T executeInTransaction(Supplier<T> operation) {
        String txId = UUID.randomUUID().toString();
        Instant startTime = Instant.now();

        return ScopedValue.where(TransactionContext.TRANSACTION_ID, txId)
            .where(TransactionContext.START_TIME, startTime)
            .call(() -> {
                try {
                    beginTransaction();
                    T result = operation.get();
                    commitTransaction();
                    return result;
                } catch (Exception e) {
                    rollbackTransaction();
                    throw e;
                } finally {
                    logTransactionDuration();
                }
            });
    }

    private void logTransactionDuration() {
        String txId = TransactionContext.TRANSACTION_ID.get();
        Instant startTime = TransactionContext.START_TIME.get();
        Duration duration = Duration.between(startTime, Instant.now());

        log.info("Transaction {} completed in {}ms", txId, duration.toMillis());
    }
}
```

### 场景3: 安全上下文

```java
public class SecurityContext {
    public static final ScopedValue<User> CURRENT_USER = ScopedValue.newInstance();
    public static final ScopedValue<Set<String>> PERMISSIONS = ScopedValue.newInstance();
}

// 认证拦截器
public class AuthenticationInterceptor implements HandlerInterceptor {

    @Override
    public boolean preHandle(HttpServletRequest request, HttpServletResponse response,
                            Object handler) {

        String token = request.getHeader("Authorization");
        User user = authService.validateToken(token);
        Set<String> permissions = authService.getUserPermissions(user.getId());

        // 绑定用户和权限
        ScopedValue.where(SecurityContext.CURRENT_USER, user)
            .where(SecurityContext.PERMISSIONS, permissions)
            .run(() -> {
                try {
                    // 继续请求处理
                } catch (Exception e) {
                    throw new RuntimeException(e);
                }
            });

        return true;
    }
}

// 权限检查
public class PermissionChecker {

    public static void requirePermission(String permission) {
        Set<String> permissions = SecurityContext.PERMISSIONS.get();

        if (!permissions.contains(permission)) {
            User user = SecurityContext.CURRENT_USER.get();
            throw new AccessDeniedException(
                "User " + user.getName() + " lacks permission: " + permission
            );
        }
    }
}

// 业务代码
@Service
public class AdminService {

    public void deleteUser(String userId) {
        // 检查权限
        PermissionChecker.requirePermission("USER_DELETE");

        // 记录操作者
        User operator = SecurityContext.CURRENT_USER.get();
        log.info("User {} is deleting user {}", operator.getName(), userId);

        userRepository.delete(userId);
    }
}
```

### 场景4: 日志上下文（MDC替代）

```java
public class LogContext {
    public static final ScopedValue<String> CORRELATION_ID = ScopedValue.newInstance();
    public static final ScopedValue<String> USER = ScopedValue.newInstance();
    public static final ScopedValue<String> SOURCE_IP = ScopedValue.newInstance();
}

// 自定义日志格式
public class ContextualLogger {

    private final Logger logger;

    public ContextualLogger(Class<?> clazz) {
        this.logger = LoggerFactory.getLogger(clazz);
    }

    public void info(String message) {
        String correlationId = LogContext.CORRELATION_ID.orElse("N/A");
        String user = LogContext.USER.orElse("anonymous");
        String ip = LogContext.SOURCE_IP.orElse("unknown");

        logger.info("[{}] [{}] [{}] {}",
            correlationId, user, ip, message);
    }
}

// 使用
public class OrderController {

    private static final ContextualLogger log = new ContextualLogger(OrderController.class);

    public void handleRequest(HttpServletRequest request) {
        String correlationId = UUID.randomUUID().toString();
        String user = request.getRemoteUser();
        String ip = request.getRemoteAddr();

        ScopedValue.where(LogContext.CORRELATION_ID, correlationId)
            .where(LogContext.USER, user)
            .where(LogContext.SOURCE_IP, ip)
            .run(() -> {
                log.info("Processing order request");
                // [abc-123] [alice] [192.168.1.100] Processing order request

                processOrder();  // 内部日志也会包含上下文信息
            });
    }
}
```

## 四、与ThreadLocal对比

### 详细对比表

| 特性 | ThreadLocal | ScopedValue |
|------|-------------|-------------|
| **可变性** | 可变（有set方法） | 不可变（无set方法） |
| **生命周期** | 手动管理（需调用remove） | 自动管理（作用域结束自动清理） |
| **内存泄漏风险** | 高（容易忘记remove） | 无（自动清理） |
| **虚拟线程友好** | 否（每个虚拟线程都有副本） | 是（子线程共享父线程的值） |
| **继承性** | InheritableThreadLocal支持 | 原生支持子线程访问 |
| **性能** | 较慢（需维护ThreadLocalMap） | 更快（不可变，优化更好） |
| **API复杂度** | 简单（get/set/remove） | 稍复杂（where/run/call） |
| **线程安全** | 每线程独立，天然安全 | 不可变，天然安全 |

### 代码对比

#### ThreadLocal实现

```java
// ThreadLocal：可变，需手动清理
public class ThreadLocalExample {

    private static final ThreadLocal<String> context = new ThreadLocal<>();

    public static void main(String[] args) {
        context.set("value1");  // 可变

        try {
            System.out.println(context.get());  // value1

            context.set("value2");  // 可以修改
            System.out.println(context.get());  // value2

            processRequest();

        } finally {
            context.remove();  // 必须手动清理
        }
    }

    private static void processRequest() {
        String value = context.get();  // 可以访问
        System.out.println("Processing: " + value);
    }
}
```

#### ScopedValue实现

```java
// ScopedValue：不可变，自动清理
public class ScopedValueExample {

    private static final ScopedValue<String> CONTEXT = ScopedValue.newInstance();

    public static void main(String[] args) {
        ScopedValue.where(CONTEXT, "value1")
            .run(() -> {
                System.out.println(CONTEXT.get());  // value1

                // 无法修改值（没有set方法）

                processRequest();

                // 作用域结束后自动清理
            });

        // 作用域外无法访问
        // CONTEXT.get();  // NoSuchElementException
    }

    private static void processRequest() {
        String value = CONTEXT.get();  // 可以访问
        System.out.println("Processing: " + value);
    }
}
```

### 虚拟线程内存对比

```java
// ThreadLocal：每个虚拟线程都有副本，内存占用大
ThreadLocal<byte[]> threadLocal = new ThreadLocal<>();
threadLocal.set(new byte[1024]);  // 1KB

for (int i = 0; i < 1_000_000; i++) {
    Thread.ofVirtual().start(() -> {
        byte[] data = threadLocal.get();  // 每个虚拟线程复制一份
        // 总内存: 1_000_000 × 1KB = 1GB
    });
}

// ScopedValue：子线程共享父线程的值，内存占用小
ScopedValue<byte[]> scopedValue = ScopedValue.newInstance();

ScopedValue.where(scopedValue, new byte[1024])  // 1KB
    .run(() -> {
        for (int i = 0; i < 1_000_000; i++) {
            Thread.ofVirtual().start(() -> {
                byte[] data = scopedValue.get();  // 共享父线程的值
                // 总内存: 1KB（所有线程共享）
            });
        }
    });
```

## 五、嵌套和重绑定

### 嵌套作用域

```java
ScopedValue<String> NAME = ScopedValue.newInstance();

ScopedValue.where(NAME, "Alice")
    .run(() -> {
        System.out.println(NAME.get());  // Alice

        // 嵌套作用域，覆盖外层的值
        ScopedValue.where(NAME, "Bob")
            .run(() -> {
                System.out.println(NAME.get());  // Bob
            });

        // 恢复到外层的值
        System.out.println(NAME.get());  // Alice
    });
```

### 继承与覆盖

```java
ScopedValue<String> USER = ScopedValue.newInstance();
ScopedValue<String> ROLE = ScopedValue.newInstance();

ScopedValue.where(USER, "alice")
    .where(ROLE, "admin")
    .run(() -> {
        System.out.println(USER.get());  // alice
        System.out.println(ROLE.get());  // admin

        // 只覆盖ROLE，USER保持不变
        ScopedValue.where(ROLE, "user")
            .run(() -> {
                System.out.println(USER.get());  // alice（继承）
                System.out.println(ROLE.get());  // user（覆盖）
            });
    });
```

## 六、启用预览特性

### 编译和运行

```bash

# 衍生問題

- (待補充)
