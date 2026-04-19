---
title: JavaClaw
type: summary
tags: [Java, AI Agent, JavaClaw]
sources: [javaclaw.md]
date: 2026-04-14
---

# JavaClaw：4000行代码的极简AI助手

## 概述

参照 OpenClaw 原理，Java 8 重写的超轻量个人 AI 助手。

## 核心特性

- **多渠道**：QQ（已完整）、钉钉（预留）
- **LLM**：任意 OpenAI 兼容 API
- **轻量**：纯 Java 8，零依赖
- **4000行代码**

## 核心架构

```
渠道(Channel) → 消息总线(MessageBus) → Agent Loop → 工具(Tools) → LLM
```

## 核心模块

### Channel
- QQChannel：WebSocket 单聊收+发
- DingTalkChannel：预留

### MessageBus
解耦渠道与 Agent 的异步消息队列。

### AgentLoop
消费 inbound → 组装 context → 调用 LLM → 执行 tool → 写入 outbound

### MemoryStore
- MEMORY.md：长期事实
- HISTORY.md：可 grep 的日志

### SkillsLoader
按需/常驻加载 SKILL.md

## 配置

~/.javaclawbot/config.json

## 命令入口

- gateway：网关模式
- agent：命令行模式
- debug：本地调试