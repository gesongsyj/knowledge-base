---
title: UniHttp
type: concept
tags: [Java, HTTP, 接口对接]
sources: [unihttp.md]
date: 2026-04-14
---

# UniHttp

## 概述

声明式 HTTP 接口对接框架。

## 用法

```java
@HttpApi(url = "http://api.example.com")
interface OrderApi {
    @PostHttpInterface("/create")
    BaseRsp<OrderDTO> createOrder(@BodyJsonPar OrderReq req);
}
```

## 注解

- @QueryPar - 查询参数
- @HeaderPar - 请求头
- @BodyJsonPar - JSON 请求体
- @BodyFormPar - 表单请求体