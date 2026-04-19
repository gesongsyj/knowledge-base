# 单体 Spring Boot 无损上下线

> 来源：微信公众号 - 码神秘籍

## 核心配置

```yaml
server:
  shutdown: graceful  # 开启优雅停机
spring:
  lifecycle:
    timeout-per-shutdown-phase: 30s
```

## Nginx 配合

```nginx
upstream backend {
    server 127.0.0.1:8080 max_fails=2 fail_timeout=10s;
    server 127.0.0.1:8081 max_fails=2 fail_timeout=10s;
}
```

## 发布流程

1. `kill -15 <PID>` 发送 SIGTERM
2. 实例停止接收新请求
3. Nginx 探活失败后自动摘除
4. 处理完存量请求后退出

**注意**：永远不要用 `kill -9`