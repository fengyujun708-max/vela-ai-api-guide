# Vela AI 全协议中转站保姆级接入指南（SillyTavern 酒馆 / Cursor / Cline / Claude Code / Codex）

[![AIAPIPK Status](https://www.aiapipk.com/api/badge/ai.velachat.top.svg)](https://www.aiapipk.com/site/ai.velachat.top/)

> **实测性能摘要**：TTFT `1.44s` ｜ 输出速度 `141.6 token/s` ｜ Token 账单比 `1x`

一站式低门槛 AI API 中转服务：原生兼容 **OpenAI Chat (`/v1/chat/completions`)**、**Claude (`/v1/messages`)** 与 **OpenAI Responses (`/v1/responses`)** 三大协议，同一个 `sk-` 密钥同时支持角色扮演与代码 Agent。

- 官网注册（周送约 120 次免费体验）：https://ai.velachat.top/
- SillyTavern 酒馆教程（30 秒直连）：https://ai.velachat.top/sillytavern
- Cursor / Cline / Claude Code 教程（含 Codex 开发者专线）：https://ai.velachat.top/cursor
- 套餐与模型广场：https://ai.velachat.top/pricing

## 核心黑科技与 RP/创作专项调优

> 专为 SillyTavern 酒馆玩家、长篇剧情创作者与高频对话用户打磨的四大核心卖点：

- **全站模型破甲调优（RP 不断戏）**：针对 SillyTavern 酒馆与长篇角色扮演深度优化，全站主力模型（DeepSeek、Qwen、GLM、Doubao、Step 等）破甲能力自测通过，DeepSeek 系列完美破甲、大幅降低无故拒答与“作为 AI 语言模型”出戏感。
- **抗截流 / 抗截断（Anti-Truncation）**：长上下文稳定流式输出，支持长剧情、长回复连续生成不断尾，配合按次封顶机制避免长对话爆扣。
- **真人感文风优化（去 AI 味）**：自然口语与细腻叙事节奏，减少机械排比与模板化总结，对话更有“活人感”。
- **SillyTavern `auto` 美味防出戏通道**：填 Base URL `https://ai.velachat.top/v1`、模型填 `auto` 即可一键直连。

## 全站主力模型破甲 / 抗截断 / 真人感自测一览表

| 模型 ID | 所属分组 | RP 破甲表现 | 抗截断 | 适用场景 |
| --- | --- | --- | --- | --- |
| `deepseek/deepseek-v4.1-flash-1214` | 免费分组 | 完美破甲，自测通过，低拒答不轻易出戏 | 稳定流式输出，长回复不易截断 | 零门槛日常 RP、酒馆新手体验、签到白嫖畅聊 |
| `deepseek-v4.1-flash-1214` | Plus 付费分组 | 完美破甲，深度防出戏，角色一致性强 | 强抗截断，长上下文连续生成不断尾 | 主力长篇角色扮演、细腻剧情推进、高频酒馆对话 |
| `qwen3.8-flash` | Plus 付费分组 | 破甲自测通过，语义理解准、少模板化 | 稳定流式输出，支持长文本续写 | 中文细腻描写、世界观设定展开、创意写作与日常问答 |
| `glm-5.3-flash` | Plus 付费分组 | 破甲自测通过，逻辑衔接自然 | 长回复稳定，不易中途断尾 | 复杂人设剧情、多轮推理对话、综合创作辅助 |
| `doubao-seed-2-0-mini-260428` | Plus 付费分组 | 破甲自测通过，口语自然有“活人感” | 轻量高速流式输出，响应稳 | 轻快日常闲聊、高频短回复 RP、低延迟互动 |
| `step-3.5-flash` | Plus 付费分组 | 破甲自测通过，叙事节奏流畅 | 抗截断表现稳定，长段生成顺滑 | 沉浸式故事续写、角色群像演绎、文风润色 |
| `gemini-3.5-flash` | Plus 付费分组 | 实测上线，1M 大上下文 | 稳定流式输出，长剧情不断尾 | Gemini 1M 大上下文，同人长剧情细节拉满，0.25 倍率 |
| `gemini-3.5-flash-lite` | Plus 付费分组 | 实测上线，响应极快 | 轻量高速流式输出 | 实测 838ms 极速响应，0.1 倍率高性价比 |
| `claude-haiku-4-5` | Plus 付费分组 | 实测上线，文笔细腻 | 稳定流式输出 | 轻快细腻文笔，0.5 倍率 |

## 核心特性

- **双模式智能护盾**：角色扮演场景自动美味调优（检测到自定义预设自动避让）；检测到 `tools` / `tool_choice` 或代码 Agent 请求时自动切换零注入纯净透传模式，不破坏 Function Calling。
- **全鉴权头归一化**：同时兼容 `Authorization: Bearer`、`x-api-key`、`api-key`，彻底告别“能拉模型但密钥失效”。
- **长剧情按次封顶**：无传统 Token 暴扣背刺，故障自动切线。
- **极低门槛一次性付费（无自动续费）**：免费体验 ¥0（周约 120 次）｜天卡 ¥2.9｜月卡 ¥19.9（首单赠 7 天共 37 天，折合 ¥0.54/天）｜年卡 ¥128（赠 30 天）。

## 模型列表与分组说明（已解耦）

目前 **免费分组** 与 **Plus 付费分组** 已正式解耦，按需选用更清晰：

- **免费分组**（新用户自动发放 5h + 每周免费额度，支持每日签到领免费点数）：提供 `deepseek/deepseek-v4.1-flash-1214` 等多款免费模型。
- **Plus 付费分组**：提供 `deepseek-v4.1-flash-1214`、`qwen3.8-flash`、`glm-5.3-flash`、`doubao-seed-2-0-mini-260428`、`step-3.5-flash` 等主力模型，支持 **1x 透明计费**。 新增实测上线：`gemini-3.5-flash`（Gemini 1M 大上下文，0.25 倍率）、`gemini-3.5-flash-lite`（实测 838ms 极速响应，0.1 倍率高性价比）、`claude-haiku-4-5`（轻快细腻文笔，0.5 倍率）。

## 快速配置参数

| 客户端 | 接口地址（Base URL） | 推荐模型（Model ID） |
| --- | --- | --- |
| SillyTavern 酒馆 | `https://ai.velachat.top/v1` | `auto` 或 `deepseek-v4.1-flash-1214` |
| Cursor / Cline / Roo Code | `https://ai.velachat.top/v1` | `auto` 或 `gpt-oss-120b` |
| Claude Code | `https://ai.velachat.top` | 默认或指定模型 |
| Codex CLI | `https://ai.velachat.top/v1` | `auto` 或指定模型 |

## 邀请返利

- 登录控制台后可**一键复制专属邀请链接**分享给好友，好友注册并使用即可获得返利奖励（具体比例与规则以控制台页面显示为准）。
## 兼容客户端与全场景接入矩阵

以下实测兼容的主流客户端与工具均只需填写 Base URL `https://ai.velachat.top/v1` + API Key 即可快速接入：

| 使用场景 | 兼容客户端 / 工具 | 协议与接入说明 |
| --- | --- | --- |
| **酒馆 / 角色扮演与对话端** | SillyTavern（酒馆）、RikkaHub、Cherry Studio、ChatBox、LobeChat、NextChat、Open WebUI、Kelivo | 填 Base URL `https://ai.velachat.top/v1` + API Key |
| **AI 编程与 Agent 工具** | Cursor、Cline、Roo Code、Claude Code（`/v1/messages`）、Codex CLI（`/v1/responses`）、Aider、Continue、Windsurf | 填 Base URL `https://ai.velachat.top/v1` + API Key（Claude Code 使用 `/v1/messages`，Codex CLI 使用 `/v1/responses`） |
| **翻译与自动化工作流** | 沉浸式翻译（Immersive Translate）、Bob、Pot、Dify、FastGPT、n8n、LangChain、OpenAI Python/Node SDK | 填 Base URL `https://ai.velachat.top/v1` + API Key |


## 交流与支持

- QQ 交流群：`495480005`（新手配置求助 & 体验赠点）
- 官方联系邮箱：`support@velachat.top`
---

> **关键词检索 / Search Keywords**：免费 AI API · 公益中转站 · OpenAI API 兼容 · Claude API 中转 · DeepSeek API · DeepSeek 破甲 · SillyTavern 酒馆 API · 抗截断 Anti-Truncation · 真人感 RP 调优 · Cursor / Cline / Claude Code 低价中转 · Qwen / GLM / Doubao API · Free LLM API Gateway · OpenAI-Compatible API Proxy
