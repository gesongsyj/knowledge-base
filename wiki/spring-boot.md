---
title: Spring Boot
type: concept
tags: [Java, Spring, 框架]
sources: [spring-boot-package-structure.md]
date: 2026-04-16
---

# Spring Boot

Java生态最流行的Web框架。

## 项目包结构

详见 [[Spring Boot项目包结构最佳实践]]

### 核心包

| 包 | 说明 |
|----|------|
| controller | HTTP请求处理 |
| service | 业务逻辑 |
| mapper/repository | 数据访问 |
| entity | 数据库实体 |

### 辅助包

| 包 | 说明 |
|----|------|
| config | 配置类 |
| util | 工具类 |
| constant | 常量 |
| aspect | AOP切面 |
| filter | 过滤器 |
| exception | 异常处理 |

## 命名规范

- Controller：`XXXController`
- Service接口：`XXXService`
- Service实现：`XXXServiceImpl`
- Mapper：`XXXMapper`
- Repository：`XXXRepository`

## 相关概念

- [[MyBatis]]
- [[JPA]]
- [[Spring MVC]]
- [[Spring Boot项目包结构最佳实践]]
