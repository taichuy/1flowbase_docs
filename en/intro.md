# What is 1flowbase

1flowbase is an open-source, self-hosted **AI Gateway and Business Application Runtime** built in **Rust** and backed by **PostgreSQL** (Apache-2.0 License).

Shipped as a precompiled single binary for Windows, macOS, and Linux alongside a one-command Docker deployment, 1flowbase unifies **multi-protocol model routing, in-process streaming PII redaction, cross-agent session archiving, and live React TSX application building** inside one lightweight runtime.

## Why Teams Choose 1flowbase

When developers and engineering teams adopt local coding agents (Claude Code, Codex, OpenClaw, Antigravity, OpenCode) and build internal AI tools, four infrastructure gaps quickly appear:

### 1. Routing Models Safely Without Leaking Secrets
Stateless proxies forward traffic without retaining structured traces or protecting sensitive context. 1flowbase pairs **turnkey form-based routing** and **visual multi-model workflows** with an **in-process Rust streaming privacy masking kernel**—replacing PII, API keys, and custom terms before outbound API calls, restoring placeholders live mid-SSE stream, and persisting zero plaintext in audit logs.

### 2. Scattered & Ephemeral Coding Agent Logs
Claude Code purges local transcripts after 30 days while other agents scatter history across isolated laptops. 1flowbase provides official local collectors that sync session trajectories into **structured PostgreSQL tables**, enabling exact SQL/MCP queries, token cost attribution, and one-click Langfuse export.

### 3. Going Beyond Chat Widgets to Real Internal Apps
Real operations require tables, permissions, and custom workflows—not just a chat box. 1flowbase lets you create physical PostgreSQL tables (standard, ordered-tree, and file-linked) with instant OpenAPI CRUD routes, author **native React 19 + Ant Design TSX screens** live without server restarts, and export finished workspaces as portable `.zip` templates.

### 4. GUI = MCP = Unified System API
Every action in the 1flowbase web console maps to one unified REST API governed by per-endpoint RBAC. Humans use the browser GUI while coding agents operate all 287+ platform endpoints on demand through **4 Progressive MCP meta-tools** (`mcp_list`, `mcp_get`, `mcp_call`, `mcp_result`), cutting upfront schema context overhead by 98.6%.

## Recommended Starting Paths

| Goal | Start Here |
| --- | --- |
| Connect Claude Code, Codex, or OpenCode to 1flowbase over MCP | [Local Agent MCP Quickstart](/docs/quickstart-mcp/) |
| Deploy with Docker (including mirror acceleration) | [Docker Deployment Guide](/docs/docker-aliyun-deploy/) |
| Route one model endpoint dynamically across specialized sub-models | [Smart LLM Routing for AI Agents](/docs/smart-routing/) |
| Run parallel multi-model verification behind a single virtual model | [Fusion-Style Multi-Model Workflow](/docs/fusion-workflow/) |
| Add vision understanding to text-first coding models | [Make GLM-5.2 See Images in Claude Code](/docs/glm-vision/) |
| Redact sensitive PII & secrets in streaming LLM calls | [Streaming Privacy Masking Architecture](/docs/privacy-masking/) |
| Exchange 3-tier traces with Langfuse or OpenLIT | [Agent Logs: OTLP & Langfuse](/docs/agent-logs-langfuse/) · [Token BOM](/docs/token-bom/) |
| Understand crate boundaries, events, and ordered-tree schemas | [Architecture Overview](/docs/architecture/) · [Event Lifecycle](/docs/event-lifecycle/) |
