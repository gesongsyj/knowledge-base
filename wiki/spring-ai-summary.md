---
title: Spring AI
type: summary
tags: [Spring, AI, Spring AI]
sources: [spring-ai.md]
date: 2026-04-14
---

# Spring AI

## 概述

Spring 官方的 AI 框架，让 AI 成为 Spring 生态的一等公民。

## 背景问题

- SDK 碎片化（各模型厂商不同SDK）
- 缺少统一抽象层
- 只能选择 Python Sidecar 架构

## 核心价值

提供统一的 AI 抽象层：

- **ChatClient**：聊天
- **EmbeddingClient**：向量化
- **VectorStore**：向量存储
- **Tool**：工具调用
- **Prompt**：提示词

## 最小示例

```java
@RestController
public class AIController {
    @Autowired
    ChatClient chatClient;
    
    @PostMapping("/chat")
    public String chat(@RequestBody String question) {
        return chatClient.prompt()
            .user(question)
            .call()
            .content();
    }
}
```

## RAG 流程

1. 文档向量化 → 存入 VectorStore
2. 检索 → 注入上下文
3. 生成答案

## Tool Calling

```java
@Tool(description = "获取服务器时间")
public String getServerTime() {
    return LocalDateTime.now().toString();
}
```

## 生产最佳实践

- Prompt 版本化（Git 管理）
- 强制 Grounding（无上下文回答"不知道"）
- 成本监控（token 消耗）
- 模型作为配置（profile 切换）
- Tool 默认只读

## 适用场景

1. 企业文档 AI FAQ
2. 客服回复推荐
3. PR Release Notes
4. 代码审查助手

## 相关概念

- [[RAG]]
- [[向量检索]]