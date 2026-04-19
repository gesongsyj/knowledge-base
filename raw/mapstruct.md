# MapStruct：Java 对象映射神器

> 来源：微信公众号 - 仙人库
> 日期：2024年

## 概述

解决对象之间属性转换的手动 get/set 问题，编译期生成代码，高性能。

## 基本功能

### 1. 代替手动 get/set
定义接口：
```java
@Mapper
public interface Converter {
    Converter INST = Mappers.getMapper(Converter.class);
    
    B a2b(A a);
    A b2a(B b);
}
```
直接使用 `Converter.INST.a2b(a)` 即可转换。

### 2. 多源转换
```java
B a2b(A a, Boolean isVipUser);
```
MapStruct 自动合并多个 source。

### 3. 名称不同的字段
```java
@Mapping(target = "isVipUser", source = "vipUser")
B a2b(A a, Boolean vipUser);
```

## 技术原理

### APT (Annotation Processing Tool)
- 编译期扫描注解
- 生成 interface 实现类
- 编译期完成，无运行时开销

### freemarker
内部使用 freemarker 模板引擎生成代码。

## 性能

1亿次转换：
- 首次：0ms
- 100万次：8ms
- 1亿次：600ms

性能优异。

## 优点

- 编译期生成代码，无反射性能损耗
- 类型安全（IDE可跳转）
- 可搜索变量引用