# Spring Cloud 无损上下线

> 来源：微信公众号 - 码神秘籍

## 无损下线配置

```yaml
server:
  shutdown: graceful
spring:
  lifecycle:
    timeout-per-shutdown-phase: 30s
  cloud:
    nacos:
      discovery:
        ephemeral: true  # 临时实例才能动态移除
```

## 健康检查实现

```java
@Component
public class CacheHealthIndicator implements HealthIndicator {
    @Override
    public Health health() {
        if (cacheLoaded) {
            return Health.up().build();
        }
        return Health.down().withDetail("reason", "cache not ready").build();
    }
}
```

## 客户端重试配置

```yaml
spring:
  cloud:
    loadbalancer:
      retry:
        max-retries-on-same-service-instance: 0
        max-retries-on-next-service-instance: 1
```

## Nacos 推拉结合模式

1. 服务变更 → Nacos Server
2. UDP 推送通知给客户端
3. 客户端立即 HTTP 拉取最新数据