# 1flowbase 使用指南

1flowbase 是用 Rust 和 PostgreSQL 构建的开源 AI 应用底座。你可以先归档编程助手的会话，也可以直接配置模型网关。这两条路径可以独立使用。

## 先完成一件事

1. **找回上周讨论过的方案。** [查看 Claude Code 和 Codex 的本地路径](https://1flowbase.taichuy.com/zh/docs/agent-logs-local/)，确认文件还在。配置采集器后，用模拟工单号 `EXP-042` 验证两边的会话能否查到。
2. **给多个客户端接入模型。** [选择原生安装包或 Docker](https://1flowbase.taichuy.com/zh/docs/docker-aliyun-deploy/)，通过[网关表单](https://1flowbase.taichuy.com/zh/templates/ai-gateway-form-router/)发布模型，用 `/v1/models` 核对模型 ID，再发送一次测试请求。
3. **保留团队共同决定。** [把两段对话整理成一条项目记录](https://1flowbase.taichuy.com/zh/blog/from-agent-conversations-to-project-tracker/)，写明负责人、状态和依据。授权后，其他客户端可以通过 [MCP](https://1flowbase.taichuy.com/zh/docs/quickstart-mcp/) 查询允许访问的记录。

## 数据存在哪里

原生包自带 PostgreSQL 18。你可以在自己的机器或服务器上保存会话和业务记录，动态建表并组合 React 区块。工作流可以作为模型接口发布，工作区支持模板导出和还原。

连接外部供应商时，模型请求仍会发送到所选服务。先[测试网关隐私规则](https://1flowbase.taichuy.com/zh/docs/privacy-masking/)，并单独核对日志采集、访问权限和保留周期。

## 推荐上手路径

| 你的目标 | 推荐阅读文档 |
| --- | --- |
| 授权 Claude Code 或 Codex 查询系统 | [本地 Agent 接入 MCP 快速开始](https://1flowbase.taichuy.com/zh/docs/quickstart-mcp/) |
| 在国内服务器通过阿里云镜像一键部署 Docker 环境 | [Docker 与阿里云镜像私有化部署](https://1flowbase.taichuy.com/zh/docs/docker-aliyun-deploy/) |
| 将单个模型端点按任务智能分发给不同子模型 | [智能 LLM 路由配置指南](https://1flowbase.taichuy.com/zh/docs/smart-routing/) |
| 让纯文本编程模型在 Claude Code 中识别截图与设计稿 | [让 GLM-5.2 在 Claude Code 里看图](https://1flowbase.taichuy.com/zh/docs/glm-vision/) |
| 保护发往外部大模型的企业敏感信息与工具参数 | [流式可逆隐私脱敏架构与配置](https://1flowbase.taichuy.com/zh/docs/privacy-masking/) |
| 归档本地 Codex / Claude Code 会话并与 Langfuse 互通 | [采集本地 Agent 日志](https://1flowbase.taichuy.com/zh/docs/agent-logs-local/) · [OTLP 与 Langfuse 互通](https://1flowbase.taichuy.com/zh/docs/agent-logs-langfuse/) |
| 开发自定义模型供应商或业务扩展插件 | [插件扩展开发总览](https://1flowbase.taichuy.com/zh/docs/plugin-extensions/) · [系统分层架构](https://1flowbase.taichuy.com/zh/docs/architecture/) |
