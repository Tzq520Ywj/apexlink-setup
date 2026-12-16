# 极衡科技 ApexLink

**一个密钥，接入主流模型。** 极速接入，衡稳调度。

GPT、Claude、Gemini、Grok 以及生图模型统一接入同一个 API 密钥，同时提供 OpenAI 与 Anthropic 两套协议，Codex、Claude Code 改个地址就能用。

- 控制台：https://api.jishuakeji.top
- 接口地址：https://ai.jishuakeji.top
- 充值比例：¥1 = $1 站内额度

## 快速开始

1. 打开控制台注册账号，充值余额。
2. 到「API 密钥」页，按需要的模型分组创建密钥，复制完整的 `sk-` 密钥。
   - 一把密钥只能调用所属分组的模型，多家族需要多把密钥。
   - 模型名用分组内的标准小写名，可在控制台「模型广场」查询。
3. 按下面的方法把密钥填进你的工具。

## 一键接入（推荐）

在终端执行一条命令，脚本会自动验证密钥、备份已有配置，并把 Claude Code 与 Codex 都配置好：

```bash
curl -sSL https://ai.jishuakeji.top/setup.sh | bash -s -- sk-xxxx
```

把 `sk-xxxx` 换成你自己的完整密钥。

- macOS / Linux：直接在终端运行。
- Windows：先装 Git for Windows，在 **Git Bash** 里运行，不要在 PowerShell 或 CMD 里直接跑；备选方案是 WSL。
- 配置完成后，Claude Code 直接运行 `claude`，Codex 直接运行 `codex`。

## 手动配置 Claude Code

编辑 `~/.claude/settings.json`，在 `env` 段写入（已有文件只加 `env` 段，保留其他字段）：

```json
{
  "env": {
    "ANTHROPIC_BASE_URL": "https://ai.jishuakeji.top",
    "ANTHROPIC_AUTH_TOKEN": "sk-xxxx"
  }
}
```

注意：Claude Code 的地址用根地址，**不要加 `/v1`**。

## 手动配置 Codex

编辑 `~/.codex/config.toml`：

```toml
model = "gpt-6-sol"
model_provider = "apexlink"

[model_providers.apexlink]
name = "ApexLink"
base_url = "https://ai.jishuakeji.top/v1"
wire_api = "responses"
requires_openai_auth = true
```

`model` 按你密钥所属分组的可用模型填写。

编辑 `~/.codex/auth.json`：

```json
{
  "OPENAI_API_KEY": "sk-xxxx"
}
```

注意：Codex 的地址要带 **`/v1`**。

## 通用调用（OpenAI 兼容）

```bash
curl https://ai.jishuakeji.top/v1/chat/completions \
  -H "Authorization: Bearer sk-xxxx" \
  -H "Content-Type: application/json" \
  -d '{"model": "模型名", "messages": [{"role": "user", "content": "你好"}]}'
```

## 常见问题

**密钥填了还是报错？**
先确认密钥所属分组包含你要用的模型，再确认地址有没有写错：Claude Code 不加 `/v1`，Codex 要加 `/v1`。

**Windows 跑一键脚本没反应？**
确认是在 Git Bash 里运行，不是在 PowerShell 或 CMD 里。

**余额和模型列表在哪看？**
登录控制台 https://api.jishuakeji.top 查看。

---

极衡科技 ApexLink · 一个密钥，接入主流模型
