---
title: Tools Reference
slug: /platform/mcp/tools
sidebar_position: 4
description: The tools appse ai MCP offers to an AI client, what each one does and what it needs.
---

appse ai MCP offers 14 tools. Your AI client picks the right one from what you ask, so you rarely need to name a tool yourself. This page helps you know what is possible.

To see the live list, open your AI client's MCP settings, or ask it: "Which appse ai tools do you have?"

---

## Catalog

Browse what appse ai can connect to. No organization is needed.

| Tool | What it does | Main inputs |
| --- | --- | --- |
| `list_apps` | Lists active apps with code, name and description | `category`, `search` (both optional) |
| `list_operations` | Lists one type of operation for an app: action, trigger or tool | `app_code`, `type`, `search`, `page` |
| `get_operation_detail` | Returns the parameters of one operation and its release stage | `app_code`, `operation_code` |

- Each operation shows its release stage.
- Preview-only operations are hidden unless you ask to include them.
- Catalog answers never contain credentials or customer data.

---

## Workflows

| Tool | What it does | Main inputs |
| --- | --- | --- |
| `list_organizations` | Lists the organizations you belong to, with your role and status in each | none |
| `list_workflows` | Lists an organization's workflows: id, name, active or not, last changed | `org_id`, `search`, `active_only`, `page`, `page_size` |
| `get_workflow` | Returns one workflow with its nodes, connections and details | `workflow_id` |
| `create_workflow` | Creates a new empty workflow | `org_id` (optional) |
| `save_workflow` | Replaces a workflow's full flow with the one provided | `workflow_id`, `flow_json` |

- `list_workflows` returns names and ids, not full workflow definitions. It returns 20 per page by default.
- `create_workflow` and `save_workflow` need a role that allows changes.
- `save_workflow` replaces the whole flow. The AI client reads the workflow first, changes it, then saves it.

---

## Runs

| Tool | What it does | Main inputs |
| --- | --- | --- |
| `list_executions` | Browses one workflow's past runs, newest first | `workflow_id`, `status`, `from_date`, `to_date`, `page`, `page_size` |
| `find_runs_by_record` | Finds the runs of one workflow that touched a record, with a link to each run | `term`, `workflow_id` |
| `get_execution_summary` | Returns one run's outcome and per-step numbers: timings, record counts, the failed step | `execution_id` |
| `get_execution_stats` | Returns run count, failure rate, and median and p95 run time for one workflow | `workflow_id`, `from_date`, `to_date` |
| `get_node_data` | Returns what one step sent and received in one run | `workflow_id`, `execution_id`, `node_id` |

- `status` is `failed` or `success`. Dates use the ISO-8601 format, for example `2026-11-30`.
- `list_executions` returns 10 runs per page by default.
- `find_runs_by_record` matches the whole term, in any letter case. It returns the run, the step, the time and a link, not the record itself.
- `get_execution_summary` shows numbers only. The values inside your records are hidden.
- `get_node_data` works only when your organization allows it. See [Real run data](./access-and-limits.md#real-run-data).
- p95 is the time that 95 out of 100 runs finish within.

---

## Credentials

| Tool | What it does | Main inputs |
| --- | --- | --- |
| `list_credentials` | Lists an organization's credentials: name, app, type, validated or not, last changed | `org_id` (optional) |

- Secrets, tokens and connection details are never returned.
- Credentials cannot be created or edited from an AI client.

---

## Which tools need which role

| Tool group | Viewer | Roles that allow changes |
| --- | --- | --- |
| Catalog | Yes | Yes |
| Read workflows, runs and credentials | Yes | Yes |
| `create_workflow`, `save_workflow` | No | Yes |
