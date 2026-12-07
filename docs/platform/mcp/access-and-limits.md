---
title: Access, Limits and Troubleshooting
slug: /platform/mcp/access-and-limits
sidebar_position: 5
description: How sign-in, roles, organizations and data access work in appse ai MCP, the request limit, and fixes for common problems.
---

appse ai MCP follows the same access rules as the appse ai product. There is one set of permissions to think about.

---

## Sign-in

- You sign in through the browser with your own appse ai account.
- No API key or token is pasted or stored in your AI client's settings.
- Connecting and listing the tools work without a sign-in. Using a tool needs one.

---

## Roles

| Role | Can do from an AI client |
| --- | --- |
| **Viewer** | Read the catalog, workflows, runs and credential names |
| **Editor** | Everything a Viewer can do, plus create and save workflows |
| **Owner** | Everything an Editor can do |

- A role change applies on your next request. You do not need to sign in again.
- When a member is removed or suspended, their next request is refused.

---

## Organizations

- If you are an active member of one organization, it is chosen for you.
- If you are an active member of several, name the one you want. The refusal message lists your organizations and their ids.
- If you name an organization you are not an active member of, the request is refused.
- Every answer covers only the organization in use.

---

## Real run data

Run summaries show numbers only: timings, record counts and the failed step. The values inside your records are hidden.

Reading what one step really sent and received is a separate tool, `get_node_data`.

- Your organization decides whether AI clients can read real run data.
- When it is turned off, the tool returns the reason and no values.
- It reads one step of one run at a time.

:::warning
Real run data can include personal or business data, which may fall under GDPR or DPDP. It is sent to the AI client you connected. Check your organization's data policy before you turn this on.
:::

---

## Request limit

Each person can make up to 120 requests a minute. Above that, the request is refused with a short wait and a "try again" message.

---

## Troubleshooting

| Problem | Cause | Fix |
| --- | --- | --- |
| The AI client cannot connect | The address is missing `/mcp` | Use the full address `https://mcp.appse.ai/mcp` |
| The browser sign-in does not open | The AI client has not started the sign-in | Use any appse ai tool, or reconnect the server in the client's MCP settings |
| The refusal says the request "needs an organization and you are an active member of more than one" | You belong to several organizations | Name one of the listed organizations and repeat the command |
| A save is refused | Your role is Viewer | Ask an organization owner to change your role |
| Every request is refused | Your membership was removed or suspended | Ask an organization owner to check your membership |
| "Try again" after many requests | You passed the request limit | Wait for the time shown, then repeat |
| `get_node_data` returns no values | Your organization has turned off real run data | Ask an organization owner, or open the run in appse ai |
| An operation is "not found" | The code is misspelt | Check the code with `list_operations` |
| The sign-in page appears again | The earlier sign-in can no longer be renewed | Sign in once more |

---

## Support

Need help? Contact our support team at [support@appseconnect.com](mailto:support@appseconnect.com)
