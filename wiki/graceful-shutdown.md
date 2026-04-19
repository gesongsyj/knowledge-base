---
title: 优雅停机
type: concept
tags: [Spring Boot, 运维, 高可用]
sources: [graceful-shutdown-springboot.md]
date: 2026-04-14
---

# 优雅停机 (Graceful Shutdown)

## 核心配置

```yaml
server:
  shutdown: graceful
spring:
  lifecycle:
    timeout-per-shutdown-phase: 30s
```

## 发布流程

1. `kill -15` 发送 SIGTERM
2. 停止接收新请求
3. 处理存量请求
4. Nginx 探活失败后摘除

**注意**：禁止使用 `kill -9`