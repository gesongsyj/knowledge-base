---
title: Redis
type: concept
tags: [Redis, 缓存, 内存数据库]
sources: [spring-boot-redis-cache.md]
date: 2026-04-14
---

# Redis

高性能的内存型 Key-Value 存储，非常适合做缓存层。

## 核心特性

- 内存存储，性能极高
- Key-Value 数据结构
- 支持多种序列化方式（JSON、JDK等）

## 在Spring Boot中使用

通常结合 Spring Cache 注解使用：

- `@Cacheable` - 读取缓存
- `@CachePut` - 更新缓存  
- `@CacheEvict` - 删除缓存

## 注意事项

- 需要配置 `@EnableCaching` 启用
- 建议使用 JSON 序列化（比 JDK 更可读）
- 生产环境需配置密码、SSL、连接池