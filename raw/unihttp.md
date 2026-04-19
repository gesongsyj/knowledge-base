# UniHttp 框架：声明式 HTTP 接口对接

> 来源：根据获取信息整理

## 概述

声明式 HTTP 接口对接框架，极简方式完成第三方接口对接。

## 快速开始

### 定义接口
```java
@HttpApi(url = "http://localhost:8080")
interface UserHttpApi {
    @GetHttpInterface("/getUser")
    BaseRsp<String> getUser(@QueryPar("name") String name);
    
    @PostHttpInterface("/addUser")
    BaseRsp<Add4DTO> addUser(@BodyJsonPar Add4DTO req);
}
```

### 使用
```java
@Autowired
private UserHttpApi userHttpApi;

userHttpApi.getUser("jay");
```

## 注解类型

- `@QueryPar` - URL查询参数
- `@PathPar` - 路径变量
- `@HeaderPar` - 请求头
- `@CookiePar` - Cookie
- `@BodyJsonPar` - JSON请求体
- `@BodyFormPar` - 表单请求体
- `@BodyMultiPartPar` - 文件上传

## 生命周期钩子

HttpApiProcessor 提供：
- `postBeforeHttpMetadata` - 发送前
- `postSendHttpRequest` - 发送时
- `postAfterHttpResponseBodyString` - 响应后处理字符串
- `postAfterHttpResponseBodyResult` - 响应后处理结果