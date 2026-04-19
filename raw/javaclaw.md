# JavaClaw：4000行代码实现极简版 OpenClaw

> 来源：微信公众号 - 程序员与王子喵
> 日期：2026年

## 概述

参照 OpenClaw 原理，使用 Java 8 重写的超轻量个人 AI 助手。核心逻辑仅4000行代码，不依赖任何框架。

## 特性

- 多渠道：QQ、钉钉（预留）
- LLM：任意 OpenAI 兼容 API
- Agent + 工具：多轮对话、记忆、技能
- 轻量：纯 Java 8，无额外依赖

## 核心架构

```
渠道(Channel) → 消息总线(MessageBus) → Agent → 工具(Tools) → LLM
```

## 核心模块

### Channel
- QQChannel：已完整对接
- DingTalkChannel：预留

### MessageBus
解耦渠道与 Agent 的异步消息队列

### AgentLoop
核心处理引擎：消费消息 → 组装上下文 → 调用LLM → 执行工具 → 写入回复

### MemoryStore
- MEMORY.md：长期事实
- HISTORY.md：可grep的日志

### SkillsLoader
按需/常驻加载 SKILL.md

## 工作流程

1. Gateway 启动 → 加载配置 → 创建 MessageBus → 初始化 Agent
2. Channel 收消息 → publishInbound
3. AgentLoop 消费 → runAgentLoop → 调用 LLM
4. ChannelManager 分发 → 渠道发送