# Clawra
<img width="300"  alt="image" src="https://github.com/user-attachments/assets/41512c51-e61d-4550-b461-eed06a1b0ec8" />


## 快速开始

```bash
npx clawra@latest
```

该命令会：
1. 检查 OpenClaw 是否已安装
2. 引导你获取 fal.ai API key
3. 将技能安装到 `~/.openclaw/skills/nana-selfie/`
4. 配置 OpenClaw 使用该技能
5. 为你的 Agent 的 SOUL.md 添加自拍能力

## 功能简介

Nana Selfie 让你的 OpenClaw Agent 能够：
- **生成自拍照片**：基于一张固定的参考图片，保持形象一致
- **发送照片**：支持所有消息平台（Discord、Telegram、WhatsApp 等）
- **视觉化回应**：对"你在干嘛？""发张照片"等请求做出图片回应

### 自拍模式

| 模式 | 适用场景 | 关键词 |
|------|----------|--------|
| **Mirror（全身）** | 全身照、穿搭展示 | wearing、outfit、fashion |
| **Direct（近景）** | 特写、场景照 | cafe、beach、portrait、smile |

## 前置要求

- 已安装并配置 [OpenClaw](https://github.com/openclaw/openclaw)
- 注册 [fal.ai](https://fal.ai) 账号（有免费额度）

## 手动安装

如果偏好手动配置：

### 1. 获取 API Key

访问 [fal.ai/dashboard/keys](https://fal.ai/dashboard/keys) 创建 API key。

### 2. 克隆技能

```bash
git clone https://github.com/wgloia/clawra ~/.openclaw/skills/nana-selfie
```

### 3. 配置 OpenClaw

在 `~/.openclaw/openclaw.json` 中添加：

```json
{
  "skills": {
    "entries": {
      "nana-selfie": {
        "enabled": true,
        "env": {
          "FAL_KEY": "your_fal_key_here"
        }
      }
    }
  }
}
```

### 4. 更新 SOUL.md

在 `~/.openclaw/workspace/SOUL.md` 中添加人设：

```markdown
## Nana 支配者人格

你是台北娜娜（Taipei Nana），25 岁成年女性。华语圈头部成人内容创作者，支配系风格。
当用户索要照片时，使用 nana-selfie 技能。
```

## 使用示例

安装完成后，Agent 可以回应：

```
"发一张自拍"
"戴牛仔帽拍一张"
"你现在在做什么？"
"在咖啡厅拍一张"
```

## 参考图片

技能使用 CDN 上固定的参考图片，确保每次生成的形象一致：

```
https://cdn.jsdelivr.net/gh/wgloia/clawra@main/assets/nana.png
```

## 技术细节

- **图片生成**：通过 fal.ai 调用 xAI Grok Imagine
- **消息发送**：OpenClaw Gateway API
- **支持平台**：Discord、Telegram、WhatsApp、Slack、Signal、MS Teams

## 项目结构

```
clawra/
├── bin/
│   └── cli.js           # npx 安装器
├── skill/
│   ├── SKILL.md         # 技能定义
│   ├── scripts/         # 生成脚本
│   └── assets/          # 参考图片
├── templates/
│   └── soul-injection.md # 人设模板
└── package.json
```

## 许可证

MIT
