---
aliases:
  - "ArrayList vs LinkedList原理与应用"
group: "Java"
subGroup: "Java集合"
scope: "理论考题"
tags: []
level: "Senior"
status: "未驗證"
date: 2025-11-21
---

# 問題

> ArrayList vs LinkedList原理与应用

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

## 一、ArrayList原理

### 底层数据结构

**ArrayList基于动态数组**实现：

```java
public class ArrayList<E> extends AbstractList<E> {

    // 默认初始容量
    private static final int DEFAULT_CAPACITY = 10;

    // 存储元素的数组
    transient Object[] elementData;

    // 实际元素个数
    private int size;

    // 无参构造（懒加载）
    public ArrayList() {
        this.elementData = DEFAULTCAPACITY_EMPTY_ELEMENTDATA;
    }

    // 指定容量构造
    public ArrayList(int initialCapacity) {
        if (initialCapacity > 0) {
            this.elementData = new Object[initialCapacity];
        } else if (initialCapacity == 0) {
            this.elementData = EMPTY_ELEMENTDATA;
        } else {
            throw new IllegalArgumentException("Illegal Capacity: " + initialCapacity);
        }
    }
}
```

### 扩容机制

#### 扩容触发条件

```java
// 添加元素时，如果容量不足，触发扩容
public boolean add(E e) {
    ensureCapacityInternal(size + 1);  // 检查容量
    elementData[size++] = e;
    return true;
}

private void ensureCapacityInternal(int minCapacity) {
    if (elementData == DEFAULTCAPACITY_EMPTY_ELEMENTDATA) {
        minCapacity = Math.max(DEFAULT_CAPACITY, minCapacity);
    }
    ensureExplicitCapacity(minCapacity);
}

private void ensureExplicitCapacity(int minCapacity) {
    modCount++;
    if (minCapacity - elementData.length > 0)
        grow(minCapacity);  // 扩容
}
```

#### 扩容策略

```java
private void grow(int minCapacity) {
    int oldCapacity = elementData.length;

    // 新容量 = 旧容量 * 1.5
    int newCapacity = oldCapacity + (oldCapacity >> 1);

    if (newCapacity - minCapacity < 0)
        newCapacity = minCapacity;

    if (newCapacity - MAX_ARRAY_SIZE > 0)
        newCapacity = hugeCapacity(minCapacity);

    // 创建新数组，复制元素
    elementData = Arrays.copyOf(elementData, newCapacity);
}
```

**扩容过程示例**：

```
初始容量：10
添加第11个元素：10 * 1.5 = 15
添加第16个元素：15 * 1.5 = 22
添加第23个元素：22 * 1.5 = 33
```

### ArrayList的操作

#### 添加元素

```java
// 1. 尾部添加：O(1)（不考虑扩容）
list.add("element");

// 2. 指定位置插入：O(n)
list.add(index, "element");

// 源码实现
public void add(int index, E element) {
    rangeCheckForAdd(index);
    ensureCapacityInternal(size + 1);

    // 将index及之后的元素后移
    System.arraycopy(elementData, index, elementData, index + 1, size - index);

    elementData[index] = element;
    size++;
}
```

**插入示例**：

```
原数组：[A, B, C, D]
插入E到索引1：
  1. 将[B, C, D]后移 → [A, _, B, C, D]
  2. 插入E → [A, E, B, C, D]
```

#### 删除元素

```java
// 1. 按索引删除：O(n)
list.remove(index);

// 2. 按值删除：O(n)
list.remove(object);

// 源码实现
public E remove(int index) {
    rangeCheck(index);
    modCount++;
    E oldValue = elementData(index);

    int numMoved = size - index - 1;
    if (numMoved > 0)
        // 将index+1及之后的元素前移
        System.arraycopy(elementData, index+1, elementData, index, numMoved);

    elementData[--size] = null;  // GC
    return oldValue;
}
```

**删除示例**：

```
原数组：[A, B, C, D, E]
删除索引1的元素：
  1. 将[C, D, E]前移 → [A, C, D, E, _]
  2. size减1
```

#### 查询元素

```java
// 按索引查询：O(1)
public E get(int index) {
    rangeCheck(index);
    return elementData(index);
}

// 按值查询：O(n)
public int indexOf(Object o) {
    if (o == null) {
        for (int i = 0; i < size; i++)
            if (elementData[i] == null)
                return i;
    } else {
        for (int i = 0; i < size; i++)
            if (o.equals(elementData[i]))
                return i;
    }
    return -1;
}
```

## 二、LinkedList原理

### 底层数据结构

**LinkedList基于双向链表**实现：

```java
public class LinkedList<E> extends AbstractSequentialList<E> {

    // 链表长度
    transient int size = 0;

    // 头节点
    transient Node<E> first;

    // 尾节点
    transient Node<E> last;

    // 节点内部类
    private static class Node<E> {
        E item;          // 数据
        Node<E> next;    // 下一个节点
        Node<E> prev;    // 上一个节点

        Node(Node<E> prev, E element, Node<E> next) {
            this.item = element;
            this.next = next;
            this.prev = prev;
        }
    }
}
```

**链表结构**：

```
null ← [A] ↔ [B] ↔ [C] ↔ [D] → null
       ↑                    ↑
     first                last
```

### LinkedList的操作

#### 添加元素

```java
// 1. 尾部添加：O(1)
public boolean add(E e) {
    linkLast(e);
    return true;
}

void linkLast(E e) {
    final Node<E> l = last;
    final Node<E> newNode = new Node<>(l, e, null);
    last = newNode;
    if (l == null)
        first = newNode;
    else
        l.next = newNode;
    size++;
    modCount++;
}

// 2. 头部添加：O(1)
public void addFirst(E e) {
    linkFirst(e);
}

// 3. 指定位置插入：O(n)
public void add(int index, E element) {
    checkPositionIndex(index);
    if (index == size)
        linkLast(element);
    else
        linkBefore(element, node(index));  // 先查找节点O(n)，再插入O(1)
}
```

**插入示例**：

```
原链表：[A] ↔ [B] ↔ [D]
在索引2插入C：
  1. 找到索引2的节点（D）
  2. 创建新节点C
  3. 调整指针：
     B.next = C
     C.prev = B
     C.next = D
     D.prev = C
  结果：[A] ↔ [B] ↔ [C] ↔ [D]
```

#### 删除元素

```java
// 1. 头部删除：O(1)
public E removeFirst() {
    final Node<E> f = first;
    if (f == null)
        throw new NoSuchElementException();
    return unlinkFirst(f);
}

// 2. 尾部删除：O(1)
public E removeLast() {
    final Node<E> l = last;
    if (l == null)
        throw new NoSuchElementException();
    return unlinkLast(l);
}

// 3. 按索引删除：O(n)
public E remove(int index) {
    checkElementIndex(index);
    return unlink(node(index));  // 先查找O(n)，再删除O(1)
}

// 删除节点
E unlink(Node<E> x) {
    final E element = x.item;
    final Node<E> next = x.next;
    final Node<E> prev = x.prev;

    if (prev == null) {
        first = next;
    } else {
        prev.next = next;
        x.prev = null;
    }

    if (next == null) {
        last = prev;
    } else {
        next.prev = prev;
        x.next = null;
    }

    x.item = null;
    size--;
    modCount++;
    return element;
}
```

#### 查询元素

```java
// 按索引查询：O(n)
public E get(int index) {
    checkElementIndex(index);
    return node(index).item;
}

// 查找节点（优化：从中间判断，决定从头还是从尾遍历）
Node<E> node(int index) {
    if (index < (size >> 1)) {
        // 从头遍历
        Node<E> x = first;
        for (int i = 0; i < index; i++)
            x = x.next;
        return x;
    } else {
        // 从尾遍历
        Node<E> x = last;
        for (int i = size - 1; i > index; i--)
            x = x.prev;
        return x;
    }
}
```

## 三、详细对比

### 性能对比表

| 操作 | ArrayList | LinkedList | 说明 |
|------|-----------|------------|------|
| **按索引访问** | O(1) | O(n) | ArrayList直接数组访问，LinkedList需遍历 |
| **尾部添加** | O(1)* | O(1) | ArrayList不考虑扩容 |
| **头部添加** | O(n) | O(1) | ArrayList需移动所有元素 |
| **中间插入** | O(n) | O(n) | ArrayList移动元素，LinkedList查找节点 |
| **按索引删除** | O(n) | O(n) | ArrayList移动元素，LinkedList查找节点 |
| **按值删除** | O(n) | O(n) | 都需要遍历查找 |
| **内存占用** | 小 | 大 | LinkedList每个节点额外存储2个指针 |
| **扩容开销** | 有 | 无 | ArrayList扩容需复制数组 |

*注：ArrayList扩容时为O(n)

### 内存占用对比

```java
// ArrayList内存占用
// 假设存储1000个Integer对象
// - 数组：1000 * 4字节（引用） = 4KB
// - 对象：1000 * 16字节 = 16KB
// 总计：约20KB

// LinkedList内存占用
// - 节点：1000 * (16字节对象头 + 8字节item + 8字节next + 8字节prev) = 40KB
// - 对象：1000 * 16字节 = 16KB
// 总计：约56KB（是ArrayList的2.8倍）
```

## 四、应用场景

### ArrayList适用场景

```java
// 场景1: 大量随机访问
public User getUserById(int id) {
    return userList.get(id);  // O(1)
}

// 场景2: 尾部添加/删除频繁
public void addLog(String log) {
    logList.add(log);  // O(1)
}

// 场景3: 遍历操作
for (int i = 0; i < list.size(); i++) {
    process(list.get(i));  // O(1)访问
}

// 场景4: 数据量已知
List<User> users = new ArrayList<>(1000);  // 预分配容量
```

### LinkedList适用场景

```java
// 场景1: 频繁头部/尾部操作（队列、栈）
// 实现队列
Queue<Task> taskQueue = new LinkedList<>();
taskQueue.offer(task);    // 尾部添加 O(1)
Task t = taskQueue.poll(); // 头部删除 O(1)

// 实现栈
Deque<Integer> stack = new LinkedList<>();
stack.push(1);    // 头部添加 O(1)
int top = stack.pop();  // 头部删除 O(1)

// 场景2: 频繁中间插入/删除（已知节点位置）
LinkedList<String> list = new LinkedList<>();
ListIterator<String> iterator = list.listIterator();
while (iterator.hasNext()) {
    String item = iterator.next();
    if (shouldInsert(item)) {
        iterator.add("newItem");  // O(1)
    }
}

// 场景3: 实现LRU缓存
class LRUCache {
    private LinkedHashMap<Integer, Integer> cache;
    // LinkedList可以实现类似功能
}
```

### 实际案例对比

#### 案例1: 批量添加元素

```java
public class BenchmarkAdd {

    public static void main(String[] args) {
        int count = 100000;

        // ArrayList尾部添加
        long start1 = System.currentTimeMillis();
        List<Integer> arrayList = new ArrayList<>();
        for (int i = 0; i < count; i++) {
            arrayList.add(i);
        }
        long end1 = System.currentTimeMillis();
        System.out.println("ArrayList尾部添加: " + (end1 - start1) + "ms");  // 约5ms

        // LinkedList尾部添加
        long start2 = System.currentTimeMillis();
        List<Integer> linkedList = new LinkedList<>();
        for (int i = 0; i < count; i++) {
            linkedList.add(i);
        }
        long end2 = System.currentTimeMillis();
        System.out.println("LinkedList尾部添加: " + (end2 - start2) + "ms");  // 约10ms

        // ArrayList头部添加
        long start3 = System.currentTimeMillis();
        List<Integer> arrayList2 = new ArrayList<>();
        for (int i = 0; i < count; i++) {
            arrayList2.add(0, i);  // 头部插入
        }
        long end3 = System.currentTimeMillis();
        System.out.println("ArrayList头部添加: " + (end3 - start3) + "ms");  // 约5000ms

        // LinkedList头部添加
        long start4 = System.currentTimeMillis();
        LinkedList<Integer> linkedList2 = new LinkedList<>();
        for (int i = 0; i < count; i++) {
            linkedList2.addFirst(i);  // 头部插入
        }
        long end4 = System.currentTimeMillis();
        System.out.println("LinkedList头部添加: " + (end4 - start4) + "ms");  // 约10ms
    }
}
```

#### 案例2: 随机访问

```java
public class BenchmarkGet {

    public static void main(String[] args) {
        int count = 100000;
        List<Integer> arrayList = new ArrayList<>();
        List<Integer> linkedList = new LinkedList<>();

        for (int i = 0; i < count; i++) {
            arrayList.add(i);
            linkedList.add(i);
        }

        // ArrayList随机访问
        long start1 = System.currentTimeMillis();
        for (int i = 0; i < count; i++) {
            int value = arrayList.get(i);
        }
        long end1 = System.currentTimeMillis();
        System.out.println("ArrayList随机访问: " + (end1 - start1) + "ms");  // 约2ms

        // LinkedList随机访问
        long start2 = System.currentTimeMillis();
        for (int i = 0; i < count; i++) {
            int value = linkedList.get(i);
        }
        long end2 = System.currentTimeMillis();
        System.out.println("LinkedList随机访问: " + (end2 - start2) + "ms");  // 约5000ms
    }
}
```

## 五、选择建议

### 决策树

```
开始
  ↓
需要频繁随机访问？ ─ 是 → ArrayList
  ↓ 否
需要频繁头部插入/删除？ ─ 是 → LinkedList
  ↓ 否
需要频繁中间插入/删除？ ─ 是 → 考虑其他数据结构（如TreeSet）
  ↓ 否
内存敏感？ ─ 是 → ArrayList
  ↓ 否
默认选择 → ArrayList（90%的场景）
```

### 具体建议

| 场景 | 推荐 | 原因 |
|------|------|------|
| **查询为主** | ArrayList | O(1)随机访问 |
| **尾部添加为主** | ArrayList | O(1)且内存效率高 |
| **头部添加/删除** | LinkedList | O(1)vs O(n) |
| **实现队列** | LinkedList/ArrayDeque | 双端操作O(1) |
| **实现栈** | ArrayDeque | 比LinkedList更快 |
| **中间频繁插入** | 都不理想 | 考虑跳表或树 |
| **内存受限** | ArrayList | 内存占用小 |
| **不确定** | ArrayList | 默认选择 |

## 六、常见误区

### 误区1: LinkedList中间插入更快

```java
// 错误理解：LinkedList中间插入是O(1)
LinkedList<String> list = new LinkedList<>();
list.add(1000, "item");  // 实际是O(n)，需要先遍历找到节点

// 只有在已知节点引用时，插入才是O(1)
ListIterator<String> iterator = list.listIterator();
while (iterator.hasNext()) {
    iterator.next();
    iterator.add("item");  // 这才是O(1)
}
```

### 误区2: ArrayList扩容很慢

```java
// 担心扩容性能问题？
// 解决方案：预分配容量
List<User> users = new ArrayList<>(10000);  // 避免扩容
for (int i = 0; i < 10000; i++) {
    users.add(new User());
}
```

### 误区3: LinkedList更适合大数据量

```java
// 实际上：LinkedList内存占用更大
// 1000万个Integer：
// ArrayList: 约40MB
// LinkedList: 约320MB（8倍）
```

## 扩展问题

**Q1: 为什么ArrayList查询快，插入慢？**
A: 基于数组，支持随机访问（O(1)），但插入需要移动元素（O(n)）。

**Q2: LinkedList真的比ArrayList插入快吗？**
A: 不一定。只有头尾插入快（O(1)），中间插入仍需遍历（O(n)）。

**Q3: 什么时候真正应该用LinkedList？**
A: 实现队列、栈，或明确需要频繁头尾操作的场景。大多数情况用ArrayList。

**Q4: ArrayList的扩容因子为什么是1.5？**
A: 平衡扩容次数和内存浪费。1.5倍既不会频繁扩容，也不会浪费太多空间。

**Q5: 遍历LinkedList用for循环还是迭代器？**
A:
```java
// 错误：for循环遍历LinkedList（每次get都是O(n)，总复杂度O(n²)）
for (int i = 0; i < list.size(); i++) {
    list.get(i);  // O(n)
}

// 正确：使用迭代器（O(n)）
for (String item : list) {
    // 增强for循环底层使用迭代器
}
```

## 最佳实践

1. **默认使用ArrayList**：90%的场景ArrayList都是最佳选择
2. **预分配容量**：已知大小时指定初始容量
3. **队列/栈用ArrayDeque**：比LinkedList性能更好
4. **遍历LinkedList用迭代器**：避免O(n²)
5. **考虑业务场景**：根据实际操作频率选择
6. **性能测试**：不确定时进行基准测试

**核心总结**：
- ArrayList基于数组，查询快O(1)，插入慢O(n)
- LinkedList基于链表，头尾操作快O(1)，查询慢O(n)
- ArrayList内存占用小，LinkedList占用大（2-3倍）
- 90%的场景选择ArrayList
- 实现队列/栈优先选ArrayDeque
- 预分配容量可避免ArrayList扩容开销

# 衍生問題

- (待補充)
