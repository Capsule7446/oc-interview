---
aliases:
  - "ConcurrentHashMap的实现原理（JDK7 vs JDK8）？"
group: "Java"
subGroup: "并发编程"
scope: "理论考题"
tags: []
level: "Senior"
status: "未驗證"
date: 2025-11-24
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

## JDK 7 实现：分段锁（Segment）

### 数据结构

```
ConcurrentHashMap
     │
     ├── Segment[0] ──→ HashEntry[] ──→ HashEntry ──→ HashEntry
     │                                     │
     ├── Segment[1] ──→ HashEntry[]        ▼
     │                                   (链表)
     ├── Segment[2] ──→ HashEntry[]
     │
     └── ... (默认16个Segment)
```

### 核心设计

```java
// Segment 继承 ReentrantLock
static final class Segment<K,V> extends ReentrantLock {
    transient volatile HashEntry<K,V>[] table;
    transient int count;
}

// HashEntry 节点
static final class HashEntry<K,V> {
    final int hash;
    final K key;
    volatile V value;
    volatile HashEntry<K,V> next;
}
```

### 并发特点

- **分段锁**：默认16个Segment，最多支持16个线程并发写
- **读不加锁**：value 和 next 使用 volatile 保证可见性
- **写加锁**：只锁定对应的 Segment

```java
// put 操作
public V put(K key, V value) {
    Segment<K,V> s = segmentFor(hash);
    return s.put(key, hash, value, false);
}

// 定位 Segment
final Segment<K,V> segmentFor(int hash) {
    return segments[(hash >>> segmentShift) & segmentMask];
}
```

## JDK 8 实现：CAS + synchronized

### 数据结构

```
ConcurrentHashMap
     │
     └── Node[] table
           │
           ├── [0] ──→ Node ──→ Node (链表)
           │
           ├── [1] ──→ TreeBin ──→ TreeNode (红黑树)
           │                          │
           ├── [2] = null             ▼
           │                       TreeNode
           └── ...
```

### 核心设计

```java
// 普通节点
static class Node<K,V> {
    final int hash;
    final K key;
    volatile V val;
    volatile Node<K,V> next;
}

// 树节点
static final class TreeNode<K,V> extends Node<K,V> {
    TreeNode<K,V> parent;
    TreeNode<K,V> left;
    TreeNode<K,V> right;
    TreeNode<K,V> prev;
    boolean red;
}

// 重要常量
static final int TREEIFY_THRESHOLD = 8;   // 树化阈值
static final int UNTREEIFY_THRESHOLD = 6; // 退化阈值
static final int MIN_TREEIFY_CAPACITY = 64; // 最小树化容量
```

### put 操作流程

```java
final V putVal(K key, V value, boolean onlyIfAbsent) {
    int hash = spread(key.hashCode());
    for (Node<K,V>[] tab = table;;) {
        Node<K,V> f; int n, i, fh;

        // 1. 表为空，初始化
        if (tab == null || (n = tab.length) == 0)
            tab = initTable();

        // 2. 桶为空，CAS 插入
        else if ((f = tabAt(tab, i = (n - 1) & hash)) == null) {
            if (casTabAt(tab, i, null, new Node<K,V>(hash, key, value)))
                break;
        }

        // 3. 正在扩容，帮助迁移
        else if ((fh = f.hash) == MOVED)
            tab = helpTransfer(tab, f);

        // 4. 桶不为空，synchronized 加锁
        else {
            synchronized (f) {  // 只锁头节点
                if (fh >= 0) {
                    // 链表操作
                } else if (f instanceof TreeBin) {
                    // 红黑树操作
                }
            }
        }
    }
    addCount(1L, binCount);
    return null;
}
```

### get 操作（无锁）

```java
public V get(Object key) {
    Node<K,V>[] tab; Node<K,V> e, p; int n, eh; K ek;
    int h = spread(key.hashCode());

    if ((tab = table) != null && (n = tab.length) > 0 &&
        (e = tabAt(tab, (n - 1) & h)) != null) {

        // 直接命中
        if ((eh = e.hash) == h) {
            if ((ek = e.key) == key || (ek != null && key.equals(ek)))
                return e.val;
        }
        // 红黑树查找
        else if (eh < 0)
            return (p = e.find(h, key)) != null ? p.val : null;
        // 链表查找
        while ((e = e.next) != null) {
            if (e.hash == h && ((ek = e.key) == key || key.equals(ek)))
                return e.val;
        }
    }
    return null;
}
```

## JDK 7 vs JDK 8 对比

| 特性 | JDK 7 | JDK 8 |
|------|-------|-------|
| 数据结构 | Segment + HashEntry数组 + 链表 | Node数组 + 链表/红黑树 |
| 锁粒度 | Segment（分段锁） | 单个桶（头节点） |
| 锁实现 | ReentrantLock | CAS + synchronized |
| 并发度 | 固定（默认16） | 动态（等于桶数量） |
| 查询复杂度 | O(n) | O(log n)（红黑树） |
| 扩容 | 每个Segment独立扩容 | 多线程协助扩容 |

## 扩容机制（JDK 8）

```java
// 扩容时的特殊节点
static final class ForwardingNode<K,V> extends Node<K,V> {
    final Node<K,V>[] nextTable;
    // hash = MOVED = -1，表示正在迁移
}

// 多线程协助扩容
private final void transfer(Node<K,V>[] tab, Node<K,V>[] nextTab) {
    // 将桶分配给多个线程处理
    // 每个线程负责一段连续的桶
}
```

## 常见问题

**Q: 为什么 JDK 8 放弃分段锁？**
- 分段锁粒度固定，并发度有上限
- 红黑树需要更细粒度的锁控制
- synchronized 在 JDK 6+ 已经优化

**Q: 为什么 get 不需要加锁？**
- Node 的 val 和 next 使用 volatile 修饰
- tabAt() 使用 Unsafe.getObjectVolatile() 保证可见性

# 衍生問題

- (待補充)
