---
title: DiffUtils
type: concept
tags: [Java, 差异对比, DiffUtils]
sources: [diffutils.md]
date: 2026-04-14
---

# DiffUtils

## 概述

Java 文本差异对比库（java-diff-utils v4.16）。

## 核心类

1. **DiffUtils** - 计算差异
2. **Patch** - 差异集合
3. **Delta** - 最小变更单元 (INSERT/DELETE/CHANGE)
4. **DiffRowGenerator** - 可视化生成

## 基本用法

```java
Patch<String> patch = DiffUtils.diff(original, revised);
Delta<String> delta : patch.getDeltas()
```

## 生成 Unified Diff

```java
UnifiedDiffUtils.generateUnifiedDiff("file_v1.txt", "file_v2.txt", original, patch, 0)
```