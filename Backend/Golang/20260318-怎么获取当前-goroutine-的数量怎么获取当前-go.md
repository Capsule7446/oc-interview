---
aliases:
  - "怎么获取当前 goroutine 的数量，怎么获取当前 goroutine 的 id"
group: "GoLang"
subGroup: "channel"
scope: "面试题库"
tags: []
level: "Mid"
status: "未驗證"
date: 2026-03-18
---

# 問題

> 怎么获取当前 goroutine 的数量，怎么获取当前 goroutine 的 id

# 出題意圖

(待補充)

# 相似題目

- [[20260318-为什么需要域驱动设计ddd]]
- [[20260318-go-语言是如何实现切片扩容的]]
- [[20260318-golang-中需要使用协程池吗为什么]]

# 答案

run.NumGoroutines()
goid 从 runtime.stack 上获取

# 衍生問題

- (待補充)
