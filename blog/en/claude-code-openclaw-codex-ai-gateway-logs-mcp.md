---
title: "Connect Claude Code, Codex and OpenClaw to One AI Gateway"
description: "Configure Messages, Responses and Chat Completions for a self-hosted gateway. Verify the first request, inspect its cost and look up a conversation via MCP."
publishedAt: 2026-12-06
updatedAt: 2026-12-13
lang: en
slug: claude-code-openclaw-codex-ai-gateway-logs-mcp
topic: observability
tags:
  - Claude Code
  - OpenClaw
  - Codex
  - MCP
  - Token cost
---

Claude Code needs the gateway root. Codex needs a base URL ending in `/v1`. OpenClaw needs a provider entry matching the API exposed by your route. This walkthrough uses a native 1flowbase installation and the same published model ID in all three clients.

If your goal is to search **past** Claude Code and Codex sessions, start with the [local history and import guide](https://1flowbase.taichuy.com/docs/agent-logs-local/). You can leave model settings alone for that task.

## Get one model ID and an application key

[Start a native package or Docker](https://1flowbase.taichuy.com/docs/docker-aliyun-deploy/). The default port is `7800` for the native package and `3100` for Docker. These examples assume the client and gateway run on the same machine. For a remote client use your own HTTPS origin.

Add a provider and publish a compatible model through the [gateway form](https://1flowbase.taichuy.com/templates/ai-gateway-form-router/). Use a gateway **application** key for client requests. The provider secret stays on the server. The collector upload key and the user key for MCP have different scopes.

Set `FLOWBASE_API_KEY` privately in the environment of the client. The example uses hidden input in Bash.

```bash
read -rs -p 'Gateway application key: ' FLOWBASE_API_KEY
export FLOWBASE_API_KEY
echo
curl -sS http://127.0.0.1:7800/v1/models \
  -H "Authorization: Bearer $FLOWBASE_API_KEY"
```

Find the published ID under `data[].id`. Replace `<published-model-id>` below. An empty list is a reason to check app access and model publication before changing client settings.

## Claude Code uses the gateway root

```bash
export ANTHROPIC_BASE_URL="http://127.0.0.1:7800"
export ANTHROPIC_AUTH_TOKEN="$FLOWBASE_API_KEY"
claude --model "<published-model-id>"
```

The client appends `/v1/messages`. If a request reaches `/v1/v1/messages`, remove the extra path segment from `ANTHROPIC_BASE_URL`.

## Codex uses the Responses API

Merge this into `~/.codex/config.toml`. Keep the first two settings at the top level, before any table headers. Avoid defining the same key twice. Launch Codex from the shell where `FLOWBASE_API_KEY` is set.

```toml
model_provider = "flowbase"
model = "<published-model-id>"

[model_providers.flowbase]
name = "1flowbase"
base_url = "http://127.0.0.1:7800/v1"
env_key = "FLOWBASE_API_KEY"
wire_api = "responses"
```

## OpenClaw needs a matching provider

For a route that accepts Chat Completions, add a provider under `models.providers` with `baseUrl` set to `http://127.0.0.1:7800/v1` and `api` set to `openai-completions`. Register the model’s `id` and `name` in that provider’s `models` list. Supply its application key through your version’s supported credential configuration. Select `provider-id/model-id` in the client.

Check [OpenClaw’s custom provider reference](https://docs.openclaw.ai/concepts/model-providers/custom-providers) for the exact configuration. A service running inside a container sees its own loopback address. Use a reachable gateway address in that case.

## Check the conversation and cost

Send the same harmless question in each client, adding a distinct marker such as `EXP-042-A`, `EXP-042-B` or `EXP-042-C`. Wait for a full response and compare the application logs with the time you sent the request.

| Check | What to inspect |
| --- | --- |
| Task | Application, model, status and available usage |
| Conversation | Original prompt and final answer for the chosen turn |
| Trace | Workflow nodes, model calls, tool results and timing where available |

A successful model listing, token count or context compaction request alone does not prove a normal conversation was recorded. If the source omitted token counts, treat them as unknown. [Trace the cost of one run](https://1flowbase.taichuy.com/docs/token-bom/) before comparing providers.

## Read a turn from a second client

[Connect an authorized MCP instance](https://1flowbase.taichuy.com/docs/quickstart-mcp/). The gateway-demo conversation tools must be mounted, and the user must have permission to read the test records. These are tool arguments, using the example template’s directory.

```text
mcp_list({"path":"/ai_chat_logs/conversations","depth":1})
mcp_get({"tool_id":"application_log_records_query"})
mcp_call({"tool_id":"application_log_records_query","arguments":{"body":{"keyword":"EXP-042","limit":5}}})
```

Use `mcp_list` to discover tools and `mcp_get` to check the current contract. Only `mcp_call` executes the query. For a longer response, use the returned result reference and continuation cursor in `mcp_result({"result_ref":"<detail.result_ref>","cursor":"<next_cursor>"})`. Supply the outer `des_id` when required by your instance.

Once the source matches, [save a reviewed decision in a wiki](https://1flowbase.taichuy.com/templates/cross-agent-memory-wiki/). If you need model selection or parallel review, see [smart routing](https://1flowbase.taichuy.com/docs/smart-routing/) and [parallel workflows](https://1flowbase.taichuy.com/docs/fusion-workflow/).

If you need to recall a decision across clients, [compare Claude-Mem and Mem0 with a reviewed wiki](https://1flowbase.taichuy.com/alternatives/claude-mem-mem0/) before choosing what to retain.
