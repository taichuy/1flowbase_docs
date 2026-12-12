# 1flowbase Documentation

1flowbase is an open-source AI application platform built with Rust and PostgreSQL. You can start with a session archive or a model gateway. Each works independently.

## Start with one task

1. **Find a decision from last week.** [Locate Claude Code and Codex transcripts](https://1flowbase.taichuy.com/docs/agent-logs-local/) before installing the collectors. Use a synthetic ticket like `EXP-042` to verify that you can find turns from both clients.
2. **Connect multiple clients.** [Choose native or Docker deployment](https://1flowbase.taichuy.com/docs/docker-aliyun-deploy/), publish a model using the [gateway form](https://1flowbase.taichuy.com/templates/ai-gateway-form-router/), check the ID at `/v1/models` and send a test request.
3. **Record a team decision.** [Turn two conversations into a project record](https://1flowbase.taichuy.com/blog/from-agent-conversations-to-project-tracker/) with an owner, status and evidence. Authorize an [MCP client](https://1flowbase.taichuy.com/docs/quickstart-mcp/) to query the records it needs.

## Where does the data live?

The native distribution includes PostgreSQL 18. Store sessions and business records on your machine or server, define tables and build pages with React blocks. You can publish a workflow as a model endpoint and export workspace templates for reuse.

When using a remote provider, model requests still travel to that service. [Test the gateway masking rules](https://1flowbase.taichuy.com/docs/privacy-masking/) and review collector scope, access permissions and retention separately.

## Recommended Starting Paths

| Goal | Start Here |
| --- | --- |
| Connect Claude Code, Codex, or OpenCode to 1flowbase over MCP | [Local Agent MCP Quickstart](https://1flowbase.taichuy.com/docs/quickstart-mcp/) |
| Deploy with Docker (including mirror acceleration) | [Docker Deployment Guide](https://1flowbase.taichuy.com/docs/docker-aliyun-deploy/) |
| Route one model endpoint dynamically across specialized sub-models | [Smart LLM Routing for AI Agents](https://1flowbase.taichuy.com/docs/smart-routing/) |
| Run parallel multi-model verification behind a single virtual model | [Fusion-Style Multi-Model Workflow](https://1flowbase.taichuy.com/docs/fusion-workflow/) |
| Add vision understanding to text-first coding models | [Make GLM-5.2 See Images in Claude Code](https://1flowbase.taichuy.com/docs/glm-vision/) |
| Redact sensitive PII & secrets in streaming LLM calls | [Streaming Privacy Masking Architecture](https://1flowbase.taichuy.com/docs/privacy-masking/) |
| Exchange 3-tier traces with Langfuse or OpenLIT | [Agent Logs: OTLP & Langfuse](https://1flowbase.taichuy.com/docs/agent-logs-langfuse/) · [Token BOM](https://1flowbase.taichuy.com/docs/token-bom/) |
| Understand crate boundaries, events, and ordered-tree schemas | [Architecture Overview](https://1flowbase.taichuy.com/docs/architecture/) · [Event Lifecycle](https://1flowbase.taichuy.com/docs/event-lifecycle/) |
