---
name: 1flowbase-article
description: 为 1flowbase 官网检索已有教程、编写或修订中英文博客和产品文档、制作配图、验证示例与发布结果。用户说写文章、补教程、迁移博客或整理公开素材时使用。
---

# 1flowbase 官网写作与发布

## 先找已有内容

1. 确认两个同级仓库 `1flowbase_docs` 和 `1flowbase_website`，先读各自的 `AGENTS.md`、文档仓库的 `README.md` 与 `maintainers/publishing.md`。核对工作树和远程 `main`，保留他人的改动。
2. 在 `1flowbase_docs` 用 `rg` 搜索 `zh/`、`en/`、`blog/` 和 `docs.config.json`，同时查中英文术语与产品界面用词。检查线上入口和已有示例。相同任务优先修订原文，新场景可独立成篇并链接基础教程。

## 按内容选择位置

- [1flowbase_docs](https://github.com/taichuy/1flowbase_docs) 是正文和配套素材的唯一源仓库。博客写入 `blog/zh/<slug>.md` 或 `blog/en/<slug>.md`，译文沿用同一个 slug。用普通 Markdown。元数据和素材引用按 [发布清单](../../../maintainers/publishing.md) 执行。
- 博客的发布用图片和下载附件归入 `blog/assets/<slug>/`。产品教程和参考页放在 `zh/`、`en/`，登记到 `docs.config.json`，图片和合成示例用 `assets/docs/` 与 `assets/examples/`。跨页面工具依赖的小型示例见 `downloads/`。
- 官网仓库负责布局、导航、渲染和交互工具。首页变更先取得用户许可。不要把文章写成独立 Astro 页面，不要往官网的 `public/`、`src/content/`、缓存或技能目录存放正文和配图。技能只维护操作说明和调用信息。
- 草稿、原始截图、会话及检查记录只留在 `1flowbase_website/tmp/<任务名>/`。公开仓库中的 `draft` 标志仅控制官网展示，不能保护未公开内容。

## 写作与核验

围绕读者要完成的具体任务，先给出结果，再写前提、步骤、对照样例、失败边界和复核办法。使用合成数据。在获准的服务器实际操作并截图，检查每张图中的账号、路径、凭据和会话，裁掉无关区域。按需压缩，写出图中可验证的结果。区分预览、真实调用与未测试的情形。只陈述有证据的效果。

在官网仓库运行 `pnpm dev` 预览本地改动，核查手机和桌面、正文链接、图片与真实下载。执行 `pnpm build`、`pnpm test` 和 `pnpm audit:site`。核对原网址、语言切换、RSS、站点地图和部署包，确认博客附件未被打包。

按用户授权范围发布。跨仓变更先推文档，再用 `ONEFLOWBASE_DOCS_SOURCE=https://github.com/taichuy/1flowbase_docs.git` 构建并复核。官网代码有变化时再推官网。仅内容更新可用官网定时构建。检查部署记录与线上实际内容后再报告上线。
