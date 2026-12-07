---
title: Connect Your AI Client
slug: /platform/mcp/connect
sidebar_position: 2
description: Add the appse ai MCP address to Claude, Claude Code, Cursor or VS Code and sign in through the browser.
---

Connecting takes one address and one browser sign-in. You need an appse ai account that is an active member of at least one organization.

```text
https://mcp.appse.ai/mcp
```

:::tip
Open [mcp.appse.ai](https://mcp.appse.ai) in a browser to copy a ready-made prompt. Paste it into your AI agent and it adds the server for you.
:::

---

## Step 1: Add the server

Pick your AI client.

### Claude

1. Open **Settings → Connectors**.
2. Select **Add custom connector**.
3. Enter the name `appse ai` and the address `https://mcp.appse.ai/mcp`.
4. Select **Add**, then **Connect**.

:::note
On Claude Team and Enterprise plans, an organization owner may need to add the custom connector before members can connect.
:::

### Claude Code

```bash
claude mcp add --transport http appse-ai https://mcp.appse.ai/mcp
```

Then type `/mcp` in Claude Code and choose **appse-ai** to sign in.

### Cursor

Add this to `.cursor/mcp.json` in your project, or to `~/.cursor/mcp.json` for every project:

```json
{
  "mcpServers": {
    "appse-ai": {
      "url": "https://mcp.appse.ai/mcp"
    }
  }
}
```

### VS Code

Add this to `.vscode/mcp.json` in your workspace:

```json
{
  "servers": {
    "appse-ai": {
      "type": "http",
      "url": "https://mcp.appse.ai/mcp"
    }
  }
}
```

---

## Step 2: Sign in

1. Use any appse ai tool, for example ask "list my appse ai workflows".
2. Your browser opens the appse ai sign-in page.
3. Sign in with your appse ai account.
4. Go back to your AI client. It is now connected.

Your AI client renews the sign-in in the background. If it can no longer renew, the browser sign-in appears once more.

---

## Step 3: Pick your organization

- **One organization:** it is chosen for you.
- **Several organizations:** the first command that needs one is refused, with a list of your organizations and their ids. Name one and repeat the command.

```text
Use the organization "Acme Retail" and list my workflows.
```

:::note
Switching organization in the appse ai browser tab does not change the organization in your AI client. Name the organization in the AI client instead.
:::

---

## Check that it works

Ask your AI client:

```text
Which apps does appse ai support for e-commerce?
```

You should get a list of apps with their names and descriptions. If not, see [Troubleshooting](./access-and-limits.md#troubleshooting).
