# Claude Code & Codex Token Usage Analyzer

## How two replies add up to 5,400 tokens

The [web viewer](https://1flowbase.taichuy.com/docs/token-bom/#session-demo) opens with a fictional order conversation. Both replies mention Friday. The shorter second reply still reads 1,600 cached tokens.

| Claude Code example | Input | Cache read | Cache write | Output | Total |
| --- | --- | --- | --- | --- | --- |
| First turn | 1,600 | 700 | 300 | 600 | 3,200 |
| Second turn | 400 | 1,600 | 0 | 200 | 2,200 |
| Combined | 2,000 | 2,300 | 300 | 800 | 5,400 |

You can also open one session you have permission to read. The viewer counts the latest Claude Code usage per message ID, falling back to request ID. For Codex it uses the last `total_token_usage` snapshot. Input already includes cached tokens and output includes reasoning. Adding consecutive snapshots would count earlier turns twice.

These counts only cover the available log. Check the provider for subscription limits and charges. To investigate retries or multiple model calls, inspect a run trace as described below.

## Trace a total back to the calls that produced it

A Token Bill of Materials (Token BOM) is a breakdown of a run by model call. It pairs input, cache and output counts with latency and tool activity so you can distinguish a follow-up question from a retry or a handoff to another model.

Coding agents are no longer simple chat sessions. A single request can trigger:

- a planning step
- file search and file reads
- tool calls
- branch model calls
- image or UI inspection
- retries and fallbacks
- final answer synthesis

If you only inspect the final response, you cannot answer the important questions:

```text
Which model spent the tokens?
Which tool call caused the spike?
Was the request slow because of the model, the tool, or the route?
Did a cheap model handle the simple part?
Did a strong model only run where it was needed?
Was the failed step visible, or hidden inside the agent run?
```

1flowbase turns the agent run into an inspectable workflow-backed virtual model endpoint. Claude Code, Codex, Cursor, OpenCode, Cline, Continue, LibreChat, or an SDK can still call one model endpoint. Behind that endpoint, 1flowbase records the execution path.

## The run list is the first BOM view

The log table shows every run with total tokens, input tokens, output tokens, cache-hit tokens, cache hit rate, update time, and a link to the run details.

![1flowbase log table showing total tokens, input tokens, output tokens, cache-hit tokens, and cache hit rate](../assets/docs/token-bom/log-table.png)

This is the fastest way to find abnormal runs.

For example:

```text
One request may look small at the prompt level.
The run table may show millions of total tokens because most of the cost came from cache-hit context, routed work, or repeated agent steps.
```

The point is not only cost accounting. The table tells you which runs deserve inspection.

## The monitor view shows aggregate cost shape

A Token BOM is useful at two levels:

- one run: what happened in this request
- many runs: what pattern is growing over time

The monitor dashboard shows total tokens, input tokens, output tokens, cache-hit tokens, new tokens, tool callbacks, protocol distribution, source distribution, and token trend.

![1flowbase monitor dashboard showing token trend, protocol distribution, source distribution, and tool callback count](../assets/docs/token-bom/monitor-dashboard.png)

This helps answer:

```text
Are most tokens coming from public API traffic or console usage?
Are cache-hit tokens dominating the workload?
Are tool callbacks increasing?
Which protocol is carrying the traffic?
Is one day or one endpoint causing the spike?
```

For an agent team, this is the difference between "Claude Code feels expensive" and "this route produced 7.5M total tokens, 7.3M cache-hit tokens, and 99 tool callbacks."

## The API endpoint keeps clients simple

1flowbase publishes workflows as common model APIs. The client can call a normal endpoint:

- OpenAI-compatible Chat Completions API
- OpenAI-compatible Responses API
- OpenAI-compatible Models API
- Claude-compatible Messages API
- Claude-compatible token counting API

![1flowbase public API page showing OpenAI-compatible and Anthropic-compatible endpoints](../assets/docs/token-bom/api-endpoints.png)

That means the client does not need to understand the internal workflow.

```text
Claude Code / Codex / Cursor / SDK
  -> one 1flowbase virtual model endpoint
  -> workflow-backed model path
  -> observable run log
  -> Token BOM
```

This is different from a plain model router. A router chooses an upstream model. 1flowbase can expose a workflow as the model, then show what happened inside it.

## The track view turns a run into an execution tree

Open a run and switch to the Track tab. You can inspect the work as nested steps, not as one opaque response.

![1flowbase conversation log Track tab showing tools, agents, failed steps, successful steps, and run details](../assets/docs/token-bom/run-track.png)

In the track view, a Token BOM becomes concrete:

- tool steps
- agent steps
- LLM calls
- success or failure state
- token count per step
- duration per step
- input and output payloads
- final run details

This matters when an agent looks like it "just answered" but actually delegated work, retried, or failed in the middle.

## Smart routing makes routed work visible

Many agent teams want model routing for cost control. That is useful, but routing alone is not enough.

If your model is actually a workflow, you need to see the routed work too.

In 1flowbase, a mounted LLM tool can use Smart routing mode. The main model can delegate a subtask to a branch LLM. That branch LLM can use enabled external tools, then return the result to the main model as a tool result.

![1flowbase smart routing trace showing image_llm intercepted and executed successfully with media input](../assets/docs/token-bom/smart-routing-trace.png)

The log can show:

- `image_llm Smart routing Intercepted`
- `image_llm Smart routing Executed successfully`
- tool input
- media references
- branch model result
- final answer

That makes the route auditable. You can see why the request left the main model path and what the routed model received.

## Mounted tools define the BOM boundary

The mounted tool configuration defines when a branch model should be used and what it is allowed to do.

![1flowbase mounted LLM tool configuration showing tool description, Smart routing mode, branch LLM, and external tools](../assets/docs/token-bom/mounted-tool.png)

For example, a tool description can say:

```text
Do not use Read to view images. When you need to view images, call this tool.
```

Then the tool can be configured with:

- Allow branch LLM
- Smart routing mode
- open external tools
- a task-specific branch model
- controlled context and tool access

This is where cost control and safety become practical. You are not only saying "use a cheaper model." You are defining which subtask is allowed to route, what context it sees, and which tools it may use.

## A practical Token BOM schema

For each run, the useful fields are:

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

For each step, the useful fields are:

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

You do not need all of this for every dashboard. But when an agent run becomes expensive or wrong, this is the shape of the evidence you want.

## What to optimize after reading the BOM

Once the Token BOM is visible, you can make better routing and workflow decisions:

- Move simple extraction or formatting to a cheaper model.
- Keep complex coding or reasoning on a stronger model.
- Route image inspection to a multimodal branch model.
- Disable external tools for routes that do not need them.
- Add fallback only where provider failure is common.
- Fix prompts that cause repeated tool calls.
- Watch cache-hit tokens separately from new tokens.
- Investigate failed steps instead of blaming the final model.

This is the main difference:

```text
Without a Token BOM:
  The agent was expensive.

With a Token BOM:
  This branch model used tools 99 times, most tokens were cache-hit context,
  the slow path was the routed image inspection, and the failed agent step
  happened before final synthesis.
```

## When to use this pattern

Use a Token BOM when:

- Claude Code or another agent client is connected to a custom endpoint
- you route between multiple models
- you mount multimodal or tool-using branch LLMs
- you need cost and latency visibility per run
- you need to debug failed agent steps
- you want one client-facing model name but a richer internal workflow

If you only need a static proxy, a normal router may be enough. If your endpoint is a workflow, you need the workflow trace.

## Why does the estimate differ from the provider invoice?

Match the application, request, model version and billing period first. Check which cache reads, writes and output tokens the source actually reported. Verify the pricing unit and effective date. Leave unavailable fields unknown.

Group retries and tool round trips by run ID. Sum the individual calls once, excluding any parent total already included. Local estimates use the available usage and rates. Provider discounts, subscriptions and settlement rules can change the final bill.

## Continue the cost review

- [Import local sessions to check reported usage](https://1flowbase.taichuy.com/docs/agent-logs-local/)
- [Check whether routing pays off](https://1flowbase.taichuy.com/docs/smart-routing/)
- [Inspect the branches of a parallel workflow](https://1flowbase.taichuy.com/docs/fusion-workflow/)
- [Review vision tool calls in Claude Code](https://1flowbase.taichuy.com/docs/glm-vision/)
