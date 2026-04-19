---
title: dbVisitor
type: summary
tags: [Java, ORM, dbVisitor, MyBatis替代]
sources: [dbvisitor.md]
date: 2026-04-14
---

# dbVisitor：MyBatis 替代方案

## 概述

新一代数据库访问工具，核心理念是"让 SQL 回归 SQL"。

## 核心问题

MyBatis XML 标签（<if>、<where>、<choose>、<foreach>）冗长难维护。

## 语法规则

### 智能判空
```sql
SELECT * FROM tb_user
WHERE @{and, name = :name}
```
参数为 null 时自动忽略整个条件块。

### 智能补全
自动补全 WHERE/AND 关键字。

### IN 查询
```sql
WHERE @{ifand, !idList.isEmpty, and id @{in, :idList}}
```
一行搞定。

### SET 处理
```sql
UPDATE tb_user
SET @{set, name = :name, @{and, email = :email}}
```
自动处理逗号。

### 分支 CASE
```sql
WHERE @{case, role = :role, 'MGR' = dept_id = :deptId}
```

## 使用方式

1. 编程式 API (JdbcTemplate)
2. 声明式 API（注解）
3. 传统 XML 文件

## 优势

- SQL 更加清晰
- 代码量大幅减少
- 可组合规则（乐高积木式）

## 相关概念

- [[动态SQL]]
- [[ORM]]