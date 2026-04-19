# Dubbo 无损上下线

> 来源：微信公众号 - 码神秘籍

## 无损上线三法

### 1. 延迟暴露
```yaml
dubbo:
  provider:
    delay: 10000  # 延迟10秒
```

### 2. API 手动暴露
```yaml
dubbo:
  provider:
    delay: -1  # 禁用自动暴露
```
```java
@Service
public class AppConfig implements ApplicationContextAware {
    @Override
    public void setApplicationContext(ApplicationContext ctx) {
        ctx.getBean(ServiceBean.class).export();
    }
}
```

### 3. QOS 命令上线
```bash
telnet localhost 22222
> online com.example.Service
```

## 无损下线三法

### 1. 优雅停机等待
```yaml
dubbo:
  shutdown:
    wait: 20000  # 最多等待20秒
```

### 2. QOS 命令下线
```bash
curl http://localhost:22222/offline?service=com.example.Service
kill -15 <PID>
```

### 3. 控制台下线
通过 Dubbo Admin 或 Nacos 控制台禁用实例