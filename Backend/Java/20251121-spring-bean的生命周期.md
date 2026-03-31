---
aliases:
  - "Spring Bean的生命周期？"
group: "Java"
subGroup: "Spring"
scope: "理论考题"
tags: []
level: "Senior"
status: "未驗證"
date: 2025-11-21
---

# 問題

> Spring Bean的生命周期？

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

## 一、Bean生命周期概览

Spring Bean的生命周期从创建到销毁，经历多个阶段：

```
Bean定义
    ↓
实例化
    ↓
属性注入
    ↓
Aware接口回调
    ↓
BeanPostProcessor.postProcessBeforeInitialization
    ↓
初始化方法
    ↓
BeanPostProcessor.postProcessAfterInitialization
    ↓
Bean就绪，可以使用
    ↓
销毁方法
```

## 二、完整的生命周期流程

### 流程图

```
┌─────────────────────────────────────────┐
│ 1. 实例化（Instantiation）               │
│    - 调用构造函数创建对象                 │
└─────────────────────────────────────────┘
                    ↓
┌─────────────────────────────────────────┐
│ 2. 设置属性（Populate Properties）       │
│    - 依赖注入（@Autowired）              │
└─────────────────────────────────────────┘
                    ↓
┌─────────────────────────────────────────┐
│ 3. Aware接口回调                         │
│    - BeanNameAware                      │
│    - BeanFactoryAware                   │
│    - ApplicationContextAware            │
└─────────────────────────────────────────┘
                    ↓
┌─────────────────────────────────────────┐
│ 4. BeanPostProcessor前置处理             │
│    - postProcessBeforeInitialization    │
└─────────────────────────────────────────┘
                    ↓
┌─────────────────────────────────────────┐
│ 5. 初始化（Initialization）              │
│    - @PostConstruct注解方法              │
│    - InitializingBean.afterPropertiesSet│
│    - 自定义init-method                   │
└─────────────────────────────────────────┘
                    ↓
┌─────────────────────────────────────────┐
│ 6. BeanPostProcessor后置处理             │
│    - postProcessAfterInitialization     │
│    - AOP代理在这里创建                   │
└─────────────────────────────────────────┘
                    ↓
┌─────────────────────────────────────────┐
│ 7. Bean就绪，可以使用                    │
└─────────────────────────────────────────┘
                    ↓
           容器关闭/Bean销毁
                    ↓
┌─────────────────────────────────────────┐
│ 8. 销毁（Destruction）                   │
│    - @PreDestroy注解方法                 │
│    - DisposableBean.destroy             │
│    - 自定义destroy-method               │
└─────────────────────────────────────────┘
```

## 三、详细步骤解析

### 完整示例代码

```java
@Component
public class LifecycleBean implements
    BeanNameAware,
    BeanFactoryAware,
    ApplicationContextAware,
    InitializingBean,
    DisposableBean {

    private String name;

    // 1. 构造函数（实例化）
    public LifecycleBean() {
        System.out.println("1. 构造函数执行");
    }

    // 2. 属性注入
    @Autowired
    public void setName(String name) {
        this.name = name;
        System.out.println("2. 属性注入: " + name);
    }

    // 3.1 BeanNameAware
    @Override
    public void setBeanName(String name) {
        System.out.println("3.1 BeanNameAware.setBeanName: " + name);
    }

    // 3.2 BeanFactoryAware
    @Override
    public void setBeanFactory(BeanFactory beanFactory) throws BeansException {
        System.out.println("3.2 BeanFactoryAware.setBeanFactory: " + beanFactory);
    }

    // 3.3 ApplicationContextAware
    @Override
    public void setApplicationContext(ApplicationContext context)
        throws BeansException {
        System.out.println("3.3 ApplicationContextAware.setApplicationContext: "
            + context);
    }

    // 4. BeanPostProcessor.postProcessBeforeInitialization
    // （由自定义的BeanPostProcessor调用）

    // 5.1 @PostConstruct
    @PostConstruct
    public void postConstruct() {
        System.out.println("5.1 @PostConstruct执行");
    }

    // 5.2 InitializingBean.afterPropertiesSet
    @Override
    public void afterPropertiesSet() throws Exception {
        System.out.println("5.2 InitializingBean.afterPropertiesSet执行");
    }

    // 5.3 自定义init-method
    public void customInit() {
        System.out.println("5.3 自定义init-method执行");
    }

    // 6. BeanPostProcessor.postProcessAfterInitialization
    // （由自定义的BeanPostProcessor调用）

    // 7. Bean就绪，可以使用

    // 8.1 @PreDestroy
    @PreDestroy
    public void preDestroy() {
        System.out.println("8.1 @PreDestroy执行");
    }

    // 8.2 DisposableBean.destroy
    @Override
    public void destroy() throws Exception {
        System.out.println("8.2 DisposableBean.destroy执行");
    }

    // 8.3 自定义destroy-method
    public void customDestroy() {
        System.out.println("8.3 自定义destroy-method执行");
    }
}
```

### 自定义BeanPostProcessor

```java
@Component
public class CustomBeanPostProcessor implements BeanPostProcessor {

    @Override
    public Object postProcessBeforeInitialization(
        Object bean, String beanName) throws BeansException {
        if (bean instanceof LifecycleBean) {
            System.out.println("4. BeanPostProcessor.postProcessBeforeInitialization");
        }
        return bean;
    }

    @Override
    public Object postProcessAfterInitialization(
        Object bean, String beanName) throws BeansException {
        if (bean instanceof LifecycleBean) {
            System.out.println("6. BeanPostProcessor.postProcessAfterInitialization");
        }
        return bean;
    }
}
```

### 配置类

```java
@Configuration
public class AppConfig {

    @Bean(initMethod = "customInit", destroyMethod = "customDestroy")
    public LifecycleBean lifecycleBean() {
        return new LifecycleBean();
    }
}
```

### 测试代码

```java
@SpringBootApplication
public class Application {
    public static void main(String[] args) {
        ConfigurableApplicationContext context =
            SpringApplication.run(Application.class, args);

        System.out.println("\n7. Bean就绪，可以使用\n");

        // 获取Bean
        LifecycleBean bean = context.getBean(LifecycleBean.class);

        System.out.println("\n容器关闭中...\n");

        // 关闭容器，触发销毁方法
        context.close();
    }
}
```

### 运行结果

```
1. 构造函数执行
2. 属性注入: test
3.1 BeanNameAware.setBeanName: lifecycleBean
3.2 BeanFactoryAware.setBeanFactory: org.springframework...
3.3 ApplicationContextAware.setApplicationContext: org.springframework...
4. BeanPostProcessor.postProcessBeforeInitialization
5.1 @PostConstruct执行
5.2 InitializingBean.afterPropertiesSet执行
5.3 自定义init-method执行
6. BeanPostProcessor.postProcessAfterInitialization

7. Bean就绪，可以使用

容器关闭中...

8.1 @PreDestroy执行
8.2 DisposableBean.destroy执行
8.3 自定义destroy-method执行
```

## 四、各阶段详解

### 1. 实例化（Instantiation）

**时机**：容器启动时（单例Bean）或getBean()时（原型Bean）

**方式**：
- 通过反射调用构造函数
- 通过工厂方法
- 通过FactoryBean

```java
// 源码简化版
protected Object createBeanInstance(String beanName, RootBeanDefinition mbd) {
    // 1. 选择构造函数
    Constructor<?> constructorToUse = determineConstructor(beanName, mbd);

    // 2. 通过反射实例化
    return instantiate(beanName, mbd, constructorToUse, args);
}
```

### 2. 属性注入（Populate Properties）

**时机**：实例化之后

**方式**：
- @Autowired字段注入
- @Autowired setter注入
- @Autowired构造器注入

```java
@Service
public class UserService {

    // 字段注入
    @Autowired
    private UserDao userDao;

    // setter注入
    @Autowired
    public void setUserDao(UserDao userDao) {
        this.userDao = userDao;
    }

    // 构造器注入（推荐）
    @Autowired
    public UserService(UserDao userDao) {
        this.userDao = userDao;
    }
}
```

### 3. Aware接口回调

**作用**：让Bean感知到Spring容器的存在

**执行顺序**：
```java
// invokeAwareMethods
private void invokeAwareMethods(String beanName, Object bean) {
    if (bean instanceof Aware) {
        if (bean instanceof BeanNameAware) {
            ((BeanNameAware) bean).setBeanName(beanName);
        }
        if (bean instanceof BeanClassLoaderAware) {
            ((BeanClassLoaderAware) bean).setBeanClassLoader(getBeanClassLoader());
        }
        if (bean instanceof BeanFactoryAware) {
            ((BeanFactoryAware) bean).setBeanFactory(this);
        }
    }
}
```

**常用Aware接口**：

| 接口 | 作用 |
|------|------|
| BeanNameAware | 获取Bean名称 |
| BeanClassLoaderAware | 获取类加载器 |
| BeanFactoryAware | 获取BeanFactory |
| EnvironmentAware | 获取环境变量 |
| ApplicationContextAware | 获取ApplicationContext |
| ResourceLoaderAware | 获取资源加载器 |
| ApplicationEventPublisherAware | 获取事件发布器 |

**应用场景**：
```java
@Component
public class SpringContextHolder implements ApplicationContextAware {

    private static ApplicationContext applicationContext;

    @Override
    public void setApplicationContext(ApplicationContext context)
        throws BeansException {
        applicationContext = context;
    }

    // 获取Bean
    public static <T> T getBean(Class<T> clazz) {
        return applicationContext.getBean(clazz);
    }

    // 获取Bean
    public static Object getBean(String name) {
        return applicationContext.getBean(name);
    }
}
```

### 4. BeanPostProcessor前置处理

**作用**：在初始化之前修改Bean

**常见实现**：
- `CommonAnnotationBeanPostProcessor`：处理@PostConstruct、@PreDestroy
- `AutowiredAnnotationBeanPostProcessor`：处理@Autowired
- `ApplicationContextAwareProcessor`：处理Aware接口

```java
@Component
public class CustomBeanPostProcessor implements BeanPostProcessor {

    @Override
    public Object postProcessBeforeInitialization(
        Object bean, String beanName) throws BeansException {

        if (bean instanceof UserService) {
            System.out.println("UserService初始化之前");
            // 可以修改bean
        }

        return bean;
    }
}
```

### 5. 初始化（Initialization）

**执行顺序**：
1. @PostConstruct注解方法
2. InitializingBean.afterPropertiesSet()
3. 自定义init-method

**为什么有三种初始化方式？**
- @PostConstruct：JSR-250规范，推荐使用
- InitializingBean：Spring接口，侵入性强
- init-method：XML配置，解耦

```java
@Component
public class MyBean {

    // 方式1：@PostConstruct（推荐）
    @PostConstruct
    public void init() {
        System.out.println("初始化");
    }

    // 方式2：InitializingBean接口
    @Override
    public void afterPropertiesSet() {
        System.out.println("初始化");
    }

    // 方式3：自定义init-method
    public void customInit() {
        System.out.println("初始化");
    }
}

// 配置init-method
@Bean(initMethod = "customInit")
public MyBean myBean() {
    return new MyBean();
}
```

### 6. BeanPostProcessor后置处理

**作用**：在初始化之后修改Bean，**AOP代理在这里创建**

```java
@Component
public class CustomBeanPostProcessor implements BeanPostProcessor {

    @Override
    public Object postProcessAfterInitialization(
        Object bean, String beanName) throws BeansException {

        if (bean instanceof UserService) {
            // 创建AOP代理
            return createProxy(bean);
        }

        return bean;
    }

    private Object createProxy(Object target) {
        // 创建代理对象
        return Proxy.newProxyInstance(
            target.getClass().getClassLoader(),
            target.getClass().getInterfaces(),
            (proxy, method, args) -> {
                System.out.println("方法执行前");
                Object result = method.invoke(target, args);
                System.out.println("方法执行后");
                return result;
            }
        );
    }
}
```

### 7. Bean就绪

此时Bean已经完全初始化，可以被使用。

### 8. 销毁（Destruction）

**触发时机**：
- 容器关闭（context.close()）
- 单例Bean销毁
- 原型Bean不会自动销毁

**执行顺序**：
1. @PreDestroy注解方法
2. DisposableBean.destroy()
3. 自定义destroy-method

```java
@Component
public class MyBean {

    // 方式1：@PreDestroy（推荐）
    @PreDestroy
    public void cleanup() {
        System.out.println("销毁");
    }

    // 方式2：DisposableBean接口
    @Override
    public void destroy() {
        System.out.println("销毁");
    }

    // 方式3：自定义destroy-method
    public void customDestroy() {
        System.out.println("销毁");
    }
}

// 配置destroy-method
@Bean(destroyMethod = "customDestroy")
public MyBean myBean() {
    return new MyBean();
}
```

## 五、Bean作用域

### 1. singleton（单例）

**默认作用域**，容器中只有一个实例。

```java
@Component
@Scope("singleton")  // 默认，可省略
public class SingletonBean {
}
```

**特点**：
- 容器启动时创建
- 容器关闭时销毁
- 线程不安全（如果有可变状态）

### 2. prototype（原型）

每次getBean()都创建新实例。

```java
@Component
@Scope("prototype")
public class PrototypeBean {
}
```

**特点**：
- getBean()时创建
- Spring不负责销毁（需要手动销毁）
- 线程安全

### 3. request（Web）

每个HTTP请求创建一个实例。

```java
@Component
@Scope("request")
public class RequestBean {
}
```

### 4. session（Web）

每个HTTP会话创建一个实例。

```java
@Component
@Scope("session")
public class SessionBean {
}
```

### 5. application（Web）

整个ServletContext共享一个实例。

```java
@Component
@Scope("application")
public class ApplicationBean {
}
```

## 六、生命周期源码分析

### AbstractAutowireCapableBeanFactory.doCreateBean

```java
protected Object doCreateBean(String beanName, RootBeanDefinition mbd,
    Object[] args) {

    // 1. 实例化Bean
    BeanWrapper instanceWrapper = createBeanInstance(beanName, mbd, args);
    Object bean = instanceWrapper.getWrappedInstance();

    // 2. 属性注入
    populateBean(beanName, mbd, instanceWrapper);

    // 3. 初始化Bean
    Object exposedObject = initializeBean(beanName, bean, mbd);

    return exposedObject;
}
```

### initializeBean方法

```java
protected Object initializeBean(String beanName, Object bean,
    RootBeanDefinition mbd) {

    // 1. 调用Aware接口
    invokeAwareMethods(beanName, bean);

    // 2. BeanPostProcessor前置处理
    Object wrappedBean = applyBeanPostProcessorsBeforeInitialization(
        bean, beanName);

    // 3. 调用初始化方法
    invokeInitMethods(beanName, wrappedBean, mbd);

    // 4. BeanPostProcessor后置处理（AOP代理）
    wrappedBean = applyBeanPostProcessorsAfterInitialization(
        wrappedBean, beanName);

    return wrappedBean;
}
```

## 七、实际应用场景

### 1. 初始化资源

```java
@Component
public class DataSourceBean {

    private HikariDataSource dataSource;

    @PostConstruct
    public void init() {
        HikariConfig config = new HikariConfig();
        config.setJdbcUrl("jdbc:mysql://localhost:3306/db");
        config.setUsername("root");
        config.setPassword("password");
        dataSource = new HikariDataSource(config);
    }

    @PreDestroy
    public void cleanup() {
        if (dataSource != null) {
            dataSource.close();
        }
    }
}
```

### 2. 预热缓存

```java
@Component
public class CacheService {

    private Map<String, Object> cache = new ConcurrentHashMap<>();

    @PostConstruct
    public void warmUp() {
        // 容器启动时预热缓存
        cache.put("key1", loadData1());
        cache.put("key2", loadData2());
    }
}
```

### 3. 注册监听器

```java
@Component
public class EventListenerBean implements ApplicationContextAware {

    private ApplicationContext context;

    @Override
    public void setApplicationContext(ApplicationContext context) {
        this.context = context;
    }

    @PostConstruct
    public void registerListeners() {
        context.addApplicationListener(event -> {
            System.out.println("事件: " + event);
        });
    }
}
```

## 扩展问题

**Q1: 原型Bean的销毁方法会被调用吗？**
A: 不会。Spring不负责管理原型Bean的销毁，需要手动销毁。

**Q2: 如果同时实现InitializingBean和配置init-method，哪个先执行？**
A: InitializingBean.afterPropertiesSet()先执行，然后是init-method。

**Q3: BeanPostProcessor会对所有Bean生效吗？**
A: 是的，BeanPostProcessor会处理容器中的所有Bean。

**Q4: @PostConstruct和InitializingBean哪个更好？**
A: @PostConstruct更好，因为它是JSR-250规范，不依赖Spring，代码更解耦。

## 最佳实践

1. **优先使用@PostConstruct和@PreDestroy**
2. **避免在构造函数中执行复杂逻辑**
3. **初始化方法中不要抛出异常**
4. **销毁方法中释放资源**
5. **原型Bean需要手动管理销毁**
6. **理解AOP代理在后置处理器中创建**

**记住**：
- Bean生命周期就是Spring管理Bean的全过程
- 理解生命周期有助于排查问题和优化性能
- 初始化和销毁方法是扩展点，可以执行自定义逻辑

# 衍生問題

- (待補充)
