---
title: Example Prompts
slug: /platform/mcp/example-prompts
sidebar_position: 3
description: Prompts you can copy into your AI client to scope work, build workflows and check runs in appse ai.
---

Copy any prompt below into your AI client after you [connect](./connect.md). Change the app names, workflow names and record numbers to your own.

---

## Scope a project

For presales, sales and implementation teams who need to know what appse ai can connect to.

```text
Which ERP apps does appse ai support?
```

```text
What triggers does SAP Business One have in appse ai?
```

```text
Show me the fields needed for the Shopify "Create Order" action.
```

```text
Does appse ai have an action to create an invoice in Zoho Books? List what it needs.
```

---

## Build a workflow

For members whose role allows changes.

```text
Create a workflow that sends new Shopify orders to SAP Business One as sales orders.
```

```text
Open my workflow "Shopify Orders to SAP B1" and add a step that sends a Slack message when an order fails.
```

```text
Which credentials do I have for Shopify? Use the validated one in this workflow.
```

```text
List my active workflows that changed this week.
```

:::note
The AI client saves the workflow. It cannot run it. Open the workflow in appse ai to test and activate it.
:::

---

## Find why a run failed

```text
Why did the last run of "Shopify Orders to SAP B1" fail?
```

```text
Show me the failed runs of this workflow from last week.
```

```text
Which step took the longest in yesterday's run, and how many records did each step handle?
```

---

## Trace one record

Give an order number, invoice number, email address or id.

```text
Which runs of "Shopify Orders to SAP B1" touched order 10045?
```

```text
Find the runs that handled the invoice INV-2291 and give me a link to each one.
```

---

## Check how a workflow is doing

```text
How often did "Shopify Orders to SAP B1" fail this month?
```

```text
What is the usual run time of this workflow between 1 November and 30 November?
```

---

## Fix a workflow with real run data

This works only when your organization allows AI clients to read real run data. See [Real run data](./access-and-limits.md#real-run-data).

```text
In the last failed run, show me what the "Create Sales Order" step sent and received, then correct the mapping and save the workflow.
```
