# 安装指南 / Installation Guide

Looming 是一份纯文本协议，喂给任何 LLM 就能用。下面是每个平台的具体步骤。

Looming is a plain-text protocol. Feed it to any LLM as instructions. 
Platform-specific steps below.

---

## 快速验证 / Quick verify

不管哪个平台，装完后用这句话测试：

> 我有几篇论文想梳理，帮我找出它们之间的矛盾和我自己的论点。

**正确反应：** 它会先问你"你追问的**问题**是什么？"（Stage ⓪），而不是直接开始总结。

**错误反应：** 它直接甩出一段综述 → 协议没生效，检查是否正确加载。

---

## Claude Code

最推荐的方式——协议作为 skill 自动加载，不用每次手动粘贴。

**步骤：**

```bash
# 1. 克隆仓库（或直接下载）
git clone https://github.com/PIPI0037/looming.git

# 2. 把精简的运行时协议 + 模板拷到 Claude Code 的 skills 目录
mkdir -p ~/.claude/skills/looming
cp looming/skills/looming/PROTOCOL.md ~/.claude/skills/looming/SKILL.md
cp looming/skills/looming/template.html ~/.claude/skills/looming/template.html

# 3. 验证
ls ~/.claude/skills/looming/SKILL.md ~/.claude/skills/looming/template.html
```

最后一行应该打印出文件路径。如果报 `No such file`，说明多套了一层目录。

**验证：** 新开一个 Claude Code 会话，喂论文 + 说上面的测试句。

**常见坑：**
- `SKILL.md` 必须直接在 `~/.claude/skills/looming/` 里，不能是 `~/.claude/skills/looming/skills/looming/SKILL.md`（多了一层）。
- 改了 `SKILL.md` 后要**新开会话**才生效，旧会话读的是旧版。
- 如果 skill 没触发，在请求里加一句"用 looming 来做"。

**仅当前项目生效（可选）：** 把 skill 放在项目根目录的 `.claude/skills/looming/SKILL.md`，只在该项目内生效。

---

## Claude Projects（claude.ai）

适合在网页端长期使用，不需要 Claude Code。

**步骤：**

1. 打开 [claude.ai](https://claude.ai)，进入或新建一个 Project。
2. 点击 Project 设置（齿轮图标）→ **Custom Instructions**。
3. 打开 `PROTOCOL.md` 文件，**全选 → 复制**。
4. 粘贴到 Custom Instructions 文本框，保存。

**验证：** 在该 Project 里新开对话，喂论文 + 测试句。

**常见坑：**
- 粘贴时确认 frontmatter（开头 `---` 到 `---` 那段）也粘进去了，不影响功能但确保描述完整。
- Custom Instructions 有字数上限，当前版本（~208 行）在限制内。如果超限，删掉末尾 "What this protocol cannot fix" 那节（它是给你看的，不影响协议运行）。

---

## ChatGPT / Custom GPT（OpenAI）

**方式 A — Custom GPT（推荐，一次配置长期用）：**

1. 打开 [ChatGPT](https://chat.openai.com) → 左侧 **Explore GPTs** → **Create**。
2. 在 **Configure** 标签页，**Instructions** 框里粘贴 `PROTOCOL.md` 全文。
3. **Name** 填 `Looming`，**Description** 填 `Literature analysis protocol — verified anchors, exhaustive extraction, forced pairwise matrix.`
4. 保存。之后每次用这个 GPT 聊天，协议自动生效。

**方式 B — 单次对话：**

新开对话，第一条消息粘贴 `PROTOCOL.md` 全文，加一句：

> 以上是你的工作协议。接下来我会给你论文，请严格按照协议执行。

然后第二条消息喂论文 + 测试句。

**验证：** 同上——它应该先问研究问题。

**常见坑：**
- GPT-4o 的上下文窗口足够放协议 + 多篇论文。GPT-4o-mini 上下文较短，论文多时可能挤掉协议尾部指令，优先用 GPT-4o。
- Custom GPT 里 **Conversation starters** 可以预设为"我有几篇论文想梳理"——降低用户上手门槛。
- ChatGPT 不能创建文件，所以 ④ 的 HTML 张力地图会以代码块输出——用户复制存为 `.html` 打开即可。

---

## Gemini（Google）

**步骤：**

1. 打开 [Gemini](https://gemini.google.com) 或 AI Studio。
2. 如果用 **AI Studio**：新建 Prompt → 左侧 **System Instruction** 框粘贴 `PROTOCOL.md` 全文。
3. 如果用 **Gemini 网页版**：在 Gems 功能里新建一个 Gem，把 `SKILL.md` 粘贴为 Instructions。

**验证：** 喂论文 + 测试句。

**常见坑：**
- Gemini 对 markdown 表格的渲染偶尔不稳，如果 ③ 的表格输出乱了，追加一句"请用标准 markdown 表格重新输出"。
- Gemini 网页版不能创建文件——④ 的 HTML 以代码块输出。AI Studio 可能支持代码执行，视版本而定。

---

## DeepSeek

**步骤：**

1. 打开 [DeepSeek Chat](https://chat.deepseek.com)。
2. 新对话，第一条消息粘贴 `PROTOCOL.md` 全文 + "以上是你的工作协议，请严格执行。"
3. 第二条消息喂论文。

**API 方式（推荐）：**

```python
from openai import OpenAI

client = OpenAI(
    api_key="your-deepseek-key",
    base_url="https://api.deepseek.com"
)

# 读取协议
with open("PROTOCOL.md", "r") as f:
    protocol = f.read()

response = client.chat.completions.create(
    model="deepseek-chat",
    messages=[
        {"role": "system", "content": protocol},
        {"role": "user", "content": "我有以下几篇论文，帮我找出矛盾和我自己的论点：\n\n[粘贴论文内容]"}
    ]
)
```

**常见坑：**
- DeepSeek Chat 网页版没有持久的 system prompt 设置，每次新对话都要重新粘贴。用 API 或用支持自定义系统提示的第三方客户端（如 ChatBox、LobeChat）更方便。
- DeepSeek-V3 / R1 对中文学术论文的理解通常很好，适合中文质性研究场景。

---

## Cursor / Windsurf

适合在 IDE 里做研究笔记或分析。

**步骤：**

```bash
# 在项目根目录创建规则文件
cp PROTOCOL.md .cursorrules
```

或者在 Cursor 设置 → **Rules for AI** 里粘贴 `PROTOCOL.md` 全文。

Windsurf 类似：放在 `.windsurfrules` 或项目级配置中。

**常见坑：**
- `.cursorrules` 对所有对话生效，如果你同时做编程任务，协议可能干扰代码生成。建议用项目级规则，把研究项目和代码项目分开。

---

## 任意 LLM API（通用）

任何兼容 OpenAI 格式的 API 都能用：

```python
import openai

with open("PROTOCOL.md", "r") as f:
    protocol = f.read()

response = openai.ChatCompletion.create(
    model="your-model-name",
    messages=[
        {"role": "system", "content": protocol},
        {"role": "user", "content": "我有以下论文...\n\n[内容]"}
    ]
)
```

兼容的平台包括但不限于：OpenRouter、Together AI、Groq、Fireworks、
Ollama（本地模型）、vLLM、LM Studio 等。只要支持 `system` 消息就能用。

**上下文窗口提醒：** 协议本身约 3000 tokens。如果模型上下文窗口较小（如 8K），
论文数量要相应控制。推荐使用 32K+ 上下文的模型以获得最佳效果。

---

## 还是不确定？

打开一个 [issue](https://github.com/PIPI0037/looming/issues)，告诉我们你
用的平台和遇到的问题。
