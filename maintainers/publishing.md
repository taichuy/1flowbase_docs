# 官网文档发布与效果验证

本仓库统一维护[博客](https://1flowbase.taichuy.com/zh/blog/)、[英文文档](https://1flowbase.taichuy.com/docs/)、[中文文档](https://1flowbase.taichuy.com/zh/docs/)、许可说明和公开示例。站点组件、交互工具与案例模板在[官网仓库](https://github.com/taichuy/1flowbase_website)，产品代码和安装包在[主仓库](https://github.com/taichuy/1flowbase)。

## 先写出用户能检查的结果

一篇指南解决一个具体问题。开头先给出最短答案，随后写明适用版本、前提条件、配置、预期结果、故障排查和清理方法。在相关段落中链接到相邻步骤。优先完善已有地址，保持外部收藏和文档内部链接可用。

| 用户的问题 | 主要入口 | 怎样验证 |
| --- | --- | --- |
| 换了编程助手，原来的会话在哪里？ | [会话归档](../zh/agent-logs-local.md) | 在原目录找到文件，再按示例编号查到同一次对话 |
| 怎样让两个客户端使用一个模型入口？ | [网关模板](https://1flowbase.taichuy.com/zh/templates/ai-gateway-form-router/) | 在已发布的模型列表查到 ID，再核对两个客户端的请求 |
| 怎么把结论交给下一个同事？ | [项目台账](https://1flowbase.taichuy.com/zh/blog/from-agent-conversations-to-project-tracker/) | 确认决定、负责人、状态、原始来源和边界值 |
| 哪些内容被发给了模型？ | [隐私脱敏](../zh/privacy-masking.md) | 分别核对外发、客户端收到的内容和本地留存 |
| 助手能读写什么？ | [MCP 接入](../zh/quickstart-mcp.md) | 使用测试账户核对允许的查询以及受限的更新 |

[EXP-042 示例](../assets/examples/export-decision.json)全部使用合成数据。50,000 行仍直接下载，50,001 行返回任务编号。发布前请对照网页、说明和 JSON 中的阈值及来源。这个文件用于理解记录结构，不能作为客户端的原始会话文件或可导入的应用模板。

## 博客文章

1. 先查找同主题的指南和文章。独立案例放在 `blog/zh/<slug>.md` 或 `blog/en/<slug>.md`。保持原有网址，翻译共用 slug。文章由官网自动发现，无需登记在指南侧栏。可参考[中文借款合同案例](../blog/zh/redact-loan-agreement-before-ai-review.md)和[英文版本](../blog/en/redact-loan-agreement-before-ai-review.md)。
2. 使用 Markdown 和 YAML 文件头。`title` 是页面唯一的一级标题，正文从段落和二级标题开始。填写 `description`、`publishedAt`、`lang`、`slug`、`tags` 和 `topic`。分类为 `gateway`、`workflows`、`observability` 或 `field-notes`。日期用 `YYYY-MM-DD`，迁移和排版不改变日期。`draft: true` 只控制官网展示，不要把私密草稿推到公开 Git 仓库。
3. 截图与下载附件放 `blog/assets/<slug>/`，文件名用英文、数字、点、短横线或下划线。正文用 `../assets/<slug>/<文件名>`。截图写明替代文字、实际宽高和 `loading="lazy"`，需要下载的文件用带 `download` 属性的链接。官网内部链接可用 `https://1flowbase.taichuy.com/` 开头，便于在 GitHub 阅读。
4. 官网本地开发用 `pnpm dev` 读取相邻工作区，包括未提交的配图。改动文稿后重新同步。发布构建只取博客 Markdown，并按同一次 Git 提交生成图片和下载地址。核对图片能打开、示例可以下载、文章出现在对应语言列表、RSS 和站点地图中。博客附件不进入官网静态包。
5. 网站工具依赖的少量固定输入放 `downloads/`。保留已对外提供的文件名。新增此类输入需同步检查官网的下载路由和使用它的组件。具体操作见[官网写作技能](../.agents/skills/1flowbase-article/SKILL.md)。

## 文档与页面元数据

1. 在 `en/` 和 `zh/` 维护正文。第一行使用唯一的一级标题，二、三级标题用于目录。Markdown 标题会自动生成锚点，避免再添加同名的 HTML `id`。
2. 在 [docs.config.json](../docs.config.json) 对应条目保留稳定的 `slug` 和中英文文件路径。`navTitle` 用于侧栏，`description` 用一句话说明读者能完成什么。语言键为 `en` 与 `zh`。`intro` 发布在 `/docs/` 和 `/zh/docs/`，许可说明使用独立的 `license` 配置。
3. `updatedAt` 使用实际内容修订日，格式为 `YYYY-MM-DD`。只有操作步骤、适用版本、示例或结论有实质变化时才更新。未核对的日期可以留空。官网使用该字段生成页面日期和站点地图的 `lastmod`。
4. 只提交可公开的材料。图片放在 `assets/docs/`，正文使用 `![图片说明](../assets/docs/文件名)`。核对大小写、图中网址、账户、密钥和真实会话内容。保留第三方材料的许可说明。
5. 客户端参数、权限和安装命令需核对对应的发布版本。明确区分演示数据、已发布功能、可选插件和规划中的渠道。对比页面附产品官方来源与可复现的测试方法。

## 发布前和发布后

在同级目录检出官网和文档仓库。本地官网默认读取相邻的 `1flowbase_docs` 工作区。在官网仓库运行以下命令。

```sh
pnpm install --frozen-lockfile
pnpm build
pnpm test
pnpm audit:site
```

确认首页和相关文章能通过正文链接进入指南。桌面和手机都要能阅读表格与命令、切换语言、返回案例并打开仓库。检查主仓 README 的相关链接是否仍指向同一任务。

线上构建读取文档主分支。跨仓发布时先合入文档，使用 `ONEFLOWBASE_DOCS_SOURCE=https://github.com/taichuy/1flowbase_docs.git` 在官网重跑构建和检查，确认日志中记录的是要发布的文档提交，再发布官网。仅修改内容时可由官网定时构建同步。核对[官网部署记录](https://github.com/taichuy/1flowbase_website/actions/workflows/deploy.yml)、正式网址、匿名访问、图片和[站点地图](https://1flowbase.taichuy.com/sitemap.xml)。首页或重点指南有实质性变化后，可以在 Google Search Console 对代表性网址做实时测试。测试通过和申请收录都不保证编入索引。

## 判断用户是否从搜索走到了仓库

按同一时间窗口、入口路径和语言分别观察。记录发布日，按周查看收录情况，积累足够样本后比较连续两个 28 天窗口。用聚合数据复盘，不在公开仓库提交分析后台导出、用户标识或凭据。

| 环节 | 数据和口径 | 可支持的判断 |
| --- | --- | --- |
| 搜索曝光 | Search Console 的索引状态、查询、展示、点击和点击率 | 哪个问题被搜索，哪个页面获得展示 |
| 站内操作 | `example_select`、`jump_docker_deploy`、`copy_docker_command`、`download_binary_click` | 访客选择或点击了什么。点击复制或下载不证明部署成功 |
| 仓库访问意向 | `github_repo_click` 只统计前往主仓根地址的操作。用 `link_location`、`intent`、`page_path` 和 `entry_path` 分组 | 哪个入口带来仓库点击，哪些点击来自标有 Star 的链接 |
| 其他 GitHub 资源 | `github_resource_click` 或对应的下载、社区等专用事件 | 查看源码、文档、插件和发行包等操作 |
| 实际关注 | 主仓的 Star 总数变化、GitHub 流量与来源报告 | 同期净增和来源变化。无法逐个确认哪次站外点击带来了 Star |

有会话级统计时，仓库点击率按「有主仓点击的去重会话数 ÷ 同一入口的全部可观测会话数」计算。缺少可比的会话分母时只报告点击次数。增长分析优先看搜索点击和仓库访问意向能否一起改善。旧事件 `github_star_click` 的目标范围更广，请在切换日分段比较。

`entry_channel=google_referral` 表示检测到 Google 来源，搜索表现以 Search Console 为准。README 链接使用 `utm_source=github`、`utm_medium=readme` 或 `readme_cn`，用 `utm_content` 区分任务。站内链接保留原入口，不添加新的渠道标签。来源缺失、拦截分析脚本或跨设备访问都会影响归因。

参考 [Google 的实用内容指南](https://developers.google.com/search/docs/fundamentals/creating-helpful-content?hl=zh-cn)、[多语言页面指南](https://developers.google.com/search/docs/specialty/international/localized-versions?hl=zh-cn) 和 [GitHub 仓库流量说明](https://docs.github.com/en/repositories/viewing-activity-and-data-for-your-repository/viewing-traffic-to-a-repository)。
