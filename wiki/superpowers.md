---
title: Superpowers
type: concept
tags: [AI, Agent, 工作流, Superpowers]
sources: [superpowers.md]
date: 2026-04-14
---

# Superpowers

## 概述

Coding Agent 工程化工作流框架。37K+ 星标。

## 核心流程（7步）

1. **头脑风暴** - 需求与方案梳理
2. **Git 工作树** - 隔离工作区
3. **编写实现计划** - 拆成 2~5 分钟小任务
4. **子代理驱动开发** - 分配子代理执行
5. **测试驱动开发** - 红-绿-重构
6. **代码审查** - 关键问题阻断
7. **完成分支** - 清理环境

## 核心理念

- 测试优先
- 流程优先
- 先验证再完成

## Skills 库

14 个 skills，覆盖测试、调试、协作、元技能。

## 安装

```json
{
  "plugin": ["superpowers@git+https://github.com/obra/superpowers.git"]
}
```

## 效果

让 Agent 从"乱写"变成"先澄清→确认方案→拆计划→交付→验收"