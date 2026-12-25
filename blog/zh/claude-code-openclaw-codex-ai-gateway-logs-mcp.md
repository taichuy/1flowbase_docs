---
title: "用一个 AI 网关接入 Claude Code、Codex 和 OpenClaw"
description: "分别配置 Messages、Responses 和 Chat Completions 的地址及应用密钥，验证首条请求，核对会话、Token 花费和 MCP 查询权限。"
publishedAt: 2026-12-06
updatedAt: 2026-12-13
lang: zh
slug: claude-code-openclaw-codex-ai-gateway-logs-mcp
topic: observability
tags:
  - Claude Code
  - OpenClaw
  - Codex
  - MCP
  - Token 成本
---

Claude Code 要填网关根地址，Codex 要填带 `/v1` 的基础地址。OpenClaw 则要注册与网关协议匹配的供应商。下面用 1flowbase 原生包和同一个已发布的模型 ID，分别配置三个客户端。

如果你只想搜索**已有的** Claude Code 和 Codex 历史记录，先看[本地路径和导入教程](https://1flowbase.taichuy.com/zh/docs/agent-logs-local/)。这件事可以保留当前的模型配置。

## 先拿到模型 ID 和应用密钥

[选择原生包或 Docker 部署](https://1flowbase.taichuy.com/zh/docs/docker-aliyun-deploy/)。原生包默认端口是 `7800`，Docker 是 `3100`。以下假设客户端和网关在同一台机器上，远程访问请更换成自己的 HTTPS 域名。

添加供应商，通过[网关模板表单](https://1flowbase.taichuy.com/zh/templates/ai-gateway-form-router/)发布支持对应协议的模型。给客户端调用的是**网关应用的 API 密钥**。上游供应商密钥保存在服务端。采集器上传日志的密钥和使用 MCP 的用户密钥各有用途。

在启动客户端的环境中设置 `FLOWBASE_API_KEY`。Bash 用户可以通过隐藏输入读取密钥，避免把密钥直接写入命令历史。

```bash
read -rs -p 'Gateway application key: ' FLOWBASE_API_KEY
export FLOWBASE_API_KEY
echo
curl -sS http://127.0.0.1:7800/v1/models \
  -H "Authorization: Bearer $FLOWBASE_API_KEY"
```

在返回的 `data[].id` 中找到模型名称，替换下面的 `<published-model-id>`。如果列表是空的，先检查应用授权和模型发布状态。

## Claude Code 使用网关根地址

```bash
export ANTHROPIC_BASE_URL="http://127.0.0.1:7800"
export ANTHROPIC_AUTH_TOKEN="$FLOWBASE_API_KEY"
claude --model "<published-model-id>"
```

客户端会自己拼接 `/v1/messages`。如果实际请求路径是 `/v1/v1/messages`，去掉 `ANTHROPIC_BASE_URL` 尾部多写的 `/v1`。

## Codex 使用 Responses 接口

把以下配置合并到 `~/.codex/config.toml`。前两项是顶层配置，需要放在所有表头之前。已有同名配置时请直接修改，避免重复定义。从已设置 `FLOWBASE_API_KEY` 的终端启动 Codex。

```toml
model_provider = "flowbase"
model = "<published-model-id>"

[model_providers.flowbase]
name = "1flowbase"
base_url = "http://127.0.0.1:7800/v1"
env_key = "FLOWBASE_API_KEY"
wire_api = "responses"
```

## OpenClaw 添加兼容的供应商

如果路由支持 Chat Completions，在 `models.providers` 下添加自定义供应商，将 `baseUrl` 设为 `http://127.0.0.1:7800/v1`，`api` 设为 `openai-completions`。在该供应商的 `models` 列表中声明模型的 `id` 和 `name`，按当前版本的凭据配置方式传入应用密钥。客户端选择 `供应商ID/模型ID`。

具体写法见 [OpenClaw 自定义供应商文档](https://docs.openclaw.ai/concepts/model-providers/custom-providers)。如果 OpenClaw 在容器中运行，容器内的回环地址指向容器自身，需要换成能访问网关的地址。

## 验证对话和费用

在三个客户端发送同一个不含业务信息的简单问题，分别加上 `EXP-042-A`、`EXP-042-B` 和 `EXP-042-C`。等待回答完成，再对照发送时间查看应用日志。

| 查看位置 | 核对内容 |
| --- | --- |
| 任务 | 应用、模型、状态和可用的用量数据 |
| 会话 | 这一轮的原始输入和最终回答 |
| 轨迹 | 有记录的工作流节点、模型调用、工具结果与耗时 |

只调用模型列表、Token 计数或上下文压缩接口，不能验证普通对话是否入库。来源没有上报的 Token 应视为未知。要比较供应商成本，请先[拆解一次运行的费用](https://1flowbase.taichuy.com/zh/docs/token-bom/)。

## 让第二个客户端按权限查记录

[连接已授权的 MCP 实例](https://1flowbase.taichuy.com/zh/docs/quickstart-mcp/)。以下示例使用 gateway-demo 模板的目录，需要已挂载对话工具，并且当前用户能读取测试应用。括号中为工具参数。

```text
mcp_list({"path":"/ai_chat_logs/conversations","depth":1})
mcp_get({"tool_id":"application_log_records_query"})
mcp_call({"tool_id":"application_log_records_query","arguments":{"body":{"keyword":"EXP-042","limit":5}}})
```

`mcp_list` 用于找工具，`mcp_get` 核对参数，`mcp_call` 执行查询。长结果若返回引用和游标，可以用 `mcp_result({"result_ref":"<detail.result_ref>","cursor":"<next_cursor>"})` 继续读取。若实例要求 `des_id`，在外层参数中补齐。

确认来源后，可以[把决策写进团队 Wiki](https://1flowbase.taichuy.com/zh/templates/cross-agent-memory-wiki/)。需要自动选择模型或并行复核时，再看[智能路由](https://1flowbase.taichuy.com/zh/docs/smart-routing/)和[多模型并行工作流](https://1flowbase.taichuy.com/zh/docs/fusion-workflow/)。

需要跨客户端找回决策时，可以先[比较 Claude-Mem、Mem0 和人工审核的 Wiki](https://1flowbase.taichuy.com/zh/alternatives/claude-mem-mem0/)，再决定保留哪些内容。
