---
title: "用 1flowbase 构建自托管产品反馈与研发决策应用"
description: "基于 1flowbase 数据模型与原生 React TSX 区块搭建产品反馈应用：将用户观察、假设判断、人工决策与状态流转留在同一张表里。"
publishedAt: 2026-10-04
lang: zh
slug: onboarding-feedback-product-decisions
topic: field-notes
tags:
  - 数据模型
  - 原生 React
  - 产品反馈
draft: false
---

当你观察一位用户第一次创建项目：他停顿了片刻，打开了两次「设置」，仍然没有找到添加条目的入口。后来，路线图上多了一张任务卡：「优化新手引导」。问题在于：当初看到了什么现象、提出了什么假设、为什么决定要做（或不做），这些上下文往往散落在了不同地方。

这篇实践记录用 1flowbase 搭建一个轻量的**反馈与研发决策应用**，把「观察事实、改进假设、人工决策与状态流转」保存在同一张服务端 PostgreSQL 物理表里。

全文使用合成演示数据。在测试环境中，我们验证了一条记录完整走过 `new → planned → in_progress → done`，另一条走过 `new → declined`，刷新浏览器后状态和决策备注全部持久保留。界面直接调用自动生成的表 CRUD API，不包含 LLM 调用。

## 为什么要把观察事实与主观判断分开存？

建议将每条反馈拆成三个独立字段记录：

- **观察事实（Observed facts）**：用户在什么步骤停下来、重复操作了什么；
- **假设判断（Hypothesis）**：为什么会出现这个卡点（标注为待验证假设，而不是既定结论）；
- **引导干预（Moderator prompt）**：演示或访谈中人工给予过哪些提示。

这样后续复盘时，团队可以随时重新审视当初的假设是否成立，而不被浓缩后的一句「优化引导」误导。

## 第 1 步：创建反馈证据表 `feedback_evidence`

打开 **设置 → 数据源**，在主数据源下新建一张普通实体表 **Feedback Evidence**（模型编码 `feedback_evidence`），添加以下业务字段：

- `public_title` — 字符串，必填；简短标题
- `public_summary` — 文本，必填；拟议改进方案
- `source_type` — 字符串，必填；如 `feedback`、`onboarding_observation`
- `status` — 字符串，必填，默认 `new`
- `internal_source_url` — 字符串，选填；关联公开证据链接
- `internal_observed_step` — 文本，必填；观察到的操作与摩擦点
- `internal_decision_reason` — 文本，选填；每次状态变更时追加人工说明
- `internal_hypothesis` — 文本，选填；待验证的原因假设
- `internal_moderator_prompt` — 文本，选填；过程中的提示或协助记录

`id`、`scope_id`、`created_by`、`updated_by`、`created_at`、`updated_at` 等系统字段由 1flowbase 自动维护。注意 `public_` / `internal_` 前缀只是业务约定；如对外开放局部视图，应在服务端配置独立权限规则。

## 第 2 步：接入自动生成的模型 CRUD API

切换到 UI 模式，在顶部添加菜单新建页面，拖入一个原生代码区块打开 TSX 编辑器，使用接口连接器检查实时生成的 REST 契约：

```ts
// 分页查询（返回 items 与 total）
ctx.api.get('/api/runtime/models/feedback_evidence/list', {
  query: { page: 1, page_size: 100, sort: 'created_at:desc' }
});

// 新建记录
ctx.api.post('/api/runtime/models/feedback_evidence/create', { body });

// 按服务端 ID 更新状态与决策理由
ctx.api.patch('/api/runtime/models/feedback_evidence/update/{id}', {
  path: { id },
  body
});
```

完整前端代码可查看 <a href="../assets/onboarding-feedback-product-decisions/feedback-manual-block.tsx.txt" download>feedback-manual-block.tsx.txt（可下载 TSX 源码）</a> 或 [在 GitHub 上查看源码](https://github.com/taichuy/1flowbase_docs/blob/main/blog/assets/onboarding-feedback-product-decisions/feedback-manual-block.tsx.txt)。

## 第 3 步：让每一次人工决策显式落库

区块内约定以下状态流转路径：

```text
new → planned → in_progress → done
```

处于 `new`、`planned` 或 `in_progress` 的条目也可以流转到 `declined`（明确拒绝），并强制要求输入非空理由。每次流转把 `[目标状态] 决策说明` 追加到 `internal_decision_reason`，待服务端写入确认并重新拉取列表校验后再提示成功。

## 第 4 步：从最小闭环走向多用户生产系统

本演示验证了单操作员路径下的「建表 → React 区块列表 → 创建/状态流转 → 刷新持久化」完整闭环；如果要推广给跨团队生产使用，建议按需补齐以下能力：

1. **服务端状态机与 RBAC**：在工作空间权限与事件 Hook / 工作流中强制校验状态转移与写权限，而不是仅依赖前端按钮禁用；
2. **并发冲突检测与幂等**：多评审人同时编辑同一条目时，按版本或时间戳做原子校验，避免旧状态覆盖新决策；
3. **模板打包导出**：调试完成后导出为应用 `.zip` 模板，方便快速复用到其他工作区或客户现场。

想在自己的环境复现这套最小闭环，可以先参考 [安装与部署上线](https://1flowbase.taichuy.com/zh/docs/docker-aliyun-deploy/) 与 [数据模型与有序树状表](https://1flowbase.taichuy.com/zh/docs/ordered-tree-tables/)。
