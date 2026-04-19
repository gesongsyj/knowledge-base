---
title: Spring Boot项目包结构
type: concept
tags: [Java, Spring Boot, 架构]
sources: [spring-boot-package-structure.md]
date: 2026-04-16
---

# Spring Boot项目包结构

## 核心原则

**职责分明、一眼定位** —— 每个包、每个类都有明确的作用。

## 方案对比

| 方案 | 适用场景 | 特点 |
|------|----------|------|
| 扁平化结构 | 小型项目 | 简单直接，学习成本低 |
| 模块化结构 | 中大型项目 | 业务隔离，技术解耦 |

## 扁平化结构（小型项目）

```
cn.pottercoding.demo/
├── DemoApplication.java  # 主启动类
├── controller/          # 控制器层
├── service/
│   └── impl/             # 服务实现
├── mapper/               # MyBatis
│   # 或 repository/      # JPA
├── entity/               # 数据库实体
├── config/               # 配置类
├── constant/             # 常量、枚举、错误码
├── util/                 # 工具类
├── aspect/               # AOP切面
├── filter/               # 过滤器
└── exception/           # 异常处理
```

## 模块化结构（大型项目）

```
cn.pottercoding.demo/
├── common/               # 全局通用模块
│   ├── util/
│   ├── constant/
│   ├── exception/
│   └── model/
├── config/               # 全局配置
├── framework/            # 技术组件层
│   ├── aspect/
│   ├── filter/
│   ├── listener/
│   └── task/
└── module/               # 业务模块
    ├── user/
    │   ├── controller/
    │   ├── service/
    │   ├── mapper/
    │   └── model/
    ├── order/
    └── product/
```

## 各层职责

| 层级 | 职责 | 不做 |
|------|------|------|
| controller | 接收请求、参数校验、返回响应 | 业务逻辑 |
| service | 封装业务逻辑 | 数据库操作 |
| mapper | CRUD操作 | 业务逻辑 |

## 模型层细分

| 类型 | 说明 |
|------|------|
| entity/DO | 数据库实体 |
| dto | 数据传输对象 |
| vo | 视图对象 |
| query | 查询参数 |

## 特殊场景

| 场景 | 包结构 |
|------|--------|
| 定时任务 | task/ 或 job/ |
| MQ | mq/producer, mq/consumer |
| 第三方集成 | integration/payment, integration/sms |

## 注意事项

- 主启动类必须在根包下
- 避免循环依赖
- 团队统一命名规范

## 相关页面

- [[Spring Boot]]
- [[MyBatis]]
