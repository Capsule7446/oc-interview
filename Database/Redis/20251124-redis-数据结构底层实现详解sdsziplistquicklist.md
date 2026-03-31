---
aliases:
  - "Redis 数据结构底层实现详解（SDS、ziplist、quicklist）"
group: "Redis"
subGroup: ""
scope: "理论考题"
tags: []
level: "Senior"
status: "未驗證"
date: 2025-11-24
---

# 問題

> Redis 数据结构底层实现详解（SDS、ziplist、quicklist）

# 出題意圖

(待補充)

# 相似題目

- [[20260318-秒杀促销设计]]
- [[20260318-redis-哨兵集群中有服务挂掉哨兵会做哪些事]]
- [[20231121-redis-内存很多碎片导致内存居高不下如何解决]]

# 思路

## 核心困難

(待補充)

## 核心思路

(待補充)

## 整體思路

(待補充)

# 答案

## 一、SDS（Simple Dynamic String）

### 为什么不用 C 字符串？

C 语言字符串存在以下问题：
- 获取长度需要遍历，时间复杂度 O(n)
- 不能存储二进制数据（遇到 `\0` 就截断）
- 容易发生缓冲区溢出

### SDS 结构

```c
struct sdshdr {
    int len;      // 已使用长度
    int free;     // 剩余可用空间
    char buf[];   // 字符数组
};
```

### SDS 优势

| 特性 | C 字符串 | SDS |
|------|---------|-----|
| 获取长度 | O(n) | O(1) |
| 二进制安全 | 否 | 是 |
| 缓冲区溢出 | 可能 | 不会 |
| 内存重分配 | 每次修改 | 空间预分配+惰性释放 |

### 空间预分配策略

- 修改后 len < 1MB：分配 2 * len 空间
- 修改后 len >= 1MB：分配 len + 1MB 空间

## 二、ziplist（压缩列表）

### 结构

```
<zlbytes><zltail><zllen><entry>...<entry><zlend>
```

- **zlbytes**：整个 ziplist 占用字节数
- **zltail**：尾节点偏移量，支持 O(1) 反向遍历
- **zllen**：节点数量
- **entry**：数据节点
- **zlend**：结束标志 0xFF

### Entry 结构

```
<prevlen><encoding><content>
```

- **prevlen**：前一节点长度（用于反向遍历）
- **encoding**：编码类型和数据长度
- **content**：实际数据

### 适用场景

- List 元素数量少且元素较小时
- Hash 字段数量少且值较小时
- Sorted Set 元素少时

### 连锁更新问题

当插入或删除元素导致 prevlen 字段从 1 字节变为 5 字节时，可能引发连锁更新，最坏情况下时间复杂度为 O(n²)。

## 三、quicklist（快速列表）

### 为什么需要 quicklist？

- **双向链表**：插入删除快，但内存碎片多，指针占用空间大
- **ziplist**：内存紧凑，但修改可能触发连锁更新

Redis 3.2 引入 quicklist，结合两者优点。

### 结构

```
quicklist = 双向链表 + ziplist

[ziplist] <-> [ziplist] <-> [ziplist] <-> [ziplist]
```

```c
typedef struct quicklist {
    quicklistNode *head;    // 头节点
    quicklistNode *tail;    // 尾节点
    unsigned long count;    // 所有 ziplist 中的元素总数
    unsigned long len;      // quicklistNode 节点数
    int fill : 16;          // ziplist 大小限制
    unsigned int compress : 16;  // 压缩深度
} quicklist;
```

### 配置参数

```

# 衍生問題

- (待補充)
