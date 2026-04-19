---
title: web-access Skill
type: entity
tags: [Agent, 联网, Chrome, CDP, 开源]
sources: [web-access-skill.md]
date: 2026-04-16
---

# web-access Skill

增强AI Agent联网能力的开源Skill，让Agent能像真实用户一样操控浏览器。

## 基本信息

- **GitHub**：https://github.com/eze-is/web-access
- **Star**：2.8K+
- **技术栈**：Chrome DevTools MCP + CDP

## 核心价值

| 痛点 | 解决方案 |
|------|----------|
| Agent联网碰到登录墙就歇菜 | CDP直连浏览器，登录态天然携带 |
| 动态渲染页面无法抓取 | 真实浏览器渲染，操作DOM |
| 搜索只能拿摘要 | 像真人一样浏览网页 |

## 能力层次

| 层级 | 工具 | 说明 |
|------|------|------|
| 基础层 | WebSearch, WebFetch, curl, Jina | 轻量工具 |
| 核心层 | CDP浏览器直连 | 动态页面、登录墙 |
| 效率层 | 多Agent并行 | 任务拆分，并行执行 |

## Skill vs MCP

- **MCP**：给Agent扩展工具箱的标准协议
- **Skill**：给工具 + 使用方法论 + 经验积累

## 安装步骤

1. 在Claude Code安装：`帮我安装 web-access skill`
2. 开启Chrome远程调试：`chrome://inspect/#remote-debugging`
3. 环境检查（自动）

## 相关概念

- [[Chrome DevTools Protocol]]
- [[MCP]]
- [[Claude Code]]
