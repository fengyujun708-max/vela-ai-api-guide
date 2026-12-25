# Vela AI 全协议中转站保姆级接入指南（SillyTavern 酒馆 / Cursor / Cline / Claude Code / Codex）

一站式低门槛 AI API 中转服务：原生兼容 **OpenAI Chat (`/v1/chat/completions`)**、**Claude (`/v1/messages`)** 与 **OpenAI Responses (`/v1/responses`)** 三大协议，同一个 `sk-` 密钥同时支持角色扮演与代码 Agent。

- 官网注册（周送约 120 次免费体验）：https://ai.velachat.top/
- SillyTavern 酒馆 30 秒直连教程：https://ai.velachat.top/sillytavern
- Cursor / Cline / Claude Code / Codex 开发者专线教程：https://ai.velachat.top/cursor
- 套餐与模型广场：https://ai.velachat.top/pricing

## 核心特性

- **双模式智能护盾**：角色扮演场景自动美味调优（检测到自定义预设自动避让）；检测到 `tools` / `tool_choice` 或代码 Agent 请求时自动切换零注入纯净透传模式，不破坏 Function Calling。
- **全鉴权头归一化**：同时兼容 `Authorization: Bearer`、`x-api-key`、`api-key`，彻底告别“能拉模型但密钥失效”。
- **长剧情按次封顶**：无传统 Token 暴扣背刺，故障自动切线。
- **极低门槛一次性付费（无自动续费）**：免费体验 ¥0（周约 120 次）｜天卡 ¥2.9｜月卡 ¥19.9（首单赠 7 天共 37 天，折合 ¥0.54/天）｜年卡 ¥128（赠 30 天）。

## 快速配置参数

| 客户端 | 接口地址（Base URL） | 推荐模型（Model ID） |
| --- | --- | --- |
| SillyTavern 酒馆 | `https://ai.velachat.top/v1` | `auto` 或 `deepseek-v4.1-flash-1214` |
| Cursor / Cline / Roo Code | `https://ai.velachat.top/v1` | `auto` 或 `gpt-oss-120b` |
| Claude Code | `https://ai.velachat.top` | 默认或指定模型 |
| Codex CLI | `https://ai.velachat.top/v1` | `auto` 或指定模型 |

## 交流与支持

- QQ 交流群：`495480005`（新手配置求助 & 体验赠点）
- 客服邮箱：`support@velachat.top`
