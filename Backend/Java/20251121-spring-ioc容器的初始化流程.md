---
aliases:
  - "Spring IoC容器的初始化流程？"
group: "Java"
subGroup: "Spring"
scope: "理论考题"
tags: []
level: "Senior"
status: "未驗證"
date: 2025-11-21
---

# 問題

> Spring IoC容器的初始化流程？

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

## 一、什么是IoC（控制反转）？

### 传统方式 vs IoC方式

**传统方式**（对象自己管理依赖）：
```java
public class UserService {
    // 自己创建依赖对象
    private UserDao userDao = new UserDaoImpl();

    public User getUser(Long id) {
        return userDao.findById(id);
    }
}
```

**IoC方式**（由容器管理依赖）：
```java
public class UserService {
    // 依赖由外部注入
    private UserDao userDao;

    // 构造器注入
    public UserService(UserDao userDao) {
        this.userDao = userDao;
    }

    public User getUser(Long id) {
        return userDao.findById(id);
    }
}
```

**IoC的核心思想**：
- 控制权转移：对象的创建、管理、装配由程序代码转移到容器
- 降低耦合：对象不再主动创建依赖，而是被动接受注入
- 提高可测试性：便于使用Mock对象进行单元测试

## 二、Spring IoC容器的类型

### 1. BeanFactory

**定义**：Spring IoC容器的基础接口，提供了IoC容器最基本的功能。

```java
// BeanFactory接口
public interface BeanFactory {
    Object getBean(String name) throws BeansException;
    <T> T getBean(String name, Class<T> requiredType) throws BeansException;
    <T> T getBean(Class<T> requiredType) throws BeansException;
    // ...
}
```

**特点**：
- 懒加载：调用getBean()时才创建Bean
- 功能简单：只提供基本的依赖注入功能
- 一般不直接使用

### 2. ApplicationContext

**定义**：BeanFactory的子接口，提供更多企业级功能。

```java
public interface ApplicationContext extends
    EnvironmentCapable,      // 环境相关
    ListableBeanFactory,     // 可列举Bean
    HierarchicalBeanFactory, // 分层
    MessageSource,           // 国际化
    ApplicationEventPublisher, // 事件发布
    ResourcePatternResolver  // 资源加载
{
    // ...
}
```

**常用实现类**：
- `ClassPathXmlApplicationContext`：从classpath加载配置文件
- `FileSystemXmlApplicationContext`：从文件系统加载配置文件
- `AnnotationConfigApplicationContext`：基于注解的配置
- `WebApplicationContext`：Web应用专用

**特点**：
- 预加载：容器启动时就创建所有单例Bean
- 功能丰富：国际化、事件机制、AOP等
- 实际开发中常用

## 三、Spring IoC容器初始化流程

### 整体流程图

```
ApplicationContext启动
    │
    ▼
┌─────────────────────────────────────┐
│ 1. 加载配置（XML/注解/Java Config）  │
└─────────────────────────────────────┘
    │
    ▼
┌─────────────────────────────────────┐
│ 2. 解析BeanDefinition               │
│    - 扫描@Component等注解            │
│    - 解析XML配置                     │
│    - 注册到BeanDefinitionRegistry   │
└─────────────────────────────────────┘
    │
    ▼
┌─────────────────────────────────────┐
│ 3. 执行BeanFactoryPostProcessor     │
│    - 修改BeanDefinition              │
│    - 如：PropertyPlaceholderConfigurer│
└─────────────────────────────────────┘
    │
    ▼
┌─────────────────────────────────────┐
│ 4. 实例化Bean                        │
│    - 调用构造函数                     │
│    - 通过反射创建对象                 │
└─────────────────────────────────────┘
    │
    ▼
┌─────────────────────────────────────┐
│ 5. 属性注入（依赖注入）               │
│    - @Autowired注入                  │
│    - setter方法注入                   │
└─────────────────────────────────────┘
    │
    ▼
┌─────────────────────────────────────┐
│ 6. 执行Aware接口回调                 │
│    - BeanNameAware                   │
│    - BeanFactoryAware                │
│    - ApplicationContextAware         │
└─────────────────────────────────────┘
    │
    ▼
┌─────────────────────────────────────┐
│ 7. 执行BeanPostProcessor.postProcess│
│    BeforeInitialization              │
└─────────────────────────────────────┘
    │
    ▼
┌─────────────────────────────────────┐
│ 8. 执行初始化方法                    │
│    - @PostConstruct注解的方法        │
│    - InitializingBean.afterPropertiesSet│
│    - 自定义init-method               │
└─────────────────────────────────────┘
    │
    ▼
┌─────────────────────────────────────┐
│ 9. 执行BeanPostProcessor.postProcess│
│    AfterInitialization（AOP在这里）  │
└─────────────────────────────────────┘
    │
    ▼
┌─────────────────────────────────────┐
│ 10. Bean就绪，可以使用               │
└─────────────────────────────────────┘
    │
    │ 容器关闭
    ▼
┌─────────────────────────────────────┐
│ 11. 执行销毁方法                     │
│    - @PreDestroy注解的方法           │
│    - DisposableBean.destroy          │
│    - 自定义destroy-method            │
└─────────────────────────────────────┘
```

## 四、详细步骤解析

### 步骤1：加载配置

#### XML方式
```java
ApplicationContext context =
    new ClassPathXmlApplicationContext("applicationContext.xml");
```

```xml
<!-- applicationContext.xml -->
<beans>
    <bean id="userDao" class="com.example.UserDaoImpl"/>
    <bean id="userService" class="com.example.UserService">
        <property name="userDao" ref="userDao"/>
    </bean>
</beans>
```

#### 注解方式
```java
@Configuration
@ComponentScan("com.example")
public class AppConfig {

    @Bean
    public UserDao userDao() {
        return new UserDaoImpl();
    }

    @Bean
    public UserService userService(UserDao userDao) {
        return new UserService(userDao);
    }
}

// 启动容器
ApplicationContext context =
    new AnnotationConfigApplicationContext(AppConfig.class);
```

#### Spring Boot方式
```java
@SpringBootApplication
public class Application {
    public static void main(String[] args) {
        SpringApplication.run(Application.class, args);
    }
}
```

### 步骤2：解析BeanDefinition

**BeanDefinition**：描述Bean的元数据，包括：
- Bean的类名
- 作用域（单例/原型）
- 构造函数参数
- 属性值
- 依赖关系
- 初始化方法、销毁方法

```java
// BeanDefinition示例
public interface BeanDefinition {
    String getBeanClassName();
    void setBeanClassName(String beanClassName);

    String getScope();
    void setScope(String scope);

    boolean isSingleton();
    boolean isPrototype();

    // 构造函数参数
    ConstructorArgumentValues getConstructorArgumentValues();

    // 属性值
    MutablePropertyValues getPropertyValues();

    // 初始化方法名
    String getInitMethodName();

    // 销毁方法名
    String getDestroyMethodName();
}
```

**注册过程**：
```java
// 扫描@Component注解
ClassPathBeanDefinitionScanner scanner =
    new ClassPathBeanDefinitionScanner(registry);
scanner.scan("com.example");

// 或解析XML配置
XmlBeanDefinitionReader reader =
    new XmlBeanDefinitionReader(registry);
reader.loadBeanDefinitions("applicationContext.xml");
```

### 步骤3：BeanFactoryPostProcessor

**作用**：在Bean实例化之前，修改BeanDefinition。

**常见实现**：
- `PropertyPlaceholderConfigurer`：解析占位符
- `CustomScopeConfigurer`：注册自定义作用域

```java
@Component
public class CustomBeanFactoryPostProcessor
    implements BeanFactoryPostProcessor {

    @Override
    public void postProcessBeanFactory(
        ConfigurableListableBeanFactory beanFactory)
        throws BeansException {

        // 获取BeanDefinition
        BeanDefinition bd = beanFactory.getBeanDefinition("userService");

        // 修改属性
        MutablePropertyValues pvs = bd.getPropertyValues();
        pvs.add("timeout", 3000);

        System.out.println("BeanFactoryPostProcessor executed");
    }
}
```

### 步骤4：实例化Bean

**实例化方式**：
1. **构造函数**：通过反射调用构造函数
2. **工厂方法**：调用静态工厂方法或实例工厂方法
3. **FactoryBean**：通过FactoryBean.getObject()

```java
// 源码简化版
protected Object createBeanInstance(
    String beanName,
    RootBeanDefinition mbd,
    Object[] args) {

    // 1. 获取Bean的Class对象
    Class<?> beanClass = resolveBeanClass(mbd, beanName);

    // 2. 选择构造函数
    Constructor<?> constructorToUse = determineConstructorsFromBeanPostProcessors(beanClass, beanName);

    // 3. 通过反射实例化
    return instantiate(beanName, mbd, constructorToUse, args);
}
```

### 步骤5：属性注入

**注入方式**：
1. **构造器注入**（推荐）
2. **Setter方法注入**
3. **字段注入**（不推荐）

```java
@Service
public class UserService {

    private UserDao userDao;

    // 1. 构造器注入（推荐）
    @Autowired
    public UserService(UserDao userDao) {
        this.userDao = userDao;
    }

    // 2. Setter注入
    @Autowired
    public void setUserDao(UserDao userDao) {
        this.userDao = userDao;
    }

    // 3. 字段注入（不推荐，难以测试）
    @Autowired
    private UserDao userDao2;
}
```

**@Autowired注入流程**：
```java
// 源码简化版
protected void populateBean(
    String beanName,
    RootBeanDefinition mbd,
    BeanWrapper bw) {

    // 1. 应用InstantiationAwareBeanPostProcessor
    for (BeanPostProcessor bp : getBeanPostProcessors()) {
        if (bp instanceof InstantiationAwareBeanPostProcessor) {
            // 处理@Autowired等注解
            ((InstantiationAwareBeanPostProcessor) bp)
                .postProcessProperties(pvs, bw.getWrappedInstance(), beanName);
        }
    }

    // 2. 注入属性值
    applyPropertyValues(beanName, mbd, bw, pvs);
}
```

### 步骤6：Aware接口回调

**作用**：让Bean感知到Spring容器的存在。

```java
@Component
public class MyBean implements
    BeanNameAware,           // 获取Bean名称
    BeanFactoryAware,        // 获取BeanFactory
    ApplicationContextAware  // 获取ApplicationContext
{

    @Override
    public void setBeanName(String name) {
        System.out.println("Bean name is: " + name);
    }

    @Override
    public void setBeanFactory(BeanFactory beanFactory)
        throws BeansException {
        System.out.println("BeanFactory: " + beanFactory);
    }

    @Override
    public void setApplicationContext(ApplicationContext context)
        throws BeansException {
        System.out.println("ApplicationContext: " + context);
    }
}
```

**Aware接口的执行顺序**：
1. BeanNameAware.setBeanName()
2. BeanClassLoaderAware.setBeanClassLoader()
3. BeanFactoryAware.setBeanFactory()
4. EnvironmentAware.setEnvironment()
5. EmbeddedValueResolverAware.setEmbeddedValueResolver()
6. ResourceLoaderAware.setResourceLoader()
7. ApplicationEventPublisherAware.setApplicationEventPublisher()
8. MessageSourceAware.setMessageSource()
9. ApplicationContextAware.setApplicationContext()

### 步骤7-9：初始化

```java
@Component
public class MyBean {

    // 1. @PostConstruct（JSR-250规范）
    @PostConstruct
    public void postConstruct() {
        System.out.println("1. @PostConstruct");
    }

    // 2. InitializingBean接口
    @Override
    public void afterPropertiesSet() throws Exception {
        System.out.println("2. InitializingBean.afterPropertiesSet()");
    }

    // 3. 自定义init-method
    public void customInit() {
        System.out.println("3. custom init method");
    }
}
```

**配置init-method**：
```java
@Bean(initMethod = "customInit")
public MyBean myBean() {
    return new MyBean();
}
```

**BeanPostProcessor**：
```java
@Component
public class CustomBeanPostProcessor implements BeanPostProcessor {

    @Override
    public Object postProcessBeforeInitialization(
        Object bean, String beanName) throws BeansException {
        System.out.println("Before initialization: " + beanName);
        return bean;
    }

    @Override
    public Object postProcessAfterInitialization(
        Object bean, String beanName) throws BeansException {
        System.out.println("After initialization: " + beanName);
        // AOP代理在这里创建
        return bean;
    }
}
```

### 步骤11：销毁

```java
@Component
public class MyBean {

    // 1. @PreDestroy
    @PreDestroy
    public void preDestroy() {
        System.out.println("1. @PreDestroy");
    }

    // 2. DisposableBean接口
    @Override
    public void destroy() throws Exception {
        System.out.println("2. DisposableBean.destroy()");
    }

    // 3. 自定义destroy-method
    public void customDestroy() {
        System.out.println("3. custom destroy method");
    }
}
```

## 五、关键源码分析

### AbstractApplicationContext.refresh()

```java
@Override
public void refresh() throws BeansException, IllegalStateException {
    synchronized (this.startupShutdownMonitor) {
        // 1. 准备刷新上下文环境
        prepareRefresh();

        // 2. 初始化BeanFactory，读取配置
        ConfigurableListableBeanFactory beanFactory = obtainFreshBeanFactory();

        // 3. 对BeanFactory进行功能填充
        prepareBeanFactory(beanFactory);

        try {
            // 4. 子类覆盖方法做额外处理
            postProcessBeanFactory(beanFactory);

            // 5. 调用BeanFactoryPostProcessor
            invokeBeanFactoryPostProcessors(beanFactory);

            // 6. 注册BeanPostProcessor
            registerBeanPostProcessors(beanFactory);

            // 7. 初始化国际化资源
            initMessageSource();

            // 8. 初始化事件广播器
            initApplicationEventMulticaster();

            // 9. 子类覆盖方法，初始化其他特殊Bean
            onRefresh();

            // 10. 注册事件监听器
            registerListeners();

            // 11. 实例化所有单例Bean
            finishBeanFactoryInitialization(beanFactory);

            // 12. 完成刷新过程，通知生命周期处理器，发布事件
            finishRefresh();
        }
        catch (BeansException ex) {
            // 销毁已创建的Bean
            destroyBeans();
            cancelRefresh(ex);
            throw ex;
        }
        finally {
            resetCommonCaches();
        }
    }
}
```

## 六、循环依赖的解决

### 什么是循环依赖？

```java
@Service
public class ServiceA {
    @Autowired
    private ServiceB serviceB;  // 依赖ServiceB
}

@Service
public class ServiceB {
    @Autowired
    private ServiceA serviceA;  // 依赖ServiceA
}
```

### 三级缓存解决方案

```java
// DefaultSingletonBeanRegistry
public class DefaultSingletonBeanRegistry {

    // 一级缓存：存放完全初始化好的Bean
    private final Map<String, Object> singletonObjects =
        new ConcurrentHashMap<>(256);

    // 二级缓存：存放实例化但未初始化的Bean
    private final Map<String, Object> earlySingletonObjects =
        new HashMap<>(16);

    // 三级缓存：存放Bean工厂对象
    private final Map<String, ObjectFactory<?>> singletonFactories =
        new HashMap<>(16);
}
```

**解决流程**：
```
1. 创建ServiceA
   - 实例化ServiceA（调用构造函数）
   - 将ServiceA的工厂放入三级缓存

2. 注入ServiceA的依赖
   - 发现需要ServiceB
   - 开始创建ServiceB

3. 创建ServiceB
   - 实例化ServiceB
   - 将ServiceB的工厂放入三级缓存

4. 注入ServiceB的依赖
   - 发现需要ServiceA
   - 从三级缓存获取ServiceA的工厂
   - 调用工厂创建ServiceA的早期引用
   - 将早期引用放入二级缓存
   - 注入到ServiceB

5. ServiceB初始化完成
   - 从二级/三级缓存移除
   - 放入一级缓存

6. ServiceA继续初始化
   - 注入完成的ServiceB
   - ServiceA初始化完成
   - 放入一级缓存
```

## 扩展问题

**Q1: BeanFactory和ApplicationContext的区别？**
A:
- BeanFactory：基础容器，懒加载
- ApplicationContext：高级容器，预加载，提供更多功能

**Q2: Spring如何解决循环依赖？**
A: 通过三级缓存：实例化后立即暴露，延迟属性注入

**Q3: 构造器循环依赖能解决吗？**
A: 不能。构造器注入无法提前暴露对象引用

**Q4: @Autowired和@Resource的区别？**
A:
- @Autowired：Spring注解，按类型注入
- @Resource：JDK注解，按名称注入

## 实际应用

1. **理解Bean生命周期**：优化初始化逻辑
2. **自定义BeanPostProcessor**：实现AOP、参数校验
3. **循环依赖问题排查**：理解三级缓存机制
4. **性能优化**：懒加载、条件注入

**最佳实践**：
- 优先使用构造器注入
- 避免循环依赖
- 合理使用@Lazy延迟加载
- 理解Bean生命周期钩子

# 衍生問題

- (待補充)
