---
title: Search Marketplace Templates
slug: /platform/mcp/template-search
sidebar_position: 6
description: Search published Marketplace templates from your AI client by words, app and operation, and open a copy in appse ai.
draft: true
---

You can search published Marketplace templates from your AI client. Start from a template that already does the job, not from an empty workflow.

---

## What you can search by

| Search by | Example | Result |
| --- | --- | --- |
| **Words** | "orders" | Templates with those words in the title or description, in any letter case |
| **Apps** | Shopify and SAP Business One | Only templates that use every named app |
| **Operations** | Shopify **New Order**, SAP Business One **Create Sales Order** | Only templates that use every named action or trigger |

You can mix words, apps and operations. A template must match all of them.

---

## Example prompts

```text
Is there a template that creates SAP Business One sales orders from Shopify?
```

```text
Find templates about refunds that use Stripe.
```

```text
Show me the newest published templates.
```

---

## What each result shows

- Title, summary and publish date
- The apps it uses
- Each operation, and whether it is an action or a trigger
- The submitter's name and organization
- A link that opens a copy of the template in the editor, in your current organization

---

## Good to know

- Any role can search, including Viewer.
- Only published templates are returned. Templates in review are never shown.
- With no filter, templates are returned newest first, page by page.
- If nothing matches, you get an empty list. Ask the AI client to build the workflow from scratch.
- If an app or operation code is wrong, the message names the wrong value.
- The copy opens through the link. The AI client does not copy the template for you.
