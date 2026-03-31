---
aliases:
  - "String、StringBuffer、StringBuilder详解"
group: "Java"
subGroup: "Java基础"
scope: "理论考题"
tags: []
level: "Mid"
status: "未驗證"
date: 2025-11-21
---

# 問題

> String、StringBuffer、StringBuilder详解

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

## 一、String详解

### String的不可变性

**String是不可变的（Immutable）**：一旦创建，内容无法修改。

```java
public final class String {
    // 字符数组是final的
    private final char[] value;  // JDK 8
    // private final byte[] value;  // JDK 9+

    // 没有提供修改value的方法
}
```

**示例**：

```java
String s1 = "hello";
s1 = s1 + " world";  // 看起来修改了s1

// 实际上：
// 1. 创建新字符串 "hello world"
// 2. s1指向新字符串
// 3. 原字符串 "hello" 仍然存在（可能被GC回收）
```

**不可变的好处**：
1. **线程安全**：多线程可以安全共享
2. **可以缓存hash值**：HashMap的key可以用String
3. **字符串常量池**：节省内存

### 字符串常量池

**字符串常量池**（String Pool）：JVM为了优化字符串，维护一个常量池。

```java
// 字面量创建：在常量池中
String s1 = "hello";
String s2 = "hello";
System.out.println(s1 == s2);  // true（同一个对象）

// new创建：在堆中
String s3 = new String("hello");
String s4 = new String("hello");
System.out.println(s3 == s4);  // false（不同对象）

// s1在常量池，s3在堆
System.out.println(s1 == s3);  // false
System.out.println(s1.equals(s3));  // true（值相同）
```

**内存分布**：

```
┌─────────────────────────────────┐
│         字符串常量池              │
│   "hello" ← s1, s2都指向这里     │
└─────────────────────────────────┘

┌─────────────────────────────────┐
│             堆                    │
│   String对象1 ← s3指向            │
│   String对象2 ← s4指向            │
└─────────────────────────────────┘
```

### intern()方法

```java
String s1 = "hello";
String s2 = new String("hello");

// intern(): 将字符串放入常量池，返回常量池中的引用
String s3 = s2.intern();

System.out.println(s1 == s2);  // false
System.out.println(s1 == s3);  // true（s3是常量池中的引用）
```

**intern()的应用**：

```java
// 场景：大量重复字符串（如日志、配置）
public class LogProcessor {

    // 使用intern()减少内存占用
    public void processLogs(List<String> logs) {
        Set<String> uniqueLogs = new HashSet<>();
        for (String log : logs) {
            // 假设日志有很多重复
            uniqueLogs.add(log.intern());  // 使用常量池中的字符串
        }
    }
}
```

### String的拼接

#### 方式1: +操作符

```java
// 编译期常量拼接：直接优化
String s1 = "hello" + " world";
// 编译后等价于：
// String s1 = "hello world";

// 运行时拼接：使用StringBuilder
String s2 = "hello";
String s3 = s2 + " world";
// 编译后等价于：
// String s3 = new StringBuilder(s2).append(" world").toString();
```

#### 方式2: concat()

```java
String s1 = "hello";
String s2 = s1.concat(" world");
// 每次创建新的char[]数组，性能不如StringBuilder
```

#### 方式3: StringBuilder/StringBuffer

```java
// 推荐：循环中拼接字符串
StringBuilder sb = new StringBuilder();
for (int i = 0; i < 1000; i++) {
    sb.append("item").append(i);
}
String result = sb.toString();
```

### String性能陷阱

```java
// 陷阱：循环中使用+拼接
public String buildStringSlow() {
    String result = "";
    for (int i = 0; i < 10000; i++) {
        result += i;  // 每次创建新String对象
    }
    return result;
}
// 时间复杂度：O(n²)
// 创建了10000个String对象

// 优化：使用StringBuilder
public String buildStringFast() {
    StringBuilder sb = new StringBuilder();
    for (int i = 0; i < 10000; i++) {
        sb.append(i);  // 在原数组上扩展
    }
    return sb.toString();
}
// 时间复杂度：O(n)
// 只创建1个StringBuilder对象
```

## 二、StringBuilder详解

### StringBuilder特点

- **可变**：可以修改内容
- **非线程安全**：性能更好
- **适用场景**：单线程字符串拼接

### StringBuilder原理

```java
public final class StringBuilder extends AbstractStringBuilder {

    // 继承自AbstractStringBuilder的字段
    char[] value;       // 字符数组（可变）
    int count;          // 当前字符数

    // 默认容量16
    public StringBuilder() {
        super(16);
    }

    // 指定容量
    public StringBuilder(int capacity) {
        super(capacity);
    }
}
```

### 扩容机制

```java
// append时如果容量不足，自动扩容
public AbstractStringBuilder append(String str) {
    if (str == null)
        str = "null";
    int len = str.length();
    ensureCapacityInternal(count + len);  // 检查容量
    str.getChars(0, len, value, count);
    count += len;
    return this;
}

private void ensureCapacityInternal(int minimumCapacity) {
    if (minimumCapacity - value.length > 0) {
        expandCapacity(minimumCapacity);  // 扩容
    }
}

void expandCapacity(int minimumCapacity) {
    // 扩容策略：(原容量 * 2) + 2
    int newCapacity = value.length * 2 + 2;
    if (newCapacity - minimumCapacity < 0)
        newCapacity = minimumCapacity;
    if (newCapacity < 0) {
        if (minimumCapacity < 0)  // overflow
            throw new OutOfMemoryError();
        newCapacity = Integer.MAX_VALUE;
    }
    // 创建新数组，复制数据
    value = Arrays.copyOf(value, newCapacity);
}
```

**扩容示例**：

```
初始容量：16
添加17个字符：16 * 2 + 2 = 34
添加35个字符：34 * 2 + 2 = 70
```

### StringBuilder常用方法

```java
StringBuilder sb = new StringBuilder();

// 追加
sb.append("hello");
sb.append(" ").append("world");
sb.append(123);
sb.append(true);

// 插入
sb.insert(5, " beautiful");  // "hello beautiful world123true"

// 删除
sb.delete(5, 15);  // 删除索引[5, 15)的字符

// 替换
sb.replace(0, 5, "Hi");  // 替换索引[0, 5)的字符

// 反转
sb.reverse();

// 获取字符
char c = sb.charAt(0);

// 转换为String
String result = sb.toString();

// 容量管理
int capacity = sb.capacity();  // 当前容量
int length = sb.length();      // 当前长度
sb.ensureCapacity(100);        // 确保容量至少为100
sb.trimToSize();               // 缩小容量到实际长度
```

## 三、StringBuffer详解

### StringBuffer特点

- **可变**：可以修改内容
- **线程安全**：方法都是synchronized的
- **适用场景**：多线程字符串拼接

### StringBuffer vs StringBuilder

```java
// StringBuffer：线程安全
public final class StringBuffer extends AbstractStringBuilder {

    @Override
    public synchronized StringBuffer append(String str) {
        toStringCache = null;
        super.append(str);
        return this;
    }

    @Override
    public synchronized StringBuffer insert(int offset, String str) {
        toStringCache = null;
        super.insert(offset, str);
        return this;
    }

    // 所有修改方法都是synchronized的
}

// StringBuilder：非线程安全
public final class StringBuilder extends AbstractStringBuilder {

    @Override
    public StringBuilder append(String str) {
        super.append(str);
        return this;
    }

    // 没有synchronized
}
```

### 性能对比

```java
public class PerformanceTest {

    public static void main(String[] args) {
        int iterations = 100000;

        // 测试1: String拼接
        long start1 = System.currentTimeMillis();
        String s = "";
        for (int i = 0; i < iterations; i++) {
            s += i;
        }
        long end1 = System.currentTimeMillis();
        System.out.println("String: " + (end1 - start1) + "ms");  // 约10000ms

        // 测试2: StringBuilder
        long start2 = System.currentTimeMillis();
        StringBuilder sb = new StringBuilder();
        for (int i = 0; i < iterations; i++) {
            sb.append(i);
        }
        String result2 = sb.toString();
        long end2 = System.currentTimeMillis();
        System.out.println("StringBuilder: " + (end2 - start2) + "ms");  // 约10ms

        // 测试3: StringBuffer
        long start3 = System.currentTimeMillis();
        StringBuffer sbf = new StringBuffer();
        for (int i = 0; i < iterations; i++) {
            sbf.append(i);
        }
        String result3 = sbf.toString();
        long end3 = System.currentTimeMillis();
        System.out.println("StringBuffer: " + (end3 - start3) + "ms");  // 约20ms
    }
}
```

**性能排序**：StringBuilder > StringBuffer >> String

## 四、三者对比

### 详细对比表

| 特性 | String | StringBuilder | StringBuffer |
|------|--------|---------------|--------------|
| **可变性** | 不可变 | 可变 | 可变 |
| **线程安全** | 是（不可变） | 否 | 是（synchronized） |
| **性能** | 慢 | 快 | 较快 |
| **内存** | 每次修改创建新对象 | 原地修改 | 原地修改 |
| **适用场景** | 不变字符串 | 单线程拼接 | 多线程拼接 |
| **引入版本** | JDK 1.0 | JDK 1.5 | JDK 1.0 |

### 内存对比

```java
// String：每次拼接创建新对象
String s = "a";
s += "b";  // 新对象 "ab"
s += "c";  // 新对象 "abc"
// 总共创建：3个String对象 + 3个char[]数组

// StringBuilder：原地修改
StringBuilder sb = new StringBuilder("a");
sb.append("b");  // 原地修改
sb.append("c");  // 原地修改
// 总共创建：1个StringBuilder对象 + 1个char[]数组（可能扩容）
```

## 五、选择建议

### 使用场景

```java
// 场景1: 字符串不变
String name = "Tom";
String greeting = "Hello, " + name;  // 编译期优化，使用String

// 场景2: 单线程拼接（推荐StringBuilder）
public String buildSQL(List<String> conditions) {
    StringBuilder sql = new StringBuilder("SELECT * FROM users WHERE 1=1");
    for (String condition : conditions) {
        sql.append(" AND ").append(condition);
    }
    return sql.toString();
}

// 场景3: 多线程拼接（使用StringBuffer）
public class Logger {
    private StringBuffer logBuffer = new StringBuffer();

    public void log(String message) {
        // 多线程调用log方法
        logBuffer.append(new Date()).append(": ").append(message).append("\n");
    }

    public String getLogs() {
        return logBuffer.toString();
    }
}

// 场景4: 常量拼接（使用String）
String url = "https://" + "example.com" + "/api";  // 编译期优化
```

### 性能优化技巧

#### 技巧1: 预分配容量

```java
// 不推荐：频繁扩容
StringBuilder sb1 = new StringBuilder();  // 默认容量16
for (int i = 0; i < 1000; i++) {
    sb1.append("item");  // 多次扩容
}

// 推荐：预估容量
StringBuilder sb2 = new StringBuilder(4000);  // 4 * 1000
for (int i = 0; i < 1000; i++) {
    sb2.append("item");  // 无需扩容
}
```

#### 技巧2: 复用StringBuilder

```java
// 不推荐：每次创建新StringBuilder
public List<String> formatList(List<User> users) {
    List<String> result = new ArrayList<>();
    for (User user : users) {
        StringBuilder sb = new StringBuilder();  // 创建1000次
        sb.append(user.getName()).append(",").append(user.getAge());
        result.add(sb.toString());
    }
    return result;
}

// 推荐：复用StringBuilder
public List<String> formatListOptimized(List<User> users) {
    List<String> result = new ArrayList<>();
    StringBuilder sb = new StringBuilder(50);  // 只创建1次
    for (User user : users) {
        sb.setLength(0);  // 清空（不创建新对象）
        sb.append(user.getName()).append(",").append(user.getAge());
        result.add(sb.toString());
    }
    return result;
}
```

#### 技巧3: 链式调用

```java
// 推荐：链式调用
StringBuilder sb = new StringBuilder()
    .append("SELECT * FROM users")
    .append(" WHERE age > ")
    .append(18)
    .append(" AND status = '")
    .append("active")
    .append("'");
```

## 六、实际应用案例

### 案例1: 构建JSON

```java
public class JSONBuilder {

    // 使用StringBuilder构建JSON
    public static String buildUserJSON(User user) {
        StringBuilder json = new StringBuilder(200);
        json.append("{")
            .append("\"id\":").append(user.getId()).append(",")
            .append("\"name\":\"").append(user.getName()).append("\",")
            .append("\"age\":").append(user.getAge()).append(",")
            .append("\"email\":\"").append(user.getEmail()).append("\"")
            .append("}");
        return json.toString();
    }
}
```

### 案例2: 日志格式化

```java
public class Logger {

    private static final ThreadLocal<StringBuilder> BUILDER =
        ThreadLocal.withInitial(() -> new StringBuilder(256));

    public static String formatLog(String level, String message, Object... args) {
        StringBuilder sb = BUILDER.get();
        sb.setLength(0);  // 清空

        sb.append("[").append(level).append("] ")
          .append(LocalDateTime.now()).append(" - ")
          .append(String.format(message, args));

        return sb.toString();
    }
}
```

### 案例3: SQL构建器

```java
public class SQLBuilder {

    private final StringBuilder sql;
    private boolean whereAdded = false;

    public SQLBuilder(String table) {
        sql = new StringBuilder("SELECT * FROM ").append(table);
    }

    public SQLBuilder where(String condition) {
        if (!whereAdded) {
            sql.append(" WHERE ");
            whereAdded = true;
        } else {
            sql.append(" AND ");
        }
        sql.append(condition);
        return this;
    }

    public SQLBuilder orderBy(String column) {
        sql.append(" ORDER BY ").append(column);
        return this;
    }

    public SQLBuilder limit(int count) {
        sql.append(" LIMIT ").append(count);
        return this;
    }

    public String build() {
        return sql.toString();
    }
}

// 使用
String sql = new SQLBuilder("users")
    .where("age > 18")
    .where("status = 'active'")
    .orderBy("created_at DESC")
    .limit(10)
    .build();
```

## 扩展问题

**Q1: String为什么设计成不可变的？**
A:
1. **安全性**：String常用作HashMap的key，不可变保证hash值不变
2. **线程安全**：多线程可以安全共享
3. **性能**：可以缓存hash值，字符串常量池节省内存

**Q2: String的+操作符是如何实现的？**
A: 编译器会将+转换为StringBuilder.append()（运行时拼接）或直接合并字符串（编译期常量）。

**Q3: 什么时候用StringBuffer而不是StringBuilder？**
A: 只有在多线程环境下，多个线程需要修改同一个字符串时使用StringBuffer。大多数情况用StringBuilder。

**Q4: StringBuilder的初始容量如何选择？**
A: 根据实际需要估算。默认16，如果已知大概长度，最好指定容量避免扩容。

**Q5: String的intern()方法适合什么场景？**
A: 大量重复字符串的场景（如日志分析、配置管理），可以减少内存占用。但要注意常量池大小限制。

## 最佳实践

1. **不变字符串**：使用String
2. **单线程拼接**：使用StringBuilder（推荐）
3. **多线程拼接**：使用StringBuffer或锁
4. **循环拼接**：绝对不要用String的+操作符
5. **预估容量**：指定StringBuilder的初始容量
6. **复用对象**：ThreadLocal复用StringBuilder
7. **性能优化**：大量字符串操作使用StringBuilder

**核心总结**：
- String不可变，线程安全，每次修改创建新对象
- StringBuilder可变，非线程安全，性能最好
- StringBuffer可变，线程安全，性能略低于StringBuilder
- 90%的场景使用StringBuilder
- 循环中拼接字符串必须使用StringBuilder/StringBuffer
- 预估容量可以避免扩容，提升性能

# 衍生問題

- (待補充)
