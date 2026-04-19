---
title: AgentScope Java
type: summary
tags: [Java, AI Agent, AgentScope]
sources: [agentscope-java.md]
date: 2026-04-14
---

# AgentScope Java

## 概述

阿里巴巴通义实验室开源的企业级 AI Agent 框架，为 Java 开发者打造。

## 背景

Java 团队 AI 集成困境：
- Python/ Java 双语言架构
- 调试困难
- 运维体系不兼容

## 核心特性

### 1. ReAct 模式
思考 → 行动 → 观察 → 再思考，像人类一样解决问题。

### 2. 实时介入机制
- 安全中断
- 实时打断
- 状态保存

### 3. 多层沙箱
- 文件系统沙箱
- 网络沙箱
- Docker 沙箱

## 快速开发

```java
@AgentComponent("order-assistant")
public class OrderAssistantAgent {
    @AITool
    public Order queryOrder(String orderId) {
        return orderService.findById(orderId);
    }
}
```

## Java AI 框架对比

| 框架 | 适合场景 |
|------|----------|
| LangChain4j | 快速 Demo |
| Spring AI | 标准化 AI 接入 |
| AgentScope | 企业级 Agent |

## 相关概念

- [[ReAct]] - 推理与行动结合
- [[A2A协议]] - Agent间通信协议