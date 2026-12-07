# 1flowbase 是什么

1flowbase 是基于 **Rust** 与 **PostgreSQL** 构建的开源自托管 AI 网关与业务应用底座（Apache-2.0 协议）。

你可以将它作为一个轻量级单二进制程序直接在 Windows、macOS、Linux 上运行，或通过一行 Docker 命令完成私有化部署。在同一套运行时内，1flowbase 打通了**多协议模型路由、流式隐私脱敏、多端编程 Agent 会话归档与低代码业务应用构建**。

## 为什么需要 1flowbase

随着团队同时高频使用 Claude Code、Codex、OpenClaw、Antigravity 等本地 Agent 与云端大模型，工程落地通常会遇到四个典型痛点：

### 1. 多模型转发与敏感信息保护难以兼顾
普通代理网关只负责无状态转发，既无法留存完整调用轨迹，也难以阻断企业手机号、客户名称、密钥等敏感信息外泄。1flowbase 内置**免工作流表单路由**与**多模型智能编排**，并在网关进程内集成 **Rust 流式可逆隐私脱敏**——请求出网前自动替换为占位符，SSE 流式响应返回时实时还原，审计日志零明文落盘。

### 2. 各端编程 Agent 对话散落且易丢失
Claude Code 默认定期清理本地记录，不同工具的对话历史分散在各自目录中。1flowbase 提供 6 款官方无侵入采集包，将多端历史会话与网关流量统一写入 **PostgreSQL 结构化数据表**，支持 SQL / MCP 精准查询，并可一键同步至 Langfuse 进行评测。

### 3. 交付真实业务系统需要从零拼凑前后端
许多 AI 平台止步于单一“聊天窗口”。当业务需要真实的审批台账、树状知识库或自定义看板时，1flowbase 允许直接在线创建 PostgreSQL 物理表（自动生成标准 OpenAPI 增删改查接口），并通过**原生 React 19 + Ant Design TSX 区块**在线修改界面，无需重启后端服务，整套系统支持导出为 `.zip` 模板跨环境一键恢复。

### 4. GUI = MCP = 统一系统接口
1flowbase 的所有控制台能力均收敛在同一套受接口级 RBAC 管控的 REST API 上。人类在浏览器操作 GUI，编程 Agent 通过 **4 个渐进式 MCP 基础工具**（`mcp_list` / `mcp_get` / `mcp_call` / `mcp_result`）按需调用全站 287+ 接口，减少 98.6% 初始工具上下文开销。

## 推荐上手路径

| 你的目标 | 推荐阅读文档 |
| --- | --- |
| 本地启动并让 Claude Code / Codex 通过 MCP 接管系统 | [本地 Agent 接入 MCP 快速开始](/zh/docs/quickstart-mcp/) |
| 在国内服务器通过阿里云镜像一键部署 Docker 环境 | [Docker 与阿里云镜像私有化部署](/zh/docs/docker-aliyun-deploy/) |
| 将单个模型端点按任务智能分发给不同子模型 | [智能 LLM 路由配置指南](/zh/docs/smart-routing/) |
| 让纯文本编程模型在 Claude Code 中识别截图与设计稿 | [让 GLM-5.2 在 Claude Code 里看图](/zh/docs/glm-vision/) |
| 保护发往外部大模型的企业敏感信息与工具参数 | [流式可逆隐私脱敏架构与配置](/zh/docs/privacy-masking/) |
| 归档本地 Codex / Claude Code 会话并与 Langfuse 互通 | [采集本地 Agent 日志](/zh/docs/agent-logs-local/) · [OTLP 与 Langfuse 互通](/zh/docs/agent-logs-langfuse/) |
| 开发自定义模型供应商或业务扩展插件 | [插件扩展开发总览](/zh/docs/plugin-extensions/) · [系统分层架构](/zh/docs/architecture/) |

## 私有化部署与自主掌控

无论是下载预编译跨平台二进制文件直接运行，还是通过官方脚本拉起包含 PostgreSQL 18 的 Docker 容器，所有模型凭据、隐私脱敏规则、会话记录与业务物理表均 100% 运行并保存在你自己的基础设施中。
