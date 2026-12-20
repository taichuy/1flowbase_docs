# Connect Claude Code and Codex to Internal Tools via MCP

An MCP instance exposes a catalog. The current account still needs permission to read each business record. Start with what you already have.

- **An endpoint and a personal key.** Go to step 4 to connect one client, then use step 5 to check discovery and read access. Keep credentials out of chat.
- **The order exercise.** [Build the table](https://1flowbase.taichuy.com/docs/first-order-table/), [enter three orders](https://1flowbase.taichuy.com/docs/order-entry-page/) and [mount one lookup tool](https://1flowbase.taichuy.com/docs/order-lookup-mcp/). Use `order_reader` with separate test credentials and skip the steps for copying the built-in instance.
- **An administrator reusing the official catalog.** Start with step 1. Review the copied mounts before enabling the instance and keep only the actions you need.

> The screenshots show the Chinese UI with private domains and API keys redacted. This guide uses `https://YOUR_HOST` as the example base URL and `1flowbase_copy` as the example `instance_id`; replace both with your actual deployment URL and instance ID.

---

## Before copying the official instance

- A running 1flowbase deployment reachable from the machine where your local Agent runs (for local debugging you can use a local address; across machines, use a reachable HTTPS hostname or LAN address rather than `localhost`).
- A signed-in account with permissions for **MCP Management** and **API Key** management.
- The built-in official `1flowbase` MCP instance present in your workspace (typically showing a bundle source such as `1flowbase/application-template@...`).

---

## Step 1: Copy the Official MCP Instance

**Why copy first instead of editing the built-in instance directly?**

The official `1flowbase` instance is tied to a bundle source (for example, `1flowbase/application-template@1.0.0`). Future 1flowbase or official bundle updates may overwrite the built-in instance's directory structure and settings. Copying it creates an independent instance so upgrades will not clobber your customizations or client setup.

What copying an instance does:
- Detaches the new instance from the bundle source (**Bundle source** becomes `-`), protecting it from official bundle updates;
- Copies the source instance's directory groups, Tool mounts, description, default entry path, and discovery settings, while reusing the global Tool definitions;
- Does **not** copy any client API key credential saved on the source instance;
- Creates the new instance in `draft` status by default, so you must enable it before connecting.

Steps:

1. Open **Settings → MCP Management** (`/settings/mcp-management`) and locate the official `1flowbase` instance under the **MCP Instances** tab.
2. Click **More actions** (`⋮`) on that row and select **Copy instance**.

![Step 1: Find the official 1flowbase instance and click More actions → Copy instance](../assets/docs/local-agent-mcp/01-copy-official-instance.png)

3. In the **Copy MCP instance** dialog, enter a new `instance_id` and instance name (for example, `1flowbase_copy` for both), then click **Copy**.

![Step 2: Enter the new instance_id and instance name in the Copy MCP instance modal](../assets/docs/local-agent-mcp/02-copy-instance-modal.png)

---

## Step 2: Enable the Copied Instance

A newly copied instance starts in `draft` status and cannot be called by external clients yet. Switch it to `enabled`:

1. Locate `1flowbase_copy` in the list, confirm its status is `draft`, and click the **Edit** icon (pencil) in the action column.

![Step 3: The copied instance starts in draft status; click Edit to update it](../assets/docs/local-agent-mcp/03-copied-instance-draft.png)

2. In the **Edit** dialog, change `status` from `draft` to `enabled`, then save your changes.

![Step 4: Change status to enabled and save](../assets/docs/local-agent-mcp/04-enable-instance.png)

---

## Step 3. Get a personal key and client settings

Use a dedicated key bound to the role required for this task. Give a guest a separate profile and session so you do not accidentally reuse an administrator identity.

1. Back in the **MCP Instances** list, confirm `1flowbase_copy` is `enabled` and click the **Connect client** icon (link icon) in the action column.

![Step 5: Click the Connect client icon for the enabled instance](../assets/docs/local-agent-mcp/05-connect-client-entry.png)

2. In the **MCP client configuration** dialog, prepare your API key:
   - If you do not have a user API key yet, click **Generate API key** in the top right (opens `/settings/api-key-authentication`) to create one.
   - Paste the generated API key (typically prefixed with `pat_...`) into the **API Key** input. The tabs below automatically populate the ready-to-use JSON and CLI commands.
   - Optionally click **Save** if you want 1flowbase to store the key encrypted for your current user, workspace, and MCP instance so you do not have to re-enter it later (you can remove it anytime with **Clear credential**).

![Step 6: Generate and paste your API key in the MCP client configuration modal](../assets/docs/local-agent-mcp/06-client-config-modal.png)

> **Security notice**: The generated commands and JSON snippets write your API key in plaintext into your local client's user-level configuration and replace any MCP entry with the same name. Never commit or share commands, config files, or screenshots containing a live API key.

---

## Step 4: Connect Your Client

The **MCP client configuration** modal provides five tabs in order: **Common**, **ChatGPT**, **Codex**, **Claude Code**, and **OpenCode**. Choose the flow that matches your client:

| Client | Recommended entry | Authentication |
| --- | --- | --- |
| **Codex CLI** | **Codex** tab (one-click command) | `Authorization: Bearer <API_KEY>` (written to `~/.codex/config.toml`) |
| **Claude Code CLI** | **Claude Code** tab (one-click command) | `Authorization: Bearer <API_KEY>` (written to user-scope MCP config) |
| **OpenCode CLI** | **OpenCode** tab (one-click command) | `Authorization=Bearer <API_KEY>` (written via CLI to user config) |
| **Codex App (Desktop)** | App UI: Plugins → MCP | Form fields for URL + `Authorization: Bearer <API_KEY>` header |
| **Other HTTP MCP clients** | **Common** tab (Complete JSON) | HTTP Header `Authorization: Bearer <API_KEY>` |
| **ChatGPT Web** | **ChatGPT** tab | OAuth auto-discovery + 1flowbase authorization page (no key pasted in modal) |

### Option A: One-Click CLI Setup (Codex / Claude Code / OpenCode)

After pasting your API key, switch to your client's tab and run the command for your operating system:

- **Codex CLI**: Provides **macOS / Linux Shell**, **Windows PowerShell**, and **Windows CMD** install/update commands plus `codex mcp remove` removal commands. The install command cleans up any existing entry with the same name and appends the HTTP server & `Authorization` header section to `${CODEX_HOME:-~/.codex}/config.toml`.
- **Claude Code CLI**: Provides **macOS / Linux Shell** and **Windows PowerShell** commands that remove any existing user-scope entry with the same name and register the HTTP MCP server via `claude mcp add --scope user --transport http`, along with matching removal commands.
- **OpenCode CLI**: Provides **macOS / Linux Shell** and **Windows PowerShell** install commands (`opencode mcp add ...`). The current OpenCode CLI does not support removing MCP configurations via CLI; to remove it later, delete the entry manually from `~/.config/opencode/opencode.json` (or `opencode.jsonc`).

### Option B: Codex App Desktop GUI

If you use the Codex App desktop client, you can add the remote HTTP MCP server directly through the GUI (or run Option A to write `config.toml` and restart the app):

1. Open Codex App, navigate to **Settings → Integrations → Plugins**, and select the **MCP** tab.
2. Click **Add** in the top right and choose **Add MCP Server**.

![Step 7: Open Settings → Plugins → MCP in Codex App and click Add MCP Server](../assets/docs/local-agent-mcp/07-codex-app-add-mcp.png)

3. Fill in the connection form and click **Save**:
   - **URL**: `https://YOUR_HOST/api/mcp/1flowbase_copy` (matching the `url` in the **Common** JSON tab; the screenshot below shows a demo instance `1flowbase_lw`—replace it with your own `instance_id`).
   - **Headers**: Add a header with key `Authorization` and value `Bearer <YOUR_API_KEY>` (include a single space after `Bearer`).
   - If you prefer not to store the token directly in the form, you can use the **Bearer token environment variable** or **Headers from environment variables** fields instead.
4. Return to the MCP server list and make sure the toggle for your new server is turned on.

![Step 8: Configure the MCP server URL and Authorization Bearer header in Codex App](../assets/docs/local-agent-mcp/08-codex-app-mcp-form.png)

### Option C: Generic JSON Configuration (Other HTTP MCP Clients)

For any other local Agent or IDE that supports Streamable HTTP / Remote HTTP MCP servers, copy the **Complete JSON configuration** from the **Common** tab and place it under your client's `mcpServers` config:

```json
{
  "type": "http",
  "url": "https://YOUR_HOST/api/mcp/1flowbase_copy",
  "headers": {
    "Authorization": "Bearer <YOUR_API_KEY>"
  }
}
```

### Option D: ChatGPT Web

ChatGPT Web uses **OAuth auto-discovery + the 1flowbase API key authorization page** rather than pasting an API key into the client configuration modal. Follow the dedicated guide: [Connect 1flowbase to ChatGPT with OAuth and an API key](https://1flowbase.taichuy.com/docs/chatgpt-mcp-auth/).

---

## Step 5: Verify MCP Access

Restart or reload your local Agent client so the new MCP configuration takes effect.

1. **Check the exposed tools**: 1flowbase uses a directory-based Virtual UI model instead of dumping hundreds of raw tool schemas into the Agent context. A connected instance exposes four meta-tools:
   - `mcp_list`: browse groups and mounted tools in the instance directory
   - `mcp_get`: inspect a tool's full description and input schema
   - `mcp_call`: invoke a specific tool
   - `mcp_result`: paginate remaining output when a result exceeds the inline character budget
2. **Run a read-only smoke test**: Ask your local Agent:
   > "Use the 1flowbase MCP server to list the tools and groups at the root. Do not make any changes."
3. **Verify discovery.** `mcp_list` should return the groups or tools expected for the current account. An instance such as `order_reader` can have one tool at the root and no groups.
4. **Check read access separately.** Inspect the input with `mcp_get`, read one authorized sample record and repeat in a guest profile. In the [order lookup test](https://1flowbase.taichuy.com/docs/order-lookup-mcp/), both accounts saw the tool but only Support received an order status.

---

## Optional check — find a sample ticket from a second client

Follow the [collector guide](https://1flowbase.taichuy.com/docs/agent-logs-local/) to create test sessions containing `EXP-042`. In a workspace with the `gateway-demo` template installed, select an MCP instance that exposes conversation tools. Proceed only with a user authorized to read the test application. Other templates and instances may expose different directories.

Each JSON block below contains the arguments for one MCP tool. Inspect the contract on your own instance before filling in IDs.

1. Browse the directory with `mcp_list`. This step only lists tools.

```json
{"path":"/ai_chat_logs/conversations","depth":1}
```

2. Inspect the query parameters with `mcp_get`.

```json
{"tool_id":"application_log_records_query"}
```

3. Search with `mcp_call`. The keyword can match a title, a user prompt or a final answer snapshot. A value present only in an intermediate tool result may be missing from the matches.

```json
{"tool_id":"application_log_records_query","arguments":{"body":{"keyword":"EXP-042","limit":5}}}
```

4. Check application, client and time. Inspect `application_log_record_get` with `mcp_get`, then open one authorized record with `mcp_call`.

```json
{"tool_id":"application_log_record_get","arguments":{"path":{"id":"<application_id>","record_id":"<record_id>"}}}
```

If the instance reports `des_id_required`, supply the required `des_id` in the outer argument object. When the response contains a result reference and a continuation cursor, read the next part with `mcp_result`.

```json
{"result_ref":"<detail.result_ref>","cursor":"<next_cursor>"}
```

If the tools are missing, check the template, mounted operations and user permissions. You can also open **Logs** in the application. Review the actual contents and sources before [saving a team decision](https://1flowbase.taichuy.com/templates/cross-agent-memory-wiki/).

---

## Troubleshooting

If `codex mcp list` fails with `invalid transport`, check your local entry first. [Compare seven Codex CLI tests or generate an HTTP entry](https://1flowbase.taichuy.com/blog/codex-mcp-invalid-transport/#codex-mcp-config) to check `url` and `command`. Keep the token off the page.

| Symptom | Likely cause and fix |
| --- | --- |
| Connection returns 404 or instance unavailable | Confirm Step 2 is complete (`status` changed from `draft` to `enabled`) and check that the `instance_id` at the end of the URL matches exactly. |
| Endpoint returns 401 | Check spacing in `Authorization: Bearer <API_KEY>`, ownership and expiry. Replace revoked keys. |
| Discovery works but lookup fails | Inspect the JSON-RPC error. HTTP 200 can contain `Tool execution failed`. For a 403 on the data API check the role's View action, the table scope and the current workspace. |
| Local client cannot reach a remote 1flowbase server | Make sure the URL does not point to `localhost` or `127.0.0.1`; use a hostname/IP reachable from the client machine and ensure your reverse proxy forwards `/api/mcp/*`. |
| Client only shows 4 tools | Expected behavior: 1flowbase exposes `mcp_list`, `mcp_get`, `mcp_call`, and `mcp_result` for on-demand discovery so your Agent's context window is not flooded. |
| Need to rotate or revoke the API key | Revoke the old key and create a new one under **Settings → API key** (`/settings/api-key-authentication`), then re-run the client update command or update the header. If you clicked **Save** in the modal earlier, click **Clear credential** or save the new key. |
| Will re-running the Codex CLI command create duplicate entries? | No. The generated command runs `codex mcp remove` for the same instance name before appending the updated entry. |
