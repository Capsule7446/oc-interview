---
aliases:
  - "为什么 goroutine 的调度更高效"
group: "GoLang"
subGroup: "golang"
scope: "面试题库"
tags: []
level: "Mid"
status: "未驗證"
date: 2026-03-18
---

# 問題

> 为什么 goroutine 的调度更高效

# 出題意圖

(待補充)

# 相似題目

- [[20260318-为什么需要域驱动设计ddd]]
- [[20260318-go-语言是如何实现切片扩容的]]
- [[20260318-golang-中需要使用协程池吗为什么]]

# 答案

用户态避免上下文切换（避免用户态到内核态的切换）
创建与销毁的开销更小，通过 goroutine runtime
内存消耗更少，大约一个 groutine 的大小为 3kb

# 衍生問題

- (待補充)
