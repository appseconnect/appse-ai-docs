---
title: Overview
slug: /platform/mcp/overview
sidebar_position: 1
description: What appse ai MCP is, who it is for, how it works and what it cannot do yet.
---

**appse ai MCP** lets you use appse ai from your own AI client, such as Claude, Claude Code, Cursor or VS Code. MCP (Model Context Protocol) is a standard way for an AI client to call a product's tools.

You add one address, sign in through the browser once, and then ask in plain words. The AI client can browse apps, build workflows and check runs for you, under your own login and role.

```text
https://mcp.appse.ai/mcp
```

---

## When to use it

| You want to | Ask your AI client |
| --- | --- |
| Scope a project | "Which ERPs does appse ai support? What triggers does SAP Business One have?" |
| Build a workflow | "Create a workflow that sends new Shopify orders to SAP Business One." |
| Find why a run failed | "Why did last night's order sync fail?" |
| Trace one record | "Which runs touched order 10045?" |
| Check reliability | "How often did this workflow fail this month?" |

See [Example prompts](./example-prompts.md) for more.

---

## How it works

1. You add the appse ai MCP address to your AI client.
2. The AI client opens your browser, and you sign in to appse ai.
3. You ask a question or give an instruction in plain words.
4. The AI client picks the right appse ai tool and calls it as you.
5. appse ai checks your organization and your role, then answers.

No API key or token is pasted into the AI client. Your role in appse ai decides what the AI client can do.

---

## What you can do

| Area | What the AI client can do |
| --- | --- |
| **Catalog** | List apps, and the actions, triggers and tools of each app |
| **Workflows** | List, read, create and save workflows |
| **Runs** | Browse run history, find runs by record, read a run summary and run statistics |
| **Run data** | Read what one step sent and received in one run, when your organization allows it |
| **Credentials** | List credentials by name. Secrets are never returned |

The full list is in the [Tools reference](./tools.md).

---

## Limitations

- **No running from the AI client.** You can build and save a workflow, but not run it or a single node.
- **No deleting, scheduling or publishing** a workflow from the AI client.
- **No creating or editing credentials.** Set them up in appse ai first, then use them in a workflow.
- **One login per person.** Shared logins, such as one login for a whole Slack channel, are not supported.
- **Remote connection only.** The server is hosted by appse ai. There is no local version to install.

---

## Get started

- [Connect your AI client](./connect.md)
- [Example prompts](./example-prompts.md)
- [Tools reference](./tools.md)
- [Access, limits and troubleshooting](./access-and-limits.md)
