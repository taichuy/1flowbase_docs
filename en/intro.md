# 1flowbase Documentation

Use 1flowbase to keep business records on your own machine or server, build a page for your team and let an assistant query records with permission. The session archive and model gateway also work independently. Pick a task you can check right away.

## Build your first app

[Install 1flowbase and sign in](https://1flowbase.taichuy.com/docs/docker-aliyun-deploy/) to an empty test environment. The first two lessons include all the sample data on the page. You can complete them without a file or a model account.

1. [Create an order table](https://1flowbase.taichuy.com/docs/first-order-table/). Add an order number, customer, status and ETA. Reopen it and check the four fields.
2. [Build a working entry form](https://1flowbase.taichuy.com/docs/order-entry-page/). Enter three orders. After a refresh, 1048 should show shipped and 1050 should have a blank ETA.
3. [Look up an order over MCP](https://1flowbase.taichuy.com/docs/order-lookup-mcp/) (optional). Ask the same question with two test accounts. Verify that Support gets a result and the guest gets no order data.

## Find an answer

| What do you need? | Where to start | How to check |
| --- | --- | --- |
| Find a Claude Code or Codex chat before moving computers | [History, resume and backups](https://1flowbase.taichuy.com/docs/agent-logs-local/) | Locate the same exchange and resume it in the original client |
| Understand one session's token usage | [Try a sample session](https://1flowbase.taichuy.com/docs/token-bom/) | Separate input, cache and output counts |
| Help GLM read a screenshot in Claude Code | [Make a vision test card](https://1flowbase.taichuy.com/docs/glm-vision/#vision-check) | Check both the random code and its position, then inspect the model calls |
| Connect an existing MCP endpoint to Codex or Claude Code | [Client setup and tool discovery](https://1flowbase.taichuy.com/docs/quickstart-mcp/) | Find the expected tool and read one authorized record |
| Resolve `invalid transport` in Codex | [Seven tests and an HTTP configuration generator](https://1flowbase.taichuy.com/blog/codex-mcp-invalid-transport/) | Run `codex mcp list` again, then check connectivity and credentials |
| Share a gateway across clients | [Publish a model using the gateway form](https://1flowbase.taichuy.com/templates/ai-gateway-form-router/) | Check the ID at `/v1/models` and send a test request |

## Where does the data go?

The native package includes PostgreSQL 18. Sessions, records and workspace configuration can stay on machines you manage. An external provider can still receive text, images or tool results in model requests. [Test gateway masking](https://1flowbase.taichuy.com/docs/privacy-masking/) with fictional data and review collector scope, read access and retention.

## Go further

- [Turn two conversations into a project record](https://1flowbase.taichuy.com/blog/from-agent-conversations-to-project-tracker/) with an owner, status and evidence.
- [Route requests by task](https://1flowbase.taichuy.com/docs/smart-routing/), [compare multiple models](https://1flowbase.taichuy.com/docs/fusion-workflow/) or [connect OTLP and Langfuse](https://1flowbase.taichuy.com/docs/agent-logs-langfuse/).
- Explore the [architecture](https://1flowbase.taichuy.com/docs/architecture/), [event lifecycle](https://1flowbase.taichuy.com/docs/event-lifecycle/) and [plugin guide](https://1flowbase.taichuy.com/docs/plugin-extensions/).
