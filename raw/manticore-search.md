# Manticore Search：轻量级搜索引擎

> 来源：微信公众号 - 程序员大华

## 概述

开源轻量级搜索引擎，完全兼容 MySQL 协议。

## vs Elasticsearch

| 特性 | Manticore | ES |
|------|----------|-----|
| 学习成本 | 低 | 高 |
| 内存占用 | 50MB | 1GB+ |
| 启动 | 3-5秒 | 30秒+ |

## 核心用法

```sql
CREATE TABLE products (
    id BIGINT, title TEXT, description TEXT,
    price FLOAT, category STRING, status INT
);

INSERT INTO products VALUES 
(1, 'iPhone 15', '旗舰手机', 5999.0, 'electronics', 1);

SELECT *, WEIGHT() as score FROM products 
WHERE MATCH('苹果') ORDER BY score DESC;
```

## 高级特性

- 智能分词
- 相关性排序
- 拼音搜索：`MATCH('pingguo')`
- 布尔搜索：`MATCH('苹果 -水果')`
- 字段限定：`MATCH('@title 苹果')`