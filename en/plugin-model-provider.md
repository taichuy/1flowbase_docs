# Build a Model Provider Plugin

Using a fictional `acme_llm` provider as a worked walkthrough, this guide shows how to connect an upstream LLM API to 1flowbase as a standalone Rust process plugin supporting **API Key config, model listing, and streaming text generation** (`1flowbase.provider/v2`).

## First Check: Do You Actually Need a New Plugin?

If your upstream differs only in Base URL, API Key, and model IDs—and handles standard OpenAI Chat or Anthropic Messages payloads cleanly—configure the built-in `openai_compatible` or `anthropic` provider instead.

Write a custom provider plugin when you need specialized authentication, non-standard request fields, custom SSE stream framing, proprietary reasoning blocks, specialized billing/usage extraction, or stateful worker sessions.

## Responsibility Split per Invocation

```text
Workflow / Model Call
  → Host selects provider instance, resolves config & decrypted secrets
  → RuntimeExtensionHost invokes plugin via stdio_json
  → Plugin translates ProviderInvocationInput → upstream HTTP request
  → Upstream streams chunks, tool calls, usage, or errors
  → Plugin emits Provider events + final terminal result to Host
  → Host advances workflow & projects response to caller
```

| Plugin Owns | Host Owns |
| --- | --- |
| Provider config form & custom validation | Settings UI, instance storage & encrypted secret handling |
| Upstream URL construction, auth headers & request mapping | Workspace assignments, routing & RBAC permissions |
| Static/dynamic model descriptors & capabilities | Model catalog display & endpoint selection |
| Content deltas, tool-call parsing & usage translation | Workflow execution, tool invocation & 3-tier tracing |
| Preserving actionable upstream diagnostics | Standard error projection across HTTP / SSE / MCP |

## Plugin Package Layout

```text
acme_llm/
├─ manifest.yaml                 Identity, protocol, execution mode & permissions
├─ Cargo.toml                    Rust build manifest
├─ src/
│  ├─ main.rs                    stdio_json dispatch loop
│  └─ lib.rs                     Config validation, model catalog & request/stream mapping
├─ provider/
│  └─ acme_llm.yaml              Config fields, discovery mode & parameter forms
├─ models/
│  └─ llm/
│     ├─ acme-chat.yaml          Static model definitions
│     └─ _position.yaml          Catalog display order
├─ i18n/                         Localized labels
├─ readme/                       In-package documentation
└─ _assets/                      Provider icon & assets
```

The distributed `.1flowbasepkg` bundle ships the manifest, assets, and compiled binary under `bin/`—never source build artifacts.

## Step 1: Scaffold & Set Plugin Identity

Run from the root of the **1flowbase repository** into a new empty directory:

```bash
node scripts/node/plugin/cli.js init ../acme-plugins/acme_llm
```

Update `manifest.yaml` with your publisher namespace (`source_kind: uploaded`, `trust_level: unverified`):

```yaml
manifest_version: 1
plugin_id: acme_llm
publisher_namespace: acme
version: 0.1.0
vendor: Acme
display_name: Acme LLM
description: Acme text generation provider plugin
source_kind: uploaded
trust_level: unverified
consumption_kind: runtime_extension
execution_mode: process_per_call
slot_codes:
  - model_provider
binding_targets:
  - workspace
selection_mode: assignment_then_select
minimum_host_version: 0.4.1
contract_version: 1flowbase.provider/v2
schema_version: 1flowbase.plugin.manifest/v1
permissions:
  network: outbound_only
  secrets: provider_instance_only
  storage: none
  mcp: none
  subprocess: deny
runtime:
  protocol: stdio_json
  entry: bin/acme_llm-provider
  capabilities:
    - config.validate
    - models.list
  limits:
    timeout_ms: 30000
    memory_bytes: 268435456
node_contributions: []
```

Keep `manifest_version: 1` with `contract_version: 1flowbase.provider/v2` for standard model providers.

## Step 2: Config Form & Model Definitions

Declare fields in `provider/acme_llm.yaml`:

```yaml
provider_code: acme_llm
display_name: Acme LLM
protocol: openai_compatible
help_url: https://example.com/acme-llm/docs
default_base_url: https://api.example.com
model_discovery: hybrid
supports_model_fetch_without_credentials: false
config_schema:
  - key: base_url
    label: Base URL
    type: string
    required: true
    default: https://api.example.com
  - key: api_key
    label: API Key
    type: secret
    required: true
```

| `model_discovery` | Behavior |
| --- | --- |
| `static` | Read models solely from `models/**/*.yaml` inside package |
| `dynamic` | Query upstream live via `list_models` |
| `hybrid` | Merge static descriptors with dynamic upstream lookup |

Replace the scaffold model YAML in `models/llm/acme-chat.yaml` with real upstream specs:

```yaml
model: acme-chat
label: Acme Chat
family: llm
capabilities:
  - stream
context_window: 32768
max_output_tokens: 4096
```

## Step 3: Implement Provider `stdio_json` Protocol

| Feature | Capability / Condition | Runtime Wire `method` |
| --- | --- | --- |
| Config check | `config.validate` | `method: validate` |
| Model catalog | `models.list` | `method: list_models` |
| Text generation | Provider generation contract | `method: invoke`, `operation: generate` |
| Streaming SSE | Model declares `stream` | JSONL stream events ending with terminal `result` |
| Token counting | `count_tokens` | `invoke`, `operation: count_tokens` |
| Managed egress | `network_egress_handoff/v1` | Consume Host-supplied egress context |

Write protocol JSON lines to `stdout` (flush after each event) and diagnostics to `stderr` (never log API keys or secrets). Always terminate streaming responses with explicit `finish` and `result` frames:

```jsonl
{"type":"text_delta","delta":"Hello"}
{"type":"finish","reason":"stop"}
{"type":"result","result":{"final_content":"Hello","tool_calls":[],"mcp_calls":[],"usage":{"input_tokens":8,"output_tokens":2,"total_tokens":10},"finish_reason":"stop","provider_metadata":{}}}
```

Map token counters strictly to Host contract fields (`input_tokens`, `output_tokens`, `total_tokens`) and preserve actionable upstream HTTP/provider details in `ProviderRuntimeError`.

## Step 4: Compile & Package `.1flowbasepkg`

```bash
cargo build \
  --manifest-path ../acme-plugins/acme_llm/Cargo.toml \
  --release \
  --target x86_64-unknown-linux-gnu \
  --target-dir ../acme-plugins/acme_llm/target

node scripts/node/plugin/cli.js package ../acme-plugins/acme_llm \
  --out ./tmp/plugin-packages/acme_llm \
  --runtime-binary ../acme-plugins/acme_llm/target/x86_64-unknown-linux-gnu/release/acme_llm-provider \
  --target x86_64-unknown-linux-gnu
```

Compile and package separately for every target platform you distribute (Linux, macOS, Windows).

## Step 5: Verify Through Extension Center

1. Upload the `.1flowbasepkg` archive in **Settings → Extensions**.
2. Assign the plugin to a target workspace.
3. Add a provider instance under **Model Providers**, fill Base URL and API Key, and run config validation + model fetch.
4. Test streaming generation, tool calling, error propagation (`401`/`429`), cancellation, and workspace isolation.

## Official Reference Implementations

- [OpenAI Compatible](https://github.com/taichuy/1flowbase-official-plugins/tree/87c346866856c33bf7c728ab83155184d97710eb/runtime-extensions/%40taichuy/openai_compatible)
- [DeepSeek](https://github.com/taichuy/1flowbase-official-plugins/tree/87c346866856c33bf7c728ab83155184d97710eb/runtime-extensions/%40taichuy/deepseek)
- [Anthropic](https://github.com/taichuy/1flowbase-official-plugins/tree/87c346866856c33bf7c728ab83155184d97710eb/runtime-extensions/%40taichuy/anthropic)
- [Provider Input & Contract Types](https://github.com/taichuy/1flowbase/blob/2143c8d45676178b754376d6b8f4b552ad7a2b7d/api/crates/extension-contracts/src/provider_contract.rs)
- [Provider Runtime Host](https://github.com/taichuy/1flowbase/blob/2143c8d45676178b754376d6b8f4b552ad7a2b7d/api/crates/runtime-extension-host/src/provider_host.rs)
