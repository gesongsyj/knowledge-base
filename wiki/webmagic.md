---
title: WebMagic
type: concept
tags: [Java, 爬虫, WebMagic]
sources: [webmagic.md]
date: 2026-04-14
---

# WebMagic

## 概述

Java 爬虫框架，11.7K stars。

## 四大组件

- **Downloader** - 下载器
- **PageProcessor** - 页面处理器
- **Scheduler** - URL管理
- **Pipeline** - 数据持久化

## 快速开始

```java
Spider.create(new GithubRepoPageProcessor())
    .addUrl("https://github.com/code4craft")
    .addPipeline(new ConsolePipeline())
    .thread(5)
    .run();
```

## 注解方式

```java
@TargetUrl("http://my.oschina.net/.*")
class GithubBlog {
    @ExtractBy("//title")
    private String title;
}
```