---
aliases:
  - "Java 21 Sequenced Collections（有序集合）详解"
group: "Java"
subGroup: "Java21新特性"
scope: "理论考题"
tags: []
level: "Mid"
status: "未驗證"
date: 2025-11-21
---

# 問題

> Java 21 Sequenced Collections（有序集合）详解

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

## 一、为什么需要Sequenced Collections？

### 问题背景

在Java 21之前，集合框架中缺乏统一的方式来访问集合的**第一个**和**最后一个**元素。

```java
// 获取第一个和最后一个元素的传统方式

// List：简单
List<String> list = new ArrayList<>(Arrays.asList("A", "B", "C"));
String first = list.get(0);
String last = list.get(list.size() - 1);

// Deque：不同的API
Deque<String> deque = new ArrayDeque<>(Arrays.asList("A", "B", "C"));
String first = deque.getFirst();
String last = deque.getLast();

// SortedSet：更复杂
SortedSet<String> sortedSet = new TreeSet<>(Arrays.asList("A", "B", "C"));
String first = sortedSet.first();
String last = sortedSet.last();

// LinkedHashMap：最复杂
LinkedHashMap<String, Integer> map = new LinkedHashMap<>();
map.put("A", 1);
map.put("B", 2);
map.put("C", 3);
String firstKey = map.keySet().iterator().next();  // 获取第一个
String lastKey = null;
for (String key : map.keySet()) {  // 遍历到最后一个
    lastKey = key;
}
```

**问题**：
- API不统一，每种集合有不同的方法
- 获取最后一个元素很复杂（尤其是LinkedHashMap）
- 缺少统一的反向视图

## 二、Sequenced Collections概述

### 新增接口层次结构

```
                    ┌──────────────────┐
                    │   Collection     │
                    └──────────────────┘
                             ▲
                             │
                    ┌────────┴────────┐
                    │                 │
         ┌────────────────────┐  ┌──────────────────┐
         │ SequencedCollection│  │      Map         │
         └────────────────────┘  └──────────────────┘
                   ▲                 　　　     ▲
          ┌────────┴────────┐         　　　    │
          │                 │    　　　┌────────┴────────┐
   ┌──────────┐      ┌─────────────┐　 │ SequencedMap   │
   │   List   │      │ SequencedSet│ 　└────────────────┘
   └──────────┘      └─────────────┘         　 ▲
          ▲                 ▲             　 　 │
          │                 │     　 ┌──────────┴────────┐
    ArrayList         SortedSet    　│  SequencedSortedSet│
    LinkedList        LinkedHashSet └─────────────────┘
                      ...                   ▲
                                    　       │
                                       SortedMap
                                       TreeMap
                                       LinkedHashMap
```

### 核心接口

#### 1. SequencedCollection

```java
public interface SequencedCollection<E> extends Collection<E> {

    // 获取第一个和最后一个元素
    E getFirst();
    E getLast();

    // 添加元素到开头或结尾
    void addFirst(E e);
    void addLast(E e);

    // 移除第一个或最后一个元素
    E removeFirst();
    E removeLast();

    // 反转视图
    SequencedCollection<E> reversed();
}
```

#### 2. SequencedSet

```java
public interface SequencedSet<E>
    extends Set<E>, SequencedCollection<E> {

    @Override
    SequencedSet<E> reversed();
}
```

#### 3. SequencedMap

```java
public interface SequencedMap<K, V> extends Map<K, V> {

    // 获取第一个和最后一个Entry
    Map.Entry<K, V> firstEntry();
    Map.Entry<K, V> lastEntry();

    // 添加或更新第一个和最后一个Entry
    Map.Entry<K, V> pollFirstEntry();
    Map.Entry<K, V> pollLastEntry();

    // 反转视图
    SequencedMap<K, V> reversed();

    // 有序的key、value、entry视图
    SequencedSet<K> sequencedKeySet();
    SequencedCollection<V> sequencedValues();
    SequencedSet<Map.Entry<K, V>> sequencedEntrySet();
}
```

## 三、使用示例

### 1. SequencedCollection基本使用

```java
public class SequencedCollectionDemo {

    public static void main(String[] args) {
        // List实现了SequencedCollection
        List<String> list = new ArrayList<>();
        list.add("B");
        list.add("C");

        // 新API：添加到开头和结尾
        list.addFirst("A");    // [A, B, C]
        list.addLast("D");     // [A, B, C, D]

        // 新API：获取第一个和最后一个
        String first = list.getFirst();  // "A"
        String last = list.getLast();    // "D"

        // 新API：移除第一个和最后一个
        list.removeFirst();    // [B, C, D]
        list.removeLast();     // [B, C]

        // 新API：反转视图
        SequencedCollection<String> reversed = list.reversed();
        System.out.println(reversed);  // [C, B]

        // 修改反转视图会影响原集合
        reversed.addFirst("Z");  // 在reversed的开头添加，相当于在list的末尾添加
        System.out.println(list);  // [B, C, Z]
    }
}
```

### 2. SequencedSet使用

```java
public class SequencedSetDemo {

    public static void main(String[] args) {
        // LinkedHashSet实现了SequencedSet
        SequencedSet<Integer> set = new LinkedHashSet<>();
        set.add(2);
        set.add(3);
        set.addFirst(1);   // [1, 2, 3]
        set.addLast(4);    // [1, 2, 3, 4]

        System.out.println("First: " + set.getFirst());  // 1
        System.out.println("Last: " + set.getLast());    // 4

        // 反转视图
        SequencedSet<Integer> reversed = set.reversed();
        System.out.println(reversed);  // [4, 3, 2, 1]

        // 迭代反转视图
        for (Integer i : reversed) {
            System.out.print(i + " ");  // 4 3 2 1
        }
    }
}
```

### 3. SequencedMap使用

```java
public class SequencedMapDemo {

    public static void main(String[] args) {
        // LinkedHashMap实现了SequencedMap
        SequencedMap<String, Integer> map = new LinkedHashMap<>();
        map.put("B", 2);
        map.put("C", 3);

        // 新API：添加到开头（Java 21之前很难实现）
        map.putFirst("A", 1);  // {A=1, B=2, C=3}
        map.putLast("D", 4);   // {A=1, B=2, C=3, D=4}

        // 新API：获取第一个和最后一个Entry
        Map.Entry<String, Integer> first = map.firstEntry();
        System.out.println(first.getKey() + "=" + first.getValue());  // A=1

        Map.Entry<String, Integer> last = map.lastEntry();
        System.out.println(last.getKey() + "=" + last.getValue());    // D=4

        // 新API：移除并返回第一个Entry
        Map.Entry<String, Integer> removed = map.pollFirstEntry();
        System.out.println("Removed: " + removed);  // A=1
        System.out.println(map);  // {B=2, C=3, D=4}

        // 新API：反转视图
        SequencedMap<String, Integer> reversed = map.reversed();
        System.out.println(reversed);  // {D=4, C=3, B=2}

        // 有序的key视图
        SequencedSet<String> keys = map.sequencedKeySet();
        System.out.println("Keys: " + keys);  // [B, C, D]

        // 有序的value视图
        SequencedCollection<Integer> values = map.sequencedValues();
        System.out.println("Values: " + values);  // [2, 3, 4]
    }
}
```

## 四、反转视图详解

### 反转视图的特性

```java
List<String> list = new ArrayList<>(Arrays.asList("A", "B", "C"));

// 获取反转视图
SequencedCollection<String> reversed = list.reversed();
System.out.println(reversed);  // [C, B, A]

// 特性1：反转视图是原集合的"视图"，不是副本
reversed.addFirst("D");  // 在reversed的开头添加
System.out.println(list);  // [A, B, C, D] - 原集合也改变了

// 特性2：双向关联
list.addLast("E");
System.out.println(reversed);  // [E, D, C, B, A] - 反转视图也改变了

// 特性3：反转的反转是原集合
SequencedCollection<String> reversedTwice = reversed.reversed();
System.out.println(reversedTwice == list);  // true（可能）
```

### 反转视图的应用

```java
public class ReversedViewDemo {

    // 场景1：反向遍历
    public void reverseIteration(List<String> list) {
        // Java 21之前：使用ListIterator
        ListIterator<String> it = list.listIterator(list.size());
        while (it.hasPrevious()) {
            System.out.println(it.previous());
        }

        // Java 21：使用reversed()
        for (String s : list.reversed()) {
            System.out.println(s);
        }
    }

    // 场景2：反向操作队列
    public void reverseQueue(Deque<String> deque) {
        SequencedCollection<String> reversed = deque.reversed();

        // 从队尾开始处理
        while (!reversed.isEmpty()) {
            String item = reversed.removeFirst();  // 移除队尾元素
            process(item);
        }
    }

    // 场景3：LRU缓存
    public class LRUCache<K, V> {
        private final LinkedHashMap<K, V> cache;
        private final int capacity;

        public LRUCache(int capacity) {
            this.capacity = capacity;
            this.cache = new LinkedHashMap<>();
        }

        public void put(K key, V value) {
            // 移除旧值（如果存在）
            cache.remove(key);

            // 添加到末尾（最近使用）
            cache.putLast(key, value);

            // 超过容量，移除最久未使用的（第一个）
            if (cache.size() > capacity) {
                cache.pollFirstEntry();
            }
        }

        public V get(K key) {
            V value = cache.remove(key);
            if (value != null) {
                cache.putLast(key, value);  // 移动到末尾
            }
            return value;
        }

        public void printLRU() {
            // 打印LRU顺序（最久未使用在前）
            for (K key : cache.sequencedKeySet()) {
                System.out.println(key);
            }
        }
    }
}
```

## 五、性能特性

### 时间复杂度

| 操作 | ArrayList | LinkedList | LinkedHashSet | TreeSet | LinkedHashMap |
|------|-----------|------------|---------------|---------|---------------|
| addFirst() | O(n) | O(1) | O(1) | O(log n) | O(1) |
| addLast() | O(1) | O(1) | O(1) | O(log n) | O(1) |
| getFirst() | O(1) | O(1) | O(1) | O(log n) | O(1) |
| getLast() | O(1) | O(1) | O(1) | O(log n) | O(1) |
| removeFirst() | O(n) | O(1) | O(1) | O(log n) | O(1) |
| removeLast() | O(1) | O(1) | O(1) | O(log n) | O(1) |

### 使用建议

```java
// ArrayList：适合读多写少
List<String> list = new ArrayList<>();
list.addLast("A");     // 快
list.removeFirst();    // 慢（需要移动所有元素）

// LinkedList：适合频繁首尾操作
List<String> list = new LinkedList<>();
list.addFirst("A");    // 快
list.removeLast();     // 快

// LinkedHashSet：保持插入顺序的Set
SequencedSet<String> set = new LinkedHashSet<>();
set.addFirst("A");     // 快
set.getLast();         // 快

// TreeSet：自动排序
SequencedSet<Integer> set = new TreeSet<>();
set.add(3);
set.add(1);
set.add(2);
System.out.println(set);  // [1, 2, 3] - 自动排序
```

## 六、实际应用场景

### 场景1：实现双端队列

```java
public class TaskQueue {
    private final Deque<Task> queue = new ArrayDeque<>();

    // 高优先级任务加到队首
    public void addUrgentTask(Task task) {
        queue.addFirst(task);
    }

    // 普通任务加到队尾
    public void addNormalTask(Task task) {
        queue.addLast(task);
    }

    // 取出下一个任务
    public Task nextTask() {
        return queue.removeFirst();
    }

    // 查看队首任务
    public Task peekNext() {
        return queue.getFirst();
    }

    // 反向遍历（从队尾到队首）
    public void printReversed() {
        for (Task task : queue.reversed()) {
            System.out.println(task);
        }
    }
}
```

### 场景2：历史记录管理

```java
public class BrowserHistory {
    private final LinkedHashMap<String, String> history = new LinkedHashMap<>();
    private final int maxSize;

    public BrowserHistory(int maxSize) {
        this.maxSize = maxSize;
    }

    public void visit(String url, String title) {
        // 移除旧记录（如果存在）
        history.remove(url);

        // 添加到最后（最新）
        history.putLast(url, title);

        // 超过容量，移除最旧的
        if (history.size() > maxSize) {
            history.pollFirstEntry();
        }
    }

    public void printHistory() {
        // 按访问顺序打印（最旧到最新）
        history.sequencedEntrySet().forEach(entry -> {
            System.out.println(entry.getValue() + ": " + entry.getKey());
        });
    }

    public void printRecentFirst() {
        // 按访问顺序打印（最新到最旧）
        history.reversed().sequencedEntrySet().forEach(entry -> {
            System.out.println(entry.getValue() + ": " + entry.getKey());
        });
    }

    public String getMostRecent() {
        return history.lastEntry().getKey();
    }

    public String getOldest() {
        return history.firstEntry().getKey();
    }
}
```

### 场景3：滑动窗口

```java
public class SlidingWindow<T> {
    private final Deque<T> window;
    private final int size;

    public SlidingWindow(int size) {
        this.size = size;
        this.window = new ArrayDeque<>(size);
    }

    public void add(T element) {
        // 窗口满了，移除最旧的
        if (window.size() >= size) {
            window.removeFirst();
        }

        // 添加新元素
        window.addLast(element);
    }

    public T getOldest() {
        return window.getFirst();
    }

    public T getNewest() {
        return window.getLast();
    }

    public List<T> getAll() {
        return new ArrayList<>(window);
    }

    public List<T> getAllReversed() {
        return new ArrayList<>(window.reversed());
    }
}

// 使用：计算移动平均
SlidingWindow<Integer> window = new SlidingWindow<>(5);
for (int value : dataStream) {
    window.add(value);
    double avg = window.getAll().stream()
        .mapToInt(Integer::intValue)
        .average()
        .orElse(0);
    System.out.println("Moving average: " + avg);
}
```

## 七、迁移指南

### 升级到Java 21

```java
// 旧代码
List<String> list = new ArrayList<>();
String first = list.isEmpty() ? null : list.get(0);
String last = list.isEmpty() ? null : list.get(list.size() - 1);

// 新代码
List<String> list = new ArrayList<>();
String first = list.getFirst();  // 如果为空会抛NoSuchElementException
String last = list.getLast();

// 安全版本
String first = list.isEmpty() ? null : list.getFirst();
String last = list.isEmpty() ? null : list.getLast();

// 旧代码：获取LinkedHashMap的最后一个key
String lastKey = null;
for (String key : map.keySet()) {
    lastKey = key;
}

// 新代码
String lastKey = map.lastEntry().getKey();
```

## 扩展问题

**Q1: 为什么ArrayList.addFirst()是O(n)？**
A: 需要将所有元素后移一位，所以是O(n)。如果频繁addFirst，应使用LinkedList。

**Q2: reversed()返回的是副本还是视图？**
A: 视图。修改视图会影响原集合，反之亦然。

**Q3: TreeSet的reversed()如何实现？**
A: TreeSet内部使用红黑树，reversed()返回一个逆序遍历的视图，无需重新排序。

**Q4: 为什么需要SequencedMap而不是直接用List<Entry>？**
A: SequencedMap保留了Map的语义（key唯一），同时提供了顺序访问能力。

## 最佳实践

1. **选择合适的实现类**：根据操作频率选择ArrayList、LinkedList等
2. **使用反转视图避免创建副本**：节省内存和时间
3. **利用统一API**：编写更通用的代码
4. **注意空集合**：getFirst()和getLast()在空集合上会抛异常

**核心总结**：
- Sequenced Collections统一了有序集合的API
- 提供了便捷的首尾元素访问方法
- 反转视图是高效的视图，不是副本
- 简化了LRU缓存、历史记录等场景的实现
- 是Java集合框架的重要改进

# 衍生問題

- (待補充)
