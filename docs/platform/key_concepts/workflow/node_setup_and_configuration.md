---
title: Node Setup and Configuration
sidebar_position: 2
description: Learn the basics of all the steps involved in configuring any node.
slug: platform/key-concepts/workflow/node-setup-and-configuration
---

# Node Setup and Configuration

The Node Setup and Configuration guide outlines the process for adding, configuring, and testing nodes in a workflow. It covers selecting a node, configuring credentials and actions, setting necessary parameters, testing the setup, and reviewing the output to ensure everything is set up correctly before proceeding.


## 1. Select the Node
Begin by choosing a node to add to your workflow. This can be an app or an action. The available nodes are categorized for easy navigation. You can find the most popular apps and actions at the top, like SAP, Zoho CRM, Google Sheets, etc.

<img src="\img\platform\key-concepts\workflow\node-setup-and-configuration\selection-screen.jpeg" alt="appse ai selection screen" width="700"/>

---

## 2. Select Credentials and Actions
After selecting a node, you need to configure it with the appropriate credentials and actions.
- Choose the account to use for the selected app (e.g., SAP Business One account).
- Select the action event for the node, such as creating a new item or fetching data.

<img src="\img\platform\key-concepts\workflow\node-setup-and-configuration\credential-screen-selected.jpeg" alt="appse ai credentials screen" width="700"/>

---

## 3. Configure the Node
The **Configure** step has two tabs: **Parameters** and **Settings**.

### 3a. Parameters
Configure the selected action by setting necessary parameters and options.
- Provide filters or limits for the data you need (e.g., limit the number of records, specify date/time filters).
- You can also select specific fields that you want to fetch (e.g., ItemCode, ItemName, etc.).

<img src="\img\platform\key-concepts\workflow\node-setup-and-configuration\configure-screen.jpeg" alt="appse ai configure screen" width="700"/>

### 3b. Settings
The **Settings** tab controls how the node behaves when it runs. These settings apply only to this node. This section covers **Always output data** and **On error**.

<img src="\img\platform\key-concepts\workflow\node-setup-and-configuration\settings-on-error-options.png" alt="appse ai On error dropdown options" width="700"/>

#### Always output data
**Always output data** returns one output record for every input record, even when an input record gets an empty response.

- **Off** (default): input records with an empty response produce no output. If every response is empty, the node shows **0 records**.
- **On**: each empty response appears as an empty object (`{}`) in its place, so output records stay in the same order as input records. For example, if 5 records go in and only 3 get a response, the node shows **5 records**, and the other 2 are `{}`.

#### On error
**On error** decides what happens when the node fails. Choose one of two options:

| Option | What happens | What the next node receives |
|---|---|---|
| **Stop workflow** (default) | If every record fails, the run stops at this node. No later node in this connected branch runs. | Nothing. The branch ends here. |
| **Continue (using error output)** | The run always continues to the next node, even if every record fails. | All records: successful records with their normal output, and failed records with their error message. |

:::info Partial failures with Stop workflow
**Stop workflow** stops the branch only when all records fail. If even one record succeeds, the run carries on to the next node with the successful records. The failed records do not go to the next node, but they are not lost: they are shown with their error messages in the run's [Execution History](/platform/key-concepts/execution-history).
:::

**When to use each option:**
- **Stop workflow**: when later steps depend on this node's output and should not run if it fails completely. For example, don't create invoices if no orders were fetched.
- **Continue (using error output)**: when you want to handle failures inside the workflow. For example, add a [Filter](/platform/key-concepts/nodes/built-in/filter) or [Decision](/platform/key-concepts/nodes/built-in/decision) node after this node to send failed records to a notification or retry path, and successful records on to the next step.

---

## 4. Run Step
After configuring the node, you can manually trigger the action to test if everything is set up correctly.
- If the test is successful, you'll see the output and can move on to the next step in the workflow.

<img src="\img\platform\key-concepts\workflow\node-setup-and-configuration\output-screen.jpeg" alt="appse ai output screen" width="700"/>

---

## 5. View Output and Continue
Once the action has run, you'll see the output in a table format with the fetched data (e.g., ItemCode, ItemName).
- If you're satisfied with the results, click "Continue" to finalize the setup.