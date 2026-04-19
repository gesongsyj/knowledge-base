---
title: TransactionSynchronization
type: concept
tags: [Spring, 事务, 钩子函数]
sources: [transaction-synchronization.md]
date: 2026-04-14
---

# TransactionSynchronization

## 概述

Spring 事务钩子，在事务提交后执行操作。

## 用法

```java
TransactionSynchronizationManager.registerSynchronization(
    new TransactionSynchronizationAdapter() {
        @Override
        public void afterCommit() {
            // 事务提交后执行
        }
    }
);
```

## 钩子时机

afterCommit() - 提交成功后才执行
afterCompletion() - 无论成功失败都执行