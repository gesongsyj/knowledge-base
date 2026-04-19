---
title: Spring Boot项目包结构最佳实践
type: summary
tags: [Java, Spring Boot, 架构]
sources: [spring-boot-package-structure.md]
date: 2026-04-16
---

# Spring Boot项目包结构最佳实践

规范目录结构的核心：**职责分明、一眼定位**

## 两种方案

| 方案 | 适用场景 |
|------|----------|
| 扁平化结构 | 小型项目、个人项目、5人以下团队 |
| 模块化结构 | 中大型项目、多人协作、多业务模块 |

## 标准包结构

```
cn.pottercoding.demo/
├── controller/    # 控制器层：处理HTTP请求
├── service/       # 服务层：封装业务逻辑
│   └── impl/      # 服务实现类
├── mapper/        # 数据访问层（MyBatis）
│   # 或 repository/ # 数据访问层（JPA）
├── entity/        # 实体类：对应数据库表
├── config/        # 配置类
├── util/          # 工具类
├── constant/      # 常量类
├── aspect/        # AOP切面
├── filter/        # 过滤器
└── exception/     # 异常类
```

## 各层职责

| 层级 | 职责 |
|------|------|
| controller | 接收请求、参数校验、返回响应，不写业务 |
| service | 封装所有业务逻辑 |
| mapper/repository | 只做数据库CRUD |
| entity | 数据库实体，与表一一对应 |

## 模型细分

```
model/
├── entity/     # DO，数据库实体
├── dto/        # 数据传输对象
│   ├── request/  # 请求DTO
│   └── response/ # 响应DTO
├── vo/         # 视图对象
└── query/      # 查询参数对象
```

## 进阶包

| 包名 | 用途 |
|------|------|
| task/job | 定时任务 |
| mq | 消息队列（producer/consumer） |
| integration | 第三方集成（支付、短信、OSS） |

## 注意事项

- ⚠️ 主启动类必须放在根包下，否则组件扫描失败
- ⚠️ 避免循环依赖
- ⚠️ 团队统一命名规范
