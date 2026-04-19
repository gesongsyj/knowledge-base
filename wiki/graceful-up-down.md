---
title: 无损上线
type: concept
tags: [高可用, 发布, 无损上下线]
sources: [graceful-shutdown-overview.md, graceful-shutdown-dubbo.md, graceful-shutdown-springcloud.md]
date: 2026-04-14
---

# 无损上下线

## 无损上线

- 延迟暴露 (Dubbo: delay 配置)
- API 手动暴露 (ServiceBean.export())
- QOS 命令上线
- 健康检查就绪后才注册

## 无损下线

- 优雅停机 (Graceful Shutdown)
- QOS 命令下线
- 注册中心主动注销
- 确保流量摘除后再退出

## Spring Cloud 方案

- 通过 Nacos 推拉结合模式实时感知
- 客户端配置重试机制