---
aliases:
  - "Docker 中 entrypoint 和 cmd 的区别？"
group: "Docker"
subGroup: ""
scope: "理论考题"
tags: []
level: "Mid"
status: "未驗證"
date: 2023-11-21
---

# 問題

> Docker 中 entrypoint 和 cmd 的区别？

# 出題意圖

(待補充)

# 相似題目

- [[20260318-docker-映像image是什么]]
- [[20231121-docker-中心hub什么概念]]
- [[20260318-什么类型的应用无状态性或有状态性更适合-docker-容]]

# 思路

## 核心困難

(待補充)

## 核心思路

(待補充)

## 整體思路

(待補充)

# 答案

在 Docker 中，`ENTRYPOINT` 和 `CMD` 都是用于指定容器启动时执行的命令的指令，但它们之间有一些重要区别：

1. **默认执行命令**：
   - `CMD` 指定了容器的默认执行命令，当没有提供其他命令时，它就会被执行。
   - `ENTRYPOINT` 指定了容器启动时始终要运行的命令。
2. **命令覆盖**：
   - 如果你在 `docker run` 命令行中指定了额外的参数，`CMD` 中的默认命令会被这些参数覆盖。
   - `ENTRYPOINT` 设定的命令不会被 `docker run` 的命令行参数覆盖，但是如果设置了 `--entrypoint` 选项，则可以覆盖 `ENTRYPOINT`。
3. **配合使用**：
   - `ENTRYPOINT` 和 `CMD` 可以一起使用。在这种情况下，`CMD` 中的命令会作为参数传递给 `ENTRYPOINT`。这允许你在 `ENTRYPOINT` 中指定主命令，而用 `CMD` 提供额外的默认参数。
4. **格式**：
   - 两者都可以使用 exec 形式（`["executable", "param1", "param2"]`）或 shell 形式（`"executable param1 param2"`）。但是，推荐在 `ENTRYPOINT` 中使用 exec 形式，以避免与 `CMD` 或 `docker run` 提供的参数发生冲突。

### 示例
- 只使用 `CMD`：
```Dockerfile
CMD ["python", "app.py"]
```
如果没有提供额外参数，容器将执行 `python app.py`。

- 只使用 `ENTRYPOINT`：
```Dockerfile
ENTRYPOINT ["python", "app.py"]
```
容器将总是执行 `python app.py`，即使提供了额外的参数。

- 结合使用 `ENTRYPOINT` 和 `CMD`：
```Dockerfile
ENTRYPOINT ["python"]
CMD ["app.py"]
```
容器默认执行 `python app.py`，但如果提供了其他参数，如 `docker run myimage script2.py`，则执行 `python script2.py`。

# 衍生問題

- (待補充)
