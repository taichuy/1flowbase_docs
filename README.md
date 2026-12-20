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
- `assets/`: Shared images and diagrams referenced by documentation and showcase files.

## Adding or Editing a Document

1. Add or edit the Markdown file in `zh/<slug>.md` and/or `en/<slug>.md` (ensure each file starts with a single `# Title` heading).
2. Place screenshots in `assets/docs/` and reference them as `![alt](../assets/docs/<file>)`.
3. Register new slugs in `docs.config.json` with a short `navTitle` and a specific `description` in each language. Set `updatedAt` to the date of the last substantive revision when known.
4. Run `pnpm build`, `pnpm test` and `pnpm audit:site` in the sibling `1flowbase_website` checkout. The build syncs this repository into the static site.

See [官网文档发布与效果验证](maintainers/publishing.md) for the publishing checklist, example data, search reporting and the distinction between repository clicks and GitHub stars.
