# MOSS-TTS-Nano：复旦开源轻量级语音合成

来源：微信公众号「余白格」
链接：https://mp.weixin.qq.com/s/BzsoXdU5yUcHCeWUN5li6g

## 项目概述

复旦大学自然语言处理实验室和MOSI.AI联合发布的开源语音合成模型。

| 属性 | 值 |
|------|-----|
| 参数规模 | 0.1B（1亿参数） |
| 类型 | 文字转语音（TTS） |
| 特点 | CPU可运行，无需GPU |
| 许可 | 开源免费 |

## 核心能力

- **多语言支持**：20种语言（中文、英文、日语、韩语、法语、德语、阿拉伯语等）
- **高音质输出**：48kHz双声道
- **声音克隆**：提供参考音频，用该声音合成新内容

## 安装使用

### 环境要求
- Python 3.12

### 安装步骤

```bash
# 1. 下载项目
git clone https://github.com/OpenMOSS/MOSS-TTS-Nano.git
cd MOSS-TTS-Nano

# 2. 安装依赖
pip install -r requirements.txt
pip install -e .
```

### 使用方式

**命令行**：
```bash
python infer.py \
  --prompt-audio-path 你的参考音频.wav \
  --text "你想合成的文字内容"
```

**网页界面**：
```bash
python app.py
# 浏览器打开即可
```

## 背景：MOSS-TTS家族

这是复旦大学NLP实验室和MOSI.AI的"MOSS-TTS家族"之一：

| 版本 | 参数 | 定位 |
|------|------|------|
| MOSS-TTS | 8B | 旗舰版，效果最好 |
| MOSS-TTS-Dialogue | 1.7B | 对话版 |
| MOSS-TTS-Nano | 0.1B | 轻量版，CPU运行 |

## 竞品对比

| 方案 | 费用 | 硬件要求 | 部署难度 |
|------|------|----------|----------|
| ElevenLabs | 按量收费 | 云端 | 简单 |
| 微软Azure TTS | 按量收费 | 云端 | 简单 |
| 讯飞 | 按量收费 | 云端 | 简单 |
| MOSS-TTS-Nano | 免费 | CPU即可 | 中等 |

## 意义

- 打破TTS领域"要么花钱、要么有技术"的门槛
- 推动语音合成走向"开源平民化"
- 类似Stable Diffusion对图像生成的影响

## 链接

- GitHub：https://github.com/OpenMOSS/MOSS-TTS-Nano
