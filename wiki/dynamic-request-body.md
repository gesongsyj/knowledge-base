---
title: 动态请求体
type: concept
tags: [Spring Boot, Jackson, 多态]
sources: [dynamic-request-body.md]
date: 2026-04-14
---

# Spring Boot 动态请求体

## 问题背景

同一个接口需要接收不同结构的 JSON。

## 方案对比

### Map 接收
```java
@PostMapping("/orders")
public String orders(@RequestBody Map<String, Object> body)
```
- 优点：灵活
- 缺点：无类型安全

### JsonNode
```java
@PostMapping("/orders")
public String orders(@RequestBody JsonNode body)
```

### 多态 + @JsonTypeInfo（最佳）

```java
@JsonTypeInfo(use = JsonTypeInfo.Id.NAME, property = "type")
@JsonSubTypes({
    @JsonSubTypes.Type(value = PhysicalOrderRequest.class, name = "physical"),
    @JsonSubTypes.Type(value = DigitalOrderRequest.class, name = "digital")
})
public abstract class OrderRequest { }
```

## 核心优势

- 类型安全
- IDE 自动提示
- 扩展只需新增子类
- 符合开闭原则