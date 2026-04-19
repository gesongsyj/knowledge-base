# WebMagic：Java 爬虫框架

> 来源：GitHub - code4craft/webmagic (11.7K stars)

## 概述

可扩展的 Java 爬虫框架，涵盖爬虫完整生命周期。

## 核心架构

四大组件：
- **Downloader** - 下载器
- **PageProcessor** - 页面处理器
- **Scheduler** - URL管理
- **Pipeline** - 数据持久化

## 快速开始

### 引入依赖
```xml
<dependency>
    <groupId>us.codecraft</groupId>
    <artifactId>webmagic-core</artifactId>
    <version>0.7.5</version>
</dependency>
```

### 定义处理器
```java
public class GithubRepoPageProcessor implements PageProcessor {
    private Site site = Site.me().setRetryTimes(3);
    
    @Override
    public void process(Page page) {
        page.addTargetRequests(page.getHtml().links().regex(".*").all());
        page.putField("author", page.getUrl().regex(".*/(\\w+)/.*").toString());
        page.putField("name", page.getHtml().xpath("//h1/text()").toString());
    }
    
    @Override
    public Site getSite() { return site; }
}
```

### 启动爬虫
```java
Spider.create(new GithubRepoPageProcessor())
    .addUrl("https://github.com/code4craft")
    .addPipeline(new ConsolePipeline())
    .thread(5)
    .run();
```

## 特性

- 注解驱动（POJO + 注解）
- 多线程支持
- 分布式支持
- XPath/CSS/正则提取