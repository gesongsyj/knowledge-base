---
title: Video Use - AI视频剪辑工具
type: summary
tags: [AI工具, 视频剪辑, Claude Code, 开源项目]
sources: [科技前沿萌主-微信公众号]
date: 2026-04-19
---

# Video Use 项目解析

## 核心信息

- **项目性质**: 免费开源Claude Code Skill
- **团队**: Browser Use团队（browser-use项目8.8万Star）
- **地址**: https://github.com/browser-use/video-use
- **功能**: 一句话让AI把视频素材剪辑成可发布视频

## 主要功能

1. 自动盘点素材并给出剪辑方案
2. 自动识别并剪掉口头禅（呃、嗯）
3. 每段素材做色彩调级
4. 剪切点自动加30毫秒音频淡入淡出
5. 自动加字幕
6. 输出合并完成的视频

## 技术实现

### 两层处理架构

1. **音频层**: 常驻加载
   - 通过ElevenLabs Scribe转写
   - 扒出带词级时间戳的文字稿
   - 标好说话人、笑声、叹息等辅助信息

2. **视觉层**: 按需调用
   - 遇到关键决策才现场合成图像
   - 胶片缩略图、音频波形、单词标签叠加

### 技术要点

- 词级时间戳是剪辑精度的关键
- 其他主流转写工具只给句级时间戳
- Scribe同时提供词级时间戳和说话人区分

### 自检机制

渲染完成后自动扫描每个剪切点：
- 检查画面跳切
- 检查爆音
- 检查字幕遮挡
- 最多回炉重新渲染3次

### 项目文件

- 每次剪辑上下文写入project.md
- 支持从上次状态继续（适合课程、长播客、连载vlog）

## 安装方式

```bash
git clone https://github.com/browser-use/video-use
cd video-use
ln -s "$(pwd)" ~/.claude/skills/video-use
pip install -e .
brew install ffmpeg
brew install yt-dlp
```

- 需要配置ElevenLabs API Key到.env文件

## 项目意义

给LLM喂结构化信息而不是原始媒体，在两个场景验证：
1. browser-use: 读结构化DOM而非网页截图
2. video-use: 读带时间戳的转录文本而非视频帧