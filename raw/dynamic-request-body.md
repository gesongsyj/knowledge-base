# Spring Boot 动态接收请求体的终极解决方案

> 来源：微信公众号 - 路条编程
> 日期：2024年

## 问题背景

同一个接口，不同时间发送不同结构的 JSON：
- 实物商品订单
- 数字下载商品
- 订阅服务

## 方案对比

### 方案一：Map 接收（最简单）
```java
@PostMapping("/orders")
public String orders(@RequestBody Map<String, Object> body)
```
- 优点：灵活
- 缺点：无类型安全，IDE无法提示

### 方案二：JsonNode（更优雅）
```java
@PostMapping("/orders")
public String orders(@RequestBody JsonNode body)
```
- 优点：支持复杂 JSON
- 缺点：手动解析

### 方案三：多态 + @JsonTypeInfo（最佳）

#### 定义父类
```java
@JsonTypeInfo(use = JsonTypeInfo.Id.NAME, property = "type")
@JsonSubTypes({
    @JsonSubTypes.Type(value = PhysicalOrderRequest.class, name = "physical"),
    @JsonSubTypes.Type(value = DigitalOrderRequest.class, name = "digital"),
    @JsonSubTypes.Type(value = SubscriptionOrderRequest.class, name = "subscription")
})
public abstract class OrderRequest {
    private String orderId;
}
```

#### 定义子类
```java
public class PhysicalOrderRequest extends OrderRequest {
    private String shippingAddress;
}
```

#### Controller
```java
@PostMapping("/orders")
public String orders(@RequestBody OrderRequest order) {
    // Spring 自动根据 type 分发
}
```

## 核心优势

- 类型安全
- IDE 自动提示
- 扩展新类型只需新增子类
- Controller 无需修改
- 符合开闭原则