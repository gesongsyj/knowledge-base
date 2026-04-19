# 从卡顿到丝滑：Spring Boot 接入 Redis 缓存的正确打开方式

> 来源：微信公众号 - 路条编程
> 日期：2024年

## 核心问题

接口逻辑不复杂，但并发上来后响应时间从几十毫秒飙到几秒。这种"第一次慢、后面快一点"的场景，说明缺的是缓存，不是SQL优化。

## 核心思路

优先查缓存，缓存没有再查数据库，并把结果写回缓存。

## 技术要点

### 1. 依赖引入

```xml
<dependencies>
    <!-- Spring Boot Redis -->
    <dependency>
        <groupId>org.springframework.boot</groupId>
        <artifactId>spring-boot-starter-data-redis</artifactId>
    </dependency>
    <!-- Spring Cache -->
    <dependency>
        <groupId>org.springframework.boot</groupId>
        <artifactId>spring-boot-starter-cache</artifactId>
    </dependency>
</dependencies>
```

### 2. 连接配置

```properties
spring.data.redis.host=localhost
spring.data.redis.port=6379
# 生产环境还需要配置 password、SSL、连接池参数
```

### 3. 启用缓存

```java
@SpringBootApplication
@EnableCaching
public class RedisDemoApplication { }
```

**注意**：没有 @EnableCaching，后续缓存注解都不会生效。

### 4. JSON序列化配置

默认JDK序列化可读性差、性能一般，建议改为JSON：

- 设置缓存TTL
- 禁止缓存空值（防止缓存污染）
- 使用JSON序列化（便于排查）

### 5. 三大核心注解

| 注解 | 作用 |
|------|------|
| @Cacheable | 先查缓存，没有才执行方法 |
| @CachePut | 一定执行方法，同时更新缓存 |
| @CacheEvict | 删除缓存 |

### 6. 精细化TTL

不同数据不同策略：
- 商品：变化慢，TTL可以长
- 用户信息：变化频繁，TTL要短

## 核心结论

缓存从来不是"加一个Redis就结束"的事情，而是系统性能分层设计的一部分。真正的优化不是让接口更快，而是让系统在高并发下依然稳定。

## 代码示例

### ProductService

```java
@Service
public class ProductService {
    
    @Cacheable(value = "products", key = "#id")
    public Product findById(Long id) {
        return productRepository.findById(id).orElse(null);
    }
    
    @CachePut(value = "products", key = "#product.id")
    public Product update(Product product) {
        return productRepository.save(product);
    }
    
    @CacheEvict(value = "products", key = "#id")
    public void delete(Long id) {
        productRepository.deleteById(id);
    }
}
```