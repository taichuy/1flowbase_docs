# 1flowbase 使用文档

1flowbase 可以把业务数据保存在自己的电脑或服务器上，做成同事能操作的页面，再按权限交给 AI 助手查询。也可以独立使用会话归档或模型网关。刚开始时，选一个能马上检查结果的任务就够了。

## 第一次搭应用

先[安装并登录](https://1flowbase.taichuy.com/zh/docs/docker-aliyun-deploy/)，用一个空的练习环境走完前两步。全部示例都写在网页上，不用找文件，也不需要模型账号。

1. [建一张订单表](https://1flowbase.taichuy.com/zh/docs/first-order-table/)。添加订单号、客户、状态和预计送达日。重新打开，确认四个字段还在。
2. [做一个能录入的页面](https://1flowbase.taichuy.com/zh/docs/order-entry-page/)。录入三笔订单。刷新后，1048 应显示已发货，1050 的送达日为空。
3. [让客服通过 MCP 查单](https://1flowbase.taichuy.com/zh/docs/order-lookup-mcp/)（选做）。用两个测试账号问同一个问题，验证客服能读到结果、访客得不到订单内容。

## 已经有明确的问题

| 我现在遇到的问题 | 从哪一页开始 | 怎么知道做对了 |
| --- | --- | --- |
| 换电脑前想找回 Claude Code 或 Codex 对话 | [查历史、继续会话和备份](https://1flowbase.taichuy.com/zh/docs/agent-logs-local/) | 找到同一段对话，再回到原客户端继续 |
| 想看一次任务花了多少 Token | [用示例会话复算用量](https://1flowbase.taichuy.com/zh/docs/token-bom/) | 分别看到输入、缓存和输出 |
| Claude Code 里的 GLM 看不见截图 | [生成一张看图测试卡](https://1flowbase.taichuy.com/zh/docs/glm-vision/#vision-check) | 对照随机字符和所在位置，再检查模型调用 |
| 已经有 MCP 地址，想接 Codex 或 Claude Code | [连接客户端，检查工具目录](https://1flowbase.taichuy.com/zh/docs/quickstart-mcp/) | 看到预期的工具，再查一条允许读取的记录 |
| Codex 报 `invalid transport` | [看七组复现和 HTTP 配置生成器](https://1flowbase.taichuy.com/zh/blog/codex-mcp-invalid-transport/) | `codex mcp list` 恢复，另测网络和认证 |
| 想让多个客户端共用模型 | [从表单发布网关模型](https://1flowbase.taichuy.com/zh/templates/ai-gateway-form-router/) | 用 `/v1/models` 核对 ID，实际发一次测试请求 |

## 数据会发给谁

原生安装包自带 PostgreSQL 18。会话、业务表和工作区配置可以放在自己管理的机器上。接入外部模型后，请求中的文本、图片或工具返回值可能会发给服务商。先用虚构内容[验证网关脱敏](https://1flowbase.taichuy.com/zh/docs/privacy-masking/)，再核对采集范围、读取权限与保留周期。

## 继续深入

- **团队协作**　[把两段对话整理成一条项目记录](https://1flowbase.taichuy.com/zh/blog/from-agent-conversations-to-project-tracker/)，保留负责人、状态和原始依据。
- **模型网关**　[按任务路由模型](https://1flowbase.taichuy.com/zh/docs/smart-routing/)或[接入 OTLP 与 Langfuse](https://1flowbase.taichuy.com/zh/docs/agent-logs-langfuse/)。
- **扩展开发**　先读[系统分层](https://1flowbase.taichuy.com/zh/docs/architecture/)，再看[插件开发](https://1flowbase.taichuy.com/zh/docs/plugin-extensions/)。
