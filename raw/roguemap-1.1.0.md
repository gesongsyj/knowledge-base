# RogueMap 1.1.0 发布：Java 嵌入式向量检索，不依赖外部服务

> 来源：微信公众号 - 元人部落
> 日期：2024年

## 概述

RogueMap 是一个 Java 嵌入式存储引擎，底层走 mmap（内存映射文件）。1.1.0 版本新增 AI 记忆层。

## 核心数据结构

- RogueMap（键值）
- RogueList（双向链表）
- RogueSet（集合）
- RogueQueue（队列）

## 新增：RogueMemory AI 记忆层

### 特点
- 纯嵌入式，无需外部向量数据库
- 支持向量 ANN（HWSW）+ BM25 混合检索
- RRF 融合排序
- 基于 mmap 持久化

### 用法
```java
RogueMemory mem = RogueMemory.mmap()
    .persistent("data/mem")
    .searchMode(SearchMode.HYBRID)
    .embeddingProvider(new UniversalEmbeddingProvider(apiKey))
    .build();

mem.add("用户喜欢简洁风格");
List<MemoryResult> results = mem.search("界面偏好", 5);
```

### 三种检索模式
- HYBRID：向量+BM25双路召回
- VECTOR_ONLY：纯向量
- KEYWORD_ONLY：纯BM25

## Embedding 接入

只要兼容 OpenAI /v1/embeddings 协议即可：
- OpenAI、阿里云百炼、智谱GLM、Moonshot、Ollama、vLLM...

## 其他新特性

1. **TTL过期** - 数据可设置保质期
2. **自动检查点** - 后台定时持久化索引
3. **自动扩容** - mmap文件自动增长
4. **超低堆内存索引** - 100万key只占17KB堆内存
5. **复杂泛型支持** - TypeReference保留泛型信息