# 教程：安装 Codex 和 Claude Code，并接入极衡科技

很多朋友卡在第一步：工具装不上，或者装上了不知道怎么填接口。这篇一次讲清。

## 第一步：安装工具

两个工具都需要先装 Node.js（建议 18 以上版本），装好后在终端执行：

```bash
# 安装 Codex
npm install -g @openai/codex

# 安装 Claude Code
npm install -g @anthropic-ai/claude-code
```

装完分别运行 `codex --version` 和 `claude --version`，能打印版本号就是装好了。

> 安装命令以两个工具的官方文档为准，如果官方改了安装方式，按官方的来。

## 第二步：拿到密钥

1. 打开极衡科技控制台：https://api.jishuakeji.top ，注册并充值（¥1 = $1 站内额度）。
2. 到「API 密钥」页，按你想用的模型分组创建密钥。
3. 复制完整的 `sk-` 密钥，先保存好，不要发给别人。

## 第三步：一键接入

终端执行一条命令，把 `sk-xxxx` 换成你的密钥：

```bash
curl -sSL https://ai.jishuakeji.top/setup.sh | bash -s -- sk-xxxx
```

- 脚本会验证密钥、备份你已有的配置，然后把 Claude Code 和 Codex 一起配置好。
- Windows 用户请在 Git Bash 里运行（先装 Git for Windows），不要在 PowerShell 或 CMD 里直接跑。
- 跑完之后，输入 `claude` 就能用 Claude Code，输入 `codex` 就能用 Codex。

## 不想用脚本？手动配置

### Claude Code

编辑 `~/.claude/settings.json`，加入 `env` 段：

```json
{
  "env": {
    "ANTHROPIC_BASE_URL": "https://ai.jishuakeji.top",
    "ANTHROPIC_AUTH_TOKEN": "sk-xxxx"
  }
}
```

地址不要加 `/v1`。

### Codex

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

编辑 `~/.codex/auth.json`：

```json
{
  "OPENAI_API_KEY": "sk-xxxx"
}
```

地址要带 `/v1`，模型名按你密钥分组的可用模型填。

## 常见坑

- **Claude Code 和 Codex 地址搞混**：一个不加 `/v1`，一个要加，记反了必报错。
- **密钥分组不对**：一把密钥只能调所属分组的模型，报模型不存在先查分组。
- **Windows 在 PowerShell 里跑脚本**：换 Git Bash。
- **密钥泄露**：密钥等于你的余额，不要截图发群里。

---

极衡科技 ApexLink，一个密钥，接入主流模型：https://api.jishuakeji.top
