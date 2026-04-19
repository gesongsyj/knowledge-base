---
title: Manticore Search
type: concept
tags: [搜索引擎, Manticore, MySQL]
sources: [manticore-search.md]
date: 2026-04-14
---

# Manticore Search

## 概述

开源轻量级搜索引擎，完全兼容 MySQL 协议。

## vs Elasticsearch

- 学习成本：低 vs 高
- 内存占用：50MB vs 1GB+
- 部署：简单 vs 复杂

## 核心语法

```sql
SELECT *, WEIGHT() as score FROM products 
WHERE MATCH('关键词') ORDER BY score DESC
```

## 高级特性

- 智能分词
- 相关性排序
- 拼音搜索
- 布尔搜索：`MATCH('苹果 -水果')`
- 字段限定：`MATCH('@title 苹果')`