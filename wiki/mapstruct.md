---
title: MapStruct
type: concept
tags: [Java, 对象映射, MapStruct]
sources: [mapstruct.md]
date: 2026-04-14
---

# MapStruct

## 概述

Java 对象映射工具，编译期生成代码，高性能。

## 基本用法

```java
@Mapper
public interface Converter {
    Converter INST = Mappers.getMapper(Converter.class);
    
    B a2b(A a);
    A b2a(B b);
}
```

直接调用 `Converter.INST.a2b(a)`。

## 核心功能

1. **代替手动 get/set**
2. **多源转换**：`B a2b(A a, Boolean isVipUser)`
3. **名称映射**：`@Mapping(target = "isVipUser", source = "vipUser")`

## 技术原理

### APT (Annotation Processing Tool)
- 编译期扫描注解
- 生成 interface 实现类
- 无运行时反射开销

### freemarker
内部使用模板引擎生成代码。

## 性能

1亿次转换约 600ms，性能优异。

## 优点

- 编译期生成代码，无反射损耗
- 类型安全（IDE 可跳转）
- 可搜索变量引用