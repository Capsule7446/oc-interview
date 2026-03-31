---
aliases:
  - "mysql group 用法"
group: "MySQL"
subGroup: "2022-01-19 收录"
scope: "面试题库"
tags: []
level: "Mid"
status: "未驗證"
date: 2026-03-18
---

# 問題

> mysql group 用法

# 出題意圖

(待補充)

# 相似題目

- [[20260318-innodb-支持表行-默认-级锁而-myisam]]
- [[20260318-创建订单是一个数据库创建库存是一个数据库你怎么保证他们的]]
- [[20260318-数据库什么情况下走索引什么情况下不走索引]]

# 思路

## 核心困難

(待補充)

## 核心思路

(待補充)

## 整體思路

(待補充)

# 答案

group by 语法可以根据给定数据列的每个成员对查询结果进行分组统计，最终得到一个分组汇总表
查询每个部门的总的薪水数
SELECT DEPT, MAX(SALARY) AS MAXIMUM
FROM STAFF
GROUP BY DEPT
将 WHERE 子句与 GROUP BY 子句一起使用
查询公司 2010 年入职的各个部门每个级别里的最高薪水
SELECT DEPT, EDLEVEL, MAX( SALARY ) AS MAXIMUM
FROM staff
WHERE HIREDATE > '2010-01-01'
GROUP BY DEPT, EDLEVEL
ORDER BY DEPT, EDLEVEL
在 GROUP BY 子句之后使用 HAVING 子句
寻找雇员数超过 2 个的部门的最高和最低薪水
SELECT DEPT, MAX( SALARY ) AS MAXIMUM, MIN( SALARY ) AS MINIMUM
FROM staff
GROUP BY DEPT
HAVING COUNT( * ) >2
ORDER BY DEPT

# 衍生問題

- (待補充)
