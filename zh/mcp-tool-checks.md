# MCP 工具权限与安全边界校验

当编程 Agent 在工具目录里看到一个名为 `create page` 的工具时，不应该仅凭名字和一句话介绍就直接调用。还必须依次确认三件事：入参契约是否清晰、调用者是否具备权限，以及返回结果体积如何控制。

本文用一个在授权实例上可复现的只读元工具实测，演示 **1flowbase 渐进式 MCP** 在实际调用前应做的三步校验。测试仅读取公开元数据契约，不读取任何业务数据或修改应用状态。

## 校验一：在任务上下文中定位能力

先浏览目录。1flowbase 对外提供 `mcp_list` 用于目录发现，`mcp_get` 用于读取单个工具的完整契约，通过精简摘要与 `children_count` 帮 Agent 决定下一步查看哪个目录。

第一次请求示例：

`mcp_list`
```json
{
  "path": "/frontstage",
  "depth": 1,
  "limit": 10
}
```

返回结果包含 10 条目录项，其中包括低风险只读元数据工具 `frontstage_get_block_context_contract`。先确认“读取区块上下文契约”与当前任务匹配；旁边即便也列出了“创建页面”等写操作入口，也不能因为位置相邻就顺手调用——任何改变应用状态的写操作都必须单独授权和决策。

## 校验二：读取当前契约并核验权限

接着查看选中工具的实时契约：

`mcp_get`
```json
{
  "tool_id": "frontstage_get_block_context_contract"
}
```

返回的 `input_schema` 要求空对象且禁止额外属性；`result_schema` 声明了 `schema_version`、`contract_version`、`block_sdk_version`、`entries` 和 `non_context_symbols` 字段，并暴露 `des_id`、`max_inline_chars` 和 `response_fields` 三个返回控制参数。即使某次响应标注 `des_id_required: false`，也建议传回刚刚从 `mcp_get` 拿到的最新 `des_id`。

**注意：目录可见不等于有权执行。** 1flowbase 将权限校验、工作空间归属与状态机检查统一落在服务端接口入口，无论浏览器、API 还是 MCP 都会经过同一套 RBAC 鉴权，不能只凭工具描述就跳过授权边界判断。

## 校验三：在正确层级限制返回体积

如果只需要核对三个版本字段，不必拉回完整契约正文字段，直接在 `mcp_call` 中通过 JSON Pointer 按需裁剪并设置字符预算：

`mcp_call`
```json
{
  "tool_id": "frontstage_get_block_context_contract",
  "des_id": "<填入 mcp_get 返回的当前 des_id>",
  "arguments": {},
  "response_fields": [
    "/schema_version",
    "/contract_version",
    "/block_sdk_version"
  ],
  "max_inline_chars": 2000
}
```

调用返回：

```text
/schema_version     1flowbase.block-context-contract/v1
/contract_version   1.0.0
/block_sdk_version  1.0.0
```

**边界说明**：
- `response_fields` 是在后端输出映射完成后按 JSON Pointer 裁剪字段；`max_inline_chars` 限制的是序列化字符长度，而不是 Token 数量。
- **下游裁剪无法解决上游接口报错**：如果上游接口本身因分页缺失或数据过大拒绝返回，应在调用上游参数里使用分页或筛选，而不是只调小下游 `response_fields`。
- 如果单次结果超出内联预算而被缓存，应使用 `mcp_result` 读取缓存分页结果，**切勿为了拿全返回内容而重复执行一次写操作**。

## 可复用的 MCP 调用前检查清单

- 确认目标环境、账号与具体工具 ID 与当前任务一致；
- 先调用 `mcp_get` 核对当前 `input_schema`、`result_schema` 与约束，再组装 `mcp_call`；
- 独立确认调用者 RBAC 权限、目标工作空间归属及预期副作用；
- 优先通过 `response_fields` 与 `max_inline_chars` 控制上下文体积；
- 需要补看大返回结果时用 `mcp_result` 拉取缓存，避免重复触发写接口。

## 参考来源

1. [MCP 按需返回与详情续读契约](https://github.com/taichuy/1flowbase/blob/f2a94401f85f57091bc0590331e97c6dfa3e7e14/docs/architecture/mcp/return-controls.md)
2. [MCP Proxy 执行与结果交付源码](https://github.com/taichuy/1flowbase/blob/f2a94401f85f57091bc0590331e97c6dfa3e7e14/api/apps/api-server/src/routes/mcp_protocol/virtual_ui.rs#L1095-L1193)
