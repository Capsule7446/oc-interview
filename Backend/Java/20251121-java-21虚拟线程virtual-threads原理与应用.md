---
aliases: ["Java 21 虛擬線程 (Virtual Threads) 原理與應用"]
group: "Java"
subGroup: "Java 新特性"
scope: "概念題"
tags: ["Java 21", "Project Loom", "Concurrency", "Virtual Threads", "Performance"]
level: "Senior"
complexity: "Complex"
status: "未驗證"
date: 2025-11-21
---

# 問題

> Java 21 虛擬線程 (Virtual Threads) 原理與應用

# 出題意圖

考查面試者對 Java 現代並發模型的掌握程度，特別是 Java 21 正式引入的虛擬線程。重點在於理解虛擬線程如何解決傳統線程模型在應對高並發 IO 密集型任務時的瓶頸，以及其與平台線程的對應關係。

# 答案

Java 21 引入的虛擬線程（Virtual Threads，隸屬於 Project Loom）是輕量級線程，旨在降低高並發應用的開發與維護難度。

### 1. 核心原理：M:N 映射模型
虛擬線程並非直接映射到 OS 線程（1:1），而是採用了 **M:N 模型**：
- **虛擬線程 (Virtual Threads)**：運行在 JVM 內部的輕量級單元，數量可以達到百萬級。
- **平台線程 (Platform Threads)**：即傳統的 Java 線程，與操作系統線程 1:1 映射。
- **載體線程 (Carrier Threads)**：JVM 使用一個特定的平台線程池（預設是 ForkJoinPool）作為載體來調度虛擬線程。

### 2. 非阻塞 IO 的魔力
虛擬線程最大的特點是：**當虛擬線程執行 IO 操作（如網絡請求、文件讀取）發生阻塞時，JVM 會自動將該虛擬線程從載體線程上「卸載」(Unmount)，並將載體線程釋放出來去處理其他虛擬線程。** 等 IO 完成後，JVM 再將其「掛載」(Mount) 到空閒的載體線程上繼續執行。這使得 IO 操作在代碼編寫上是「同步」的，但在執行層面是「異步非阻塞」的。

### 3. 與平台線程的區別
| 特性 | 平台線程 (Platform Thread) | 虛擬線程 (Virtual Thread) |
| :--- | :--- | :--- |
| **資源消耗** | 內存佔用大 (預設 1MB 棧空間) | 極小 (約幾百字節到幾 KB) |
| **切換成本** | 涉及 OS 內核態切換，成本高 | JVM 內存切換，成本極低 |
| **創建限制** | 受 OS 限制，通常最多幾千個 | 幾乎無限制，可達百萬級 |
| **適用場景** | CPU 密集型 | **IO 密集型** |

### 4. 適用場景
- **IO 密集型任務**：例如微服務之間的調用、數據庫訪問等。
- **高併發 Server**：取代傳統的「一請求一線程」模型或複雜的反應式編程 (Reactive Programming)。

# 思路

## 核心問題
傳統 Java 線程 (Platform Threads) 在應對大量併發請求時，會因為線程上下文切換 (Context Switch) 頻繁以及內存開銷過大，導致 CPU 使用率不高但併發量上不去的「IO 等待」困境。

## 核心思路
1.  **輕量化**：大幅減小線程棧空間需求。
2.  **調度下沉**：將線程調度從 OS 層面收回到 JVM 層面。
3.  **無感異步**：通過改造 JVM 內部所有阻塞 IO 邏輯，實現「阻塞即切換」而不需要開發者顯式寫 `Callback` 或 `CompletableFuture`。

## 完整思路
虛擬線程是為了回歸「簡單代碼」。過去為了高性能，必須轉向異步/響應式編程（如 Spring WebFlux），但代碼難度大且難以調試。虛擬線程讓開發者能以原本熟悉的「一個請求一個線程」的線性代碼風格，跑出異步框架的高性能。

# 相似題

- [[20251121-线程池的工作流程及核心参数|线程池的工作流程及核心参数]]
- [[20251121-synchronized与reentrantlock的区别|synchronized 与 ReentrantLock 的区别]]

# 衍生問題

- **Pinning 問題**：什麼情況下虛擬線程會導致載體線程阻塞？（提示：`synchronized` 代碼塊內有 IO 或 native 調用）
- 虛擬線程出現後，線程池 (ThreadPoolExecutor) 還有用嗎？
- 為什麼虛擬線程不適合 CPU 密集型任務？
