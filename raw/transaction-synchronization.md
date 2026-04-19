# TransactionSynchronization 事务钩子

> 来源：微信公众号 - Java面试那些事儿

## 场景问题

事务未提交时发送MQ，消费者查不到数据。

## 解决方案

```java
@Transactional
public void createOrder(Order order) {
    orderRepository.save(order);
    
    TransactionSynchronizationManager.registerSynchronization(
        new TransactionSynchronizationAdapter() {
            @Override
            public void afterCommit() {
                mqService.sendOrderCreated(order.getId());
            }
        }
    );
}
```

## 钩子时机

- `beforeCommit()` - 提交前
- `beforeCompletion()` - 完成前
- `afterCommit()` - 提交成功后
- `afterCompletion()` - 完成（成功或失败）后

## 注意事项

```java
if (TransactionSynchronizationManager.isSynchronizationActive()) {
    // 有事务时使用钩子
} else {
    // 无事务时直接发送
    mqService.sendOrderCreated(order.getId());
}
```

## vs @TransactionalEventListener

```java
@TransactionalEventListener(phase = TransactionPhase.AFTER_COMMIT)
public void handle(OrderCreatedEvent event) {
    mqService.sendOrderCreated(event.getOrderId());
}
```