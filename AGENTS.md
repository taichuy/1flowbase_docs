# 1flowbase 公开文档仓库

写入前先读 [README 的安全与目录规范](README.md#安全与目录规范--safety-and-file-placement)。本规则也适用于从官网、源码或其他仓库跨目录写入的 AI。

## 安全与目录

- 先确定读者和用途。在 `zh/`、`en/` 和 `blog/` 检索已有内容。教程写清前提、操作和可验证的结果。参考文档说明适用范围和行为。新增指南和参考页放入 `zh/` 或 `en/` 并登记到 `docs.config.json`。
- 官网博客正文统一放 `blog/zh/<slug>.md` 和 `blog/en/<slug>.md`，配图及下载附件放 `blog/assets/<slug>/`。官网工具使用的固定小型示例放 `downloads/`。详见[文章技能](.agents/skills/1flowbase-article/SKILL.md)。不要在技能或官网仓库保存文章副本。
- 只放公开页面实际使用的素材。截图放 `assets/docs/`，合成示例放 `assets/examples/`，展示定义放 `showcase/`。检查图片和链接，移除个人数据、真实会话、凭证及本机路径。
- `maintainers/` 仅用于长期有效、可以公开的维护流程，优先更新 `publishing.md`。不要在根目录或这里新建按日期命名的工作记录。
- 官网的 SEO 计划、外链记录、流量报告、分发稿、AI 日志、视频工程和导出包放到同级 `1flowbase_website/tmp/<任务名>/`。其他项目的过程材料留在来源项目的本地工作区。不要在本仓库创建临时目录归档工作成果。
- 需要从工作记录提炼教程时，只写入可独立复现的步骤和脱敏示例。无法确认是否适合公开时，先保留在来源项目。

提交前用 `git status --short -uall` 核对文件，逐项暂存本次变更，检查 `git diff --cached` 和二进制附件。页面发布验证见 [发布清单](maintainers/publishing.md)。
