---
aliases:
  - "Spring Boot自动配置原理？"
group: "Java"
subGroup: "Spring"
scope: "理论考题"
tags: []
level: "Senior"
status: "未驗證"
date: 2025-11-21
---

# 問題

> Spring Boot自动配置原理？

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

## 一、什么是Spring Boot自动配置？

### 传统Spring配置

```xml
<!-- applicationContext.xml -->
<beans>
    <!-- 配置数据源 -->
    <bean id="dataSource" class="com.zaxxer.hikari.HikariDataSource">
        <property name="jdbcUrl" value="jdbc:mysql://localhost:3306/db"/>
        <property name="username" value="root"/>
        <property name="password" value="password"/>
    </bean>

    <!-- 配置SessionFactory -->
    <bean id="sessionFactory"
        class="org.springframework.orm.hibernate5.LocalSessionFactoryBean">
        <property name="dataSource" ref="dataSource"/>
    </bean>

    <!-- 配置事务管理器 -->
    <bean id="transactionManager"
        class="org.springframework.jdbc.datasource.DataSourceTransactionManager">
        <property name="dataSource" ref="dataSource"/>
    </bean>

    <!-- 启用事务注解 -->
    <tx:annotation-driven transaction-manager="transactionManager"/>
</beans>
```

### Spring Boot方式

```java
// application.yml
spring:
  datasource:
    url: jdbc:mysql://localhost:3306/db
    username: root
    password: password

// 主类
@SpringBootApplication
public class Application {
    public static void main(String[] args) {
        SpringApplication.run(Application.class, args);
    }
}

// 直接使用，无需配置
@Service
public class UserService {
    @Autowired
    private DataSource dataSource;  // 自动配置好的
}
```

**自动配置的优势**：
- 零配置启动
- 约定优于配置
- 自动装配常用组件
- 减少样板代码

## 二、自动配置的核心注解

### @SpringBootApplication

```java
@SpringBootApplication
public class Application {
    public static void main(String[] args) {
        SpringApplication.run(Application.class, args);
    }
}
```

**@SpringBootApplication是一个组合注解**：

```java
@Target(ElementType.TYPE)
@Retention(RetentionPolicy.RUNTIME)
@Documented
@Inherited
@SpringBootConfiguration       // 1. 配置类
@EnableAutoConfiguration       // 2. 启用自动配置（核心）
@ComponentScan                 // 3. 组件扫描
public @interface SpringBootApplication {
}
```

### 三大核心注解

#### 1. @SpringBootConfiguration

```java
@Configuration  // 本质是@Configuration
public @interface SpringBootConfiguration {
}
```

**作用**：标识这是一个配置类，等同于@Configuration

#### 2. @EnableAutoConfiguration（核心）

```java
@AutoConfigurationPackage
@Import(AutoConfigurationImportSelector.class)
public @interface EnableAutoConfiguration {
}
```

**作用**：启用自动配置，这是自动配置的入口

#### 3. @ComponentScan

**作用**：扫描主类所在包及子包下的所有组件

```java
@ComponentScan(basePackages = "com.example")
```

## 三、自动配置原理

### 核心流程

```
@SpringBootApplication
    ↓
@EnableAutoConfiguration
    ↓
@Import(AutoConfigurationImportSelector.class)
    ↓
AutoConfigurationImportSelector.selectImports()
    ↓
SpringFactoriesLoader.loadFactoryNames()
    ↓
读取META-INF/spring.factories
    ↓
加载所有自动配置类
    ↓
根据@Conditional条件过滤
    ↓
应用生效的自动配置
```

### 关键步骤

#### 步骤1：加载自动配置类

**AutoConfigurationImportSelector**是关键：

```java
public class AutoConfigurationImportSelector
    implements DeferredImportSelector {

    @Override
    public String[] selectImports(AnnotationMetadata metadata) {
        // 1. 检查自动配置是否启用
        if (!isEnabled(metadata)) {
            return NO_IMPORTS;
        }

        // 2. 加载自动配置类
        AutoConfigurationEntry entry =
            getAutoConfigurationEntry(metadata);

        return StringUtils.toStringArray(entry.getConfigurations());
    }

    protected AutoConfigurationEntry getAutoConfigurationEntry(
        AnnotationMetadata metadata) {

        // 3. 获取候选配置类
        List<String> configurations =
            getCandidateConfigurations(metadata, attributes);

        // 4. 去重
        configurations = removeDuplicates(configurations);

        // 5. 排除用户指定的配置
        Set<String> exclusions = getExclusions(metadata, attributes);
        configurations.removeAll(exclusions);

        // 6. 过滤（根据@Conditional条件）
        configurations = getConfigurationClassFilter()
            .filter(configurations);

        // 7. 触发自动配置导入事件
        fireAutoConfigurationImportEvents(configurations, exclusions);

        return new AutoConfigurationEntry(configurations, exclusions);
    }
}
```

#### 步骤2：读取spring.factories

```java
protected List<String> getCandidateConfigurations(
    AnnotationMetadata metadata, AnnotationAttributes attributes) {

    // 读取META-INF/spring.factories文件
    List<String> configurations = SpringFactoriesLoader.loadFactoryNames(
        getSpringFactoriesLoaderFactoryClass(),
        getBeanClassLoader()
    );

    return configurations;
}
```

**spring.factories文件位置**：
```
spring-boot-autoconfigure-3.x.jar
    └── META-INF
        └── spring/
            └── org.springframework.boot.autoconfigure.AutoConfiguration.imports
```

**内容示例**：
```

# 衍生問題

- (待補充)
