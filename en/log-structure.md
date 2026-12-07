# 3-Tier Session Log Schema Reference

This reference documents the PostgreSQL tables backing 1flowbase's **3-tier Agent Run Log** (`Tasks → Conversation Turns → Execution Trace Tree`) alongside internal runtime span and context projection tables. Read through supported console/API endpoints in production rather than mutating internal tables directly.

## Console View Mapping

| UI Surface | Primary Source Table(s) |
| --- | --- |
| Tier 1 — Task List | `application_run_log_tasks` |
| Tier 2 — Multi-Member Task Detail | `application_run_log_tasks.user_input` / `final_output` |
| Tier 2 — Single Run Conversation | `application_run_conversation_message_items` |
| Tier 3 — Execution Trace Tree | `application_run_trace_nodes` + `application_run_trace_node_contents` |
| Projection Status | `application_run_trace_projection_statuses` |

## Relationship Boundaries

- `application_run_log_tasks.id` reuses the anchor `flow_run_id` and references `application_run_log_summaries.flow_run_id`.
- `member_run_ids` (`uuid[]`) links all member runs belonging to a task; `parent_task_run_id` references parent task anchors in `flow_runs.id`.
- `application_run_trace_nodes.parent_trace_node_id` forms the visual hierarchy; `source_flow_run_id` / `source_trace_node_id` trace across sub-agent runs and tool callbacks.
- `invocation_count` increments per `generate` call; `compaction_count` increments per `compact` call.

## Core Schema Table Summary

| Table | Role | Primary Key | Key Columns |
| --- | --- | --- | --- |
| `application_conversations` | Conversation identity (`app + api_key + external_user + external_conversation_id`) | `id (uuid)` | `scope_id`, `application_id`, `external_conversation_id`, `client_protocol`, `client_thread_id` |
| `application_run_log_tasks` | Tier-1 task projection & aggregated token/node stats | `id (uuid)` | `member_run_ids`, `is_root`, `status`, `outcome`, `total_tokens`, `input_tokens`, `output_tokens`, `input_cache_hit_tokens`, `input_cache_hit_rate`, `invocation_count`, `compaction_count`, `tool_callback_count` |
| `application_run_log_summaries` | Single-run summary fed into task rollups | `flow_run_id (uuid)` | `log_conversation_id`, `log_task_run_id`, `parent_run_id`, `call_kind` (`generate` \| `compact` \| `count_tokens`), `status`, generated `invocation_count` / `compaction_count` |
| `application_run_conversation_message_items` | Tier-2 conversation turn items & raw `native_message` JSONB | `id (uuid)` | `flow_run_id`, `projection_version`, `display_sequence`, `source_kind` (`imported_context` \| `current_run`), `role`, `content`, `model`, `answer`, `native_message` |
| `application_run_trace_nodes` | Tier-3 hierarchical trace tree (LLM turns, tools, rounds, sub-agents) | `trace_node_id (uuid)` | `parent_trace_node_id`, `stable_locator`, `node_kind`, `order_key`, `node_type`, `status`, `duration_ms`, `metrics_payload`, `source_flow_run_id`, `parent_callback_task_id` |
| `application_run_trace_node_contents` | Trace payload details (prompts, tool args/results, raw responses) | `trace_node_id (uuid)` | `content_kind`, `payload (jsonb)`, `source_refs (jsonb)`, `flow_run_id` |
| `application_run_trace_projection_statuses` | Projection state (`pending`, `running`, `succeeded`, `failed`, `stale`, `partial`), watermark & retries | `(flow_run_id, projection_version)` | `source_watermark`, `attempt_count`, `last_error_code`, `retriable` |
| `flow_runs` | Authoritative workflow run record | `id (uuid)` | `application_id`, `flow_id`, `run_mode`, `status`, `input_payload`, `output_payload`, `log_context`, `external_trace_id` |
| `node_runs` | Per-node execution facts within a `flow_run` | `id (uuid)` | `flow_run_id`, `node_id`, `node_type`, `status`, `input_payload`, `output_payload`, `metrics_payload` |
| `flow_run_callback_tasks` | Client/external tool callback state bound to a `node_run` | `id (uuid)` | `callback_kind`, `status`, `request_payload`, `response_payload` |
| `flow_run_events` | Ordered per-run event sequence log | `id (uuid)` | `flow_run_id`, `sequence`, `event_type`, `payload` |
| `runtime_spans` | Fine-grained execution spans with parent hierarchy | `id (uuid)` | `flow_run_id`, `parent_span_id`, `kind`, `name`, `capability_id`, `input_ref`, `output_ref` |
| `runtime_context_projections` | Versioned prompt context snapshots across compactions & retries | `id (uuid)` | `llm_turn_span_id`, `projection_kind`, `transition_kind` (`initial` \| `append` \| `callback` \| `retry` \| `declared_compaction` \| `observed_replacement`), `actual_content_id` |
| `runtime_canonical_contents` | Content-addressed (`sha256:...`) deduplicated JSONB context storage | `id (uuid)` | `application_id`, `content_hash`, `content (jsonb)`, `byte_size` |
| `runtime_invocation_context_bindings` | Binds each execution span to its immutable `runtime_context_projections` row | `invocation_span_id (uuid)` | `context_version_id`, `flow_run_id`, `application_id` |

## Practical Query Guidelines

- Always query by indexed columns (`application_id`, `scope_id`, `is_root`, `created_at DESC, id DESC`, `flow_run_id`) to keep large log tables responsive.
- Check `application_run_trace_projection_statuses` before assuming a trace tree is complete (`partial` or `stale` indicates projection catch-up is still running).
- Never mutate `runtime_canonical_contents` or projection rows manually; rely on official API / Collector / OTLP ingestion paths to preserve referential integrity.
