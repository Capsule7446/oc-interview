---
aliases:
  - "HashSet、LinkedHashSet、TreeSet详解"
group: "Java"
subGroup: "Java集合"
scope: "理论考题"
tags: []
level: "Mid"
status: "未驗證"
date: 2025-11-21
---

# 問題

> HashSet、LinkedHashSet、TreeSet详解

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

## 一、Set接口概述

### Set的特点

- **不允许重复元素**：每个元素只能出现一次
- **最多一个null**：HashSet和LinkedHashSet允许一个null，TreeSet不允许
- **无索引**：不能通过索引访问元素

### Set继承体系

```
        Set (接口)
         │
    ┌────┼────────────────┐
    │    │                │
 HashSet LinkedHashSet  SortedSet
    │                     │
    │                  NavigableSet
    │                     │
    └──────────────── TreeSet
```

## 二、HashSet详解

### 底层原理

**HashSet基于HashMap实现**，元素作为HashMap的key存储：

```java
public class HashSet<E> extends AbstractSet<E> {

    // 底层使用HashMap
    private transient HashMap<E,Object> map;

    // 所有value使用同一个对象（占位符）
    private static final Object PRESENT = new Object();

    // 无参构造
    public HashSet() {
        map = new HashMap<>();
    }

    // 添加元素
    public boolean add(E e) {
        // key是元素，value是PRESENT
        return map.put(e, PRESENT) == null;
    }

    // 删除元素
    public boolean remove(Object o) {
        return map.remove(o) == PRESENT;
    }

    // 判断是否包含
    public boolean contains(Object o) {
        return map.containsKey(o);
    }

    // 获取大小
    public int size() {
        return map.size();
    }
}
```

**存储结构**：

```
HashSet存储 {"A", "B", "C"}

HashMap内部：
key    | value
-------|--------
"A"    | PRESENT
"B"    | PRESENT
"C"    | PRESENT
```

### HashSet特点

```java
// 1. 无序（不保证插入顺序）
Set<String> set = new HashSet<>();
set.add("Java");
set.add("Python");
set.add("C++");
System.out.println(set);  // 输出顺序不确定

// 2. 允许null
set.add(null);  // OK

// 3. 不允许重复
set.add("Java");  // 返回false，不会添加

// 4. 基于hash判断重复
// 元素必须正确实现hashCode()和equals()
```

### 判断重复的过程

```java
// 添加元素时的判断流程：
// 1. 计算hashCode()
// 2. 根据hashCode计算存储位置
// 3. 如果位置为空，直接存储
// 4. 如果位置不为空，调用equals()比较
// 5. equals()返回true，不存储（重复）
// 6. equals()返回false，存储（hash冲突但不重复）

public class User {
    private String id;
    private String name;

    // 必须重写hashCode和equals
    @Override
    public int hashCode() {
        return Objects.hash(id);
    }

    @Override
    public boolean equals(Object obj) {
        if (this == obj) return true;
        if (obj == null || getClass() != obj.getClass()) return false;
        User user = (User) obj;
        return Objects.equals(id, user.id);
    }
}

Set<User> users = new HashSet<>();
users.add(new User("1", "Alice"));
users.add(new User("1", "Bob"));  // id相同，视为重复，不添加
System.out.println(users.size());  // 1
```

### 时间复杂度

| 操作 | 平均时间复杂度 | 最坏时间复杂度 |
|------|--------------|--------------|
| add | O(1) | O(n) |
| remove | O(1) | O(n) |
| contains | O(1) | O(n) |

## 三、LinkedHashSet详解

### 底层原理

**LinkedHashSet基于LinkedHashMap实现**，在HashSet基础上维护了插入顺序：

```java
public class LinkedHashSet<E> extends HashSet<E> {

    public LinkedHashSet() {
        // 调用HashSet的构造方法，传入初始容量、负载因子和dummy参数
        super(16, .75f, true);
    }
}

// HashSet中的对应构造方法
HashSet(int initialCapacity, float loadFactor, boolean dummy) {
    // 使用LinkedHashMap
    map = new LinkedHashMap<>(initialCapacity, loadFactor);
}
```

**存储结构**：

```
LinkedHashSet存储 {"Java", "Python", "C++"}（按插入顺序）

LinkedHashMap内部：
   数组 + 链表/红黑树 + 双向链表

   双向链表维护插入顺序：
   head → "Java" ↔ "Python" ↔ "C++" → tail
```

### LinkedHashSet特点

```java
// 1. 有序（保持插入顺序）
Set<String> set = new LinkedHashSet<>();
set.add("Java");
set.add("Python");
set.add("C++");
System.out.println(set);  // [Java, Python, C++]（保持插入顺序）

// 2. 允许null
set.add(null);  // OK

// 3. 性能略低于HashSet
// 维护双向链表有额外开销
```

### 与HashSet的对比

```java
public class SetOrderDemo {

    public static void main(String[] args) {
        // HashSet：无序
        Set<Integer> hashSet = new HashSet<>();
        hashSet.add(3);
        hashSet.add(1);
        hashSet.add(2);
        System.out.println("HashSet: " + hashSet);
        // 输出可能：[1, 2, 3] 或其他顺序

        // LinkedHashSet：保持插入顺序
        Set<Integer> linkedHashSet = new LinkedHashSet<>();
        linkedHashSet.add(3);
        linkedHashSet.add(1);
        linkedHashSet.add(2);
        System.out.println("LinkedHashSet: " + linkedHashSet);
        // 输出：[3, 1, 2]（插入顺序）
    }
}
```

## 四、TreeSet详解

### 底层原理

**TreeSet基于TreeMap实现**，内部使用红黑树存储元素：

```java
public class TreeSet<E> extends AbstractSet<E> implements NavigableSet<E> {

    // 底层使用NavigableMap（TreeMap）
    private transient NavigableMap<E,Object> m;

    private static final Object PRESENT = new Object();

    public TreeSet() {
        this(new TreeMap<E,Object>());
    }

    public TreeSet(Comparator<? super E> comparator) {
        this(new TreeMap<>(comparator));
    }

    public boolean add(E e) {
        return m.put(e, PRESENT) == null;
    }
}
```

**存储结构**：

```
TreeSet存储 {5, 3, 8, 1, 4}

红黑树结构：
        5(B)
       /    \
     3(R)   8(B)
    /   \
  1(B)  4(B)

中序遍历：1, 3, 4, 5, 8（有序）
```

### TreeSet特点

```java
// 1. 有序（自然排序或自定义排序）
Set<Integer> set = new TreeSet<>();
set.add(5);
set.add(3);
set.add(8);
set.add(1);
System.out.println(set);  // [1, 3, 5, 8]（自动排序）

// 2. 不允许null
set.add(null);  // NullPointerException

// 3. 元素必须可比较
// 实现Comparable接口，或提供Comparator
```

### 排序方式

#### 方式1: 自然排序（Comparable）

```java
// 元素实现Comparable接口
public class User implements Comparable<User> {
    private String name;
    private int age;

    @Override
    public int compareTo(User other) {
        // 按年龄排序
        return Integer.compare(this.age, other.age);
    }
}

Set<User> users = new TreeSet<>();
users.add(new User("Alice", 25));
users.add(new User("Bob", 20));
users.add(new User("Charlie", 30));
// 遍历顺序：Bob(20), Alice(25), Charlie(30)
```

#### 方式2: 定制排序（Comparator）

```java
// 使用Comparator自定义排序
Set<User> users = new TreeSet<>((u1, u2) -> {
    // 按名字排序
    return u1.getName().compareTo(u2.getName());
});

users.add(new User("Charlie", 30));
users.add(new User("Alice", 25));
users.add(new User("Bob", 20));
// 遍历顺序：Alice, Bob, Charlie
```

### TreeSet特有方法

```java
TreeSet<Integer> set = new TreeSet<>();
set.addAll(Arrays.asList(1, 3, 5, 7, 9));

// NavigableSet方法
Integer first = set.first();       // 1（最小元素）
Integer last = set.last();         // 9（最大元素）
Integer lower = set.lower(5);      // 3（小于5的最大元素）
Integer higher = set.higher(5);    // 7（大于5的最小元素）
Integer floor = set.floor(4);      // 3（小于等于4的最大元素）
Integer ceiling = set.ceiling(4);  // 5（大于等于4的最小元素）

// 获取子集
SortedSet<Integer> sub = set.subSet(3, 7);  // [3, 5]（3到7，不包括7）
SortedSet<Integer> head = set.headSet(5);   // [1, 3]（小于5）
SortedSet<Integer> tail = set.tailSet(5);   // [5, 7, 9]（大于等于5）

// 降序遍历
NavigableSet<Integer> descending = set.descendingSet();
System.out.println(descending);  // [9, 7, 5, 3, 1]

// 弹出元素
Integer pollFirst = set.pollFirst();  // 1（弹出最小）
Integer pollLast = set.pollLast();    // 9（弹出最大）
```

### 时间复杂度

| 操作 | 时间复杂度 |
|------|-----------|
| add | O(log n) |
| remove | O(log n) |
| contains | O(log n) |
| first/last | O(log n) |

## 五、三者对比

### 详细对比表

| 特性 | HashSet | LinkedHashSet | TreeSet |
|------|---------|---------------|---------|
| **底层结构** | HashMap | LinkedHashMap | TreeMap（红黑树） |
| **排序** | 无序 | 插入顺序 | 自然/定制排序 |
| **null值** | 允许1个 | 允许1个 | 不允许 |
| **查找复杂度** | O(1) | O(1) | O(log n) |
| **插入复杂度** | O(1) | O(1) | O(log n) |
| **线程安全** | 否 | 否 | 否 |
| **迭代顺序** | 不确定 | 插入顺序 | 排序顺序 |
| **内存占用** | 小 | 中 | 大 |

### 选择建议

```
需要快速查找，不关心顺序？ → HashSet
需要保持插入顺序？ → LinkedHashSet
需要元素排序？ → TreeSet
```

### 性能对比

```java
public class SetPerformanceTest {

    public static void main(String[] args) {
        int count = 1000000;

        // HashSet
        long start1 = System.currentTimeMillis();
        Set<Integer> hashSet = new HashSet<>();
        for (int i = 0; i < count; i++) {
            hashSet.add(i);
        }
        long end1 = System.currentTimeMillis();
        System.out.println("HashSet添加: " + (end1 - start1) + "ms");  // 约50ms

        // LinkedHashSet
        long start2 = System.currentTimeMillis();
        Set<Integer> linkedHashSet = new LinkedHashSet<>();
        for (int i = 0; i < count; i++) {
            linkedHashSet.add(i);
        }
        long end2 = System.currentTimeMillis();
        System.out.println("LinkedHashSet添加: " + (end2 - start2) + "ms");  // 约60ms

        // TreeSet
        long start3 = System.currentTimeMillis();
        Set<Integer> treeSet = new TreeSet<>();
        for (int i = 0; i < count; i++) {
            treeSet.add(i);
        }
        long end3 = System.currentTimeMillis();
        System.out.println("TreeSet添加: " + (end3 - start3) + "ms");  // 约200ms
    }
}
```

## 六、实际应用场景

### 场景1: 去重

```java
// 使用HashSet去重（最快）
public List<String> removeDuplicates(List<String> list) {
    return new ArrayList<>(new HashSet<>(list));
}

// 保持原始顺序去重（LinkedHashSet）
public List<String> removeDuplicatesKeepOrder(List<String> list) {
    return new ArrayList<>(new LinkedHashSet<>(list));
}
```

### 场景2: 排行榜

```java
// 使用TreeSet实现排行榜
public class LeaderBoard {

    private TreeSet<Player> players = new TreeSet<>(
        Comparator.comparingInt(Player::getScore).reversed()
            .thenComparing(Player::getName)
    );

    public void addPlayer(Player player) {
        players.add(player);
    }

    public List<Player> getTopN(int n) {
        return players.stream().limit(n).collect(Collectors.toList());
    }
}
```

### 场景3: 缓存淘汰（LRU）

```java
// 使用LinkedHashSet实现简单LRU
public class SimpleLRUCache<T> {

    private final int capacity;
    private final LinkedHashSet<T> cache;

    public SimpleLRUCache(int capacity) {
        this.capacity = capacity;
        this.cache = new LinkedHashSet<>();
    }

    public void access(T item) {
        // 移除再添加，保证最近访问的在末尾
        cache.remove(item);
        cache.add(item);

        // 超过容量，删除最老的元素（头部）
        if (cache.size() > capacity) {
            T oldest = cache.iterator().next();
            cache.remove(oldest);
        }
    }
}
```

### 场景4: 有序事件处理

```java
// 使用TreeSet按时间排序处理事件
public class EventScheduler {

    private TreeSet<Event> events = new TreeSet<>(
        Comparator.comparing(Event::getTime)
    );

    public void schedule(Event event) {
        events.add(event);
    }

    public Event getNextEvent() {
        return events.pollFirst();  // 获取最早的事件
    }
}
```

## 扩展问题

**Q1: HashSet如何保证元素不重复？**
A: 通过hashCode()确定位置，通过equals()判断是否相同。

**Q2: TreeSet的元素为什么不能为null？**
A: TreeSet需要比较元素大小，null无法比较。

**Q3: LinkedHashSet比HashSet慢多少？**
A: 约10-20%，主要是维护双向链表的开销。

**Q4: 如何遍历Set时删除元素？**
A:
```java
// 使用迭代器
Iterator<String> it = set.iterator();
while (it.hasNext()) {
    String item = it.next();
    if (shouldRemove(item)) {
        it.remove();  // 安全删除
    }
}

// 或使用removeIf (Java 8+)
set.removeIf(item -> shouldRemove(item));
```

## 最佳实践

1. **默认选择HashSet**：性能最好
2. **需要顺序选LinkedHashSet**：保持插入顺序
3. **需要排序选TreeSet**：自动维护排序
4. **重写hashCode和equals**：自定义对象作为元素时必须重写
5. **避免在遍历中直接删除**：使用迭代器或removeIf

**核心总结**：
- HashSet：基于HashMap，无序，O(1)操作，最快
- LinkedHashSet：基于LinkedHashMap，插入顺序，O(1)操作
- TreeSet：基于TreeMap（红黑树），排序顺序，O(log n)操作
- 三者都不允许重复元素，非线程安全
- 选择依据：性能优先HashSet，需顺序选LinkedHashSet，需排序选TreeSet

# 衍生問題

- (待補充)
