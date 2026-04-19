# LLM Wiki Schema

## 概述

这是一个AI驱动的个人知识库系统。LLM负责构建和维护所有wiki页面，你负责提供源材料和提出问题。

## 架构

- **raw/** - 原始源文档（不可修改）
- **wiki/** - LLM生成的markdown文件（LLM全权维护）
- **outputs/** - 查询输出（生成的报告、图表等）
- **index.md** - wiki内容索引
- **log.md** - 操作日志

## 页面类型

1. **summary** - 源文档摘要
2. **entity** - 实体页面（人物、地点、组织等）
3. **concept** - 概念页面
4. **synthesis** - 综合分析
5. **comparison** - 对比表

## 页面格式

```yaml
---
title: 页面标题
type: entity|concept|summary|synthesis|comparison
tags: [tag1, tag2]
sources: [source1, source2]
date: 2024-01-01
---

# 内容
```

## 核心操作

### Ingest（摄入源文档）
1. 读取源文档
2. 创建summary页面
3. 提取实体和概念
4. 更新相关wiki页面
5. 更新index.md
6. 记录到log.md

### Query（查询）
1. 读取index.md定位相关页面
2. 读取相关页面
3. 综合回答
4. 有价值的答案存入wiki

### Lint（检查）
- 检查页面间矛盾
- 检查过时信息
- 检查孤立页面
- 检查缺失链接

## 链接规范

使用wiki链接: `[[页面标题]]`
外部链接: `[描述](url)`

## 命名约定

- 页面标题: 中文优先，保持简洁
- 文件名: kebab-case，如 `llm-architecture.md`
- 内部引用保持一致

## 注意事项

- 源文档绝不修改
- 保持页面间交叉引用
- 新源文档要更新相关页面
- 保留版本历史（git）