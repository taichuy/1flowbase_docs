# Plugin Extension Overview

This section is for plugin authors building custom LLM providers, authentication adapters, or managed hook/event extensions for 1flowbase. Read this overview first before jumping into the step-by-step guides:

| Guide | What It Solves | Scope |
| --- | --- | --- |
| [Build a Model Provider Plugin](/docs/plugin-model-provider/) | Add a custom LLM API upstream with config schema, model catalog & streaming | Based on `1flowbase.provider/v2` stdio protocol & packaging CLI |
| [Build an Auth Plugin (GitHub OAuth)](/docs/plugin-github-login/) | Add an external login method while delegating credentials & sessions to Host | Managed authentication contribution + account linking lifecycle |
| [Plugin Composition & Event Delivery](/docs/plugin-composition/) | How multi-contribution authorization, frozen snapshots & Outbox transactions work | Contract-driven lifecycle architecture |

## Choose the Right Extension Boundary

Understand any 1flowbase extension through three questions: **what capability it supplies, where it executes, and how the Host governs it**.

```text
What are you extending?
│
├─ Raw credential verification boundary & trusted host infrastructure
│   └─ HostExtension: assembled at Host boot; restart required on change
│
├─ External login provider protocols (GitHub OAuth, OIDC, etc.)
│   └─ Managed Authentication Contribution: plugin verifies provider identity; Host owns accounts & sessions
│
├─ Custom LLM upstream / protocol adapter
│   └─ RuntimeExtension: standard Provider stdio protocol (`model_provider` slot)
│
└─ Open API phase hooks, durable events & plugin-owned data
    └─ Managed Contributions: Manifest declaration + Host grant + Execution binding
```

### Trusted Host Extensions vs. Managed Plugins

| Boundary | Role | Current Usage |
| --- | --- | --- |
| `HostExtension` | Trusted host-level extensions (core auth factories, infrastructure, system registries) | Registered and wired on Host startup; must supply a real Rust entry point |
| `RuntimeExtension` | Executes runtime operations under Host contracts (such as model providers) | Provider worker processes (`1flowbase.provider/v2`) and managed contribution workers |
| `CapabilityPlugin` | Supplies scoped capability contributions within open Host contracts | Input classification normalized into per-contribution grants and bindings |

In the composition architecture, governance converges around **trusted host extensions** and **managed per-contribution authorizations**. One package manifest can declare multiple contributions, each bound to its own handler and permissions.

## Registration, Grant, Invocation & Delivery Flow

```text
Install package
  → Parse declarations & per-contribution execution bindings
  → Assign to workspace
  → Host persists explicit per-contribution grants
  → Compile & publish valid execution plan
  → Freeze exact plan & version per invocation
  → Run hooks / consume events / write authorized plugin-owned data
```

Manifest declarations state what a plugin **requests**; workspace grants state what that installation is **actually permitted to do**. Plugins cannot elevate privileges by editing their manifest.

| Mechanism | Best For | Responsibility |
| --- | --- | --- |
| Interface Hook | Pre/post validation or observation inside an open API lifecycle phase | Host API owns the primary business transaction outcome |
| Durable Event | Post-commit async reactions, retries, and cross-plugin workflows | Business commit and subscriber delivery are persisted separately |
| Provider Invocation | Model generation, streaming, token counting, and model listing | Constrained by `1flowbase.provider/v2` and Host egress context |

## Current Open Surface

### 6-Phase Interface Hooks (`model_definitions.create`)

The canonical open business interface hook entry point is `model_definitions.create` (`POST /api/console/settings/data-models/model-definitions`). Available lifecycle phases:

| Phase | Purpose | Plugin Boundary |
| --- | --- | --- |
| `Authorization` | Whether caller is permitted to proceed | Can add tighter restrictions; cannot override a core denial |
| `Admission` | Whether request meets organizational admission rules | Adds admission checks within Host contract |
| `Before` | Pre-execution validation | Reads permitted context and may veto (legacy adapter); cannot mutate payloads |
| `After` | Post-success callback | Observes success result; cannot convert core success into failure |
| `Failure` | Rejection or failure callback | Observes refusal/error; cannot rewrite failure into success |
| `Completion` | Final terminal observer | Observes completion state within bounded 1,000 ms observer budget |

### Contract-Driven Events

Plugins declare namespaced `contract_id`, exact `contract_version`, and bounded payload schemas. Deliveries run through PostgreSQL Outbox with independent claim, ACK, retry, and atomic `PluginData` upserts—requiring explicit per-contribution grants for both publishing and subscribing.

## Compatibility & Versioning

| Field | Meaning | Typical Value |
| --- | --- | --- |
| `manifest_version` | Manifest container format | `1` |
| `schema_version` | Manifest schema version | `1flowbase.plugin.manifest/v1` |
| `contract_version` | Host ↔ plugin execution protocol | `1flowbase.provider/v2` |
| `version` | Plugin release version | e.g. `0.1.0` |

Standard model providers continue to pair **manifest v1 + `1flowbase.provider/v2`**. Disabling or revoking a managed plugin preserves its durable backlog; re-enabling requires restoring the exact target revision and archive checksum without silently reassigning old deliveries to a newer release.

## Further Reading

- [Build a Model Provider Plugin](/docs/plugin-model-provider/)
- [Build an Auth Plugin (GitHub OAuth)](/docs/plugin-github-login/)
- [Request Architecture & Invocation Lifecycle](/docs/request-lifecycle/)
- [Plugin Composition & Event Delivery](/docs/plugin-composition/)
- [Managed Hook / Event SDK](https://github.com/taichuy/1flowbase/blob/2143c8d45676178b754376d6b8f4b552ad7a2b7d/api/crates/runtime-extension-sdk/README.md)
- [Provider Contract](https://github.com/taichuy/1flowbase/blob/2143c8d45676178b754376d6b8f4b552ad7a2b7d/api/crates/extension-contracts/src/provider_contract.rs)
