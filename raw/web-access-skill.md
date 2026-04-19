# web-access：Agent联网增强Skill

来源：微信公众号「沉默王二」
链接：https://mp.weixin.qq.com/s/A1aYj3Dh-T32NqQdlYh27Q

## 概述

web-access 是一个开源Skill，用于增强AI Agent的联网能力。底层使用 Chrome DevTools MCP + CDP 直连浏览器，可以访问需要登录session的动态网页。

| 属性 | 值 |
|------|-----|
| GitHub | https://github.com/eze-is/web-access |
| Star | 2.8K+ |
| 定位 | Agent联网能力增强 |
| 技术栈 | Chrome DevTools MCP + CDP |

## 核心价值

**痛点**：Claude Code/Codex等工具的联网能力差，遇到需要登录的网页（微信公众号、小红书）直接歇菜。

**解决方案**：让Agent像真实用户一样操控浏览器，复用登录态，访问动态渲染页面。

## Skill vs MCP

| 类型 | 说明 |
|------|------|
| MCP | 给Agent扩展工具箱的标准协议 |
| Skill | 给工具 + "怎么用工具"的完整方法论 |

web-access = 螺丝刀 + 说明书 + 使用经验

## 能力层次

### 基础层
- WebSearch：搜关键词
- WebFetch：抓网页
- curl：获取原始HTML
- Jina：转Markdown

### 核心层
**CDP浏览器直连**：这是最牛的部分
- 复用日常Chrome的登录态
- 支持动态渲染页面
- 模拟真实用户操作

### 效率层
**多任务并行**：子Agent同时执行，主Agent整合结果

## CDP技术

### CDP是什么
Chrome DevTools Protocol，Chrome远程调试协议。通过WebSocket连接Chrome，可执行：
- 控制导航：打开URL、前进后退
- 执行脚本：运行JavaScript
- 操作DOM：读取/修改节点
- 模拟输入：键盘、鼠标、滚动
- 监听网络：捕获HTTP请求
- 截图：任意时刻截图

### 启用方式
```bash
# macOS
/Applications/Google\ Chrome.app/Contents/MacOS/Google\ Chrome --remote-debugging-port=9222

# Windows
"C:\Program Files\Google\Chrome\Application\chrome.exe" --remote-debugging-port=9222

# Linux
google-chrome --remote-debugging-port=9222
```

### CDP Proxy
在WebSocket外层封装HTTP API，简化调用：

```bash
# 列出标签页
curl http://localhost:3456/targets

# 执行JS
curl "http://localhost:3456/eval?target=xxx" -d 'document.title'

# 点击元素
curl "http://localhost:3456/click?target=xxx" -d 'button.submit'

# 截图
curl "http://localhost:3456/screenshot?target=xxx"
```

## 竞品对比

| 方案 | 浏览器 | 登录态 | 实例冲突 | 调用方式 |
|------|--------|--------|----------|----------|
| CDP Proxy | 复用日常Chrome | ✅ 天然携带 | ❌ 无 | HTTP API |
| MCP chrome-devtools | 独立新实例 | ❌ 需重新登录 | ⚠️ 可能冲突 | MCP工具 |
| Puppeteer | 独立新实例 | ❌ 需重新登录 | ❌ 无 | Node.js API |

## 安装使用

### 1. 安装Skill
在Claude Code中输入：
```
帮我安装 web-access skill，仓库地址是 https://github.com/eze-is/web-access
```

### 2. 开启Chrome远程调试
地址栏输入 `chrome://inspect/#remote-debugging`，勾上允许远程调试，重启Chrome。

### 3. 环境检查
Skill会自动检查：
- Node.js版本（需22+）
- CDP端口
- Proxy进程

## 应用场景

1. **竞品调研**：并行调研多个平台，效率提升3倍
2. **社媒监控**：抓取小红书、微信公众号等登录墙内容
3. **文档生成**：根据GitHub提交记录生成技术周报
4. **表单提交**：自动填写并提交表单

## 设计理念

- **目标导向**：先理解目标，找最短路径，动态调整
- **渐进升级**：轻量方式能走就走，走不通再上浏览器
- **经验积累**：维护各类网站的操作经验（CSS选择器等）
- **并行分治**：多子任务同时执行，结果汇总

## 意义

web-access 将Agent联网从"搜索"升级为"浏览"：
- 搜索：输入关键词、拿摘要、给结论
- 浏览：打开页面、等渲染、点链接、读详情、整理内容
