---
title: Chrome DevTools Protocol
type: concept
tags: [Chrome, 协议, 浏览器自动化]
sources: [web-access-skill.md]
date: 2026-04-16
---

# Chrome DevTools Protocol (CDP)

Chrome远程调试协议，通过WebSocket连接Chrome实现浏览器自动化控制。

## 能力

| 能力 | 说明 |
|------|------|
| 控制导航 | 打开URL、前进后退、刷新 |
| 执行脚本 | 在页面上下文运行JavaScript |
| 操作DOM | 读取节点、修改样式、触发事件 |
| 模拟输入 | 键盘、鼠标、滚动 |
| 监听网络 | 捕获HTTP请求和响应 |
| 截图 | 任意时刻截图 |

## 启用方式

```bash
# macOS
/Applications/Google\ Chrome.app/Contents/MacOS/Google\ Chrome --remote-debugging-port=9222

# Windows
"C:\Program Files\Google\Chrome\Application\chrome.exe" --remote-debugging-port=9222

# Linux
google-chrome --remote-debugging-port=9222
```

验证：`http://localhost:9222/json`

## CDP Proxy

在WebSocket外封装HTTP API：

```bash
curl http://localhost:3456/targets          # 列出标签页
curl "http://localhost:3456/eval?target=xxx" -d 'document.title'  # 执行JS
curl "http://localhost:3456/click?target=xxx" -d 'button.submit'  # 点击
curl "http://localhost:3456/screenshot?target=xxx"                 # 截图
```

## 竞品对比

| 方案 | 登录态 | 调用方式 |
|------|--------|----------|
| CDP Proxy | ✅ 复用Chrome | HTTP |
| MCP chrome-devtools | ❌ 独立实例 | MCP |
| Puppeteer | ❌ 独立实例 | Node.js |

## 应用场景

- Agent联网访问登录墙页面
- 动态渲染页面抓取
- 自动化表单填写提交

## 相关页面

- [[web-access Skill]]
- [[MCP]]
