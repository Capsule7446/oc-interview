---
aliases:
  - "HashMap底层原理详解（JDK7 vs JDK8）"
group: "Java"
subGroup: "Java集合"
scope: "理论考题"
tags: []
level: "Senior"
status: "未驗證"
date: 2025-11-21
---

# 問題

> HashMap底层原理详解（JDK7 vs JDK8）

# 出題意圖

(待補充)

# 相似題目

- [[20251121-工厂模式详解简单工厂工厂方法抽象工厂]]
- [[20251121-java-21虚拟线程virtual-threads原理与应用]]
- [[20251124-concurrenthashmap的实现原理jdk7-vs-jdk8]]

# 思路

## 核心困難

(待補充)

## 核心思路

(待補充)

## 整體思路

(待補充)

# 答案

## 一、HashMap概述

### 什么是HashMap？

**HashMap**是基于**哈希表**实现的Map集合，特点：
- 键值对（Key-Value）存储
- 允许null键和null值
- 非线程安全
- 不保证顺序

### 核心参数

```java
public class HashMap<K,V> {

    // 默认初始容量：16
    static final int DEFAULT_INITIAL_CAPACITY = 1 << 4;  // 16

    // 最大容量：2^30
    static final int MAXIMUM_CAPACITY = 1 << 30;

    // 默认负载因子：0.75
    static final float DEFAULT_LOAD_FACTOR = 0.75f;

    // 链表转红黑树阈值：8
    static final int TREEIFY_THRESHOLD = 8;  // JDK 8

    // 红黑树转链表阈值：6
    static final int UNTREEIFY_THRESHOLD = 6;  // JDK 8

    // 树化的最小数组长度：64
    static final int MIN_TREEIFY_CAPACITY = 64;  // JDK 8

    // 存储数据的数组
    transient Node<K,V>[] table;

    // 实际元素个数
    transient int size;

    // 扩容阈值 = capacity * loadFactor
    int threshold;

    // 负载因子
    final float loadFactor;
}
```

## 二、JDK 7的HashMap

### 数据结构：数组 + 链表

```
┌─────────────────────────────────────────────────┐
│                    数组（table）                  │
│   [0]  [1]  [2]  [3]  [4]  [5]  [6]  [7]  ...   │
│    │    │         │                              │
│    ↓    ↓         ↓                              │
│   E1   E2        E4                              │
│    ↓              ↓                              │
│   E3             E5                              │
│                   ↓                              │
│                  E6   （链表：头插法）            │
└─────────────────────────────────────────────────┘
```

### Entry节点

```java
static class Entry<K,V> implements Map.Entry<K,V> {
    final K key;
    V value;
    Entry<K,V> next;  // 下一个节点
    int hash;         // hash值

    Entry(int h, K k, V v, Entry<K,V> n) {
        value = v;
        next = n;
        key = k;
        hash = h;
    }
}
```

### put过程（JDK 7）

```java
public V put(K key, V value) {
    // 1. 空数组初始化
    if (table == EMPTY_TABLE) {
        inflateTable(threshold);
    }

    // 2. null键特殊处理
    if (key == null)
        return putForNullKey(value);

    // 3. 计算hash值
    int hash = hash(key);

    // 4. 计算数组索引
    int i = indexFor(hash, table.length);

    // 5. 遍历链表，检查是否已存在该key
    for (Entry<K,V> e = table[i]; e != null; e = e.next) {
        Object k;
        if (e.hash == hash && ((k = e.key) == key || key.equals(k))) {
            V oldValue = e.value;
            e.value = value;
            return oldValue;  // 覆盖旧值
        }
    }

    // 6. 添加新Entry（头插法）
    modCount++;
    addEntry(hash, key, value, i);
    return null;
}

void addEntry(int hash, K key, V value, int bucketIndex) {
    // 检查是否需要扩容
    if ((size >= threshold) && (null != table[bucketIndex])) {
        resize(2 * table.length);
        hash = (null != key) ? hash(key) : 0;
        bucketIndex = indexFor(hash, table.length);
    }

    // 创建新Entry（头插法：新节点放在链表头部）
    createEntry(hash, key, value, bucketIndex);
}

void createEntry(int hash, K key, V value, int bucketIndex) {
    Entry<K,V> e = table[bucketIndex];
    // 头插法：新节点的next指向原链表头
    table[bucketIndex] = new Entry<>(hash, key, value, e);
    size++;
}
```

**头插法示意**：

```
原链表：[A] → [B] → [C]
插入D：[D] → [A] → [B] → [C]（D成为新的头节点）
```

### JDK 7的扩容问题

#### 问题1：死循环

```java
// JDK 7扩容时使用头插法
void transfer(Entry[] newTable, boolean rehash) {
    int newCapacity = newTable.length;
    for (Entry<K,V> e : table) {
        while(null != e) {
            Entry<K,V> next = e.next;
            if (rehash) {
                e.hash = null == e.key ? 0 : hash(e.key);
            }
            int i = indexFor(e.hash, newCapacity);
            // 头插法：可能导致循环链表
            e.next = newTable[i];
            newTable[i] = e;
            e = next;
        }
    }
}
```

**死循环场景**：

```
原链表：A → B → C
线程1和线程2同时扩容：

线程1：处理A，还未完成，被挂起
  e = A, next = B

线程2：完成扩容，新链表变为：C → B → A

线程1恢复：
  继续按照头插法处理
  A.next = B
  但B.next已经指向A（线程2的结果）
  → 形成循环：A → B → A → B → ...
```

#### 问题2：数据丢失

多线程同时put，可能导致某个线程的数据被覆盖。

## 三、JDK 8的HashMap

### 数据结构：数组 + 链表 + 红黑树

```
┌──────────────────────────────────────────────────────┐
│                     数组（table）                      │
│   [0]  [1]  [2]  [3]  [4]  [5]  [6]  [7]  ...        │
│    │    │         │                                   │
│    ↓    ↓         ↓                                   │
│   N1   N2        N4                                   │
│    ↓              ↓                                   │
│   N3             N5                                   │
│                   ↓                                   │
│                  N6  （链表长度≤8）                    │
│                   ↓                                   │
│                  N7                                   │
│                   ↓                                   │
│                 ┌─N8─┐  （链表长度>8 且 数组长度≥64）  │
│                ↙     ↘                                │
│              N9       N10  （转为红黑树）              │
│             ↙ ↘                                       │
│           N11  N12                                    │
└──────────────────────────────────────────────────────┘
```

### Node节点

```java
// 链表节点
static class Node<K,V> implements Map.Entry<K,V> {
    final int hash;
    final K key;
    V value;
    Node<K,V> next;

    Node(int hash, K key, V value, Node<K,V> next) {
        this.hash = hash;
        this.key = key;
        this.value = value;
        this.next = next;
    }
}

// 红黑树节点
static final class TreeNode<K,V> extends LinkedHashMap.Entry<K,V> {
    TreeNode<K,V> parent;
    TreeNode<K,V> left;
    TreeNode<K,V> right;
    TreeNode<K,V> prev;
    boolean red;

    TreeNode(int hash, K key, V val, Node<K,V> next) {
        super(hash, key, val, next);
    }
}
```

### hash计算（JDK 8优化）

```java
// JDK 7 hash计算：多次扰动
static int hash(int h) {
    h ^= (h >>> 20) ^ (h >>> 12);
    return h ^ (h >>> 7) ^ (h >>> 4);
}

// JDK 8 hash计算：一次扰动（高16位异或低16位）
static final int hash(Object key) {
    int h;
    return (key == null) ? 0 : (h = key.hashCode()) ^ (h >>> 16);
}
```

**为什么要扰动？**

```
假设数组长度16，只看低4位：
key1.hashCode() = 0001 0101 0110 1010
key2.hashCode() = 0010 0101 0110 1010

如果直接用hashCode & (16-1)：
  key1: 1010 → 10
  key2: 1010 → 10
  → 冲突！

使用扰动：
  key1: 0001 0101 0110 1010 ^ (0001 0101 0110 1010 >>> 16)
      = 0001 0101 0110 1010 ^ 0000 0000 0001 0101
      = 0001 0101 0111 1111
  低4位：1111 → 15

  key2: 0010 0101 0110 1010 ^ (0010 0101 0110 1010 >>> 16)
      = 0010 0101 0110 1010 ^ 0000 0000 0010 0101
      = 0010 0101 0100 1111
  低4位：1111 → 15

  虽然这个例子结果相同，但实际情况扰动能显著减少冲突
```

### put过程（JDK 8）

```java
public V put(K key, V value) {
    return putVal(hash(key), key, value, false, true);
}

final V putVal(int hash, K key, V value, boolean onlyIfAbsent, boolean evict) {
    Node<K,V>[] tab; Node<K,V> p; int n, i;

    // 1. 数组为空，初始化
    if ((tab = table) == null || (n = tab.length) == 0)
        n = (tab = resize()).length;

    // 2. 计算索引，如果该位置为空，直接插入
    if ((p = tab[i = (n - 1) & hash]) == null)
        tab[i] = newNode(hash, key, value, null);
    else {
        Node<K,V> e; K k;

        // 3. key已存在，准备覆盖
        if (p.hash == hash &&
            ((k = p.key) == key || (key != null && key.equals(k))))
            e = p;

        // 4. 是红黑树，使用红黑树插入
        else if (p instanceof TreeNode)
            e = ((TreeNode<K,V>)p).putTreeVal(this, tab, hash, key, value);

        // 5. 是链表，遍历链表
        else {
            for (int binCount = 0; ; ++binCount) {
                // 到达链表尾部，插入新节点（尾插法）
                if ((e = p.next) == null) {
                    p.next = newNode(hash, key, value, null);
                    // 链表长度超过8，尝试转红黑树
                    if (binCount >= TREEIFY_THRESHOLD - 1)
                        treeifyBin(tab, hash);
                    break;
                }
                // 找到相同key，跳出循环
                if (e.hash == hash &&
                    ((k = e.key) == key || (key != null && key.equals(k))))
                    break;
                p = e;
            }
        }

        // 6. 存在相同key，覆盖value
        if (e != null) {
            V oldValue = e.value;
            if (!onlyIfAbsent || oldValue == null)
                e.value = value;
            afterNodeAccess(e);
            return oldValue;
        }
    }

    // 7. 修改计数、检查扩容
    ++modCount;
    if (++size > threshold)
        resize();
    afterNodeInsertion(evict);
    return null;
}
```

**尾插法示意**：

```
原链表：[A] → [B] → [C]
插入D：[A] → [B] → [C] → [D]（D添加到尾部）
```

### 链表转红黑树条件

```java
final void treeifyBin(Node<K,V>[] tab, int hash) {
    int n, index; Node<K,V> e;

    // 条件1：数组长度 < 64，优先扩容
    if (tab == null || (n = tab.length) < MIN_TREEIFY_CAPACITY)
        resize();

    // 条件2：数组长度 >= 64 且 链表长度 > 8，转红黑树
    else if ((e = tab[index = (n - 1) & hash]) != null) {
        TreeNode<K,V> hd = null, tl = null;
        do {
            TreeNode<K,V> p = replacementTreeNode(e, null);
            if (tl == null)
                hd = p;
            else {
                p.prev = tl;
                tl.next = p;
            }
            tl = p;
        } while ((e = e.next) != null);
        if ((tab[index] = hd) != null)
            hd.treeify(tab);
    }
}
```

**转换条件**：
- 链表长度 > 8
- 数组长度 >= 64

**为什么是8？**
- 泊松分布：链表长度超过8的概率极低（约0.00000006）
- 平衡性能和空间：红黑树节点比链表节点大

### 扩容机制（JDK 8）

```java
final Node<K,V>[] resize() {
    Node<K,V>[] oldTab = table;
    int oldCap = (oldTab == null) ? 0 : oldTab.length;
    int oldThr = threshold;
    int newCap, newThr = 0;

    if (oldCap > 0) {
        // 超过最大容量，不再扩容
        if (oldCap >= MAXIMUM_CAPACITY) {
            threshold = Integer.MAX_VALUE;
            return oldTab;
        }
        // 扩容为2倍
        else if ((newCap = oldCap << 1) < MAXIMUM_CAPACITY &&
                 oldCap >= DEFAULT_INITIAL_CAPACITY)
            newThr = oldThr << 1;
    }
    // ... 初始化逻辑

    // 重新分配元素
    Node<K,V>[] newTab = (Node<K,V>[])new Node[newCap];
    table = newTab;
    if (oldTab != null) {
        for (int j = 0; j < oldCap; ++j) {
            Node<K,V> e;
            if ((e = oldTab[j]) != null) {
                oldTab[j] = null;

                // 只有一个元素
                if (e.next == null)
                    newTab[e.hash & (newCap - 1)] = e;

                // 红黑树
                else if (e instanceof TreeNode)
                    ((TreeNode<K,V>)e).split(this, newTab, j, oldCap);

                // 链表
                else {
                    // 保持原位置
                    Node<K,V> loHead = null, loTail = null;
                    // 原位置 + oldCap
                    Node<K,V> hiHead = null, hiTail = null;
                    Node<K,V> next;

                    do {
                        next = e.next;
                        // 根据hash的高位判断位置
                        if ((e.hash & oldCap) == 0) {
                            if (loTail == null)
                                loHead = e;
                            else
                                loTail.next = e;
                            loTail = e;
                        }
                        else {
                            if (hiTail == null)
                                hiHead = e;
                            else
                                hiTail.next = e;
                            hiTail = e;
                        }
                    } while ((e = next) != null);

                    if (loTail != null) {
                        loTail.next = null;
                        newTab[j] = loHead;
                    }
                    if (hiTail != null) {
                        hiTail.next = null;
                        newTab[j + oldCap] = hiHead;
                    }
                }
            }
        }
    }
    return newTab;
}
```

**扩容位置计算优化**：

```
原数组长度：16（二进制：10000）
扩容后长度：32（二进制：100000）

元素hash：01010
原位置：01010 & 01111 = 01010 = 10

扩容后，只需看hash的第5位：
如果第5位为0：新位置 = 原位置 = 10
如果第5位为1：新位置 = 原位置 + 16 = 26

这样不需要重新计算hash，只需要判断一个bit位
```

## 四、JDK 7 vs JDK 8对比

### 详细对比表

| 特性 | JDK 7 | JDK 8 |
|------|-------|-------|
| **数据结构** | 数组 + 链表 | 数组 + 链表 + 红黑树 |
| **插入方式** | 头插法 | 尾插法 |
| **hash计算** | 4次扰动 | 1次扰动（高16位^低16位） |
| **扩容** | 全部rehash | 优化：hash & oldCap判断 |
| **链表转树** | 无 | 链表长度>8且数组≥64 |
| **树转链表** | 无 | 节点数≤6 |
| **线程安全** | 不安全（死循环） | 不安全（数据覆盖） |

### 时间复杂度

| 操作 | JDK 7 | JDK 8 |
|------|-------|-------|
| **查找** | O(1) ~ O(n) | O(1) ~ O(log n) |
| **插入** | O(1) ~ O(n) | O(1) ~ O(log n) |
| **删除** | O(1) ~ O(n) | O(1) ~ O(log n) |

## 五、常见面试问题

### Q1: HashMap为什么容量是2的幂次？

```java
// 计算索引：hash & (length - 1)
// 如果length是2的幂次，length-1的二进制全是1
// 16 - 1 = 15 = 01111
// 32 - 1 = 31 = 11111

// 这样 hash & (length - 1) 等价于 hash % length
// 但位运算比取模快

// 示例：
hash = 17 = 10001
length = 16
index = 10001 & 01111 = 00001 = 1
```

### Q2: HashMap如何处理哈希冲突？

```
1. JDK 7：链表法（头插）
2. JDK 8：
   - 链表长度 ≤ 8：链表法（尾插）
   - 链表长度 > 8 且 数组 ≥ 64：红黑树
```

### Q3: HashMap的负载因子为什么是0.75？

```
负载因子 = 元素数量 / 数组长度

太小（如0.5）：
  - 优点：冲突少，查找快
  - 缺点：空间利用率低，频繁扩容

太大（如1.0）：
  - 优点：空间利用率高
  - 缺点：冲突多，链表长，查找慢

0.75是时间和空间的折中选择
```

### Q4: HashMap的key可以为null吗？

```java
// 可以，且只能有一个null键
// null键固定存储在table[0]位置

static final int hash(Object key) {
    int h;
    return (key == null) ? 0 : (h = key.hashCode()) ^ (h >>> 16);
    // null的hash值为0
}
```

### Q5: HashMap是线程安全的吗？

```java
// 不是，多线程问题：
// 1. JDK 7：死循环（扩容时）
// 2. JDK 8：数据覆盖

// 线程安全替代方案：
// 1. Collections.synchronizedMap(new HashMap<>())
// 2. ConcurrentHashMap（推荐）
```

## 六、最佳实践

### 初始化容量

```java
// 已知元素数量时，预设容量
// 公式：capacity = (expectedSize / loadFactor) + 1
int expectedSize = 1000;
float loadFactor = 0.75f;
int capacity = (int) (expectedSize / loadFactor) + 1;

// 或使用Guava
Map<String, String> map = Maps.newHashMapWithExpectedSize(1000);
```

### 选择合适的Key

```java
// 好的Key：
// 1. 不可变对象（String、Integer）
// 2. 正确实现hashCode和equals

// 坏的Key：
// 1. 可变对象（修改后hash值变化，找不到）
// 2. 未正确实现hashCode和equals

// 示例
class User {
    private String id;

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
```

## 扩展问题

**Q1: 为什么String适合做HashMap的key？**
A: String不可变，hash值可以缓存，且正确实现了hashCode和equals。

**Q2: HashMap和Hashtable的区别？**
A:
- HashMap允许null键和null值，Hashtable不允许
- HashMap非线程安全，Hashtable线程安全（synchronized）
- HashMap继承AbstractMap，Hashtable继承Dictionary

**Q3: HashMap的遍历方式？**
A:
```java
// 1. entrySet（推荐）
for (Map.Entry<K, V> entry : map.entrySet()) {
    K key = entry.getKey();
    V value = entry.getValue();
}

// 2. keySet
for (K key : map.keySet()) {
    V value = map.get(key);  // 额外查找
}

// 3. forEach（Java 8+）
map.forEach((key, value) -> {
    // 处理
});
```

**核心总结**：
- JDK 8引入红黑树，解决链表过长的性能问题
- 头插法改为尾插法，避免扩容死循环
- hash计算优化，只需一次扰动
- 扩容优化，无需重新计算hash
- 容量必须是2的幂次，便于位运算
- 负载因子0.75是时间和空间的平衡

# 衍生問題

- (待補充)
