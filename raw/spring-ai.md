# Spring AI 正悄悄改变 Java AI 生态

> 来源：微信公众号 - 路条编程
> 日期：2024年

## 背景

Java 团队 AI 集成困境：
- SDK 碎片化（各模型厂商不同 SDK）
- 缺少统一抽象层
- 只能选择 Python Sidecar 架构

## Spring AI 核心价值

让 AI 成为 Spring 生态的一等公民。

### 提供统一的抽象层

- ChatClient
- EmbeddingClient
- VectorStore
- Tool
- Prompt

### 接入多种模型

OpenAI、Azure OpenAI、AWS Bedrock、Ollama...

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

1. 构建文档向量索引 → 存入向量数据库
2. 基于文档回答问题

## Tool Calling

让 AI 调用 Java 方法：

```java
@Tool(description = "获取服务器时间")
public String getServerTime() {
    return LocalDateTime.now().toString();
}
```

## 生产最佳实践

- Prompt 版本化（Git 管理）
- 强制 Grounding（无上下文时回答"不知道"）
- 成本监控（记录 token 消耗）
- 模型作为配置（profile 切换）
- Tool 默认只读

## 落地功能

1. 企业文档 AI FAQ
2. 客服回复推荐
3. PR 自动生成 Release Notes
4. 代码审查助手