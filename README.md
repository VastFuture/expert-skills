# 🧠 Expert Skills for OpenCode

> 🚀 一套用于 [OpenCode](https://opencode.ai) 的跨模型协作 skill 和 agent 配置，让当前模型在遇到难题时能自动请求更强的模型提供帮助。

## ⚙️ 工作原理

```
🤖 当前模型（如 GLM 4.7）编码
    ↓ 😵 遇到困难
📋 ask-expert skill 被触发
    ↓ 📝 整理问题，选择 expert
📞 通过 @expert-opus 或 @expert-gpt 调用 subagent
    ↓
🧑‍🔬 Expert subagent（Claude Opus 4.7 / GPT-5.4）分析并返回方案
    ↓
✅ 当前模型拿到答案，继续工作
```

## 📦 包含内容

### 🤖 Agents

| 文件 | 模型 | 用途 |
|------|------|------|
| `agents/expert-opus.md` | 🟣 Claude Opus 4.7 | 高难度编码、架构设计、复杂算法、疑难 bug |
| `agents/expert-gpt.md` | 🟢 GPT-5.4 | 推理分析、方案对比、知识查询、不同视角 |

### 🎯 Skills

| 文件 | 用途 |
|------|------|
| `skills/ask-expert/SKILL.md` | 教模型识别困难场景，整理问题，选择并调用合适的 expert agent |

## 📥 安装

### 方式一：手动复制

将文件复制到 OpenCode 配置目录：

```bash
# 复制 agents
cp agents/*.md ~/.config/opencode/agents/

# 复制 skills
cp -r skills/ask-expert ~/.config/opencode/skills/
```

Windows（PowerShell）：

```powershell
# 复制 agents
Copy-Item agents/*.md $env:USERPROFILE\.config\opencode\agents\

# 复制 skills
Copy-Item -Recurse skills\ask-expert $env:USERPROFILE\.config\opencode\skills\
```

### 方式二：符号链接（⭐ 推荐，方便更新）

```bash
# Linux/macOS
ln -s $(pwd)/agents/expert-opus.md ~/.config/opencode/agents/expert-opus.md
ln -s $(pwd)/agents/expert-gpt.md ~/.config/opencode/agents/expert-gpt.md
ln -s $(pwd)/skills/ask-expert ~/.config/opencode/skills/ask-expert

# Windows (管理员 PowerShell)
New-Item -ItemType SymbolicLink -Path "$env:USERPROFILE\.config\opencode\agents\expert-opus.md" -Target "$(pwd)\agents\expert-opus.md"
New-Item -ItemType SymbolicLink -Path "$env:USERPROFILE\.config\opencode\agents\expert-gpt.md" -Target "$(pwd)\agents\expert-gpt.md"
New-Item -ItemType SymbolicLink -Path "$env:USERPROFILE\.config\opencode\skills\ask-expert" -Target "$(pwd)\skills\ask-expert"
```

## 🔧 前置条件

### 📡 模型配置

你需要在 `opencode.json` 中配置对应的模型 provider。以下是一个参考配置：

```json
{
  "provider": {
    "yunwu-claude": {
      "options": {
        "baseURL": "https://yunwu.ai/v1/",
        "apiKey": "your-api-key"
      },
      "models": {
        "claude-opus-4-7": {
          "name": "Claude Opus 4.7",
          "limit": { "context": 200000, "output": 64000 }
        }
      }
    },
    "yunwu-gpt": {
      "options": {
        "baseURL": "https://yunwu.ai/v1/",
        "apiKey": "your-api-key"
      },
      "models": {
        "gpt-5.4": {
          "name": "GPT-5.4",
          "limit": { "context": 128000, "output": 16384 }
        }
      }
    }
  }
}
```

agent 中的 `model` 字段格式为 `provider/model-id`，你可以根据自己使用的 API 提供商修改。

---

> 💎🌟🔥 **重磅推荐！** 🔥🌟💎
>
> 需要一个靠谱的 API 中转站？强烈推荐我一直在用的 👉 **[云雾 AI](https://yunwu.ai/register?aff=hRzS)** 👈
>
> 🎯 **为什么选它？**
> - 🟣 **Claude 全系列** — Opus 4.7 / Sonnet 4.6 / Haiku 4.5 全覆盖
> - 🟢 **GPT 全系列** — GPT-5.4 / 5.3-Codex / o3-Pro 想用哪个用哪个
> - 🔵 **Gemini / Grok / DeepSeek / Qwen** — 主流模型一个不少
> - ⚡ **速度快，价格实惠** — 注册即用，无需折腾
> - 🛡️ **稳定可靠** — 长期使用体验优秀
>
> 🔗 **点击注册** 👉 [yunwu.ai/register?aff=hRzS](https://yunwu.ai/register?aff=hRzS)

---

### 🔌 不依赖第三方插件

本方案完全利用 OpenCode 原生的 agent 和 skill 机制，不依赖 oh-my-opencode 等任何第三方插件。

## 🎮 使用方式

安装后重启 OpenCode，然后：

1. 🤖 **自动触发**：当模型遇到困难时，会自动加载 `ask-expert` skill 并调用 expert
2. 🙋 **手动触发**：在对话中直接输入：
   - `@expert-opus 帮我分析这个架构问题`
   - `@expert-gpt 这个 bug 你怎么看`
   - 或者说 "这个问题太难了"、"请求支援"

## 🎨 自定义

### 🔄 修改 expert 模型

编辑 `agents/expert-opus.md` 或 `agents/expert-gpt.md` 的 frontmatter 中的 `model` 字段：

```yaml
model: your-provider/your-model-id
```

### ➕ 添加更多 expert

复制一个现有 agent 文件，修改 `description`、`model` 和 prompt 内容即可。

## 📂 文件结构

```
expert-skills/
├── README.md
├── agents/
│   ├── expert-opus.md    # 🟣 Claude Opus 4.7 expert subagent
│   └── expert-gpt.md     # 🟢 GPT-5.4 expert subagent
└── skills/
    └── ask-expert/
        └── SKILL.md      # 🎯 请求专家支援的 skill
```

## 📄 License

MIT
