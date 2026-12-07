# 1flowbase Documentation (`1flowbase_docs`)

Official documentation source repository for [1flowbase](https://1flowbase.taichuy.com/) ([中文文档](https://1flowbase.taichuy.com/zh/docs/) | [English Docs](https://1flowbase.taichuy.com/docs/)).

## Repository Layout

- `docs.config.json`: Controls sidebar categories, page ordering, and URL slugs on `1flowbase.taichuy.com/docs/` and `/zh/docs/`.
- `zh/`: Simplified Chinese documentation Markdown files and `license.md`.
- `en/`: English documentation Markdown files and `license.md`.
- `showcase/`: Website showcase slide definitions.
- `assets/`: Shared images and diagrams referenced by documentation and showcase files.

## Adding or Editing a Document

1. Add or edit the Markdown file in `zh/<slug>.md` and/or `en/<slug>.md` (ensure each file starts with a single `# Title` heading).
2. Place screenshots in `assets/docs/` and reference them as `![alt](../assets/docs/<file>)`.
3. Register new slugs in `docs.config.json` under the desired category.
4. Rebuild `1flowbase_website` (`pnpm build`), which automatically syncs this repository into static documentation pages.
