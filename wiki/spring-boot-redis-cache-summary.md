---
title: Spring Boot Redis缓存实践
type: summary
tags: [Spring Boot, Redis, 缓存, 性能优化]
sources: [spring-boot-redis-cache.md]
date: 2026-04-14
---

# Spring Boot Redis缓存实践

## 概述

一篇关于Spring Boot如何正确接入Redis缓存的实践文章。

## 核心要点

### 问题背景
- 并发高时接口响应从几十毫秒飙到几秒
- "第一次慢、后面快"说明缺缓存

### 解决方案
1. **依赖**：spring-boot-starter-data-redis + spring-boot-starter-cache
2. **配置**：连接信息、密码、SSL、连接池
3. **启用**：`@EnableCaching` 注解（没有这个后续都不生效）
4. **序列化**：建议用JSON代替JDK默认序列化
5. **注解**：@Cacheable、@CachePut、@CacheEvict

### 进阶实践
- 不同数据设置不同TTL
- 商品 TTL 长，用户信息 TTL 短

## 关键代码

```java
@Cacheable(value = "products", key = "#id")  // 先查缓存
@CachePut(value = "products", key = "#product.id")  // 更新缓存
@CacheEvict(value = "products", key = "#id")  // 删除缓存
```

## 相关概念

- [[Redis]] - 高性能内存Key-Value存储
- [[Spring Cache]] - 缓存抽象层
- [[缓存命中率]] - 缓存性能指标

## 结论

> 缓存是系统性能分层设计的一部分，真正的优化是让高并发下系统依然稳定。