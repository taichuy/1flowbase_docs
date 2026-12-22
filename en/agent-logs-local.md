# Claude Code & Codex History: Find, Resume and Back Up Chats

To resume a conversation, run `claude --resume` or `codex resume` in your project directory and choose it from the list. To continue the most recent session, use `claude --continue` or `codex resume --last`. To try the search feature first, search the [sample conversation in the web viewer](https://1flowbase.taichuy.com/docs/agent-logs-local/#session-demo) for “Friday”. You should find replies on lines 2 and 4.

Claude Code normally stores project conversations under `~/.claude/projects/`. Codex keeps local sessions under `~/.codex/sessions/` and moves archived sessions to `~/.codex/archived_sessions/`. Check these folders when a session is missing from the list, or when you need the original text or a backup.

## Where are the original sessions?

| Client | macOS and Linux | Windows File Explorer |
| --- | --- | --- |
| Claude Code | `~/.claude/projects/` | `%USERPROFILE%\.claude\projects\` |
| Codex | `~/.codex/sessions/` | `%USERPROFILE%\.codex\sessions\` |
| Archived Codex sessions | `~/.codex/archived_sessions/` | `%USERPROFILE%\.codex\archived_sessions\` |

If you set `CLAUDE_CONFIG_DIR` or `CODEX_HOME`, start at that directory. Check the actual user account inside WSL, a container or a remote workspace if that is where the client runs. Sort the project directories by modification time and search the local `.jsonl` files for a ticket ID. Leave the originals intact and keep transcripts private.

Claude Code defaults to 30 days for `cleanupPeriodDays`. Check the [current Claude Code settings](https://code.claude.com/docs/en/settings) and [Codex configuration reference](https://developers.openai.com/codex/config-reference/) for your installation. **A collector cannot recover deleted files.** Back up the source files before setting up a long-term archive.

## Local search, a team archive or a gateway trace?

| Task | Where to look and what to verify |
| --- | --- |
| Local search | Resume the chat or open an authorized copy of a JSONL file in the browser viewer. Search for the ticket ID and check the line number in the original. The viewer reads the file locally without an upload or server setup. |
| Team handoff | Create an Agent Logs app on a self-hosted 1flowbase instance and set up the Claude Code and Codex collectors. Try the sample ticket `EXP-042` below. Look for two separate source records, each with the original question. |
| Routes and retries | Open the trace on the gateway that handled the request. Match the request ID and time to the upstream and retry events. A client transcript alone cannot reconstruct these events. |

**You can keep your model provider, key and base URL when setting up a team archive.** The collectors use client hooks to send prompts, answers, tool calls and reported usage to the Agent Logs app you choose. Confirm permission to collect those records and start with fresh test sessions.

- **New installation** — [Choose a native package or Docker](https://1flowbase.taichuy.com/docs/docker-aliyun-deploy/). Native packages include PostgreSQL and open at `http://127.0.0.1:7800`.
- **New conversations** — Install the collectors below and start a fresh test session. Triggering a hook in an older session can also sync earlier turns in that session.
- **Older conversations** — Check the configured source scope before running `import`. Use `flush` for pending work only.

> Transcripts may contain code, customer data, local paths and tool results. Review your permissions, upload scope and retention policy first. Gateway masking rules do not automatically sanitize independent collector uploads.

Screenshots show a v0.5.6 test installation with synthetic logs. Use the installer and documentation for your instance’s collector version.

```text
Local Codex / Claude Code
        │ Native Hook fires, reads incremental session delta
        ▼
Local Collector CLI ── Application API Key ──► 1flowbase Agent Logs App
                                                   ├─ Run logs & conversations
                                                   ├─ Client trajectory & sub-agents
                                                   └─ Token & cost estimates
```

## 1. Prerequisites

- Your 1flowbase instance is running and reachable from the developer workstation (`https://YOUR_HOST/api/logs/v1/events`).
- Install the collector CLI under the same OS user running Codex or Claude Code, with native hooks supported and enabled.
- Permissions to create Agent Logs apps and API keys (plus Extension Center install permissions for platform packages).

Collectors ship as precompiled native executables with no Node.js or Rust toolchain dependencies (Linux, macOS, and Windows `amd64`/`arm64`). Always use HTTPS for remote hosts; reserve `localhost`/`127.0.0.1` for local same-machine setups.

## 2. Create an Agent Logs Application

1. Sign in to your workspace and open **Settings → Applications**.
2. Create an application with type **Agent Logs** (for example, `Local Coding Agent Logs`).
3. Open the app and confirm log ingestion is active (enabled by default; no workflow graph required).
4. Open the **Collector CLI** tab.

![Create an Agent Logs application](../assets/docs/agent-logs/01-create.png)

Manage ingestion credentials under the app's **API** tab. **Agent Logs API keys upload logs** and are separate from AI Gateway inference keys.

## 3. Install to Platform, Then Workstation

In **Collector CLI → All**, locate **Codex** or **Claude Code**:

1. If shown as uninstalled on the platform, click **Install to 1flowbase** to cache the signed bundle inside your instance.
2. Open the client tab or click **Download Collector CLI**.
3. Paste your Agent Logs API key (or generate one inline). If omitted, the installer prompts interactively in your terminal.
4. Select **Shell (Linux / macOS)** or **PowerShell (Windows)** and copy the generated command.
5. Run the command on the **workstation running the coding agent**.

![Collector CLI catalog](../assets/docs/agent-logs/02-catalog.png)

![Codex macOS/Linux installer command](../assets/docs/agent-logs/03-codex-shell.png)

![Codex Windows PowerShell installer command](../assets/docs/agent-logs/04-codex-windows.png)

Always copy the live command generated by your instance rather than hardcoding URLs or IDs from screenshots. Codex native hooks require collector CLI **0.3.0+**.

## 4. Enable Hooks & Verify Sync

### Codex
1. Run the copied Codex collector installer command.
2. By default it reads `$CODEX_HOME` (or `~/.codex`), including `sessions` and `archived_sessions`.
3. The installer merges hooks into `hooks.json` while keeping existing rules intact. Run `/hooks` inside Codex to review and trust the hook command.
4. Send a quick test prompt and wait for completion, then refresh **Logs** in your 1flowbase Agent Logs app.

### Claude Code
1. Run the separate **Claude Code** collector installer command.
2. By default it reads `$CLAUDE_CONFIG_DIR` (or `~/.claude`) and merges hooks into `settings.json`. Verify `disableAllHooks` is not enabled.
3. Start a conversation turn and inspect **Logs** inside 1flowbase.

Collectors sync via `SessionStart`, `UserPromptSubmit`, `PostToolUse`, `Stop`, `SubagentStop`, and `SessionEnd` hooks. Sub-agent transcripts automatically nest under their parent turn.

## 5. Backfill & Flush Existing History

Installing hooks syncs active sessions going forward; backfill older directories explicitly via `import` (or `flush` for pending checkpoints):

| OS | Default Codex Path | Default Claude Code Path |
| --- | --- | --- |
| Linux / macOS | `${XDG_DATA_HOME:-$HOME/.local/share}/1flowbase/collectors/codex/<APP_ID>/` | `${XDG_DATA_HOME:-$HOME/.local/share}/1flowbase/collectors/claude-code/<APP_ID>/` |
| Windows | `%LOCALAPPDATA%\1flowbase\collectors\codex\<APP_ID>\` | `%LOCALAPPDATA%\1flowbase\collectors\claude-code\<APP_ID>\` |

### Linux / macOS

Replace `YOUR_APPLICATION_ID` with your application ID. Run the command for the collector you installed.

**Codex**

```bash
collector_dir="${XDG_DATA_HOME:-$HOME/.local/share}/1flowbase/collectors/codex/YOUR_APPLICATION_ID"
"$collector_dir/bin/codex-logs-collector" import --config "$collector_dir/config.json"
```

**Claude Code**

```bash
collector_dir="${XDG_DATA_HOME:-$HOME/.local/share}/1flowbase/collectors/claude-code/YOUR_APPLICATION_ID"
"$collector_dir/bin/claude-code-logs-collector" import --config "$collector_dir/config.json"
```

Use `import` to backfill the configured source. Use `flush` to retry pending items. Both commands share checkpoints with hooks and use credentials from the installed config.

### Windows PowerShell

**Codex**

```powershell
$collectorDir = Join-Path $env:LOCALAPPDATA '1flowbase\collectors\codex\YOUR_APPLICATION_ID'
& (Join-Path $collectorDir 'bin\codex-logs-collector.exe') import --config (Join-Path $collectorDir 'config.json')
```

**Claude Code**

```powershell
$collectorDir = Join-Path $env:LOCALAPPDATA '1flowbase\collectors\claude-code\YOUR_APPLICATION_ID'
& (Join-Path $collectorDir 'bin\claude-code-logs-collector.exe') import --config (Join-Path $collectorDir 'config.json')
```

## 6. Inspecting Synced Trajectories

1flowbase displays synced sessions across three structured views:
- **Run Logs**: Filter by title, source, model, reasoning effort, outcome, and token counts.
- **Conversation View**: Clean user prompts and final responses with inline trajectory drawer links.
- **Full Trajectory**: Expandable timeline of context items, tool arguments/outputs, reasoning blocks, and sub-agents.

![Agent Logs list view](../assets/docs/agent-logs/05-logs.png)

![Run detail conversation view](../assets/docs/agent-logs/06-conversation.png)

![Full trajectory timeline view](../assets/docs/agent-logs/07-trajectory.png)

## Verify two sessions with a sample ticket

The [EXP-042 sample record](https://raw.githubusercontent.com/taichuy/1flowbase_docs/main/assets/examples/export-decision.json) shows two synthetic sources and a reviewed decision. Use it for comparison. To test the collectors, create local sessions with the steps below.

1. Start a fresh Claude Code session and ask “EXP-042 — how should we handle exports over 50,000 rows?” Wait for the answer.
2. In a fresh Codex session, ask “EXP-042 — which two row counts should I test at the boundary?” Wait for it to finish.
3. Open **Logs**. Filter by application, time and client. If the generated titles omit the ticket, open the turn and check the original prompt. Expect a turn from each client. Actual answers will vary.
4. Record both source IDs. Have a reviewer confirm the rule before creating a wiki entry. This example alone does not run a regression test.

**Verify access from a second account.** Ask an authorized teammate to match the client, timestamp and record ID to each original question. Then confirm that a test account without access to the app cannot read the content. If it can, pause collection of real sessions and review workspace, role and app permissions. Disabling ingestion leaves existing records in place.

See the [sample project decision](https://1flowbase.taichuy.com/blog/from-agent-conversations-to-project-tracker/) and the [team wiki setup](https://1flowbase.taichuy.com/templates/cross-agent-memory-wiki/). If you also need a single model entry point, follow the [gateway configuration](https://1flowbase.taichuy.com/templates/ai-gateway-form-router/).

## 7. Troubleshooting & Upgrades

| Symptom | Resolution |
| --- | --- |
| Installed on platform, nothing synced locally | Platform install caches the bundle only; execute the copied CLI command on the agent workstation and trust the hooks. |
| Older conversations missing | Hooks capture newly triggered turns; run `import` to backfill older archives. |
| Upload returns HTTP 403 (`agent_logs_ingestion_disabled`) | Verify the Agent Logs API key (not Gateway key) and ensure ingestion is enabled in app settings. |
| Offline turns didn't arrive yet | No background daemon polls offline; resume chatting or run `flush` once back online. |
| Checkpoint lock error during `import` | Another hook or `import` owns `state.json`; wait briefly and retry—never delete `state.json`. |

To upgrade, update the bundle in **Collector CLI** and re-run the installer command with the same Application ID. Uninstall anytime using `--uninstall --installation-id <APP_ID>` (`-Uninstall -InstallationId <APP_ID>` on Windows).

## References

- [v0.5.6 Release Notes](https://github.com/taichuy/1flowbase/releases/tag/v0.5.6)
- [Codex Official Collector](https://github.com/taichuy/1flowbase-official-plugins/blob/main/runtime-extensions/@taichuy/codex-logs-collector/README.md)
- [Claude Code Official Collector](https://github.com/taichuy/1flowbase-official-plugins/blob/main/runtime-extensions/@taichuy/claude-code-logs-collector/README.md)
