---
aliases:
  - "ConcurrentHashMap的实现原理（JDK7 vs JDK8）？"
group: "Java"
subGroup: "并发编程"
scope: "理论考题"
tags: []
level: "Senior"
status: "未驗證"
date: 2025-11-21
---

# 問題

> ConcurrentHashMap的实现原理（JDK7 vs JDK8）？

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

## 一、为什么需要ConcurrentHashMap？

### HashMap的问题

**线程不安全**：
```java
// 多线程环境下HashMap可能导致死循环、数据丢失
Map<String, String> map = new HashMap<>();

// 线程1
new Thread(() -> {
    for (int i = 0; i < 10000; i++) {
        map.put("key" + i, "value" + i);
    }
}).start();

// 线程2
new Thread(() -> {
    for (int i = 10000; i < 20000; i++) {
        map.put("key" + i, "value" + i);
    }
}).start();

// 可能出现：
// 1. 数据丢失
// 2. JDK 7中可能死循环（扩容时链表成环）
// 3. size()不准确
```

### Hashtable的问题

**性能差**：
```java
// Hashtable对所有方法都加synchronized
public synchronized V put(K key, V value) { ... }
public synchronized V get(Object key) { ... }

// 任何时候只有一个线程能访问，并发度为1
```

### ConcurrentHashMap的优势

1. **线程安全**：使用分段锁或CAS保证线程安全
2. **高并发**：允许多个线程同时读写不同的段
3. **高性能**：相比Hashtable，并发性能大幅提升

## 二、JDK 7的实现 - Segment分段锁

### 整体结构

```
ConcurrentHashMap
    │
    ├─ Segment 0  (extends ReentrantLock)
    │     ├─ HashEntry[]
    │     │     ├─ Node1 → Node2 → Node3
    │     │     ├─ Node4
    │     │     └─ ...
    │
    ├─ Segment 1
    │     ├─ HashEntry[]
    │
    ├─ Segment 2
    │     ├─ HashEntry[]
    │
    └─ ...
```

**核心思想**：
- 将整个Map分为多个**Segment**（默认16个）
- 每个Segment是一个小的HashMap
- Segment继承ReentrantLock，本身就是一把锁
- 不同Segment之间可以并发访问

### 关键代码结构

```java
// JDK 7 ConcurrentHashMap
public class ConcurrentHashMap<K, V> extends AbstractMap<K, V>
        implements ConcurrentMap<K, V>, Serializable {

    // Segment数组
    final Segment<K,V>[] segments;

    // Segment类
    static final class Segment<K,V> extends ReentrantLock
            implements Serializable {

        // 每个Segment内部是一个小的HashMap
        transient volatile HashEntry<K,V>[] table;

        transient int count;  // Segment中的元素数量

        transient int modCount;  // 修改次数

        transient int threshold;  // 扩容阈值
    }

    // 链表节点
    static final class HashEntry<K,V> {
        final int hash;
        final K key;
        volatile V value;
        volatile HashEntry<K,V> next;
    }
}
```

### put操作流程

```java
public V put(K key, V value) {
    Segment<K,V> s;
    if (value == null) throw new NullPointerException();

    // 1. 计算hash值
    int hash = hash(key);

    // 2. 定位到Segment
    int j = (hash >>> segmentShift) & segmentMask;

    // 3. 获取Segment（可能需要初始化）
    s = ensureSegment(j);

    // 4. 调用Segment的put方法
    return s.put(key, hash, value, false);
}

// Segment的put方法
final V put(K key, int hash, V value, boolean onlyIfAbsent) {
    // 1. 尝试获取锁，失败则自旋获取
    HashEntry<K,V> node = tryLock() ? null :
        scanAndLockForPut(key, hash, value);

    V oldValue;
    try {
        HashEntry<K,V>[] tab = table;
        // 2. 计算在table中的索引
        int index = (tab.length - 1) & hash;
        HashEntry<K,V> first = entryAt(tab, index);

        // 3. 遍历链表
        for (HashEntry<K,V> e = first;;) {
            if (e != null) {
                K k;
                // 3.1 找到相同key，更新value
                if ((k = e.key) == key ||
                    (e.hash == hash && key.equals(k))) {
                    oldValue = e.value;
                    if (!onlyIfAbsent) {
                        e.value = value;
                        ++modCount;
                    }
                    break;
                }
                e = e.next;
            }
            else {
                // 3.2 未找到，插入新节点
                if (node != null)
                    node.setNext(first);
                else
                    node = new HashEntry<K,V>(hash, key, value, first);

                int c = count + 1;
                // 4. 检查是否需要扩容
                if (c > threshold && tab.length < MAXIMUM_CAPACITY)
                    rehash(node);
                else
                    setEntryAt(tab, index, node);

                ++modCount;
                count = c;
                oldValue = null;
                break;
            }
        }
    } finally {
        // 5. 释放锁
        unlock();
    }
    return oldValue;
}
```

### get操作流程

```java
public V get(Object key) {
    Segment<K,V> s;
    HashEntry<K,V>[] tab;

    int hash = hash(key);
    // 1. 定位到Segment
    long u = (((hash >>> segmentShift) & segmentMask) << SSHIFT) + SBASE;
    if ((s = (Segment<K,V>)UNSAFE.getObjectVolatile(segments, u)) != null &&
        (tab = s.table) != null) {

        // 2. 在Segment中查找
        for (HashEntry<K,V> e = (HashEntry<K,V>) UNSAFE.getObjectVolatile
                 (tab, ((long)(((tab.length - 1) & hash)) << TSHIFT) + TBASE);
             e != null; e = e.next) {

            K k;
            if ((k = e.key) == key || (e.hash == hash && key.equals(k)))
                return e.value;
        }
    }
    return null;
}
```

**注意**：get操作不需要加锁！因为：
- value使用volatile修饰，保证可见性
- HashEntry的next也是volatile

### size操作

```java
public int size() {
    final Segment<K,V>[] segments = this.segments;
    int size;
    boolean overflow; // true if size overflows 32 bits
    long sum;         // sum of modCounts
    long last = 0L;   // previous sum
    int retries = -1; // first iteration isn't retry

    try {
        for (;;) {
            // 1. 尝试不加锁计算size（最多重试2次）
            if (retries++ == RETRIES_BEFORE_LOCK) {
                // 2. 重试失败，给所有Segment加锁
                for (int j = 0; j < segments.length; ++j)
                    ensureSegment(j).lock();
            }

            sum = 0L;
            size = 0;
            overflow = false;

            // 3. 累加所有Segment的count
            for (int j = 0; j < segments.length; ++j) {
                Segment<K,V> seg = segmentAt(segments, j);
                if (seg != null) {
                    sum += seg.modCount;
                    int c = seg.count;
                    if (c < 0 || (size += c) < 0)
                        overflow = true;
                }
            }

            // 4. 检查是否有修改
            if (sum == last)
                break;
            last = sum;
        }
    } finally {
        // 5. 释放所有锁
        if (retries > RETRIES_BEFORE_LOCK) {
            for (int j = 0; j < segments.length; ++j)
                segmentAt(segments, j).unlock();
        }
    }
    return overflow ? Integer.MAX_VALUE : size;
}
```

### JDK 7的特点

**优点**：
- 分段锁减少了锁竞争，提高并发度
- 默认16个Segment，理论上支持16个线程同时写入

**缺点**：
- Segment数组一旦初始化，大小无法改变
- 锁的粒度仍然较大（一个Segment可能包含多个HashEntry）
- size、containsValue等操作需要遍历所有Segment，效率低

## 三、JDK 8的实现 - CAS + synchronized

### 整体结构

```
ConcurrentHashMap (JDK 8)
    │
    ├─ Node[] table
    │     ├─ Node1 → Node2 → Node3 (链表)
    │     ├─ TreeNode (红黑树)
    │     ├─ Node4
    │     └─ ...
```

**核心变化**：
1. 取消Segment分段锁
2. 采用CAS + synchronized控制并发
3. 链表长度超过8时转为红黑树
4. 与HashMap 1.8的结构类似

### 关键代码结构

```java
// JDK 8 ConcurrentHashMap
public class ConcurrentHashMap<K,V> extends AbstractMap<K,V>
        implements ConcurrentMap<K,V>, Serializable {

    // Node数组
    transient volatile Node<K,V>[] table;

    // 用于扩容的临时数组
    private transient volatile Node<K,V>[] nextTable;

    // 控制标识符
    private transient volatile int sizeCtl;

    // 链表节点
    static class Node<K,V> implements Map.Entry<K,V> {
        final int hash;
        final K key;
        volatile V val;
        volatile Node<K,V> next;
    }

    // 红黑树节点
    static final class TreeNode<K,V> extends Node<K,V> {
        TreeNode<K,V> parent;
        TreeNode<K,V> left;
        TreeNode<K,V> right;
        TreeNode<K,V> prev;
        boolean red;
    }
}
```

### put操作流程

```java
public V put(K key, V value) {
    return putVal(key, value, false);
}

final V putVal(K key, V value, boolean onlyIfAbsent) {
    if (key == null || value == null) throw new NullPointerException();

    // 1. 计算hash值
    int hash = spread(key.hashCode());
    int binCount = 0;

    for (Node<K,V>[] tab = table;;) {
        Node<K,V> f; int n, i, fh;

        // 2. 数组为空，初始化
        if (tab == null || (n = tab.length) == 0)
            tab = initTable();

        // 3. 找到目标位置，如果为空，使用CAS插入
        else if ((f = tabAt(tab, i = (n - 1) & hash)) == null) {
            if (casTabAt(tab, i, null,
                         new Node<K,V>(hash, key, value, null)))
                break;  // 成功插入，退出循环
        }

        // 4. 如果正在扩容，帮助扩容
        else if ((fh = f.hash) == MOVED)
            tab = helpTransfer(tab, f);

        // 5. 位置不为空，使用synchronized锁住头节点
        else {
            V oldVal = null;
            synchronized (f) {  // 锁住数组的某个位置
                if (tabAt(tab, i) == f) {

                    // 5.1 链表结构
                    if (fh >= 0) {
                        binCount = 1;
                        for (Node<K,V> e = f;; ++binCount) {
                            K ek;
                            // 找到相同key，更新value
                            if (e.hash == hash &&
                                ((ek = e.key) == key ||
                                 (ek != null && key.equals(ek)))) {
                                oldVal = e.val;
                                if (!onlyIfAbsent)
                                    e.val = value;
                                break;
                            }

                            Node<K,V> pred = e;
                            // 到达链表末尾，插入新节点
                            if ((e = e.next) == null) {
                                pred.next = new Node<K,V>(hash, key,
                                                          value, null);
                                break;
                            }
                        }
                    }

                    // 5.2 红黑树结构
                    else if (f instanceof TreeBin) {
                        Node<K,V> p;
                        binCount = 2;
                        if ((p = ((TreeBin<K,V>)f).putTreeVal(hash, key,
                                                       value)) != null) {
                            oldVal = p.val;
                            if (!onlyIfAbsent)
                                p.val = value;
                        }
                    }
                }
            }

            // 6. 检查是否需要树化
            if (binCount != 0) {
                if (binCount >= TREEIFY_THRESHOLD)
                    treeifyBin(tab, i);
                if (oldVal != null)
                    return oldVal;
                break;
            }
        }
    }

    // 7. 增加计数，检查是否需要扩容
    addCount(1L, binCount);
    return null;
}
```

### get操作流程

```java
public V get(Object key) {
    Node<K,V>[] tab; Node<K,V> e, p; int n, eh; K ek;

    // 1. 计算hash值
    int h = spread(key.hashCode());

    if ((tab = table) != null && (n = tab.length) > 0 &&
        (e = tabAt(tab, (n - 1) & h)) != null) {

        // 2. 头节点就是目标
        if ((eh = e.hash) == h) {
            if ((ek = e.key) == key || (ek != null && key.equals(ek)))
                return e.val;
        }

        // 3. hash<0，说明是红黑树或正在扩容
        else if (eh < 0)
            return (p = e.find(h, key)) != null ? p.val : null;

        // 4. 遍历链表
        while ((e = e.next) != null) {
            if (e.hash == h &&
                ((ek = e.key) == key || (ek != null && key.equals(ek))))
                return e.val;
        }
    }
    return null;
}
```

**注意**：get操作不需要加锁！
- Node的val和next都是volatile
- tabAt使用Unsafe的getObjectVolatile保证可见性

### size操作

```java
public int size() {
    long n = sumCount();
    return ((n < 0L) ? 0 :
            (n > (long)Integer.MAX_VALUE) ? Integer.MAX_VALUE :
            (int)n);
}

final long sumCount() {
    CounterCell[] as = counterCells; CounterCell a;
    long sum = baseCount;

    // 累加所有CounterCell的值
    if (as != null) {
        for (int i = 0; i < as.length; ++i) {
            if ((a = as[i]) != null)
                sum += a.value;
        }
    }
    return sum;
}
```

**CounterCell**：类似LongAdder的实现，减少并发冲突
```java
@sun.misc.Contended
static final class CounterCell {
    volatile long value;
    CounterCell(long x) { value = x; }
}
```

### 扩容机制

**JDK 8的扩容支持并发**：
```java
private final void transfer(Node<K,V>[] tab, Node<K,V>[] nextTab) {
    int n = tab.length, stride;

    // 1. 计算每个线程处理的桶数量
    if ((stride = (NCPU > 1) ? (n >>> 3) / NCPU : n) < MIN_TRANSFER_STRIDE)
        stride = MIN_TRANSFER_STRIDE;

    // 2. 多个线程协作迁移数据
    // 每个线程负责一部分桶的迁移
    // ...
}
```

## 四、JDK 7 vs JDK 8对比

| 特性 | JDK 7 | JDK 8 |
|------|-------|-------|
| 数据结构 | Segment数组 + HashEntry数组 | Node数组 + 链表/红黑树 |
| 锁机制 | Segment继承ReentrantLock | CAS + synchronized |
| 锁粒度 | 一个Segment | 一个Node（数组的一个位置） |
| 并发度 | Segment数量（默认16） | Node数组长度 |
| 扩容 | Segment内部独立扩容 | 支持多线程协作扩容 |
| 查询复杂度 | O(n) | O(log n) - 红黑树 |
| 内存占用 | 较高（Segment数组） | 较低 |
| 性能 | 好 | 更好 |

## 五、为什么JDK 8使用synchronized？

JDK 6对synchronized做了大量优化：
1. **偏向锁**：减少无竞争场景的开销
2. **轻量级锁**：使用CAS避免重量级锁
3. **锁消除**：JIT优化
4. **锁粗化**：减少加锁次数

优化后的synchronized性能已接近ReentrantLock，且synchronized：
- 由JVM实现，更易优化
- 使用更简单
- 锁粒度更细（锁住一个Node而不是一个Segment）

## 六、常见面试题

**Q1: ConcurrentHashMap为什么不允许null？**
A:
```java
// 如果允许null，会有二义性
V value = map.get(key);
if (value == null) {
    // 1. key不存在？
    // 2. key存在但value为null？
    // 无法通过containsKey判断，因为多线程环境下状态可能变化
}
```

**Q2: ConcurrentHashMap的并发度是多少？**
A:
- JDK 7：Segment数量，默认16
- JDK 8：Node数组长度，默认16，可扩容

**Q3: put和get的时间复杂度？**
A:
- put: O(1) ~ O(log n)
- get: O(1) ~ O(log n)
- 取决于是链表还是红黑树

**Q4: 为什么链表长度超过8转红黑树？**
A:
- 根据泊松分布，链表长度达到8的概率很小（0.00000006）
- 红黑树占用空间是链表的2倍
- 链表长度小于6时，红黑树转回链表（防止频繁转换）

## 实际应用

1. **高并发缓存**：替代Hashtable
2. **计数器**：统计并发访问量
3. **多线程共享数据**：生产者消费者模式
4. **Web服务器**：Session存储

**最佳实践**：
- 预估初始容量，避免频繁扩容
- 优先使用JDK 8+版本
- 了解内部实现，合理使用
- 关键业务考虑分布式缓存（如Redis）

# 衍生問題

- (待補充)
