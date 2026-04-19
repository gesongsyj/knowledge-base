---
title: Spring Cache
type: concept
tags: [Spring, 缓存, 注解]
sources: [spring-boot-redis-cache.md]
date: 2026-04-14
---

# Spring Cache

Spring 的缓存抽象，配合 Redis 等缓存实现使用。

## 三大核心注解

| 注解 | 作用 | 典型场景 |
|------|------|----------|
| @Cacheable | 先查缓存，没有才执行方法 | 读取数据 |
| @CachePut | 一定执行方法，同时更新缓存 | 更新数据 |
| @CacheEvict | 删除缓存 | 删除数据 |

## 使用前提

必须添加 `@EnableCaching` 注解启用缓存。

```java
@SpringBootApplication
@EnableCaching
public class RedisDemoApplication { }
```

## 配置建议

- 禁止缓存空值（防止缓存污染）
- 设置合理的 TTL
- 使用 JSON 序列化便于排查