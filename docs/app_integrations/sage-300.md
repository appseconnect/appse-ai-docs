---
title: "Sage 300"
slug: /app-integrations/sage-300
description: Step-by-step guide to set up Sage 300 credentials with the on-premises agent and automate ERP workflows in appse ai.
---

import Tabs from '@theme/Tabs';
import TabItem from '@theme/TabItem';
import EnableImagePreview from '@site/src/components/EnableImagePreview';

<EnableImagePreview />

Sage 300 is an enterprise resource planning (ERP) solution for mid-market businesses, covering accounts receivable, inventory control, and order entry. With appse ai, you can connect to your Sage 300 system, react to new and changed customers, items, stock, orders, and invoices, create or update customers and ship-to addresses, and create sales orders — without writing OData, REST, or SQL.

The integration uses two connections to your Sage 300 system:

- **Sage 300 Web API** — runs the actions and reads full records.
- **Company database (SQL Server)** — read-only. Triggers use it to find records that changed.

:::important
Sage 300 normally runs inside your own network with no public access. This integration therefore **requires an on-premises agent** installed on a machine that can reach both your Sage 300 Web API server and your Sage 300 database server. Every call is relayed through that agent.
:::

---

## Prerequisites

- An **on-premises agent** installed and **online**, with the `sage300` plugin. Follow the [On-Prem Connector setup guide](/platform/key-concepts/on-premise-agent/on-premise-agent-setup) if you have not set one up yet.
- The agent machine can reach the Sage 300 Web API server over the network.
- The agent machine can reach the SQL Server that stores your Sage 300 company data.
- A Sage 300 user with Web API access to the **AR** (Accounts Receivable), **IC** (Inventory Control), and **OE** (Order Entry) modules. We recommend a dedicated integration user.
- A **read-only SQL Server login** for the company database, created by your database administrator. Give it the `db_datareader` role. This is not your Sage 300 user. appse ai only reads data; it never changes it.

---

## Setup Credential

Follow the steps below to quickly set up your credential.

### Required Fields

You'll need to provide:

| Field            | Description                                                                 |
| ---------------- | --------------------------------------------------------------------------- |
| Connection Name  | A name to identify the connection                                           |
| On-Prem Connector | The online agent that can reach your Sage 300 server                       |
| Server URL       | Address of the server where the Sage 300 Web API runs                       |
| Tenant ID        | Sage tenant token. Default is `-`                                           |
| Company ID       | The Sage 300 company ID                                                     |
| User name        | Your Sage 300 user ID                                                       |
| Password         | The password for that Sage 300 user                                         |
| Database server  | The SQL Server that stores your Sage 300 company data                       |
| Database name    | The name of the database that stores this company's data                    |
| Database user name | A read-only SQL Server login (not your Sage 300 user)                     |
| Database password | The password for that database login                                       |

The API version is not asked. Sage 300 exposes only `v1.0`, and appse ai sets it for you.

---

### Step-by-Step Guide

##### 1. Add Connection Name

- Enter a user-friendly name to identify this connection (e.g., `Sage 300 Production`, `Sage 300 SAMINC`).
- This is only for reference within the appse ai platform.

---

##### 2. Select an On-Prem Connector

- Go to the **Credentials** page, click **Add Credentials**, and choose **Sage 300**.
- Select **Sage 300 connection (on-premises agent)**.
- Pick an active agent from the **On-Prem Connector** dropdown. The agent must be online before you can save.
  <img src="/img/credentials/sage-300/sage-300-cred-select-connector.jpg" alt="appse ai Sage 300 Credential - Select On-Prem Connector" width="700" />

---

##### 3. Enter Your Server URL

- Enter the address of the server where the Sage 300 Web API runs, **without** `/Sage300WebApi` at the end.
- Add a port only if your server uses one.
- An internal hostname or IP is fine — the agent resolves it from inside your network.

> **Example**: `http://itsl-sage`, `https://sage-srv`, or `http://sage-srv:8080`

- To check the value, open the following address in a browser on the agent machine. The Web API page should load:

  ```
  {Server URL}/Sage300WebApi/
  ```

  <img src="/img/credentials/sage-300/sage-300-cred-web-api-page.jpg" alt="appse ai Sage 300 Web API - Landing Page" width="700" />

---

##### 4. Set the Tenant ID

- Leave the default value `-` for a standard on-premises Sage 300.
- Change it only if your Web API is set up with named tenants.

> **Example**: `-`

---

##### 5. Find Your Company ID

- Open this address in a browser:

  ```
  {Server URL}/Sage300WebApi/v1.0/-/Companies
  ```

- Copy the **Id** of your company. Use the company ID, **not** the company name.
- Sage shows the ID padded with spaces (`"SAMINC  "`). Do not copy the trailing spaces.
  <img src="/img/credentials/sage-300/sage-300-cred-company-id.jpg" alt="appse ai Sage 300 Web API - Find Company ID" width="700" />

> **Example**: `SAMINC`

:::caution
A wrong Company ID that still exists **will not fail validation**. appse ai will read and write against that other company. Double-check the value before you save.
:::

---

##### 6. Enter Your Sage 300 Credentials

- Provide the **User name** and **Password** you use to sign in to Sage 300. The Web API uses the same user ID and password.
- The user needs access to the modules you plan to use (AR, IC, OE).
- The password is stored encrypted.

> **Example**: `ADMIN`

---

##### 7. Find Your Database Server and Database Name

- On the Sage server, open **Sage 300 Database Setup**.
- Select your company and click **Edit**.
- Copy the **Server Name** into **Database server**.
- Copy the **Database Name** into **Database name**. It is often the same as the Company ID, but not always.
  <img src="/img/credentials/sage-300/sage-300-cred-database-setup.jpg" alt="appse ai Sage 300 Database Setup - Server Name and Database Name" width="700" />

> **Example**: Database server `ITSL-SAGE`, Database name `SAGE`

- If the server has an instance name, write it as `ITSL-SAGE\SQLEXPRESS`.
- If your database administrator says the server uses a port other than `1433`, add it after a comma, for example `ITSL-SAGE,1435`.

---

##### 8. Enter Your Database Login

- Ask your database administrator to create a SQL Server login for appse ai with the `db_datareader` role on the company database.
- Enter it as **Database user name** and **Database password**. For example, `appse_reader`.
- The password is stored encrypted.

:::note
Database access is read-only. The login is a SQL Server login, not a Windows sign-in, and it is separate from your Sage 300 user.
:::

---

##### 9. Save and Authorize

- Once you've filled in all the required fields, click **"Save"** to verify your setup.
- appse ai asks the agent to run two checks:
  1. `GET CS/CSCompanyProfile` on the Web API. This checks that the host is reachable, the tenant and company are valid, and the user name and password work.
  2. A sign-in to the company database, reading one row of the company profile table. This checks the database login.
- If successful, your credential will show a "✓" icon. Now you can use this application for your integrations.
  <img src="/img/credentials/sage-300/sage-300-cred-save-authorize.jpg" alt="appse ai Sage 300 Credential - Save and Authorize" width="700" />
- If it fails, you will see a "!" icon with an error message. Common issues include:

| Message | Cause |
|---------|-------|
| **Agent ID is required** | No agent selected, or no agent is online. |
| **Gateway returned …** / **gateway unreachable** | The request never reached the agent. Check that the agent is running and connected. |
| **401** — authentication error | Wrong user name or password, or the user has no Web API access. |
| **404** | Wrong Company ID or Tenant ID — the path resolves to nothing. |
| **Connection error** | Server URL is wrong or not reachable **from the agent machine**. |
| **The database rejected the database user name or database password** | Wrong database login. |
| **The database user name cannot read the company data** | The login has no read access. Ask your database administrator for the `db_datareader` role. |
| **Database name '…' was not found, or the database user name has no access to it** | Wrong database name, or the login cannot open it. |
| **Database name '…' is not a Sage 300 company database** | The database has no Sage 300 company tables. Check the name in Sage 300 Database Setup. |
| **Database server '…' was not reached** | Wrong server name, or the agent machine cannot reach the database server. |

---

## Triggers and Actions

Every application has a pre-defined set of triggers and actions that allow users to perform application-specific activities within the platform. Here is a list of all triggers and actions available.

<Tabs>
  <TabItem value="triggers" label="Triggers">

### Triggers

All five triggers work the same way. They find records that changed in your Sage 300 company database, then hand each one to your workflow.

:::note
Sage 300 stores no "created" time. It only stores the last date and time a record was changed. So every trigger fires when a record is **created or changed**. In your workflow, look the record up in the target app by its key, then create it or update it.
:::

#### How Triggers Work

1. appse ai asks the agent to run a read-only query on your Sage 300 company database.
2. The query returns the keys of records changed since the last poll, **oldest first**.
3. For customers, items, orders, and invoices, the agent reads those records from the Web API. You get Web API field names and child lines (for example, order lines).
4. For stock, the agent returns the database values as they are.
5. Every record carries a `__cursor`. appse ai saves the largest one and starts the next poll from there.

**The cursor** is one 16-digit number — the change date followed by the change time.

| Part | Value | Meaning |
|------|-------|---------|
| Date | `20261207` | 7 December 2026 |
| Time | `10014963` | 10:01:49.63 |
| Cursor | `2026120710014963` | Both together |

##### Configuration Fields (all triggers)

| Field | Description |
|-------|-------------|
| Fetch … since | The date to start from on the first poll. (e.g., `2026-12-01`) Leave blank to start from today. Use an earlier date to load history. |
| Page size | The number of records to fetch per poll, from `1` to `100`. (default: `10`) |

**What the first poll does with "Fetch … since"**

| You enter | First poll starts at |
|-----------|----------------------|
| Blank | The start of today |
| A date, e.g. `2026-12-01` | The start of that day (UTC). A time you pick is ignored |

:::note
**Fetch … since** is read **once**, before you activate the workflow. After each automatic run the workflow replaces it with its own cursor, so changing it later has no effect. Manual and resync runs do not advance it.
:::

:::tip
Keep **Page size** small for invoices and orders. Each record comes with its full lines, so a page can be large. A page also costs one Web API call for every 10 records.
:::

---

#### Customer created or updated

The **Customer created or updated** trigger fires when an A/R customer is created or changed in Sage 300. It is built for eCommerce and CRM customer sync.

##### Select Credentials and Action Events

Once you've configured your Sage 300 credential, select it from the dropdown and click **Continue**.

<img src="/img/credentials/sage-300/sage-300-trigger-customer-select-credential.jpg" alt="appse ai Sage 300 Customer created or updated - Select Credentials and Action Events" width="700" />

---

##### Configuration Fields

| Field | Description |
|-------|-------------|
| Fetch customers since | The date to start from on the first poll. (e.g., `2026-12-01`) Leave blank to start from today. |
| Page size | Customers to fetch per poll, from `1` to `100`. (default: `10`) |

Click on **Continue**, then **Run** node.

---

##### Example Configuration

<img src="/img/credentials/sage-300/sage-300-trigger-customer-config.jpg" alt="Sage 300 Customer created or updated - Example Configuration" width="700" />

---

##### Which Customers Fire

Every A/R customer. There is no extra condition.

---

##### Output Schema

Each workflow item is one Sage 300 `ARCustomers` record. Common fields include:

- `CustomerNumber` — Customer code (the record key)
- `CustomerName` — Customer name
- `GroupCode` — A/R customer group
- `Status` — Active or Inactive
- `Email`, `PhoneNumber` — Contact details
- `CustomerOptionalFieldValues` — Optional field values, returned inline
- `__cursor` — Poll position. Ignore it in your mappings.

---

##### Result

```json
[
  {
    "CustomerNumber": "WEB-1001",
    "CustomerName": "Northwind Traders",
    "GroupCode": "ECOM",
    "Status": "Active",
    "Email": "orders@northwind.example",
    "PhoneNumber": "555-0100",
    "CustomerOptionalFieldValues": [],
    "__cursor": "2026120710014963"
  }
]
```

---

#### Web item created or updated

The **Web item created or updated** trigger fires when an inventory item **published to your web store** is created or changed in Sage 300. It is built for eCommerce catalogue sync.

##### Select Credentials and Action Events

Once you've configured your Sage 300 credential, select it from the dropdown and click **Continue**.

<img src="/img/credentials/sage-300/sage-300-trigger-web-item-select-credential.jpg" alt="appse ai Sage 300 Web item created or updated - Select Credentials and Action Events" width="700" />

---

##### Configuration Fields

| Field | Description |
|-------|-------------|
| Fetch items since | The date to start from on the first poll. (e.g., `2026-12-01`) Leave blank to start from today. |
| Page size | Items to fetch per poll, from `1` to `100`. (default: `10`) |

Click on **Continue**, then **Run** node.

---

##### Example Configuration

<img src="/img/credentials/sage-300/sage-300-trigger-web-item-config.jpg" alt="Sage 300 Web item created or updated - Example Configuration" width="700" />

---

##### Which Items Fire

Only items with **Allow in Web Store** switched on. Switch it on for the item in Sage 300 to include it.

---

##### Output Schema

Each workflow item is one Sage 300 `ICItems` record. Common fields include:

- `ItemNumber` — Item number with separators, e.g. `A1-103-0`
- `UnformattedItemNumber` — Same number with separators removed (the record key)
- `Description` — Item description
- `Category` — I/C category code
- `AllowItemInWebStore` — Web-store flag
- `ItemOptionalFields` — Optional field values, returned inline
- `__cursor` — Poll position. Ignore it in your mappings.

An item record has over 100 fields. Map only the ones you need.

---

##### Result

```json
[
  {
    "ItemNumber": "A1-103-0",
    "UnformattedItemNumber": "A1103",
    "Description": "Desk Lamp, Black",
    "Category": "LIGHT",
    "AllowItemInWebStore": true,
    "ItemOptionalFields": [],
    "__cursor": "2026120710014963"
  }
]
```

---

#### Item quantity on hand changed

The **Item quantity on hand changed** trigger fires when the stock of a web-store item changes at a warehouse. Any stock transaction can fire it — receipts, adjustments, shipments, and transfers. It fires **once for each item and warehouse** that changed, with the current quantity on hand.

##### Select Credentials and Action Events

Once you've configured your Sage 300 credential, select it from the dropdown and click **Continue**.

<img src="/img/credentials/sage-300/sage-300-trigger-stock-select-credential.jpg" alt="appse ai Sage 300 Item quantity on hand changed - Select Credentials and Action Events" width="700" />

---

##### Configuration Fields

| Field | Description |
|-------|-------------|
| Fetch stock changes since | The date to start from on the first poll. (e.g., `2026-12-01`) Leave blank to start from today. |
| Page size | Stock changes to fetch per poll, from `1` to `100`. (default: `10`) |
| Warehouses | Optional. Warehouse codes separated by commas, for example `1,2`. Leave blank for every warehouse. |

:::note
**Warehouses** uses the location codes from Sage 300 (**Inventory Control** → **I/C Setup** → **Locations**). Upper or lower case both work. Filtering by item is not supported — filter items in your workflow.
:::

Click on **Continue**, then **Run** node.

---

##### Example Configuration

<img src="/img/credentials/sage-300/sage-300-trigger-stock-config.jpg" alt="Sage 300 Item quantity on hand changed - Example Configuration" width="700" />

---

##### Which Stock Changes Fire

Only items with **Allow in Web Store** switched on, at the warehouses you list (or at every warehouse if you leave the field blank).

---

##### Output Schema

Stock has no single Web API field for quantity, so this trigger returns database values directly:

- `ItemNumber` — Formatted item number, e.g. `A1-103`
- `UnformattedItemNumber` — Item number without separators
- `Location` — Warehouse code
- `QuantityOnHand` — Quantity on hand. Includes receipts, adjustments, and shipments not yet costed, so it is right before day-end costing runs.
- `__cursor` — Poll position. Ignore it in your mappings.

---

##### Result

```json
[
  {
    "ItemNumber": "A1-103",
    "UnformattedItemNumber": "A1103",
    "Location": "1",
    "QuantityOnHand": 250,
    "__cursor": "2026120710014963"
  }
]
```

---

#### Order created or updated

The **Order created or updated** trigger fires when a sales order that holds another app's order ID is created or changed in Sage 300. Use it to send order status back to your online store, marketplace, or EDI partner. It returns the whole order with its lines.

##### Select Credentials and Action Events

Once you've configured your Sage 300 credential, select it from the dropdown and click **Continue**.

<img src="/img/credentials/sage-300/sage-300-trigger-order-select-credential.jpg" alt="appse ai Sage 300 Order created or updated - Select Credentials and Action Events" width="700" />

---

##### Configuration Fields

| Field | Description |
|-------|-------------|
| Fetch orders since | The date to start from on the first poll. (e.g., `2026-12-01`) Leave blank to start from today. |
| Page size | Orders to fetch per poll, from `1` to `100`. (default: `10`) |

Click on **Continue**, then **Run** node.

---

##### Example Configuration

<img src="/img/credentials/sage-300/sage-300-trigger-order-config.jpg" alt="Sage 300 Order created or updated - Example Configuration" width="700" />

---

##### Which Orders Fire

Only orders with a **Customer PO** (`PurchaseOrderNumber`). The **Create sales order** action stores your source system's order ID there, so orders created by appse ai fire the trigger. Orders keyed in by hand without a PO do not.

---

##### Output Schema

Each workflow item is one Sage 300 `OEOrders` record. Common fields include:

- `OrderNumber` — Sage order number (the record key)
- `CustomerNumber` — Customer code
- `PurchaseOrderNumber` — Customer PO. Holds your external order ID
- `OrderDetails` — The order lines
- `OrderOptionalFields` — Optional field values, returned inline
- `__cursor` — Poll position. Ignore it in your mappings.

An order record has over 400 fields. Map only the ones you need.

---

##### Result

```json
[
  {
    "OrderNumber": "OE0000456",
    "CustomerNumber": "WEB-1001",
    "PurchaseOrderNumber": "SO-10045",
    "OrderDetails": [
      {
        "Item": "A1-103-0",
        "QuantityOrdered": 2,
        "OrderUnitOfMeasure": "EA",
        "OrderUnitPrice": 19.99
      }
    ],
    "__cursor": "2026120710014963"
  }
]
```

---

#### Invoice created or updated

The **Invoice created or updated** trigger fires when an invoice for another app's order is created or changed in Sage 300. Use it to send the invoice back to your store, a payment app, or the customer by email. It returns the whole invoice with its lines.

##### Select Credentials and Action Events

Once you've configured your Sage 300 credential, select it from the dropdown and click **Continue**.

<img src="/img/credentials/sage-300/sage-300-trigger-invoice-select-credential.jpg" alt="appse ai Sage 300 Invoice created or updated - Select Credentials and Action Events" width="700" />

---

##### Configuration Fields

| Field | Description |
|-------|-------------|
| Fetch invoices since | The date to start from on the first poll. (e.g., `2026-12-01`) Leave blank to start from today. |
| Page size | Invoices to fetch per poll, from `1` to `100`. (default: `10`) Keep it small — each invoice carries its lines. |

Click on **Continue**, then **Run** node.

---

##### Example Configuration

<img src="/img/credentials/sage-300/sage-300-trigger-invoice-config.jpg" alt="Sage 300 Invoice created or updated - Example Configuration" width="700" />

---

##### Which Invoices Fire

Only invoices that have a **Customer PO** (`PurchaseOrderNumber`) and an invoice subtotal of `0`.

---

##### Output Schema

Each workflow item is one Sage 300 `OEInvoices` record. Common fields include:

- `InvoiceNumber` — Invoice number (the record key)
- `CustomerNumber` — Customer code
- `PurchaseOrderNumber` — Customer PO. Holds your external order ID
- `InvoiceSubtotalAmount` — Invoice subtotal
- `InvoiceOptionalFields` — Optional field values, returned inline
- `__cursor` — Poll position. Ignore it in your mappings.

An invoice record has over 300 fields, including detail lines. Map only the ones you need.

---

##### Result

```json
[
  {
    "InvoiceNumber": "IN0000123",
    "CustomerNumber": "WEB-1001",
    "PurchaseOrderNumber": "SO-10045",
    "InvoiceSubtotalAmount": 0,
    "__cursor": "2026120710014963"
  }
]
```

---

  </TabItem>
  <TabItem value="actions" label="Actions">

### Actions

#### Search records

The **Search records** action returns a list of Sage 300 records of one type, narrowed with an OData filter.

##### Select Credentials and Action Events

Select your configured Sage 300 credential from the dropdown and click **Continue**.

<img src="/img/credentials/sage-300/sage-300-action-search-records-select-credential.jpg" alt="appse ai Sage 300 Search records - Select Credentials and Action Events" width="700" />

---

##### Configuration Fields

| Field | Required | Notes |
|-------|----------|-------|
| Record type | ✅ | **AR Customer** (`AR/ARCustomers`, default), **IC Item** (`IC/ICItems`), or **Sales Order** (`OE/OEOrders`). |
| Filter value | ✅ | OData `$filter` expression without the `$filter=` prefix. Text values go in single quotes. Field names are case-sensitive. |
| Limit of records | ✅ | Maximum records to return. Defaults to `10`. |
| Select fields to fetch | — | Comma-separated fields to return, e.g. `CustomerNumber,CustomerName`. Leave blank to return every field. |

**Filter examples**

| Record type | Filter value |
|-------------|--------------|
| AR Customer | `CustomerNumber eq '1200'` |
| IC Item | `UnformattedItemNumber eq 'A1400G'` |
| Sales Order | `PurchaseOrderNumber eq 'SO-10045'` |

:::note
**Record type**, **Filter value**, and **Limit of records** are mandatory. Always set **Select fields to fetch** on anything that runs often — a sales order has 412 fields and an item 106.
:::

:::tip
Use this action before **Create customer** or **Create sales order** to check whether the record already exists. Search a sales order by `PurchaseOrderNumber`, which holds your external order ID.
:::

Click on **Continue**, then **Run** node.

---

##### Example Configuration

| Field | Value |
|-------|-------|
| Record type | Sales Order |
| Filter value | `PurchaseOrderNumber eq 'SO-10045'` |
| Limit of records | `10` |
| Select fields to fetch | `OrderNumber,CustomerNumber,PurchaseOrderNumber` |

<img src="/img/credentials/sage-300/sage-300-action-search-records-config.jpg" alt="Sage 300 Search records - Example Configuration" width="700" />

---

##### Output

Each matching record is returned as its own workflow item.

```json
[
  {
    "OrderNumber": "OE0000456",
    "CustomerNumber": "WEB-1001",
    "PurchaseOrderNumber": "SO-10045"
  }
]
```

An empty result (no match) returns no items.

---

#### Create customer

The **Create customer** action creates an A/R customer in your Sage 300 system, using `POST AR/ARCustomers`. Optional field values can be set in the same call.

##### Select Credentials and Action Events

Select your configured Sage 300 credential from the dropdown and click **Continue**.

<img src="/img/credentials/sage-300/sage-300-action-create-customer-select-credential.jpg" alt="appse ai Sage 300 Create customer - Select Credentials and Action Events" width="700" />

---

##### Configuration Fields

| Field | Required | Notes |
|-------|----------|-------|
| Customer number | ✅ | The unique customer code. Sage rejects the call if it already exists. It is the record key and **cannot be changed later**. |
| Customer name | ✅ | Full name as it should appear on documents. |
| Customer group code | ✅ | The A/R customer group. It supplies account set, terms, and other defaults. Pick from the list of groups in Sage, or type or map a code. |
| Short name | — | Leave blank and Sage derives one from the name. |
| Status | — | **Active** (default) or **Inactive**. |
| Address line 1–4 | — | Customer address lines. |
| City | — | |
| State / province | — | |
| Zip / postal code | — | |
| Country | — | |
| Contact name | — | Primary contact. |
| Phone number | — | |
| Fax number | — | |
| Email | — | |
| Website | — | |
| Currency code | — | For example `CAD` or `USD`. Settable only on a multicurrency company, and not changeable once documents exist. Leave blank to take the group's currency. |
| Account type | — | **Open Item** (default) keeps each invoice separate until paid. **Balance Forward** carries a running balance. |
| Terms code | — | Pick from the list of terms in Sage, or type or map a code. Leave blank to inherit the group's terms. |
| Territory code | — | |
| Price list code | — | Default price list when the customer is put on an order. Pick from the I/C price lists in Sage, or type or map a code. |
| Credit limit | — | In the customer's currency. Enforced only when **Check credit limit** is **Yes**. |
| Check credit limit | — | **Yes** or **No**. |
| Tax group | — | Must already exist in Sage. Drives tax on every document for this customer. |
| Salesperson | — | Primary salesperson. Pick from the A/R salespersons in Sage, or type or map a code. |

**Optional fields — Repeatable Table**

| Field | Required | Notes |
|-------|----------|-------|
| Optional field | ✅ | Code of the Sage optional field, e.g. `EXTID`. Must already be set up in Sage for A/R customers, or the **whole call is rejected**. |
| Value | ✅ | The value to store, e.g. `CRM-4471`. |

:::note
**Customer number**, **Customer name**, and **Customer group code** are mandatory. All other fields are optional.

Sage cannot filter on optional fields. If you need to find this customer again by an external ID, store that ID in a filterable field too. To avoid duplicates, run **Search records** on `CustomerNumber` first.
:::

Click on **Continue**, then **Run** node.

---

##### Example Configuration

| Field | Value |
|-------|-------|
| Customer number | `WEB-1001` |
| Customer name | `Northwind Traders` |
| Customer group code | `ECOM` |
| Email | `orders@northwind.example` |
| Optional fields | `EXTID` = `CRM-4471` |

<img src="/img/credentials/sage-300/sage-300-action-create-customer-config.jpg" alt="Sage 300 Create customer - Example Configuration" width="700" />

---

##### Output

```json
[
  {
    "CustomerNumber": "WEB-1001",
    "CustomerName": "Northwind Traders",
    "GroupCode": "ECOM",
    "Status": "Active",
    "Email": "orders@northwind.example"
  }
]
```

---

#### Update customer

The **Update customer** action changes an existing A/R customer, using `PATCH AR/ARCustomers`. **Only the fields you fill in are changed.** Every field you leave blank keeps its current value in Sage.

##### Select Credentials and Action Events

Select your configured Sage 300 credential from the dropdown and click **Continue**.

<img src="/img/credentials/sage-300/sage-300-action-update-customer-select-credential.jpg" alt="appse ai Sage 300 Update customer - Select Credentials and Action Events" width="700" />

---

##### Configuration Fields

| Field | Required | Notes |
|-------|----------|-------|
| Customer number | ✅ | Identifies the customer to change. It cannot be renamed. A number that does not exist returns `404`. |
| Customer name | — | New name for the customer. |
| Customer group code | — | Pick from the list of groups in Sage, or type or map a code. Changing the group does not alter documents already posted. |
| Short name | — | Abbreviated name used for sorting and lookups. |
| Status | — | **Active** or **Inactive**. **Inactive** stops new documents but leaves existing ones untouched. |
| Address line 1–4 | — | Customer address lines. |
| City | — | |
| State / province | — | |
| Zip / postal code | — | |
| Country | — | |
| Contact name | — | Primary contact. |
| Phone number | — | |
| Fax number | — | |
| Email | — | |
| Website | — | |
| Terms code | — | Pick from the list of terms in Sage, or type or map a code. |
| Territory code | — | |
| Price list code | — | Pick from the I/C price lists in Sage, or type or map a code. |
| Credit limit | — | In the customer's currency. Enforced only when **Check credit limit** is **Yes**. |
| Check credit limit | — | **Yes** or **No**. |
| Tax group | — | Must already exist in Sage. Drives tax on every document for this customer. |
| Salesperson | — | Pick from the A/R salespersons in Sage, or type or map a code. |

**Optional fields — Repeatable Table**

| Field | Required | Notes |
|-------|----------|-------|
| Optional field | ✅ | Code of the Sage optional field. Must already be set up in Sage for A/R customers, or the **whole call is rejected**. |
| Value | ✅ | The value to store. |

:::note
**Customer number** is mandatory. All other fields are optional.
:::

:::caution
A blank field is left unchanged. You cannot clear a value by leaving it empty. The update overwrites whatever is in Sage at that moment, with no check for edits made by someone else in between.
:::

Click on **Continue**, then **Run** node.

---

##### Example Configuration

| Field | Value |
|-------|-------|
| Customer number | `WEB-1001` |
| Email | `accounts@northwind.example` |
| Status | Active |

<img src="/img/credentials/sage-300/sage-300-action-update-customer-config.jpg" alt="Sage 300 Update customer - Example Configuration" width="700" />

---

##### Output

Only `Email` changes in this example. The other fields keep their values.

```json
[
  {
    "CustomerNumber": "WEB-1001",
    "CustomerName": "Northwind Traders",
    "GroupCode": "ECOM",
    "Status": "Active",
    "Email": "accounts@northwind.example"
  }
]
```

---

#### Create ship-to address

The **Create ship-to address** action adds a ship-to location to an existing A/R customer, using `POST AR/ARShipToLocations`. A customer can hold many ship-to addresses, each with its own code.

##### Select Credentials and Action Events

Select your configured Sage 300 credential from the dropdown and click **Continue**.

<img src="/img/credentials/sage-300/sage-300-action-create-ship-to-select-credential.jpg" alt="appse ai Sage 300 Create ship-to address - Select Credentials and Action Events" width="700" />

---

##### Configuration Fields

| Field | Required | Notes |
|-------|----------|-------|
| Customer number | ✅ | The customer must already exist. Together with the location code it forms the address key — neither can be changed later. |
| Ship-to location code | ✅ | Short code, unique **within the customer** (e.g., `WAREHOUSE`). Sage rejects a code the customer already has. |
| Description | — | Name shown when picking a ship-to location. |
| Status | — | **Active** (default) or **Inactive**. |
| Primary ship-to address | — | **Yes** or **No**. **Yes** moves the primary flag off whichever address holds it now. |
| Address line 1–4 | — | Shipping address lines. |
| City | — | |
| State / province | — | |
| Zip / postal code | — | |
| Country | — | |
| Contact name | — | |
| Phone number | — | |
| Fax number | — | |
| Email | — | Email for the location. |
| Contact email | — | Email of the named contact, when it differs from the location's. |
| Contact phone | — | |
| Territory code | — | |
| Tax group | — | Must already exist. Set it when the address is taxed differently from the customer's own — a different state or province usually means a different tax group. |
| Salesperson | — | |
| Price list code | — | Used when this address is selected on an order. |

**Optional fields — Repeatable Table**

| Field | Required | Notes |
|-------|----------|-------|
| Optional field | ✅ | Code of the Sage optional field. Must already be set up in Sage for ship-to locations, or the **whole call is rejected**. |
| Value | ✅ | The value to store. |

:::note
**Customer number** and **Ship-to location code** are mandatory. All other fields are optional.
:::

Click on **Continue**, then **Run** node.

---

##### Example Configuration

| Field | Value |
|-------|-------|
| Customer number | `WEB-1001` |
| Ship-to location code | `WAREHOUSE` |
| Description | `Main Warehouse` |
| City | `Toronto` |
| Primary ship-to address | Yes |

<img src="/img/credentials/sage-300/sage-300-action-create-ship-to-config.jpg" alt="Sage 300 Create ship-to address - Example Configuration" width="700" />

---

##### Output

```json
[
  {
    "CustomerNumber": "WEB-1001",
    "ShipToLocationKey": "WAREHOUSE",
    "Description": "Main Warehouse",
    "Status": "Active",
    "City": "Toronto",
    "PrimaryShipToIndicator": "Yes"
  }
]
```

---

#### Update ship-to address

The **Update ship-to address** action changes an existing ship-to location on an A/R customer, using `PATCH AR/ARShipToLocations`. **Only the fields you fill in are changed.** Every field you leave blank keeps its current value in Sage.

##### Select Credentials and Action Events

Select your configured Sage 300 credential from the dropdown and click **Continue**.

<img src="/img/credentials/sage-300/sage-300-action-update-ship-to-select-credential.jpg" alt="appse ai Sage 300 Update ship-to address - Select Credentials and Action Events" width="700" />

---

##### Configuration Fields

| Field | Required | Notes |
|-------|----------|-------|
| Customer number | ✅ | Part of the address key, so it cannot be changed. To move an address to another customer, create it there instead. |
| Ship-to location code | ✅ | Also part of the key. If the customer and code do not match an existing address, Sage returns `404`. |
| Description | — | Name shown when picking a ship-to location. |
| Status | — | **Active** or **Inactive**. |
| Primary ship-to address | — | **Yes** or **No**. **Yes** moves the primary flag off whichever address holds it now. |
| Address line 1–4 | — | Shipping address lines. |
| City | — | |
| State / province | — | |
| Zip / postal code | — | |
| Country | — | |
| Contact name | — | |
| Phone number | — | |
| Fax number | — | |
| Email | — | Email for the location. |
| Contact email | — | Email of the named contact, when it differs from the location's. |
| Contact phone | — | |
| Territory code | — | |
| Tax group | — | Must already exist. Check it when the address moves to a different state or province, because the tax group drives tax on orders to this address. |
| Salesperson | — | |
| Price list code | — | Used when this address is selected on an order. |

**Optional fields — Repeatable Table**

| Field | Required | Notes |
|-------|----------|-------|
| Optional field | ✅ | Code of the Sage optional field. Must already be set up in Sage for ship-to locations, or the **whole call is rejected**. |
| Value | ✅ | The value to store. |

:::note
**Customer number** and **Ship-to location code** are mandatory. All other fields are optional.
:::

:::caution
A blank field is left unchanged. You cannot clear a value by leaving it empty. The update overwrites whatever is in Sage at that moment, with no check for edits made by someone else in between.
:::

Click on **Continue**, then **Run** node.

---

##### Example Configuration

| Field | Value |
|-------|-------|
| Customer number | `WEB-1001` |
| Ship-to location code | `WAREHOUSE` |
| City | `Ottawa` |

<img src="/img/credentials/sage-300/sage-300-action-update-ship-to-config.jpg" alt="Sage 300 Update ship-to address - Example Configuration" width="700" />

---

##### Output

Only `City` changes in this example. The other fields keep their values.

```json
[
  {
    "CustomerNumber": "WEB-1001",
    "ShipToLocationKey": "WAREHOUSE",
    "Description": "Main Warehouse",
    "Status": "Active",
    "City": "Ottawa",
    "PrimaryShipToIndicator": "Yes"
  }
]
```

---

#### Create sales order

The **Create sales order** action creates an O/E sales order in your Sage 300 system, with its lines and optional fields in the same call, using `POST OE/OEOrders`. Sage returns the order number it assigned.

##### Select Credentials and Action Events

Select your configured Sage 300 credential from the dropdown and click **Continue**.

<img src="/img/credentials/sage-300/sage-300-action-create-sales-order-select-credential.jpg" alt="appse ai Sage 300 Create sales order - Select Credentials and Action Events" width="700" />

---

##### Configuration Fields

**Order Header**

| Field | Required | Notes |
|-------|----------|-------|
| Customer number | ✅ | Must be an existing, active customer. Supplies defaults for terms, tax group, price list, and currency. |
| Customer PO / external order number | — | The customer's own reference. **Put your source system's order ID here.** It is a native Sage field, so **Search records** can filter on it. |
| Order date | — | Date only, `YYYY-MM-DD`. Blank uses the session date on the Sage server, which may not be your day. |
| Expected ship date | — | Date only, `YYYY-MM-DD`. |
| Order type | — | **Active** (default), **Future**, **Standing**, or **Quote**. A quote does not commit stock. |
| Ship-to location code | — | Must already exist on the customer. Blank uses the primary address. |
| Default warehouse location | — | I/C location the lines ship from, unless a line sets its own. A wrong code puts the order on the wrong picking list. |
| Default price list | — | Blank uses the customer's price list. |
| Terms code | — | Blank inherits the customer's terms. |
| Ship via code | — | Carrier or shipping method code. |
| Tax group | — | Blank inherits from the customer or ship-to. A wrong group silently changes the tax. |
| Salesperson | — | Primary salesperson credited. |
| On hold | — | Create the order on hold until released. Default `false`. Useful for payment or credit review. |

**Order lines — Repeatable Table**

| Field | Required | Notes |
|-------|----------|-------|
| Item number | ✅ | Use the **formatted** number with separators, e.g. `A1-103-0`. |
| Quantity | ✅ | Units to order. |
| Unit of measure | — | e.g. `EA`. Must be a unit defined for the item, or the line is rejected. |
| Unit price | — | Leave blank to let Sage price from the price list. |
| Warehouse location | — | Blank uses the order's default location. |
| Description | — | Overrides the item description on this line. |
| Discount percent | — | Line discount as a percentage. |
| Price list | — | Blank uses the order's default price list. |
| Line number | — | Blank and Sage numbers lines in the order sent. |

**Optional fields — Repeatable Table**

| Field | Required | Notes |
|-------|----------|-------|
| Optional field | ✅ | Code of the Sage optional field, e.g. `SOURCE`. Must already be set up for O/E orders, or the **whole call is rejected**. |
| Value | ✅ | The value to store, e.g. `WEBSHOP`. |

:::note
**Customer number**, at least one row in **Order lines**, and each line's **Item number** and **Quantity** are mandatory.

Use optional fields only for data you read back. Anything you need to search on belongs in **Customer PO / external order number**.
:::

:::tip
An order with a **Customer PO / external order number** fires the **Order created or updated** trigger when it changes in Sage 300. Fill it in if you want order status to flow back to your source system.
:::

:::important
**A sales order cannot be changed after it is created.** The Sage 300 Web API accepts only `GET` and `POST` on orders — no update, no delete. There is no Update Sales Order action for this reason. Check every field before you run the action.
:::

Click on **Continue**, then **Run** node.

---

##### Example Configuration

| Field | Value |
|-------|-------|
| Customer number | `WEB-1001` |
| Customer PO / external order number | `SO-10045` |
| Order date | `2026-12-01` |
| Order lines | `A1-103-0`, quantity `2`, unit `EA`, unit price `19.99` |

<img src="/img/credentials/sage-300/sage-300-action-create-sales-order-config.jpg" alt="Sage 300 Create sales order - Example Configuration" width="700" />

---

##### Output

```json
[
  {
    "OrderNumber": "OE0000456",
    "CustomerNumber": "WEB-1001",
    "PurchaseOrderNumber": "SO-10045",
    "OrderDetails": [
      {
        "Item": "A1-103-0",
        "QuantityOrdered": 2,
        "OrderUnitOfMeasure": "EA",
        "OrderUnitPrice": 19.99
      }
    ]
  }
]
```

---

  </TabItem>
</Tabs>

## Error Handling

A failed call can originate from four layers:

| Layer | Indicator | Message |
|-------|-----------|---------|
| **appse ai → agent** | *Agent ID is required*, *gateway unreachable*, 502 *Sage 300 query failed* | The request never reached your network. Check that the agent is online. |
| **Agent → Sage 300 server** | Connection error | The agent could not reach the Server URL. Test it from the agent machine. |
| **Sage 300 Web API** | HTTP 4xx with an OData error | Sage's own message, shown as `Sage {code}: {message}`. |
| **Company database** | 401, 403, 404, 503, or *Database query failed* | The database login, name, or server is wrong. See the credential error table above. |

### Common Error Scenarios

**If you see 401 and your password is right:**
- Check the **Company ID**. A lowercase or space-padded ID is a different company to the Web API, and Sage answers 401 as if the password were wrong. appse ai trims spaces and upper-cases it for you, but the ID itself must exist.

**If you see 404:**
- The Company ID or Tenant ID is wrong.
- On an update or lookup, the record key does not exist.

**If a trigger fails but the credential saved:**
- **Limit must be between 1 and 100** — set **Page size** inside that range.
- **Invalid since_from** — **Fetch … since** must be a date (`2026-12-01`) or a saved 16-digit cursor.
- **Database query failed** — SQL Server rejected the query, for example on a timeout. Try a smaller **Page size**.
- A Web API read error stops the poll. The cursor is not saved, so the next poll retries the same page.

**If a create call is rejected:**
- A referenced code does not exist in Sage — customer group, terms, tax group, price list, location, unit of measure, or an optional field. Sage rejects the **whole** call, so create the code in Sage first.
- The customer number or ship-to code already exists.

---

## Known Limitations

- **Triggers fire on create and on change.** Sage 300 keeps no created time, so there is no create-only trigger. Look the record up in the target app, then create or update it.
- **Triggers need database access.** Every trigger needs the Database fields on the credential. A credential without them cannot run a trigger.
- **Triggers read only.** appse ai reads the company database and never writes to it.
- **Web items only.** Item and stock triggers fire only for items with **Allow in Web Store** switched on.
- **Orders and invoices need a Customer PO.** The order and invoice triggers fire only for records that carry a Customer PO. Invoices must also have an invoice subtotal of `0`.
- **Stock filter is by warehouse only.** To filter by item, filter in your workflow.
- **Dates are UTC.** A date typed into **Fetch … since** starts at the start of that day in UTC.
- **Page size is 1 to 100.** Each page costs one Web API call for every 10 records, and the whole poll must finish within the gateway's 110 seconds.
- **Sales orders are create-only.** No update, no delete. Invoices are read-only.
- **No `$orderby`, no `$expand`.** Search records supports only `$filter`, `$select`, and `$top`.
- **Optional fields cannot be filtered.** Search records cannot filter on them. Store external IDs in native fields — `PurchaseOrderNumber` on orders and invoices.
- **Keys cannot be changed.** Customer number, item number, and the customer-plus-location pair identify the record.
- **Wide records.** A sales order has 412 fields, an invoice 345, and an item 106. Use **Select fields to fetch** wherever you can.
- **Agent required.** The on-premises agent must be online for every call, including saving the credential. The agent accepts the self-signed TLS certificates common on internal Sage servers. Database traffic is encrypted, but the server certificate is not checked.
- **Web API version.** Built against Sage 300 Web API **6.5.0.10**.

---

## References

- [On-Prem Connector setup guide](/platform/key-concepts/on-premise-agent/on-premise-agent-setup)

## Support

Need help? Contact the support team at [support@appse.ai](mailto:support@appse.ai)
