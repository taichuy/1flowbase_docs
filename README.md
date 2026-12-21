# 1flowbase Documentation (`1flowbase_docs`)

Official documentation source repository for [1flowbase](https://1flowbase.taichuy.com/) ([中文文档](https://1flowbase.taichuy.com/zh/docs/) | [English Docs](https://1flowbase.taichuy.com/docs/)).

| Task | English | 简体中文 |
| --- | --- | --- |
| Archive Claude Code and Codex sessions | [Find and import history](en/agent-logs-local.md) | [定位和导入历史会话](zh/agent-logs-local.md) |
| Run 1flowbase locally | [Native packages or Docker](en/docker-aliyun-deploy.md) | [原生包与 Docker 部署](zh/docker-aliyun-deploy.md) |
| Create an order table and form | [Table](en/first-order-table.md) · [Form](en/order-entry-page.md) | [建订单表](zh/first-order-table.md) · [设计录入页](zh/order-entry-page.md) |
| Test a read-only MCP tool with two accounts | [Order lookup](en/order-lookup-mcp.md) | [验证客服与访客的查询权限](zh/order-lookup-mcp.md) |
| Check what leaves the gateway | [Test a masking rule](en/privacy-masking.md) | [验证隐私脱敏](zh/privacy-masking.md) |
| Connect a client with scoped permissions | [MCP setup](en/quickstart-mcp.md) | [MCP 权限与接入](zh/quickstart-mcp.md) |

The [EXP-042 decision](assets/examples/export-decision.json) contains two synthetic sessions and their reviewed outcome. It illustrates a record format and is not an importable client transcript.

## Repository Layout

- `docs.config.json`: Controls sidebar categories, page ordering, and URL slugs on `1flowbase.taichuy.com/docs/` and `/zh/docs/`.
- `zh/`: Simplified Chinese documentation Markdown files and `license.md`.
- `en/`: English documentation Markdown files and `license.md`.
- `showcase/`: Website showcase slide definitions.
- `assets/`: Shared images, diagrams and examples. Keep published showcase media in `assets/showcase/` and published videos in `assets/videos/`.

## 安全与目录规范 / Safety and file placement

提交前先问两个问题。读者能用它完成什么任务或查到什么信息？内容和附件能否全部公开？只有两项都能说清楚，才把成稿放入本仓库。

| 内容 | 存放位置 |
| --- | --- |
| 可复现的教程、部署指南、故障排查和产品参考 | 中文用 `zh/`，英文用 `en/`，新页面在 `docs.config.json` 登记 |
| 正文引用的脱敏截图、合成示例、官网展示定义 | 分别放入 `assets/docs/`、`assets/examples/`、`showcase/` |
| 可重复使用的公开发布流程 | 优先更新 [maintainers/publishing.md](maintainers/publishing.md) |
| SEO 实验、渠道清单、运营复盘、AI 工作记录、草稿、视频工程和压缩包 | 官网工作放在同级 `1flowbase_website/tmp/<任务名>/`，仅本地保留，不提交 |

例如，两个账号如何验证订单查询权限，写进[权限教程](zh/order-lookup-mcp.md)。这篇教程发到哪些渠道、带来多少流量，留在官网工作目录。

公开前逐项检查正文、截图、链接和附件。使用测试账号和合成数据，移除真实会话、个人信息、本机路径和带凭证的 URL。密码、密钥和 Cookie 不得写入文档或临时材料。忽略规则不能保护秘密。

Keep public guides, references and their reviewed assets here. Keep campaign notes, drafts and production files in the website checkout’s ignored `tmp/` directory. Review text, links and images for private data before staging. See [AGENTS.md](AGENTS.md) for contributor instructions.

## Adding or Editing a Document

1. Add or edit the Markdown file in `zh/<slug>.md` and/or `en/<slug>.md` (ensure each file starts with a single `# Title` heading).
2. Place screenshots in `assets/docs/` and reference them as `![alt](../assets/docs/<file>)`.
3. Register new slugs in `docs.config.json` with a short `navTitle` and a specific `description` in each language. Set `updatedAt` to the date of the last substantive revision when known.
4. Run `pnpm build`, `pnpm test` and `pnpm audit:site` in the sibling `1flowbase_website` checkout. The build syncs this repository into the static site.

See [官网文档发布与效果验证](maintainers/publishing.md) for the publishing checklist, example data, search reporting and the distinction between repository clicks and GitHub stars.
