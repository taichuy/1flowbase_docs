# Claude Code 与 Codex Token 用量分析器

## 两轮问答为什么是 5,400 个 Token

打开[网页版的用量分析器](https://1flowbase.taichuy.com/zh/docs/token-bom/#session-demo)会先看到一段虚构的查单对话。两轮回答中都提到了周五，第二次回答更短，但还是读了 1,600 个缓存 Token。

| Claude Code 示例 | 普通输入 | 读取缓存 | 写入缓存 | 输出 | 小计 |
| --- | --- | --- | --- | --- | --- |
| 第一轮 | 1,600 | 700 | 300 | 600 | 3,200 |
| 第二轮 | 400 | 1,600 | 0 | 200 | 2,200 |
| 合计 | 2,000 | 2,300 | 300 | 800 | 5,400 |

要核对自己的用量，可选一个获准查看的会话文件。Claude Code 以消息 ID 去重，缺少时用请求 ID。Codex 取最后一个 `total_token_usage` 累计快照，输入已包含缓存，输出已包含推理。若把多个累计值再相加，就会重复计算。

这张表只反映日志记录的用量。套餐剩余额度、最终费用请查看服务商后台。若你需要查清一次请求经过几个模型、是否重试，还要检查下方的调用轨迹。

## 怎样从 Token 总数查到每一次调用

Token BOM（Token Bill of Materials）是一次任务的调用明细。它把每个模型的输入、缓存、输出、延迟和工具调用放在同一条执行记录上，方便判断第二次调用是正常追问、重试，还是转发到了另一个模型。

现在的 coding agent 已经不是简单聊天。一次请求可能触发：

- planning
- 文件搜索和文件读取
- tool calls
- branch model calls
- 图片或 UI 截图理解
- retries 和 fallback
- final answer synthesis

如果只看最终回复，你很难回答这些问题：

```text
哪个模型花了 tokens？
哪个 tool call 造成了 token 峰值？
请求慢是因为模型、工具，还是路由路径？
简单任务有没有交给便宜模型？
强模型是不是只用在必要步骤？
失败发生在哪里，还是被藏在最终回答之前？
```

1flowbase 把 agent run 变成可观测的 workflow-backed virtual model endpoint。Claude Code、Codex、Cursor、OpenCode、Cline、Continue、LibreChat 或 SDK 仍然只调用一个模型端点，但 1flowbase 会记录背后的执行路径。

## Run list 是第一层 BOM

Log 表格展示每次运行的 total tokens、input tokens、output tokens、cache-hit tokens、cache hit rate、更新时间，以及 run details 入口。

![1flowbase log table showing total tokens, input tokens, output tokens, cache-hit tokens, and cache hit rate](../assets/docs/token-bom/log-table.png)

这是发现异常运行最快的视图。

比如：

```text
从 prompt 看，一次请求可能很短。
但 run table 里可能出现数百万 total tokens，
因为成本来自 cache-hit context、路由工作或重复 agent 步骤。
```

它不只是成本统计。它会告诉你哪一次运行值得打开细看。

## Monitor 视图展示整体成本形状

Token BOM 有两个层次：

- 单次运行：这次请求发生了什么
- 多次运行：一段时间内什么模式在增长

Monitor dashboard 展示 total tokens、input tokens、output tokens、cache-hit tokens、new tokens、tool callbacks、protocol distribution、source distribution 和 token trend。

![1flowbase monitor dashboard showing token trend, protocol distribution, source distribution, and tool callback count](../assets/docs/token-bom/monitor-dashboard.png)

它可以回答：

```text
tokens 主要来自 Public API 还是 console？
cache-hit tokens 是否占主导？
tool callbacks 是否在增加？
哪个协议承载了主要流量？
是哪一天或哪个 endpoint 造成峰值？
```

对 agent 团队来说，这就是“Claude Code 好像很贵”和“这条 route 产生了 7.5M total tokens、7.3M cache-hit tokens、99 次 tool callbacks”之间的差别。

## API endpoint 让客户端保持简单

1flowbase 可以把 workflow 发布成常见模型 API。客户端只需要调用普通 endpoint：

- OpenAI-compatible Chat Completions API
- OpenAI-compatible Responses API
- OpenAI-compatible Models API
- Claude-compatible Messages API
- Claude-compatible token counting API

![1flowbase public API page showing OpenAI-compatible and Anthropic-compatible endpoints](../assets/docs/token-bom/api-endpoints.png)

也就是说，客户端不需要理解内部 workflow。

```text
Claude Code / Codex / Cursor / SDK
  -> 一个 1flowbase virtual model endpoint
  -> workflow-backed model path
  -> observable run log
  -> Token BOM
```

这和普通 model router 不一样。普通 router 选择上游模型；1flowbase 可以把一个 workflow 暴露成模型，并展示 workflow 内部发生了什么。

## Track 视图把一次运行变成执行树

打开 run，切到 Track tab，就能看到嵌套的执行步骤，而不是一个黑盒响应。

![1flowbase conversation log Track tab showing tools, agents, failed steps, successful steps, and run details](../assets/docs/token-bom/run-track.png)

在 Track 视图里，Token BOM 会变得非常具体：

- tool steps
- agent steps
- LLM calls
- 成功或失败状态
- 每一步 token 数
- 每一步耗时
- input 和 output payloads
- final run details

这在 agent “看起来只是回答了一句”，但中间其实委托、重试或失败过时特别重要。

## Smart routing 让被路由的工作也可见

很多 agent 团队想做 model routing 来降成本。这是有用的，但仅仅 routing 不够。

如果你的 model endpoint 实际上是一个 workflow，你就需要看到被路由的工作。

在 1flowbase 里，mounted LLM tool 可以使用 Smart routing mode。主模型可以把一个子任务委托给 branch LLM。branch LLM 可以使用允许的外部工具，然后把结果作为 tool result 返回给主模型。

![1flowbase smart routing trace showing image_llm intercepted and executed successfully with media input](../assets/docs/token-bom/smart-routing-trace.png)

Log 里可以看到：

- `image_llm Smart routing Intercepted`
- `image_llm Smart routing Executed successfully`
- tool input
- media references
- branch model result
- final answer

这样 route 就不是黑盒。你可以看到为什么请求离开主模型路径，被路由模型收到了什么，以及它返回了什么。

## Mounted tool 定义 BOM 边界

Mounted tool 配置定义了什么时候使用 branch model，以及它能做什么。

![1flowbase mounted LLM tool configuration showing tool description, Smart routing mode, branch LLM, and external tools](../assets/docs/token-bom/mounted-tool.png)

比如 tool description 可以写：

```text
Do not use Read to view images. When you need to view images, call this tool.
```

然后工具可以配置：

- Allow branch LLM
- Smart routing mode
- open external tools
- task-specific branch model
- 受控的 context 和 tool access

成本控制和安全边界在这里变得实际。你不是简单说“用便宜模型”，而是在定义哪个子任务可以被路由、它能看到什么上下文、能使用哪些工具。

## 一个实用的 Token BOM schema

对每次 run，有用字段包括：

```text
run_id
client
protocol
virtual_model
total_tokens
input_tokens
output_tokens
cache_hit_tokens
cache_hit_rate
new_tokens
tool_callback_count
latency
slow_request_rate
source
route_decisions
failed_steps
successful_steps
final_status
```

对每个 step，有用字段包括：

```text
step_id
step_type
model_or_tool
input_tokens
output_tokens
cache_hit_tokens
latency
status
error
input_payload
output_payload
parent_step
```

不是每个 dashboard 都需要展示所有字段。但当一次 agent run 变贵或出错时，这就是你希望拥有的证据形状。

## 看完 BOM 后该优化什么

Token BOM 可见之后，你可以做更好的 routing 和 workflow 决策：

- 把简单提取或格式化交给便宜模型。
- 把复杂 coding 或 reasoning 留给强模型。
- 把图片理解路由给多模态 branch model。
- 不需要工具的 route 关闭 external tools。
- 只在容易出错的 provider 路径上加 fallback。
- 修复导致重复 tool calls 的 prompt。
- 分开观察 cache-hit tokens 和 new tokens。
- 定位失败步骤，而不是直接怪最终模型。

核心区别是：

```text
没有 Token BOM：
  这个 agent 太贵了。

有 Token BOM：
  这个 branch model 调用了 99 次工具，大部分 tokens 来自 cache-hit context，
  慢路径是 routed image inspection，失败发生在 final synthesis 之前。
```

## 什么时候用这个模式

适合使用 Token BOM 的场景：

- Claude Code 或其他 agent client 接入 custom endpoint
- 多模型之间做 routing
- 挂载多模态或可使用工具的 branch LLM
- 需要按 run 查看 cost 和 latency
- 需要调试失败的 agent steps
- 希望对外只有一个 model name，内部却是更丰富的 workflow

如果你只需要静态 proxy，普通 router 可能够用。只要 endpoint 背后是 workflow，就应该有 workflow trace。

## 为什么 Token 明细和供应商账单不一致？

先把应用、请求、模型版本和时间范围对齐。检查来源是否上报了缓存读取、缓存写入和输出用量，再核对价格单位与生效日期。模型没有返回的字段应保留为未知。

同一个任务可能包含重试或多次工具往返。先按运行编号列出子调用，避免同时累加汇总行与明细行。平台显示的是按已知用量和价格计算的估算值，折扣、套餐和结算以供应商账单为准。

## 继续检查成本

- [导入本地会话，检查来源提供的用量](https://1flowbase.taichuy.com/zh/docs/agent-logs-local/)
- [验证智能路由是否值得使用](https://1flowbase.taichuy.com/zh/docs/smart-routing/)
- [查看并行工作流每个分支的用量](https://1flowbase.taichuy.com/zh/docs/fusion-workflow/)
- [检查 Claude Code 的看图工具调用](https://1flowbase.taichuy.com/zh/docs/glm-vision/)
