---
aliases:
  - "Spring AOP的实现原理？JDK动态代理vs CGLIB？"
group: "Java"
subGroup: "Spring"
scope: "理论考题"
tags: []
level: "Senior"
status: "未驗證"
date: 2025-11-21
---

# 問題

> Spring AOP的实现原理？JDK动态代理vs CGLIB？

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

## 一、什么是AOP？

### AOP（面向切面编程）

**定义**：Aspect-Oriented Programming，一种编程范式，将横切关注点（如日志、事务、安全）从业务逻辑中分离出来。

**核心概念**：
- **切面（Aspect）**：横切关注点的模块化
- **连接点（Join Point）**：程序执行的某个特定位置（如方法调用）
- **切入点（Pointcut）**：匹配连接点的表达式
- **通知（Advice）**：在切入点执行的动作
- **织入（Weaving）**：将切面应用到目标对象的过程

### 为什么需要AOP？

**没有AOP的代码**：
```java
public class UserService {

    public User getUserById(Long id) {
        // 日志记录
        System.out.println("开始查询用户: " + id);
        long start = System.currentTimeMillis();

        // 权限检查
        if (!SecurityContext.hasPermission("user:read")) {
            throw new SecurityException("无权限");
        }

        // 事务开启
        TransactionManager.begin();

        try {
            // 核心业务逻辑
            User user = userDao.findById(id);

            // 事务提交
            TransactionManager.commit();

            // 日志记录
            long end = System.currentTimeMillis();
            System.out.println("查询完成，耗时: " + (end - start) + "ms");

            return user;
        } catch (Exception e) {
            // 事务回滚
            TransactionManager.rollback();
            throw e;
        }
    }
}
```

**问题**：
- 业务逻辑与非业务逻辑混杂
- 代码重复（每个方法都要写日志、事务等）
- 难以维护

**使用AOP后**：
```java
@Service
public class UserService {

    @Transactional
    @RequiresPermission("user:read")
    @Logging
    public User getUserById(Long id) {
        // 只关注核心业务逻辑
        return userDao.findById(id);
    }
}
```

## 二、AOP核心概念

### 1. 通知（Advice）类型

#### Before（前置通知）
```java
@Before("execution(* com.example.service.*.*(..))")
public void before(JoinPoint joinPoint) {
    System.out.println("方法执行前: " + joinPoint.getSignature().getName());
}
```

#### After（后置通知）
```java
@After("execution(* com.example.service.*.*(..))")
public void after(JoinPoint joinPoint) {
    System.out.println("方法执行后: " + joinPoint.getSignature().getName());
}
```

#### AfterReturning（返回通知）
```java
@AfterReturning(
    pointcut = "execution(* com.example.service.*.*(..))",
    returning = "result"
)
public void afterReturning(JoinPoint joinPoint, Object result) {
    System.out.println("方法返回值: " + result);
}
```

#### AfterThrowing（异常通知）
```java
@AfterThrowing(
    pointcut = "execution(* com.example.service.*.*(..))",
    throwing = "ex"
)
public void afterThrowing(JoinPoint joinPoint, Exception ex) {
    System.out.println("方法抛出异常: " + ex.getMessage());
}
```

#### Around（环绕通知）
```java
@Around("execution(* com.example.service.*.*(..))")
public Object around(ProceedingJoinPoint pjp) throws Throwable {
    System.out.println("方法执行前");

    Object result = pjp.proceed();  // 执行目标方法

    System.out.println("方法执行后");
    return result;
}
```

**执行顺序**：
```
Around Before
    ↓
Before
    ↓
目标方法执行
    ↓
Around After / AfterReturning / AfterThrowing
    ↓
After
```

### 2. 切入点表达式

```java
// 匹配所有public方法
@Pointcut("execution(public * *(..))")

// 匹配com.example.service包下的所有方法
@Pointcut("execution(* com.example.service.*.*(..))")

// 匹配com.example.service包及子包下的所有方法
@Pointcut("execution(* com.example.service..*.*(..))")

// 匹配指定类的所有方法
@Pointcut("execution(* com.example.service.UserService.*(..))")

// 匹配指定方法
@Pointcut("execution(* com.example.service.UserService.getUserById(..))")

// 匹配返回类型为User的方法
@Pointcut("execution(com.example.domain.User *(..))")

// 匹配第一个参数为Long的方法
@Pointcut("execution(* *(Long, ..))")

// 匹配带有@Transactional注解的方法
@Pointcut("@annotation(org.springframework.transaction.annotation.Transactional)")

// 匹配实现了UserService接口的类的方法
@Pointcut("this(com.example.service.UserService)")

// 匹配目标对象为UserServiceImpl的方法
@Pointcut("target(com.example.service.impl.UserServiceImpl)")

// 组合表达式
@Pointcut("execution(* com.example.service.*.*(..)) && !execution(* com.example.service.*.get*(..))")
```

## 三、Spring AOP的实现原理

### 代理模式

Spring AOP基于**代理模式**实现：
```
Client → Proxy → Target Object
```

**代理对象的职责**：
1. 接收客户端调用
2. 执行Before通知
3. 调用目标对象的方法
4. 执行After通知
5. 返回结果

### Spring AOP的两种代理方式

#### 1. JDK动态代理

**要求**：目标对象必须实现接口

**实现原理**：
- 基于Java反射机制
- 通过`Proxy.newProxyInstance()`创建代理对象
- 代理对象实现了目标对象的所有接口

**示例**：
```java
// 接口
public interface UserService {
    User getUserById(Long id);
}

// 实现类
public class UserServiceImpl implements UserService {
    @Override
    public User getUserById(Long id) {
        System.out.println("查询用户: " + id);
        return new User(id, "张三");
    }
}

// JDK动态代理
public class JdkProxyExample {
    public static void main(String[] args) {
        UserService target = new UserServiceImpl();

        // 创建代理对象
        UserService proxy = (UserService) Proxy.newProxyInstance(
            target.getClass().getClassLoader(),
            target.getClass().getInterfaces(),
            new InvocationHandler() {
                @Override
                public Object invoke(Object proxy, Method method, Object[] args)
                    throws Throwable {

                    System.out.println("Before: " + method.getName());

                    // 调用目标方法
                    Object result = method.invoke(target, args);

                    System.out.println("After: " + method.getName());

                    return result;
                }
            }
        );

        // 调用代理方法
        proxy.getUserById(1L);
    }
}
```

**输出**：
```
Before: getUserById
查询用户: 1
After: getUserById
```

#### 2. CGLIB动态代理

**要求**：目标对象不需要实现接口

**实现原理**：
- 基于ASM字节码生成框架
- 通过继承目标类生成子类
- 重写目标方法，在方法中织入通知

**示例**：
```java
// 没有接口的类
public class UserService {
    public User getUserById(Long id) {
        System.out.println("查询用户: " + id);
        return new User(id, "张三");
    }
}

// CGLIB代理
public class CglibProxyExample {
    public static void main(String[] args) {
        Enhancer enhancer = new Enhancer();

        // 设置父类
        enhancer.setSuperclass(UserService.class);

        // 设置回调
        enhancer.setCallback(new MethodInterceptor() {
            @Override
            public Object intercept(Object obj, Method method,
                Object[] args, MethodProxy proxy) throws Throwable {

                System.out.println("Before: " + method.getName());

                // 调用父类方法
                Object result = proxy.invokeSuper(obj, args);

                System.out.println("After: " + method.getName());

                return result;
            }
        });

        // 创建代理对象
        UserService proxy = (UserService) enhancer.create();

        // 调用代理方法
        proxy.getUserById(1L);
    }
}
```

## 四、JDK动态代理 vs CGLIB

### 对比表

| 特性 | JDK动态代理 | CGLIB |
|------|------------|-------|
| 实现方式 | Java反射 | ASM字节码生成 |
| 要求 | 必须实现接口 | 无需接口 |
| 代理对象 | 实现目标接口 | 继承目标类 |
| 性能（JDK 8+） | 较好 | 稍好（差距不大） |
| final方法 | 可以代理 | 不能代理 |
| private方法 | 不能代理 | 不能代理 |
| 使用场景 | 面向接口编程 | 无接口的类 |
| 生成速度 | 快 | 慢（生成字节码） |
| 执行速度 | 稍慢 | 快 |

### Spring的选择策略

```java
// Spring AOP默认策略
if (目标对象实现了接口) {
    使用JDK动态代理
} else {
    使用CGLIB动态代理
}

// 强制使用CGLIB
@EnableAspectJAutoProxy(proxyTargetClass = true)
```

**Spring Boot 2.x默认使用CGLIB**（即使实现了接口）。

### 性能对比

**JDK 8之前**：
- CGLIB创建代理慢，执行快
- JDK动态代理创建快，执行慢

**JDK 8之后**：
- JDK动态代理性能大幅提升
- 两者性能差距不大

**建议**：
- 优先面向接口编程，使用JDK动态代理
- 如果没有接口，使用CGLIB
- 性能不再是选择的主要因素

## 五、Spring AOP实现完整示例

### 1. 定义切面

```java
@Aspect
@Component
public class LoggingAspect {

    // 定义切入点
    @Pointcut("execution(* com.example.service.*.*(..))")
    public void serviceLayer() {}

    // 前置通知
    @Before("serviceLayer()")
    public void logBefore(JoinPoint joinPoint) {
        String methodName = joinPoint.getSignature().getName();
        Object[] args = joinPoint.getArgs();
        System.out.println("方法 " + methodName + " 开始执行，参数: "
            + Arrays.toString(args));
    }

    // 环绕通知：记录执行时间
    @Around("serviceLayer()")
    public Object logAround(ProceedingJoinPoint pjp) throws Throwable {
        long start = System.currentTimeMillis();

        String methodName = pjp.getSignature().getName();
        System.out.println("开始执行: " + methodName);

        try {
            Object result = pjp.proceed();

            long end = System.currentTimeMillis();
            System.out.println("执行完成: " + methodName
                + "，耗时: " + (end - start) + "ms");

            return result;
        } catch (Throwable throwable) {
            System.out.println("执行异常: " + methodName);
            throw throwable;
        }
    }

    // 返回通知
    @AfterReturning(
        pointcut = "serviceLayer()",
        returning = "result"
    )
    public void logAfterReturning(JoinPoint joinPoint, Object result) {
        System.out.println("方法返回: " + result);
    }

    // 异常通知
    @AfterThrowing(
        pointcut = "serviceLayer()",
        throwing = "ex"
    )
    public void logAfterThrowing(JoinPoint joinPoint, Exception ex) {
        System.out.println("方法异常: " + ex.getMessage());
    }
}
```

### 2. 启用AOP

```java
@Configuration
@EnableAspectJAutoProxy  // 启用AOP
@ComponentScan("com.example")
public class AppConfig {
}
```

### 3. 业务类

```java
@Service
public class UserService {

    public User getUserById(Long id) {
        System.out.println("执行业务逻辑: getUserById");
        return new User(id, "张三");
    }
}
```

### 4. 测试

```java
@SpringBootApplication
public class Application {
    public static void main(String[] args) {
        ApplicationContext context =
            SpringApplication.run(Application.class, args);

        UserService userService = context.getBean(UserService.class);

        // 调用方法
        userService.getUserById(1L);
    }
}
```

**输出**：
```
方法 getUserById 开始执行，参数: [1]
开始执行: getUserById
执行业务逻辑: getUserById
执行完成: getUserById，耗时: 5ms
方法返回: User(id=1, name=张三)
```

## 六、Spring AOP源码分析

### 1. 代理对象的创建

```java
// AbstractAutoProxyCreator
@Override
public Object postProcessAfterInitialization(Object bean, String beanName) {
    if (bean != null) {
        Object cacheKey = getCacheKey(bean.getClass(), beanName);

        // 如果不是自己创建的代理，则创建代理
        if (!this.earlyProxyReferences.contains(cacheKey)) {
            return wrapIfNecessary(bean, beanName, cacheKey);
        }
    }
    return bean;
}

protected Object wrapIfNecessary(Object bean, String beanName, Object cacheKey) {
    // 1. 获取适用于该Bean的所有Advisor
    Object[] specificInterceptors = getAdvicesAndAdvisorsForBean(
        bean.getClass(), beanName, null);

    // 2. 如果有Advisor，创建代理
    if (specificInterceptors != DO_NOT_PROXY) {
        return createProxy(
            bean.getClass(), beanName, specificInterceptors,
            new SingletonTargetSource(bean));
    }

    return bean;
}
```

### 2. 选择代理方式

```java
// DefaultAopProxyFactory
@Override
public AopProxy createAopProxy(AdvisedSupport config) throws AopConfigException {
    // 1. 判断使用JDK动态代理还是CGLIB
    if (config.isOptimize() ||
        config.isProxyTargetClass() ||
        hasNoUserSuppliedProxyInterfaces(config)) {

        Class<?> targetClass = config.getTargetClass();

        if (targetClass == null) {
            throw new AopConfigException("无法确定目标类");
        }

        // 如果是接口或已经是JDK代理，使用JDK动态代理
        if (targetClass.isInterface() || Proxy.isProxyClass(targetClass)) {
            return new JdkDynamicAopProxy(config);
        }

        // 否则使用CGLIB
        return new ObjenesisCglibAopProxy(config);
    }
    else {
        // 默认使用JDK动态代理
        return new JdkDynamicAopProxy(config);
    }
}
```

### 3. JDK动态代理执行

```java
// JdkDynamicAopProxy
@Override
public Object invoke(Object proxy, Method method, Object[] args)
    throws Throwable {

    // 1. 获取拦截器链
    List<Object> chain = this.advised.getInterceptorsAndDynamicInterceptionAdvice(
        method, targetClass);

    // 2. 如果没有拦截器，直接调用目标方法
    if (chain.isEmpty()) {
        Object[] argsToUse = AopProxyUtils.adaptArgumentsIfNecessary(method, args);
        return AopUtils.invokeJoinpointUsingReflection(this.target, method, argsToUse);
    }

    // 3. 创建方法调用器，执行拦截器链
    MethodInvocation invocation = new ReflectiveMethodInvocation(
        proxy, this.target, method, args, targetClass, chain);

    // 4. 执行拦截器链
    return invocation.proceed();
}
```

## 七、常见问题

### 1. 同类方法调用AOP失效

```java
@Service
public class UserService {

    @Transactional
    public void methodA() {
        System.out.println("methodA");
        methodB();  // 直接调用，AOP失效！
    }

    @Transactional
    public void methodB() {
        System.out.println("methodB");
    }
}
```

**原因**：
- methodA通过代理对象调用，AOP生效
- methodB是通过this调用，不是代理对象，AOP失效

**解决方案**：

```java
// 方案1：注入自己
@Service
public class UserService {
    @Autowired
    private UserService self;

    @Transactional
    public void methodA() {
        System.out.println("methodA");
        self.methodB();  // 通过代理对象调用
    }
}

// 方案2：使用AopContext
@Service
public class UserService {
    @Transactional
    public void methodA() {
        System.out.println("methodA");
        ((UserService) AopContext.currentProxy()).methodB();
    }
}

// 启用exposeProxy
@EnableAspectJAutoProxy(exposeProxy = true)

// 方案3：拆分成两个类
```

### 2. private方法无法代理

```java
@Service
public class UserService {

    @Transactional  // 不生效！
    private void privateMethod() {
        System.out.println("private method");
    }
}
```

**原因**：
- JDK动态代理：只能代理接口的public方法
- CGLIB：通过继承实现，无法重写private方法

### 3. final方法无法被CGLIB代理

```java
@Service
public class UserService {

    @Transactional  // 不生效！
    public final void finalMethod() {
        System.out.println("final method");
    }
}
```

**原因**：CGLIB通过继承实现，无法重写final方法

## 扩展问题

**Q1: Spring AOP和AspectJ的区别？**
A:
- Spring AOP：运行时织入，基于代理，功能较弱，性能较好
- AspectJ：编译时织入，修改字节码，功能强大，性能最好

**Q2: @Transactional是如何实现的？**
A: 通过AOP，在方法执行前开启事务，执行后提交，异常时回滚

**Q3: 如何自定义注解实现AOP？**
A:
```java
@Target(ElementType.METHOD)
@Retention(RetentionPolicy.RUNTIME)
public @interface MyLog {
}

@Aspect
@Component
public class MyLogAspect {
    @Around("@annotation(MyLog)")
    public Object log(ProceedingJoinPoint pjp) throws Throwable {
        // 日志逻辑
        return pjp.proceed();
    }
}
```

## 实际应用

1. **日志记录**：统一记录方法调用日志
2. **事务管理**：@Transactional
3. **权限校验**：@RequiresPermission
4. **性能监控**：统计方法执行时间
5. **异常处理**：统一异常捕获和处理
6. **缓存**：@Cacheable

**最佳实践**：
- 优先面向接口编程
- 避免同类方法调用
- 注意代理失效的场景
- 合理使用切入点表达式
- 不要在切面中执行耗时操作

# 衍生問題

- (待補充)
