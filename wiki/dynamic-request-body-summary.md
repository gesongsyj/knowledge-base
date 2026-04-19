---
title: 动态请求体接收
type: summary
tags: [Spring Boot, Jackson, 多态]
sources: [dynamic-request-body.md]
date: 2026-04-14
---

# Spring Boot 动态请求体

## 概述

同一接口接收不同结构的 JSON 的解决方案。

## 问题背景

/orders 接口需要接收：
- 实物商品订单
- 数字下载商品
- 订阅服务

## 最佳方案：多态 + @JsonTypeInfo

### 父类定义
```java
@JsonTypeInfo(use = JsonTypeInfo.Id.NAME, property = "type")
@JsonSubTypes({
    @JsonSubTypes.Type(value = PhysicalOrderRequest.class, name = "physical"),
    @JsonSubTypes.Type(value = DigitalOrderRequest.class, name = "digital")
})
public abstract class OrderRequest {
    private String orderId;
}
```

### 子类
```java
public class PhysicalOrderRequest extends OrderRequest {
    private String shippingAddress;
}
```

### Controller
```java
@PostMapping("/orders")
public String orders(@RequestBody OrderRequest order) {
    // Spring 自动根据 type 分发到对应子类
}
```

## 核心优势

- 类型安全
- IDE 自动提示
- 扩展新类型只需新增子类
- Controller 无需修改
- 符合开闭原则