---
title: RogueMap 1.1.0
type: summary
tags: [Java, 嵌入式存储, 向量检索, RogueMap]
sources: [roguemap-1.1.0.md]
date: 2026-04-14
---

# RogueMap 1.1.0 发布

## 概述

Java 嵌入式存储引擎，新增 AI 记忆层。

## 核心数据结构

- **RogueMap**：键值存储
- **RogueList**：双向链表
- **RogueSet**：集合
- **RogueQueue**：队列

## 新增：RogueMemory AI 记忆层

### 核心能力
- 纯嵌入式，无需外部向量数据库
- 向量 ANN（HNSW）+ BM25 混合检索
- RRF 融合排序

```java
RogueMemory mem = RogueMemory.mmap()
    .persistent("data/mem")
    .searchMode(SearchMode.HYBRID)
    .embeddingProvider(new UniversalEmbeddingProvider(apiKey))
    .build();
```

### 检索模式
| 模式 | 说明 |
|------|------|
| HYBRID | 向量+BM25双路召回 |
| VECTOR_ONLY | 纯向量语义检索 |
| KEYWORD_ONLY | 纯BM25关键词 |

## 版本新特性

1. **TTL过期**：设置数据保质期
2. **自动检查点**：后台定时持久化
3. **自动扩容**：mmap文件自动增长
4. **超低堆内存索引**：100万key仅占17KB堆
5. **复杂泛型支持**：TypeReference保留泛型

## Embedding 接入

兼容 OpenAI /v1/embeddings 协议：OpenAI、阿里云百炼、智谱GLM、Moonshot、Ollama、vLLM

## 适用场景

- 堆内存压力大
- Full GC 问题
- 需要持久化但不想上 Redis
- AI 应用（RAG、Agent记忆）

## 相关概念

- [[向量检索]]
- [[HNSW算法]]
- [[BM25]]
- [[mmap]]