# System Event Catalog

Use this catalog to identify system event IDs, payload structures, and trigger timings in 1flowbase. Available catalog entries depend on your deployment version, workspace permissions, and enabled plugins; inspect the live Event Catalog screen inside the console for runtime schemas and triggers.

## Understanding Events

An event records something that happened: the **Event ID** identifies the category, and the **Event Payload** describes the concrete occurrence. For example, `host.application.run.ended.v1` fires when an application run reaches a terminal state, with `status` distinguishing succeeded, failed, or cancelled outcomes.

Catalog availability indicates **selectable event definitions**—it does not mean an event has already fired or that subscribers exist.

| What to Inspect | Section |
| --- | --- |
| Application run start/end | [Application Runs](#application-runs) |
| Inbound messages & outbound delivery status | [Communication Events](#communication-events) |
| Credit reserve, settle, release, or charge | [Credit Notifications](#credit-notifications) |
| Data model commits & notifications | [Model Definitions](#model-definitions) |
| API invocations & Agent Logs hooks | [Interface Calls & Agent Logs](#interface-calls-and-agent-logs) |
| Runtime stream channels | [Runtime Event Streams](#runtime-event-streams) |

<a id="application-runs"></a>

## Application Runs

| Event ID | When It Fires | Typical Usage |
| --- | --- | --- |
| `host.application.run.started.v1` | After an application run enters `running` and commits | Track run start, correlate by `flow_run_id` |
| `host.application.run.ended.v1` | After an application run enters a terminal state and commits | Summarize runs or trigger post-run notifications |

Key fields: `workspace_id`, `application_id`, `flow_run_id`, `run_mode`, `status` (`succeeded` / `incomplete` / `failed` / `cancelled`), and `occurred_at`.

<a id="communication-events"></a>

## Communication Events

| Event ID | When It Fires | Typical Usage |
| --- | --- | --- |
| `system.communication.received` | When the platform receives an inbound message | Route downstream workflows by source, sender, conversation, or message body |
| `system.communication.send_result` | When an outbound message produces a delivery status | Track delivery (`accepted`, `failed`, `unknown`) via `result_kind` filters |

Note that `.accepted`, `.failed`, and `.unknown` in the UI catalog are filtered views over `system.communication.send_result.result_kind`, not three separate dispatches.

<a id="credit-notifications"></a>

## Credit Notifications

`credit.integration_notification` emits filtered sub-types via `payload.event_type`: `CreditReserved`, `CreditSettled`, `CreditReleased`, `CreditGranted`, `CreditCharged`, `CreditRefunded`, `CreditAdjusted`, `CreditChargeSettingChanged`, and `CreditCommandRejected`.

<a id="model-definitions"></a>

## Model Definitions

| Event ID | Meaning | Typical Usage |
| --- | --- | --- |
| `model_definition.committed` | Committed transaction fact for a data model definition change | Downstream schema sync after commit |
| `model_definition.integration_notification` | Optional integration notification for subscribers | Trigger external notifications |

<a id="interface-calls-and-agent-logs"></a>

## Interface Calls & Agent Logs

Supported HTTP/MCP operations expose `interface.<interface_id>.before` and `interface.<interface_id>.completion` entries:
- `before`: fired immediately before executing the interface (does not prove eventual success).
- `completion`: fired when the API call terminates (inspect result/error—completion does not imply business success).

Agent Logs ingestion/import endpoints also project `host.application.operation.<interface_id>.before` and `.completion` for application-scoped filtering.

Full interface catalog identifiers include:
- **Agent Logs & OTLP**: `application.logs.events.ingest`, `application.logs.otlp.traces.ingest`, `applications.logs.otlp.import`
- **Applications & Runtime Runs**: `application.native.runs.{create-async,execute-blocking,execute-stream}`, `applications.{create,update,delete,get,list}`, `applications.runtime.debug-runs.{create,stream.create,stream.subscribe}`, `applications.runtime.nodes.debug-runs.create`, `applications.runtime.callback-tasks.complete`, `applications.runtime.runs.{cancel,resume}`
- **Communications & Notifications**: `communications.binding.{get,update}`, `communications.management.{conversations.messages.list,messages.get,messages.list}`, `communications.messages.{list,retry}`, `notifications.instances.send`

<a id="runtime-event-streams"></a>

## Runtime Event Streams

- `runtime-event-required-stream` — Channel carrying required runtime events.
- `runtime-event-diagnostic-stream` — Channel carrying runtime diagnostics.
- `runtime-event-after-commit-stream` — Channel carrying post-commit events.

## Troubleshooting & Reliability Semantics

1. Locate the event in Event Catalog and inspect its live JSON Schema and scope (Workspace vs. System).
2. Trigger the action once and inspect recent activity + workflow run logs.
3. Distinguish **"published"**, **"claimed"**, and **"succeeded"**—lifecycle Outbox guarantees durable at-least-once delivery for authorized local handlers, whereas queue previews are ephemeral operational views.

See [Request, Plugin & Event Lifecycles](/docs/event-lifecycle/) for full hook, Outbox, ACK, and idempotency contracts.
