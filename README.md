# 🧠 Expert Skills for OpenCode

> 🚀 一套用于 [OpenCode](https://opencode.ai) 的跨模型协作 skill 和 agent 配置，让当前模型在遇到难题时能自动请求更强的模型提供帮助。

## ⚙️ 工作原理

```
🤖 当前模型（如 GLM 4.7）编码
    ↓ 😵 遇到困难
📋 ask-expert skill 被触发
    ↓ 📝 整理问题，选择 expert
📞 通过 @expert-* 调用对应 subagent
    ↓
🧑‍🔬 Expert subagent（Opus 4.7 / GPT-5.4 / Gemini 3.1 / DeepSeek R1 / Grok 4）分析并返回方案
    ↓
✅ 当前模型拿到答案，继续工作
```

## 📦 包含内容

### 🤖 Agents（5 个专家）

| 文件 | 模型 | Provider | 用途 |
|------|------|----------|------|
| `agents/expert-opus.md` | 🟣 Claude Opus 4.7 | 云雾 AI | 高难度编码、架构设计、复杂算法、疑难 bug |
| `agents/expert-gpt.md` | 🟢 GPT-5.4 | 云雾 AI | 推理分析、方案对比、知识查询、不同视角 |
| `agents/expert-gemini.md` | 🔵 Gemini 3.1 Pro | OpenRouter | 大规模代码审查、长文档分析、多文件关联 |
| `agents/expert-deepseek.md` | 🟠 DeepSeek R1 | OpenRouter | 深度推理、数学/逻辑推导、算法证明 |
| `agents/expert-grok.md` | ⚡ Grok 4 | OpenRouter | 快速定位、创新方案、挑战思路 |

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
for f in agents/expert-*.md; do
  ln -s $(pwd)/$f ~/.config/opencode/agents/$(basename $f)
done
ln -s $(pwd)/skills/ask-expert ~/.config/opencode/skills/ask-expert

# Windows (管理员 PowerShell)
Get-ChildItem agents\expert-*.md | ForEach-Object {
  New-Item -ItemType SymbolicLink -Path "$env:USERPROFILE\.config\opencode\agents\$($_.Name)" -Target $_.FullName
}
New-Item -ItemType SymbolicLink -Path "$env:USERPROFILE\.config\opencode\skills\ask-expert" -Target "$(pwd)\skills\ask-expert"
```

## 🔧 前置条件

### 📡 模型配置

你需要在 `~/.config/opencode/opencode.json` 中配置对应的模型 provider。以下是与本项目 agent 完整对应的参考配置（API key 已脱敏）：

```json
{
  "$schema": "https://opencode.ai/config.json",

  "provider": {
    "yunwu-claude": {
      "options": {
        "baseURL": "https://yunwu.ai/v1/",
        "apiKey": "<你的云雾 API Key>"
      },
      "models": {
        "claude-opus-4-7": {
          "name": "Claude Opus 4.7",
          "limit": { "context": 200000, "output": 64000 }
        },
        "claude-opus-4-6": {
          "name": "Claude Opus 4.6",
          "limit": { "context": 200000, "output": 64000 }
        },
        "claude-sonnet-4-6": {
          "name": "Claude Sonnet 4.6",
          "limit": { "context": 200000, "output": 64000 }
        },
        "claude-haiku-4-5-20251001": {
          "name": "Claude Haiku 4.5",
          "limit": { "context": 200000, "output": 64000 }
        }
      }
    },

    "yunwu-gpt": {
      "options": {
        "baseURL": "https://yunwu.ai/v1/",
        "apiKey": "<你的云雾 API Key>"
      },
      "models": {
        "gpt-5.4": {
          "name": "GPT-5.4",
          "limit": { "context": 128000, "output": 16384 }
        },
        "gpt-5.4-pro": {
          "name": "GPT-5.4-Pro",
          "limit": { "context": 128000, "output": 16384 }
        },
        "gpt-5.3-codex": {
          "name": "GPT-5.3-Codex",
          "limit": { "context": 128000, "output": 16384 }
        }
      }
    },

    "zhipuai": {
      "options": {
        "baseURL": "https://api.z.ai/api/paas/v4/",
        "apiKey": "<你的智谱 API Key>"
      },
      "models": {
        "glm-4.7": {
          "name": "GLM 4.7",
          "limit": { "context": 200000, "output": 128000 }
        },
        "glm-4.7-flash": {
          "name": "GLM 4.7 Flash",
          "limit": { "context": 200000, "output": 128000 }
        }
      }
    },

    "openrouter": {
      "models": {
        "z-ai/glm-5": {},
        "anthropic/claude-opus-4-7": {},
        "anthropic/claude-sonnet-4-6": {},
        "openai/gpt-5.4-pro": {},
        "openai/gpt-5.3-codex": {},
        "google/gemini-3.1-pro-preview": {},
        "x-ai/grok-4": {},
        "deepseek/deepseek-r1-0528": {},
        "qwen/qwen3-coder-plus": {},
        "qwen/qwen3.5-397b-a17b": {},
        "moonshotai/kimi-k2.5": {}
      }
    }
  }
}
```

### 🗺️ Provider 与 Agent 对应关系

| Provider | 需要配置 | 使用的 Agent |
|----------|---------|-------------|
| **云雾 AI** (`yunwu-claude` / `yunwu-gpt`) | `baseURL` + `apiKey` | 🟣 `expert-opus`、🟢 `expert-gpt` |
| **OpenRouter** | 仅需系统环境变量 `OPENROUTER_API_KEY` | 🔵 `expert-gemini`、🟠 `expert-deepseek`、⚡ `expert-grok` |
| **智谱** (`zhipuai`) | `baseURL` + `apiKey` | 当前主模型（如 GLM 4.7） |

> 💡 **OpenRouter 配置说明**：OpenRouter 是 [openrouter.ai](https://openrouter.ai/) 提供的模型路由服务，无需配置 `baseURL` 和 `apiKey`，只需设置环境变量 `OPENROUTER_API_KEY`，OpenCode 会自动识别。模型 ID 格式为 `组织名/模型名`，如 `google/gemini-3.1-pro-preview`。
>
> 💡 **云雾 AI 配置说明**：云雾 AI 是 API 中转服务，`yunwu-claude` 和 `yunwu-gpt` 可以使用同一个 API key，但建议分开配置以便管理。模型 ID 使用原始名称（如 `claude-opus-4-7`、`gpt-5.4`），不需要加组织前缀。

### 🔧 Agent 中的 model 字段

每个 agent 文件的 frontmatter 中有 `model: provider/model-id` 字段，必须与 `opencode.json` 中的配置对应：

```yaml
# agents/expert-opus.md
model: yunwu-claude/claude-opus-4-7

# agents/expert-gpt.md
model: yunwu-gpt/gpt-5.4

# agents/expert-gemini.md
model: openrouter/google/gemini-3.1-pro-preview

# agents/expert-deepseek.md
model: openrouter/deepseek/deepseek-r1-0528

# agents/expert-grok.md
model: openrouter/x-ai/grok-4
```

你可以根据自己使用的 API 提供商修改这些字段。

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

### 🌐 同时支持 OpenRouter

本项目的 3 个 expert agent（Gemini / DeepSeek / Grok）使用 [OpenRouter](https://openrouter.ai/) 作为 provider，你只需在 OpenRouter 注册并获取 API key，无需额外配置 baseURL。

### 🔌 不依赖第三方插件

本方案完全利用 OpenCode 原生的 agent 和 skill 机制，不依赖 oh-my-opencode 等任何第三方插件。

## 🎮 使用方式

安装后重启 OpenCode，然后：

1. 🤖 **自动触发**：当模型遇到困难时，会自动加载 `ask-expert` skill 并调用 expert
2. 🙋 **手动触发**：在对话中直接输入：
   - `@expert-opus 帮我分析这个架构问题` — 🟣 Claude 最强推理
   - `@expert-gpt 这个 bug 你怎么看` — 🟢 GPT 不同视角
   - `@expert-gemini 审查一下这批改动` — 🔵 Gemini 超长上下文
   - `@expert-deepseek 推导一下这个算法的复杂度` — 🟠 DeepSeek 深度推理
   - `@expert-grok 快速看看问题在哪` — ⚡ Grok 直击要害
   - 或者说 "这个问题太难了"、"请求支援"

## 🎨 自定义

### 🔄 修改 expert 模型

编辑对应 agent 文件的 frontmatter 中的 `model` 字段：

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
│   ├── expert-opus.md      # 🟣 Claude Opus 4.7 expert (云雾 AI)
│   ├── expert-gpt.md       # 🟢 GPT-5.4 expert (云雾 AI)
│   ├── expert-gemini.md    # 🔵 Gemini 3.1 Pro expert (OpenRouter)
│   ├── expert-deepseek.md  # 🟠 DeepSeek R1 expert (OpenRouter)
│   └── expert-grok.md      # ⚡ Grok 4 expert (OpenRouter)
└── skills/
    └── ask-expert/
        └── SKILL.md        # 🎯 请求专家支援的 skill
```

## 📄 License

MIT
