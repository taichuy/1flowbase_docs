---
title: "Codex 报 invalid transport，先检查 MCP 配置里的 url 和 command"
description: "用 7 组独立配置复现 Codex MCP 读取错误，对照 url、base_url 和启动超时参数。可在本页生成带环境变量的 HTTP 配置。"
publishedAt: 2026-12-20
lang: zh
slug: codex-mcp-invalid-transport
topic: field-notes
tags: [Codex, MCP, TOML]
---

刚给 MCP 服务加了启动超时，连 `codex mcp list` 都报错了？先看报错里的服务名。假如你自己配置的是独立 HTTP 服务，打开对应的 `[mcp_servers.服务名]` 段，找一行名为 `url` 的字段。`base_url` 在这里不起作用。

可以先[试用本页的 HTTP 配置生成器](#codex-mcp-config)。它只需要服务名和地址，令牌留在本机。

## 一行超时参数为什么会报错

在 Windows 的临时目录中，我把 `CODEX_HOME` 指向一个空目录，在其中的 `config.toml` 只放以下两行。

```toml
[mcp_servers.orders_demo]
startup_timeout_sec = 30
```

运行 `codex mcp list --json`，Codex CLI 0.153.3 以状态码 1 退出。

```text
Error: failed to load bootstrap configuration

Caused by:
    invalid transport
    in `mcp_servers.orders_demo`
```

超时参数回答了「等多久」，客户端还需要知道「连接哪个地址」或「启动哪个进程」。以下配置保留 30 秒超时，只补一个 HTTP 端点，命令就能列出 `streamable_http`。

```toml
[mcp_servers.orders_demo]
url = "https://example.invalid/mcp"
startup_timeout_sec = 30
```

这里故意使用无法连接的示例域名。列表能读出来，只能证明配置通过了解析。

## 七次测试，三种容易混淆的写法

每次只保留一段独立配置，运行同一条列表命令。表中的地址和命令均为示例。

| 同一服务段里的字段 | 本机结果 |
| --- | --- |
| 只有 `startup_timeout_sec` | 退出 1，`invalid transport` |
| 只有 `base_url` | 退出 1，`invalid transport` |
| 同时写 `command` 和 `url` | 退出 1，`url is not supported for stdio` |
| 只写 `url` | 退出 0，识别为 HTTP |
| `url` 加 `startup_timeout_sec` | 退出 0，识别为 HTTP |
| `url` 加 `bearer_token_env_var` | 退出 0，识别为 HTTP，输出变量名 |
| 只写 `command` | 退出 0，识别为 stdio |

## 如何修复自己的配置

1. 备份当前配置。根据错误中的服务名找到对应段，保留其他服务及模型设置。不要将整份配置或列表输出贴进公开帖子，里面可能包含凭据。
2. 如果是远程 HTTP 服务，填写服务提供方给出的完整 MCP 地址。使用令牌时，在启动 Codex 的进程环境里设置变量。生成器里的 `ORDERS_MCP_TOKEN` 是变量名。
3. 本地 stdio 服务按提供方说明填写 `command` 和必要的 `args`，不要同时添加 HTTP 地址。
4. 重新运行 `codex mcp list`。列表恢复后，新开会话，在已授权的环境里先查一次只读目录，再核对一项允许读取的测试记录。[1flowbase 接入教程](https://1flowbase.taichuy.com/zh/docs/quickstart-mcp/)演示了如何分开检查工具可见性和读取权限。

## 哪些情况要另外排查

如果服务由插件提供，先看插件自己的配置说明。[Codex #49199](https://github.com/openai/codex/issues/49199) 记录了用户跟随超时提示添加同名配置后无法启动的问题。[#63222](https://github.com/openai/codex/issues/63222) 则涉及 profile 覆盖和保存时校验。这两种环境都超出了上面七组独立配置的测试范围。

字段含义可以查阅 [Codex MCP 官方文档](https://developers.openai.com/codex/mcp/)。如果只是在调用时报超时，优先核对服务是否运行、网络可达性和授权，再决定是否调整超时时间。

连接恢复后，先[检查客户端能看到哪些工具](https://1flowbase.taichuy.com/zh/docs/mcp-tool-checks/)，再授予项目记录的访问权限。
