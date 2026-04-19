---
title: 装饰器模式
type: concept
tags: [设计模式, 装饰器模式]
sources: [spring-boot-decorator-pattern.md]
date: 2026-04-14
---

# 装饰器模式 (Decorator Pattern)

## 定义

在不改变原对象的前提下，对其功能进行增强的设计模式。

## 核心思想

"包一层"——在原有对象外面包装额外的功能。

## 结构

```
Client → DecoratorN → Decorator1 → Target（原始对象）
```

## 适用场景

1. 需要动态给对象添加额外功能
2. 需要动态撤销功能
3. 需要控制装饰顺序
4. 不适合用子类继承（类爆炸）

## Spring Boot 应用

结合 `@Primary` 和 `@Qualifier` 实现装饰器链的自动组装：

```java
@Service
@Primary
public class CachingProductService implements ProductService {
    @Qualifier
    private final ProductService target;
}
```

## vs 其他设计模式

### vs 代理模式
- 代理：控制访问，不改变行为
- 装饰器：增强行为

### vs AOP
- AOP：全局横切关注点
- 装饰器：特定Bean的组合增强