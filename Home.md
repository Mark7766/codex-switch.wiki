# Codex Switch

**让 AI 编程触手可及。**

Codex Switch 帮你突破网络限制，在国内流畅使用 Codex 和 Claude，接入 DeepSeek、Agnes AI、智谱 GLM 等模型——免费、快速、本地安全。

📥 **下载安装**：[GitHub Releases](https://github.com/Mark7766/codex-switch/releases) ｜ [官网下载页](https://codex-switch.cloud/download)

---

## 这是做什么的？

Codex Switch 是一款 **macOS / Windows 桌面应用**，让完全不懂命令行的你，也能「双击安装、点几下按钮」就把 Codex、Claude 接到国内可用的 AI 模型上。

- **不用翻墙**：本地代理 + 直连方案，突破网络限制
- **不用命令行**：图形界面完成所有配置
- **免费模型**：支持 Agnes AI，零成本使用（256K 上下文）

## 支持的工具

| 工具 | 说明 |
|------|------|
| **Codex Desktop** | 像聊天软件一样的对话窗口，推荐新手 |
| **Codex CLI** | 终端里对话，适合写代码 / 已熟悉终端的人 |
| **Claude Desktop** | 桌面对话应用 |
| **Claude Code CLI** | 终端里的 `claude` 命令 |

每款工具都能**独立选择** AI 供应商，互不干扰。

## 支持的供应商

| 供应商 | 特点 |
|--------|------|
| **DeepSeek** | v2.0.0 起 Codex **直连官方接口**（不再走本地代理），快速稳定 |
| **Agnes AI** | 免费，256K 上下文、支持工具调用 |
| **智谱 GLM** | 中文能力强，API 兼容性好，国内用户推荐 |
| **自定义** | 任意兼容 OpenAI / Anthropic 协议的 API，Base URL 自己填 |

## 功能亮点

- **零命令行**：图形界面完成所有配置，不懂终端也能用
- **一键切换供应商**：DeepSeek / Agnes / GLM / 自定义秒切，不重启
- **协议自动翻译**：Codex 的 OpenAI Responses API、Claude 的 Anthropic Messages API 自动翻译成上游能理解的格式
- **Key 安全存储**：API Key 存在操作系统钥匙串，不落盘明文
- **本地代理**：仅监听 `127.0.0.1:11435`，外网无法访问
- **对话持续**：长对话不丢上下文，切供应商不影响进行中的对话
- **日志脱敏**：请求日志自动隐藏 Key 和敏感信息，方便排查问题

## 快速上手

1. 去 [GitHub Releases](https://github.com/Mark7766/codex-switch/releases) 下载安装包，双击安装
2. 首次启动填写 DeepSeek API Key（[免费申请](https://platform.deepseek.com/api_keys)）或 Agnes Key（[免费申请](https://platform.agnes-ai.com/)）
3. 点「完成并启动」→ 打开 Codex / Claude 直接对话

👉 详细步骤见 [[快速开始]]

## 更多内容

- [[快速开始]] — 安装、填 Key、四款工具接入、供应商选择
- [[常见问题]] — 模型映射、Token 费用、插件安装、自动更新、安全……
- [[故障排查]] — 发消息没反应、401 / 429、端口占用、闪退……

## 问题反馈

应用内右上角搜索按钮输入问题，AI 秒回答案。也可以提 [GitHub Issue](https://github.com/Mark7766/codex-switch/issues)。

## License

MIT
