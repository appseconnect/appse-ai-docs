---
title: "NetSuite RESTlets"
description: Step-by-step guide to set up NetSuite RESTlet credentials and run custom SuiteScript RESTlets from appse ai workflows.
slug: /app-integrations/netsuite-restlets/
---

**NetSuite RESTlets** are custom SuiteScript endpoints that you deploy in your own NetSuite account. With **appse ai**, you can call any RESTlet you've deployed — passing URL parameters and JSON payloads — and poll a RESTlet to start workflows when records change. Use it when the standard [NetSuite](/app-integrations/netsuite/) connector doesn't cover your custom records, business logic, or bulk operations.

---

## Key Features

- **Run Custom Business Logic** — Call your own SuiteScript RESTlets to run logic that the standard NetSuite REST API doesn't expose.
- **Read, Create & Update Through One Endpoint** — Call a RESTlet's GET, POST, or PUT function from a single action, with URL parameters and a JSON request body.
- **Custom Record Support** — Work with custom records, custom fields, and saved searches through the SuiteScript your team already maintains.
- **Change-Based Triggers** — Poll a RESTlet for records changed since the last run, and start a workflow for each new or updated record.
- **OAuth 2.0 Security** — Connect over OAuth 2.0 (Authorization Code Grant) with the RESTlets scope, using the same Integration record setup as the NetSuite connector.

---

## Setup Credential

NetSuite RESTlets authenticate over **OAuth 2.0 (Authorization Code Grant)**. First you register an Integration record in NetSuite, then you connect it in appse ai.

:::tip
If you've already set up an Integration record for the [NetSuite](/app-integrations/netsuite/) connector with the **RESTLETS** scope checked, you can reuse its Client ID and Client Secret.
:::

### Required Fields

| Field               | Description                                                                                               |
| ------------------- | --------------------------------------------------------------------------------------------------------- |
| Connection Name     | A name to help you identify this connection                                                               |
| NetSuite Account ID | Your NetSuite account ID, found in the URL when you're logged in, or under Setup → Company → Company Information |
| Client ID           | The Consumer Key generated from your NetSuite Integration record                                          |
| Client Secret       | The Consumer Secret generated from your NetSuite Integration record                                       |

:::info
The role of the NetSuite user who completes authorization must have the **Log in using OAuth 2.0 Access Tokens** and **RESTlets** permissions. That role must also have permission for the records your RESTlet scripts read or write.
:::

---

### Step-by-Step Guide

#### 1. Create an Integration Record in NetSuite

Log in to NetSuite and go to **Setup → Integrations → Manage Integrations → New**.

<img src="/img/credentials/netsuite-restlets/oauthclient.png" alt="appse ai NetSuite RESTlets - Setup, Integrations, Manage Integrations navigation" width="700"/>

<br/>

#### 2. Add Basic Details

Give the integration record a **Name** and **Description**, and set **State** to **Enabled**.

<img src="/img/credentials/netsuite-restlets/basicoauthdetails.png" alt="appse ai NetSuite RESTlets - Integration record name and state" width="700"/>

<br/>

#### 3. Configure OAuth 2.0

Scroll to the **OAuth 2.0** section and:

1. Check **Authorization Code Grant**.
2. Paste the **Redirect URI**. Copy it from the Callback URL shown on the appse ai NetSuite RESTlet credential form (e.g. `https://embedded-ui.appse.ai/oauth-callback.html`).
3. Under **Scope**, check **RESTLETS**. You can also check **REST Web Services** to share this record with the NetSuite connector.

<img src="/img/credentials/netsuite-restlets/oauth-config.png" alt="appse ai NetSuite RESTlets - OAuth 2.0 redirect URI and RESTlets scope configuration" width="700"/>

<br/>

Click **Save**.

#### 4. Copy the Client Credentials

NetSuite shows the **Consumer Key / Client ID** and **Consumer Secret / Client Secret** only once, right after you save. Copy both and store them securely.

<img src="/img/credentials/netsuite-restlets/oauth-credentials.png" alt="appse ai NetSuite RESTlets - Consumer Key and Consumer Secret displayed after saving" width="700"/>

<br/>

:::warning
NetSuite can't show the Client Secret again. If you lose it, reset the credentials on the Integration record to generate a new pair.
:::

#### 5. Enter Credentials in appse ai

Return to **appse ai**, open the NetSuite RESTlet **Configure Credentials** form, and fill in:

- **Connection Name**
- **NetSuite Account ID** (e.g. `3639476-sb2`)
- **Client ID** and **Client Secret** from Step 4

Click **Save & Authorize** and sign in to NetSuite to complete the connection.

<img src="/img/credentials/netsuite-restlets/credential-configure.png" alt="appse ai NetSuite RESTlets - Configure Credentials form with Account ID, Client ID, and Client Secret" width="400"/>

---

## Before You Start: Script and Deployment IDs

Every action and trigger needs two values to identify the RESTlet to call:

| Field             | Where to find it                                                                                                    |
| ----------------- | ------------------------------------------------------------------------------------------------------------------- |
| **Script ID**     | **Customization → Scripting → Scripts** → open your RESTlet. Use its internal ID or its script ID (`customscript_...`). |
| **Deployment ID** | The **Deployments** tab on the same script, or **Customization → Scripting → Script Deployments**. Use the internal ID or the deployment ID (`customdeploy_...`). It's usually `1` for the first deployment. |

:::info
Set the script deployment's **Status** to **Released**, and make sure the authorizing user's role is included in its **Audience**. Otherwise NetSuite rejects the call.
:::

---

## Triggers

Here is the list of available triggers in NetSuite RESTlets.

| Trigger                     | Description                                                                                                  |
| --------------------------- | ------------------------------------------------------------------------------------------------------------ |
| **RESTlet records changed** | Polls your RESTlet's GET function and triggers for each record whose **Since field** is newer than the last run. |

### How the Trigger Works

On every poll, appse ai calls your RESTlet's `get` function with the **Since field** name as a URL parameter and the last watermark as its value (e.g. `&lastmodifieddate=2025-05-30T10:00:00`). After each run, the watermark moves forward to the latest value returned.

| Field                | Description                                                                                                      |
| -------------------- | ---------------------------------------------------------------------------------------------------------------- |
| **Script ID**        | Internal ID or script ID of the RESTlet.                                                                         |
| **Deployment ID**    | Internal ID or deployment ID of the script deployment.                                                           |
| **Since field name** | The datetime field used as the polling watermark. Defaults to `lastmodifieddate`.                                |
| **Fetch data since** | The start timestamp for the first poll, in your account's timezone (e.g. `2025-05-30T10:00:00`). Changing it doesn't affect an active workflow. |
| **Query parameters** | Optional extra key/value URL parameters, read from the `requestParams` argument of your RESTlet's `get` function. |

:::warning
To work with this trigger, your RESTlet must:

- Return a **JSON array** of records.
- Filter on the Since field parameter, returning only records where the field is greater than the value sent.
- Include the same Since field, holding a datetime, on **every** record it returns.
:::

---

## Actions

Here is the list of available actions in NetSuite RESTlets. Each action calls the matching function (`get`, `post`, or `put`) in your RESTlet script.

| Action                   | Description                                                                                             |
| ------------------------ | ------------------------------------------------------------------------------------------------------- |
| **Run a RESTlet (GET)**  | Runs your RESTlet's GET function, with optional URL parameters. Use it to read or look up data.          |
| **Run a RESTlet (POST)** | Runs your RESTlet's POST function with a JSON payload. Use it to create records or run custom logic.     |
| **Run a RESTlet (PUT)**  | Runs your RESTlet's PUT function with a JSON payload. Use it to update existing records.                 |

### Action Fields

| Field                    | Applies to      | Description                                                                                                   |
| ------------------------ | --------------- | ------------------------------------------------------------------------------------------------------------- |
| **Script ID**            | GET, POST, PUT  | Internal ID or script ID (`customscript_...`) of the RESTlet. Required.                                        |
| **Deployment ID**        | GET, POST, PUT  | Internal ID or deployment ID (`customdeploy_...`) of the script deployment. Defaults to `1`. Required.         |
| **Query parameters**     | GET, POST, PUT  | Optional extra key/value pairs added to the request URL (e.g. key `id`, value `123`). In a GET function, read them from the `requestParams` argument. |
| **Request body (JSON)**  | POST, PUT       | The JSON object your SuiteScript expects, e.g. `{"orderId":"123","custbody_aec_order_id":"A-1001"}`. It arrives as the `requestBody` argument. |

:::note
Requests are sent with `Content-Type: application/json`, and the response is parsed as JSON. Make sure your RESTlet returns a JSON object or array so you can map its output in later workflow steps.
:::

---

## Support

Contact the support team at [support@appseconnect.com](mailto:support@appseconnect.com).
