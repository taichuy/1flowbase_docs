---
title: "Fix invalid transport in a Codex MCP server configuration"
description: "Seven local Codex CLI tests show when url, base_url, command and startup_timeout_sec work. Generate an HTTP MCP entry without putting a token in the page."
publishedAt: 2026-12-20
lang: en
slug: codex-mcp-invalid-transport
topic: field-notes
tags: [Codex, MCP, TOML]
---

If `codex mcp list` stops working after you change a timeout, read the server name in the error. For a standalone HTTP server you manage, the corresponding `[mcp_servers.name]` section needs a field named `url`. A field called `base_url` will not select the HTTP transport.

[Generate an HTTP entry](#codex-mcp-config) with just a name and endpoint. Your bearer token stays on your machine.

## Reproduce the error in two lines

On Windows with Codex CLI 0.153.3, I pointed `CODEX_HOME` at an empty temporary directory. Its entire `config.toml` contained these lines.

```toml
[mcp_servers.orders_demo]
startup_timeout_sec = 30
```

Running `codex mcp list --json` exited with status 1.

```text
Error: failed to load bootstrap configuration

Caused by:
    invalid transport
    in `mcp_servers.orders_demo`
```

The timeout tells Codex how long to wait. It also needs an endpoint to contact or a process to start. Adding the endpoint while keeping the same timeout produced a `streamable_http` entry.

```toml
[mcp_servers.orders_demo]
url = "https://example.invalid/mcp"
startup_timeout_sec = 30
```

The hostname is intentionally unreachable. Listing a server demonstrates that the CLI parsed the configuration. A real request still has to succeed.

## Seven isolated configurations

I replaced the same server section between runs and issued the same list command. All addresses and commands were placeholders.

| Fields in the server section | Observed result |
| --- | --- |
| `startup_timeout_sec` alone | Exit 1, `invalid transport` |
| `base_url` alone | Exit 1, `invalid transport` |
| Both `command` and `url` | Exit 1, `url is not supported for stdio` |
| `url` alone | Exit 0, HTTP |
| `url` with `startup_timeout_sec` | Exit 0, HTTP |
| `url` with `bearer_token_env_var` | Exit 0, HTTP with the variable name |
| `command` alone | Exit 0, stdio |

## Repair the entry and verify access

1. Back up your configuration. Locate the section named in the error and preserve unrelated servers and model settings. Treat configurations and CLI output as private because they can include credentials.
2. For HTTP, use the full MCP endpoint supplied by the server operator. If you use bearer authentication, set the environment variable in the process that starts Codex. The generator uses the name `ORDERS_MCP_TOKEN`.
3. For stdio, use the provider's `command` and any required `args`. Leave out the HTTP endpoint.
4. Run `codex mcp list` again. In a new session, try a read-only listing and a permitted test record. The [1flowbase connection guide](https://1flowbase.taichuy.com/docs/quickstart-mcp/) separates tool discovery from data access.

## Check who manages the server

For a plugin-managed server, start with the plugin's own setup instructions. [Codex issue #49199](https://github.com/openai/codex/issues/49199) describes a plugin timeout hint followed by a configuration failure. [Issue #63222](https://github.com/openai/codex/issues/63222) covers validation when saving profile overrides. The seven tests above cover standalone entries only.

See the [Codex MCP reference](https://developers.openai.com/codex/mcp/) for the fields. If the list works and only a tool call times out, check that the service is running, reachable and authorized before adjusting timeouts.

Once the transport works, [check which tools the client can see](https://1flowbase.taichuy.com/docs/mcp-tool-checks/) before granting access to project records.
