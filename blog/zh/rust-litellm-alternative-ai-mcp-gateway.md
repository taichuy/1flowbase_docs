---
title: "用同一个任务对比 LiteLLM 和 Rust 网关 1flowbase"
description: "用相同模型和提示词对照两个自托管网关，核对协议、路由、脱敏、日志保存和审核记录，再决定是否迁移。"
publishedAt: 2026-12-06
updatedAt: 2026-12-13
lang: zh
slug: rust-litellm-alternative-ai-mcp-gateway
topic: gateway
tags:
  - Rust AI 网关
  - LiteLLM
  - MCP
  - 自托管
---

如果团队已经在用 LiteLLM，可以从一次模型调用结束后的工作开始评估。审核人能否找回具体会话、核实模型选择，再把结论放进一条可追溯的项目记录？先用同一个任务走完这条路径。

[LiteLLM](https://github.com/BerriAI/litellm) 提供 Python SDK 和代理，支持供应商适配、虚拟密钥、用量统计、护栏以及 [MCP 网关](https://docs.litellm.ai/docs/mcp)。1flowbase 使用 Rust 服务和 PostgreSQL，包含低代码业务应用能力。下面是一套可以在自己环境中执行的对照方法。

## 准备相同的测试条件

使用隔离的测试环境、相同的上游模型和客户端版本。记录网关版本、插件、日志开关和保留策略。核实模型支持要测的协议，并固定提示词和请求参数。

> EXP-042。一个 CSV 导出任务有 50,001 行，同步上限为 50,000 行。请只回答“直接下载”或“后台排队”。

预期回答是“后台排队”。还要核对实际收到请求的上游、模型和客户端最终收到的内容。

## 配置 1flowbase 一侧

[选择原生包或 Docker](https://1flowbase.taichuy.com/zh/docs/docker-aliyun-deploy/)。原生包包含管理后台和 PostgreSQL 18。在 Windows 上解压到可写目录，先设置账号再运行 `1flowbase.exe`。保留完整程序目录、数据和 `.env`。

添加供应商并[发布模型](https://1flowbase.taichuy.com/zh/templates/ai-gateway-form-router/)。在终端里安全设置网关应用密钥 `FLOWBASE_API_KEY`。以下使用 Bash、原生包默认端口和 Claude Code。

```bash
export ANTHROPIC_BASE_URL="http://127.0.0.1:7800"
export ANTHROPIC_AUTH_TOKEN="$FLOWBASE_API_KEY"
claude --model "<published-model-id>"
```

Claude Code 会自动加上 `/v1/messages`。Codex 和 OpenClaw 请看[各客户端协议示例](https://1flowbase.taichuy.com/zh/blog/claude-code-openclaw-codex-ai-gateway-logs-mcp/)。两个部署分别使用各自的凭据、模型别名和路径。

## 每轮留下相同的证据

| 实验 | 需要核对的结果 |
| --- | --- |
| 分别发送普通和流式请求 | 状态、首次响应时间、总时长和最终文本 |
| 调用一个无副作用的工具 | 参数、返回结果以及下一轮回答能否使用结果 |
| 在测试环境验证回退策略 | 实际路由、重试次数、上游调用数和额外成本 |
| 设置一条模拟脱敏规则 | 受控上游的请求、客户端回复和本次运行保存的内容 |
| 换一位成员打开同一条记录 | 能看到哪些记录、字段以及缺少权限时的行为 |
| 更新项目决策 | 记录的来源链接、审核人与修改历史 |

保留每次运行的原始观察。性能对比还要统一硬件、并发、任务和样本数。单凭编程语言无法判断整套系统的吞吐、内存占用和安全性。

## 把外发和存储分开看

LiteLLM 提供可配置的护栏，例如[使用 Presidio 进行 PII 脱敏](https://docs.litellm.ai/docs/proxy/guardrails/pii_masking_v2)。评估时确认当前版本、依赖与授权。在 1flowbase 中，将[脱敏策略](https://1flowbase.taichuy.com/zh/docs/privacy-masking/)绑定到工作流或供应商实例。开启回复还原时，本地运行记录仍可能包含原始输入。

若团队的 LiteLLM 路由已经稳定，可以先在一台获准的电脑上测试[独立会话采集](https://1flowbase.taichuy.com/zh/docs/agent-logs-local/)，保留现有模型配置，评估[基于 PostgreSQL 的 Wiki](https://1flowbase.taichuy.com/zh/templates/cross-agent-memory-wiki/)能否减少交接成本。

## 如何做选择

已有网关能满足协议、策略和运维要求时，可以继续沿用。如果团队需要把可查的会话、可编辑的业务记录和工作流 API 放进同一个工作区，就进一步验证 1flowbase。按[团队上线清单](https://1flowbase.taichuy.com/zh/docs/gateway-evaluation/)核实权限、成本、备份和回退步骤后，再决定切换范围。

如果迁移还涉及应用编排，可以[对照 Dify 的工作流发布方式](https://1flowbase.taichuy.com/zh/alternatives/dify/)，确认客户端该调用哪一个入口。
