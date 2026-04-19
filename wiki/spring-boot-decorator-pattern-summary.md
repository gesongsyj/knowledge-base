---
title: Spring Boot 装饰器模式
type: summary
tags: [Spring Boot, 设计模式, 装饰器模式]
sources: [spring-boot-decorator-pattern.md]
date: 2026-04-14
---

# Spring Boot 装饰器模式实践

## 概述

一篇关于如何在 Spring Boot 中使用装饰器模式实现优雅扩展的文章。

## 核心问题

Service 随着需求增加不断叠加日志、缓存、权限校验等功能，导致：
- 业务逻辑被污染
- 修改风险变高
- 不符合开闭原则（OCP）

## 解决方案

**装饰器模式**：在不改变原对象的前提下，对其功能进行增强。

### 调用链示例
```
原始服务 → 日志增强 → 缓存增强 → 权限增强
```

### 核心代码结构
```java
// 接口
public interface ProductService {
    Product getProductById(String id);
}

// 原始服务
@Service
public class SimpleProductService implements ProductService { }

// 装饰器
@Service
@Primary
@Qualifier("loggingProductService")
public class LoggingProductDecorator implements ProductService {
    private final ProductService target;
    
    public Product getProductById(String id) {
        log.info("调用: {}", id);
        return target.getProductById(id);
    }
}
```

## 装饰器 vs AOP

| 特性 | 装饰器 | AOP |
|------|--------|-----|
| 调用顺序 | 精确控制 | 全局统一 |
| 作用范围 | 特定Bean | 批量织入 |
| 结构 | 显式链式 | 解耦 |

**最佳实践**：AOP 解决"横切"，装饰器解决"组合增强"

## 注意事项

1. 装饰器控制在 3~5 层以内
2. 缓存类状态不要污染核心业务
3. 高频接口谨慎使用（每次调用都是一次方法调用）

## 相关概念

- [[开闭原则]] - 对扩展开放，对修改关闭
- [[单一职责原则]]
- [[Spring Boot]]