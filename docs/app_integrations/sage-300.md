---
title: "Sage 300"
slug: /app-integrations/sage-300
description: Step-by-step guide to set up Sage 300 credentials with the on-premises agent and automate ERP workflows in appse ai.
---

import Tabs from '@theme/Tabs';
import TabItem from '@theme/TabItem';

Sage 300 is an enterprise resource planning (ERP) solution for mid-market businesses, covering accounts receivable, inventory control, and order entry. With appse ai, you can connect your Sage 300 system to react to new and changed customers, items, stock, orders, and invoices, create or update customers and ship-to addresses, and create sales orders. The integration uses the Sage 300 Web API to run actions and read full records, and a read-only connection to your Sage 300 company database to find what changed.

---

## Prerequisites

Before you begin, confirm the following are in place.

### On-Prem Connector

Sage 300 normally runs inside your own network with no public access, so every call goes through an **on-premises agent** — a locally installed connector that bridges your Sage 300 environment and appse ai.

- The **on-premises agent** is installed and service **appseai agent** should be running.

<img src="/img/credentials/sage-300/on-prem-service.jpg" alt="on prem service" width="700" />

- The **on-premises agent** machine can reach the Sage 300 Web API server.
- The **on-premises agent** machine can reach the SQL Server that stores your Sage 300 company data.

If you have not set up an On-Prem Connector yet, follow the [On-Prem Connector setup guide](/platform/key-concepts/on-premise-agent/on-premise-agent-setup) first.

### Sage 300 access

- A Sage 300 user with Web API access to the **AR** (Accounts Receivable), **CS** (Common Services), **IC** (Inventory Control), and **OE** (Order Entry) modules. We recommend a dedicated integration user.
- A **read-only SQL Server login** for the company database, created by your database administrator. This is not your Sage 300 user.

:::info[Why do triggers need database access?]
The Sage 300 Web API returns records sorted by their **Entity Key**, not by the time they changed. Reading changes that way can skip some records and repeat others.
 
The Sage 300 database keeps the date and time of every change, so appse ai reads from it to pick up each new or changed record exactly once. The login is read-only: appse ai never creates, changes or deletes anything in your database.
:::

:::note
The **on-premises agent** accepts the self-signed TLS certificates common on internal Sage servers. Database traffic is encrypted, but the server certificate is not checked. The integration is built against Sage 300 Web API **6.5.0.10**.
:::

---

## Setup Credential

Follow the steps below to connect Sage 300 to appse ai. You first collect a few details from your Sage 300 server, then fill in the credential form.

### Required Fields

You'll be asked to fill in the following details:

| Field              | Description                                                |
| ------------------ | ---------------------------------------------------------- |
| Connection Name    | A name to help you identify this connection.               |
| On-Prem Connector  | The online **on-premises agent** that can reach your Sage 300 server.      |
| Server URL         | Address of the server where the Sage 300 Web API runs.     |
| Tenant ID          | Sage tenant token. Default is `-`.                         |
| Company ID         | The Sage 300 company ID.                                   |
| User name          | Your Sage 300 user ID.                                     |
| Password           | The password for that Sage 300 user.                       |
| Database server    | The SQL Server that stores your Sage 300 company data.    |
| Database name      | The name of the database that stores this company's data.  |
| Database user name | A read-only SQL Server login (not your Sage 300 user).     |
| Database password  | The password for that database login.                      |

The API version is not asked. Sage 300 exposes only `v1.0`, and appse ai sets it for you.

---

### Step-by-Step Guide

#### Step 1: Find Your Server URL

Enter the address of the server where the Sage 300 Web API runs, **without** `/Sage300WebApi` at the end. Add a port only if your server uses one. An internal hostname or IP is fine — the **on-premises agent** resolves it from inside your network.

> **Example**: `http://itsl-sage`, `https://sage-srv`, or `http://sage-srv:8080`

To check the value, open the following address in a browser on the **on-premises agent** machine. The Web API page should load:

```text
{Server URL}/Sage300WebApi/
```

<img src="/img/credentials/sage-300/sage-300-cred-web-api-page.jpg" alt="appse ai Sage 300 Web API - Landing Page" width="700" />

---

#### Step 2: Find Your Company ID

Open this address in a browser:

```text
{Server URL}/Sage300WebApi/v1.0/-/Companies
```

Copy the **Id** of your company. Use the company ID, **not** the company name. Sage shows the ID padded with spaces (`"SAMINC  "`). Do not copy the trailing spaces.

<img src="/img/credentials/sage-300/sage-300-cred-company-id.jpg" alt="appse ai Sage 300 Web API - Find Company ID" width="700" />

> **Example**: `SAMINC`

:::caution
A wrong Company ID that still exists **will not fail validation**. appse ai will read and write against that other company. Double-check the value before you save.
:::

---

#### Step 3: Find Your Database Server and Database Name

1. On the Sage server, open **Sage 300 Database Setup**.
2. Select your company and click **Edit**.
3. Copy the **Server Name** — you will paste it into **Database server**.
4. Copy the **Database Name** — you will paste it into **Database name**. It is often the same as the Company ID, but not always.

> **Example**: Database server `ITSL-SAGE`, Database name `SAGE`

- If the server has an instance name, write it as `ITSL-SAGE\SQLEXPRESS`.
- If your database administrator says the server uses a port other than `1433`, add it after a comma, for example `ITSL-SAGE,1435`.

---

#### Step 4: Get a Read-Only Database Login

Ask your database administrator to create a SQL Server login for appse ai with the `db_datareader` role on the company database. Keep the **user name** and **password** for the next step.

> **Example**: `appse_reader`

:::note
Database access is read-only. The login is a SQL Server login, not a Windows sign-in, and it is separate from your Sage 300 user.
:::

---

#### Step 5: Configure the Credential Form in appse ai

1. **Open the form**  
   Go to the **Credentials** page, click **Add Credentials**, and choose **Sage 300**. Select **Sage 300 connection (on-premises agent)**.

2. **Name the connection**  
   Enter a user-friendly name, for example `Sage 300 Production`. It is only for reference within appse ai.

3. **Select the On-Prem Connector**  
   Pick an active **on-premises agent** from the **On-Prem Connector** dropdown. The **on-premises agent** must be online before you can save.
   <img src="/img/credentials/sage-300/sage-300-cred-select-connector.jpg" alt="appse ai Sage 300 Credential - Select On-Prem Connector" width="700" />

4. **Enter the Sage 300 server details**
   - **Server URL** — from Step 1.
   - **Tenant ID** — leave the default `-` for a standard on-premises Sage 300. Change it only if your Web API uses named tenants.
   - **Company ID** — from Step 2.

5. **Enter your Sage 300 sign-in**  
   Enter the **User name** and **Password** you use to sign in to Sage 300. The Web API uses the same user ID and password. The password is stored encrypted.

   > **Example**: `ADMIN`

      <img src="/img/credentials/sage-300/sage-300-cred-webapi-setup.jpg" alt="appse ai Sage 300 Database Setup - Server Name and Database Name" width="700" />

6. **Enter the database details**
   - **Database server** and **Database name** — from Step 3.
   - **Database user name** and **Database password** — from Step 4. The password is stored encrypted.

   <img src="/img/credentials/sage-300/sage-300-cred-database-setup.jpg" alt="appse ai Sage 300 Database Setup - Server Name and Database Name" width="700" />

7. **Save the configuration**  
   Click **Save**.
    <!-- appse ai asks the **on-premises agent** to run two checks:
   1. `GET CS/CSCompanyProfile` on the Web API. This checks that the host is reachable, the tenant and company are valid, and the user name and password work.
   2. A sign-in to the company database, reading one row of the company profile table. This checks the database login. -->

8. **Confirmation**  
   If both checks pass, your credential shows a "✓" icon and you can use it in your workflows.
   <img src="/img/credentials/sage-300/sage-300-cred-save-authorize.jpg" alt="appse ai Sage 300 Credential - Save and Authorize" width="700" />

If a check fails, you will see a "!" icon with an error message. Common issues include:

| Message | Cause |
|---------|-------|
| **Agent ID is required** | No **on-premises agent** selected, or no **on-premises agent** is online. |
| **Gateway returned …** / **gateway unreachable** | The request never reached the **on-premises agent**. Check that the **on-premises agent** is running and connected. |
| **401** — authentication error | Wrong user name or password, or the user has no Web API access. |
| **404** | Wrong Company ID or Tenant ID — the path resolves to nothing. |
| **Connection error** | Server URL is wrong or not reachable **from the on-premises agent machine**. |
| **The database rejected the database user name or database password** | Wrong database login. |
| **The database user name cannot read the company data** | The login has no read access. Ask your database administrator for the `db_datareader` role. |
| **Database name '…' was not found, or the database user name has no access to it** | Wrong database name, or the login cannot open it. |
| **Database name '…' is not a Sage 300 company database** | The database has no Sage 300 company tables. Check the name in Sage 300 Database Setup. |
| **Database server '…' was not reached** | Wrong server name, or the **on-premises agent** machine cannot reach the database server. |

:::tip
If you see **401** and your password is right, check the **Company ID**. A lowercase or space-padded ID is a different company to the Web API, and Sage answers 401 as if the password were wrong. appse ai trims spaces and upper-cases it for you, but the ID itself must exist.
:::

---

## Triggers and Actions

Every application has a pre-defined set of triggers and actions that allow users to perform application-specific activities within the platform. Here is the current Sage 300 set available in the platform.

<Tabs>

<TabItem value="triggers" label="Triggers" default>

### Trigger Events

Triggers use the **database connection** to find new and changed records.

- [Customer created or updated](#customer-created-or-updated)
- [Web item created or updated](#web-item-created-or-updated)
- [Item quantity on hand changed](#item-quantity-on-hand-changed)
- [Order created or updated](#order-created-or-updated)
- [Invoice created or updated](#invoice-created-or-updated)

:::note
Sage 300 stores no "created" time. It only stores the last date and time a record was changed. So every trigger fires when a record is **created or changed**. In your workflow, look the record up in the target app by its key, then create it or update it.
:::

#### Customer created or updated

The **Customer created or updated** trigger fires when an A/R customer is created or changed in Sage 300. It is built for eCommerce and CRM customer sync.

##### Select Credentials and Action Events

<img src="/img/credentials/sage-300/sage-300-trigger-customer-select-credential.jpg" alt="appse ai Sage 300 Customer created or updated - Select Credentials and Action Events" width="700" />

Click on **Continue** button

---

##### Configuration Fields

| Field | Description |
|-------|-------------|
| Fetch customers since | The date to start from on the first poll. (e.g., `2026-12-01`) Leave blank to start from today. |
| Page size | Customers to fetch per poll, from `1` to `100`. (default: `10`) |

:::note
**Which records fire:** Every A/R customer. There is no extra condition.
:::

Click on **Continue**, then **Run** the node.

---

##### Example Configuration

<img src="/img/credentials/sage-300/sage-300-trigger-customer-config.jpg" alt="Sage 300 Customer created or updated - Example Configuration" width="700" />

---

##### Result

```json
[
  {
    "CustomerNumber": "WEB-1001",
    "ShortName": "NORTHWIND",
    "GroupCode": "ECOM",
    "NationalAccount": "",
    "Status": "Active",
    "InactiveDate": null,
    "DateLastMaintained": "2026-12-07T00:00:00Z",
    "OnHold": "No",
    "StartDate": "2026-12-07T00:00:00Z",
    "CreditBureauNumber": "",
    "CreditBureauRating": "",
    "CreditBureauDate": null,
    "CustomerName": "Northwind Traders",
    "AddressLine1": "100 King Street West",
    "AddressLine2": "",
    "AddressLine3": "",
    "AddressLine4": "",
    "City": "Toronto",
    "StateProvince": "ON",
    "ZipPostalCode": "M5X 1A9",
    "Country": "Canada",
    "ContactName": "Ana Trujillo",
    "PhoneNumber": "555-0100",
    "FaxNumber": "",
    "TerritoryCode": "EAST",
    "AccountSet": "RETAIL",
    "AutocashProfile": "",
    "BillingCycle": "",
    "InterestProfile": "",
    "CurrencyCode": "CAD",
    "PrintStatements": "No",
    "AccountType": "OpenItem",
    "Terms": "NET30",
    "RateType": "SP",
    "TaxGroup": "ONTARIO",
    "TaxRegistrationNumber1": "",
    "TaxRegistrationNumber2": "",
    "TaxRegistrationNumber3": "",
    "TaxRegistrationNumber4": "",
    "TaxRegistrationNumber5": "",
    "TaxClassCode1": 0,
    "TaxClassCode2": 0,
    "TaxClassCode3": 0,
    "TaxClassCode4": 0,
    "TaxClassCode5": 0,
    "CreditLimitCustomerCurrency": 5000,
    "BalanceDueInCustomerCurrency": 0,
    "BalanceDueInFunctionalCurrency": 0,
    "DateOfLastStatement": null,
    "LastStatementTotalCustomerCurrency": 0,
    "DateOfLastBalanceForwardStatement": null,
    "BeginningBalanceOnLastStatement": 0,
    "DateOfLastRevaluation": null,
    "LastRevaluationBalance": 0,
    "NumberOfOpenDocuments": 0,
    "NumberOfPaidInvoices": 0,
    "NumberOfDaysToPay": 0,
    "DateOfLargestInvoice": null,
    "DateOfHighestBalance": null,
    "DateOfLargestInvoiceLastYear": null,
    "DateOfHighestBalanceLastYear": null,
    "DateOfLastActivity": null,
    "DateOfLastInvoice": null,
    "DateOfLastCreditNote": null,
    "DateOfLastDebitNote": null,
    "DateOfLastReceipt": null,
    "DateOfLastDiscount": null,
    "DateOfLastAdjustment": null,
    "DateOfLastWriteOff": null,
    "DateOfLastReturnedCheck": null,
    "DateOfLastInterestCharge": null,
    "LargestInvoiceNumber": "",
    "LargestInvoiceNumberLastYear": "",
    "LargestInvoiceCustomerCurrency": 0,
    "HighestBalanceCustomerCurrency": 0,
    "LargestInvoiceLastYearCustomerCurrency": 0,
    "HighBalanceLastYearCustomerCurrency": 0,
    "LastInvoiceAmountCustomerCurrency": 0,
    "LastCreditNoteAmountCustomerCurrency": 0,
    "LastDebitNoteAmountCustomerCurrency": 0,
    "LastReceiptCustomerCurrency": 0,
    "LastDiscountAmountCustomerCurrency": 0,
    "LastAdjustmentAmountCustomerCurrency": 0,
    "LastWriteOffAmountCustomerCurrency": 0,
    "LastReturnedCheckAmountCustomerCurr": 0,
    "LastInterestChargeCustomerCurrency": 0,
    "LargestInvoiceFunctionalCurrency": 0,
    "HighestBalanceFunctionalCurrency": 0,
    "LargestInvoiceLastYearFunctionalCurrency": 0,
    "HighBalanceLastYearFunctionalCurrency": 0,
    "LastInvoiceAmountFunctionalCurrency": 0,
    "LastCreditNoteAmountFunctionalCurrency": 0,
    "LastDebitNoteAmountFunctionalCurrency": 0,
    "LastReceiptFunctionalCurrency": 0,
    "LastDiscountAmountFunctionalCurrency": 0,
    "LastAdjustmentAmountFunctionalCurrency": 0,
    "LastWriteOffAmountFunctionalCurrency": 0,
    "LastReturnedCheckAmountFunctionalCurr": 0,
    "LastInterestChargeFunctionalCurrency": 0,
    "Salesperson1": "SALES01",
    "Salesperson2": "",
    "Salesperson3": "",
    "Salesperson4": "",
    "Salesperson5": "",
    "SalesSplitPercentage1": 0,
    "SalesSplitPercentage2": 0,
    "SalesSplitPercentage3": 0,
    "SalesSplitPercentage4": 0,
    "SalesSplitPercentage5": 0,
    "AverageDaysToPay": 0,
    "CustomerPriceList": "",
    "CustomerDiscountType": "Base",
    "AmountPastDue": 0,
    "ContactsEmail": "",
    "Email": "orders@northwind.example",
    "WebSite": "www.northwind.example",
    "BillingMethod": 0,
    "PaymentCode": "",
    "FreeOnBoard": "",
    "ShipViaCode": "",
    "ShipViaDescription": "",
    "DeliveryMethod": "Mail",
    "PrimaryShipToLocation": "",
    "ContactsPhone": "",
    "ContactsFax": "",
    "AllowPartialShipments": "No",
    "AllowWebStoreShopping": "No",
    "PercentRetained": 0,
    "DaysRetained": 0,
    "RetainageTermsCode": "",
    "AmountRetainedCustomerCurrency": 0,
    "AmountRetainedFunctionalCurrency": 0,
    "NumberOfOptionalFields": 0,
    "ProcessCommandCode": "InsertOptionalFields",
    "NumberOfOpenPrepayments": 0,
    "AmountPrepaidCustomerCurrency": 0,
    "AmountPrepaidFunctionalCurrency": 0,
    "DateOfLastRefund": null,
    "LastRefundAmountCustomerCurrency": 0,
    "LastRefundAmountFunctionalCurrency": 0,
    "CheckLanguage": "",
    "NextClientUniqueID": 0,
    "InventoryLocation": "",
    "CheckCreditLimit": "No",
    "CheckOverdueAmounts": "No",
    "DaysOverdue": 0,
    "AmountOverdue": 0,
    "AllowBackorderQuantities": "No",
    "CheckForDuplicatePOs": "None",
    "SuppressIntegration": false,
    "ARVersion": "",
    "Database": "",
    "Mode": "NormalMode",
    "SageBillingAndPaymentCustomer": "No",
    "BusinessRegistrationNumber": "",
    "CustomerOptionalFieldValues": [],
    "UpdateOperation": "Unspecified",
    "__cursor": "2026120710014963"
  }
]
```

---

#### Web item created or updated

The **Web item created or updated** trigger fires when an inventory item **published to your web store** is created or changed in Sage 300. It is built for eCommerce catalogue sync.

##### Select Credentials and Action Events

<img src="/img/credentials/sage-300/sage-300-trigger-web-item-select-credential.jpg" alt="appse ai Sage 300 Web item created or updated - Select Credentials and Action Events" width="700" />

Click on **Continue** button

---

##### Configuration Fields

| Field | Description |
|-------|-------------|
| Fetch items since | The date to start from on the first poll. (e.g., `2026-12-01`) Leave blank to start from today. |
| Page size | Items to fetch per poll, from `1` to `100`. (default: `10`) |

:::note
**Which records fire:** Only items with **Allow in Web Store** switched on. Switch it on for the item in Sage 300 to include it.
:::

Click on **Continue**, then **Run** the node.

---

##### Example Configuration

<img src="/img/credentials/sage-300/sage-300-trigger-web-item-config.jpg" alt="Sage 300 Web item created or updated - Example Configuration" width="700" />

---

##### Result

```json
[
  {
    "UnformattedItemNumber": "A1103",
    "AlternateItemSetNumber": 0,
    "Description": "Desk Lamp, Black",
    "DateLastMaintained": "2026-12-07T00:00:00Z",
    "Status": true,
    "StructureCode": "A1",
    "ItemNumber": "A1-103",
    "Category": "LIGHT",
    "AccountSetCode": "INVENT",
    "StockItem": true,
    "StockingUnitOfMeasure": "EA",
    "DefaultPriceListCode": "WHSALE",
    "UnitWeight": 1.5,
    "DefaultPickingSequence": "",
    "SerialNumbers": false,
    "CommodityNumber": "",
    "DateInactive": null,
    "Segment1": "A1",
    "Segment2": "103",
    "Segment3": "",
    "Segment4": "",
    "Segment5": "",
    "Segment6": "",
    "Segment7": "",
    "Segment8": "",
    "Segment9": "",
    "Segment10": "",
    "Comment1": "",
    "Comment2": "",
    "Comment3": "",
    "Comment4": "",
    "AllowItemInWebStore": true,
    "KittingItem": false,
    "NumberOfOptionalFields": 0,
    "DefaultKitNumber": "",
    "Sellable": true,
    "WeightUnitOfMeasure": "kg",
    "UnformattedAlternateItemNumber": "",
    "AlternateItemNumber": "",
    "AlternateItemDescription": "",
    "CostingMethod": "MovingAverage",
    "ProcessCommand": "NothingToProcess",
    "WeightConversionFactor": 0,
    "IsItemaBOMComponent": false,
    "SerialNumberMask": "",
    "NextSerialNumber": "",
    "UseSerialsDaysToExpire": false,
    "SerialsDaysToExpire": 0,
    "AllowDifferentSerialQty": false,
    "SerialsOptionalFields": 0,
    "DefaultSerialWarrantyCode": "",
    "DefaultSerialContractCode": "",
    "SerialIsonContWhenReceived": false,
    "SerialIsonWarrantyWhenSold": false,
    "SerialIsonWarrantyWhenRegister": false,
    "LotNumbers": false,
    "LotNumberMask": "",
    "NextLotNumber": "",
    "UseLotsDaysToExpire": false,
    "LotsDaysToExpire": 0,
    "UseLotsDaysOnQuarantine": false,
    "LotsDaysOnQuarantine": 0,
    "AllowDifferentLotQty": false,
    "LotsOptionalFields": 0,
    "DefaultLotWarrantyCode": "",
    "DefaultLotContractCode": "",
    "LotIsonContWhenReceived": false,
    "LotIsonWarrantyWhenSold": false,
    "SerialNumbersInUse": false,
    "SerialMaskStructure": "",
    "SerialMaskDescription": "",
    "UnformattedSerialNumber": "",
    "SerialNumber": "",
    "AutogenSerialNumber": "",
    "NumberOfSerialsToGenerate": 0,
    "NumberOfSerialsnotGenerated": 0,
    "FirstGeneratedSerial": "",
    "LastGeneratedSerial": "",
    "LotNumbersInUse": false,
    "LotMaskStructure": "",
    "LotMaskDescription": "",
    "UnformattedLotNumber": "",
    "LotNumber": "",
    "AutogenLotNumber": "",
    "NumberOfLotsToGenerate": 0,
    "NumberOfLotsnotGenerated": 0,
    "FirstGeneratedLot": "",
    "LastGeneratedLot": "",
    "SIAPreferredVendorType": 0,
    "DefaultBOMNumber": "",
    "Seasonal": false,
    "QuantityOnHand": 250,
    "QuantityOnPurchaseOrder": 100,
    "QuantityOnSalesOrder": 30,
    "QuantityAvailable": 208,
    "QuantityCommitted": 12,
    "PreferredVendor": "",
    "PreferredVendorItem": "",
    "ItemUnitsOfMeasure": [
      {
        "ItemNumber": "A1-103",
        "UnitOfMeasure": "EA",
        "ConversionFactor": 1,
        "FACTOR": 0,
        "UpdateOperation": "Unspecified",
        "Warnings": [],
        "ETag": "",
        "IsDeleted": false,
        "IsNewLine": false,
        "HasChanged": false,
        "DisplayIndex": 0,
        "ChangeSequence": 0,
        "PreviousKey": ""
      }
    ],
    "ItemTaxAuthorities": [],
    "VendorItemNumbers": [],
    "ItemOptionalFields": [],
    "CustomerItemNumbers": [],
    "ItemSerialOptionalFields": [],
    "ItemLotOptionalFields": [],
    "UpdateOperation": "Unspecified",
    "__cursor": "2026120710014963"
  }
]
```

---

#### Item quantity on hand changed

The **Item quantity on hand changed** trigger fires when the stock of a web-store item changes at a warehouse. Any stock transaction can fire it — receipts, adjustments, shipments, and transfers. It fires **once for each item and warehouse** that changed, with the current quantity on hand.

##### Select Credentials and Action Events

<img src="/img/credentials/sage-300/sage-300-trigger-stock-select-credential.jpg" alt="appse ai Sage 300 Item quantity on hand changed - Select Credentials and Action Events" width="700" />

Click on **Continue** button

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

:::note
**Which records fire:** Only items with **Allow in Web Store** switched on, at the warehouses you list (or at every warehouse if you leave the field blank). `QuantityOnHand` includes receipts, adjustments, and shipments not yet costed, so it is right before day-end costing runs.
:::

Click on **Continue**, then **Run** the node.

---

##### Example Configuration

<img src="/img/credentials/sage-300/sage-300-trigger-stock-config.jpg" alt="Sage 300 Item quantity on hand changed - Example Configuration" width="700" />

---

##### Result

```json
[
  {
    "ItemNumber": "A1-103",
    "UnformattedItemNumber": "A1103",
    "Location": "1",
    "QuantityOnHand": 250,
    "ReceiptsNotCosted": 20,
    "AdjustmentsNotCosted": 0,
    "ShipmentsNotCosted": 5,
    "QuantityCommitted": 12,
    "QuantityOnSalesOrder": 30,
    "QuantityOnPurchaseOrder": 100,
    "__cursor": "2026120710014963"
  }
]
```

---

#### Order created or updated

The **Order created or updated** trigger fires when a sales order that holds another app's order ID is created or changed in Sage 300. Use it to send order status back to your online store, marketplace, or EDI partner. It returns the whole order with its lines.

##### Select Credentials and Action Events

<img src="/img/credentials/sage-300/sage-300-trigger-order-select-credential.jpg" alt="appse ai Sage 300 Order created or updated - Select Credentials and Action Events" width="700" />

Click on **Continue** button

---

##### Configuration Fields

| Field | Description |
|-------|-------------|
| Fetch orders since | The date to start from on the first poll. (e.g., `2026-12-01`) Leave blank to start from today. |
| Page size | Orders to fetch per poll, from `1` to `100`. (default: `10`) |

:::note
**Which records fire:** Only orders with a **Customer PO** (`PurchaseOrderNumber`). The **Create sales order** action stores your source system's order ID there, so orders created by appse ai fire the trigger. Orders keyed in by hand without a PO do not. An order record has over 400 fields. Map only the ones you need.
:::

Click on **Continue**, then **Run** the node.

---

##### Example Configuration

<img src="/img/credentials/sage-300/sage-300-trigger-order-config.jpg" alt="Sage 300 Order created or updated - Example Configuration" width="700" />

---

##### Result

```json
[
  {
    "OrderUniquifier": 456,
    "OrderNumber": "OE0000456",
    "CustomerNumber": "WEB-1001",
    "CustomerGroupCode": "",
    "BillToName": "Northwind Traders",
    "BillToAddressLine1": "",
    "BillToAddressLine2": "",
    "BillToAddressLine3": "",
    "BillToAddressLine4": "",
    "BillToCity": "",
    "BillToStateProvince": "",
    "BillToZipPostalCode": "",
    "BillToCountry": "",
    "BillToPhoneNumber": "",
    "BillToFaxNumber": "",
    "BillToContact": "",
    "ShipToLocationCode": "WAREHOUSE",
    "ShipToName": "Main Warehouse",
    "ShipToAddressLine1": "",
    "ShipToAddressLine2": "",
    "ShipToAddressLine3": "",
    "ShipToAddressLine4": "",
    "ShipToCity": "Toronto",
    "ShipToStateProvince": "",
    "ShipToZipPostalCode": "",
    "ShipToCountry": "",
    "ShipToPhoneNumber": "",
    "ShipToFaxNumber": "",
    "ShipToContact": "",
    "CustomerDiscountLevel": "Base",
    "DefaultPriceListCode": "",
    "PurchaseOrderNumber": "SO-10045",
    "Territory": "",
    "TermsCode": "NET30",
    "TotalTermsAmountDue": 0,
    "DiscountAvailable": 0,
    "TermsRateOverride": false,
    "OrderReference": "",
    "OrderType": "Active",
    "OrderDate": "2026-12-07T00:00:00Z",
    "ExpectedShipDate": "2026-12-10T00:00:00Z",
    "QuoteExpirationDate": null,
    "OrderFiscalYear": "",
    "OrderFiscalPeriod": "Num1",
    "ShipViaCode": "",
    "ShipViaCodeDescription": "",
    "LastInvoiceNumber": "",
    "NumberOfInvoices": 0,
    "FreeOnBoardPoint": "",
    "TemplateCode": "",
    "DefaultLocationCode": "",
    "OnHold": false,
    "OrderDescription": "Web order SO-10045",
    "OrderComment": "",
    "OrderPrintStatus": "None",
    "LastPostingDate": null,
    "OrderNumberOfPrepayments": 0,
    "OverCreditLimit": false,
    "ApprovedLimit": 0,
    "AuthorizingUserID": "",
    "RequiresShippingLabels": false,
    "ShippingLabelsPrinted": false,
    "OrderHomeCurrency": "",
    "OrderRateType": "",
    "OrderSourceCurrency": "",
    "OrderRateDate": null,
    "OrderRate": 0,
    "OrderSpread": 0,
    "OrderRateDateMatching": 0,
    "OrderRateOperator": 0,
    "OrderRateOverrideFlag": false,
    "TotalAmountItems": 0,
    "TotalAmountMiscellaneousCharges": 0,
    "NumberOfLinesOnOrder": 0,
    "NumberOfLabels": 0,
    "PrevPaymentsTotal": 0,
    "PrevPaymentDiscTotal": 0,
    "Salesperson1": "SALES01",
    "Salesperson2": "",
    "Salesperson3": "",
    "Salesperson4": "",
    "Salesperson5": "",
    "SalesPercentage1": 0,
    "SalesPercentage2": 0,
    "SalesPercentage3": 0,
    "SalesPercentage4": 0,
    "SalesPercentage5": 0,
    "RecalculateTax": false,
    "TaxOverridden": false,
    "TaxGroup": "ONTARIO",
    "TaxAuthority1": "",
    "TaxAuthority2": "",
    "TaxAuthority3": "",
    "TaxAuthority4": "",
    "TaxAuthority5": "",
    "TaxClass1": 0,
    "TaxClass2": 0,
    "TaxClass3": 0,
    "TaxClass4": 0,
    "TaxClass5": 0,
    "TaxBase1": 0,
    "TaxBase2": 0,
    "TaxBase3": 0,
    "TaxBase4": 0,
    "TaxBase5": 0,
    "ExcludedTaxAmount1": 0,
    "ExcludedTaxAmount2": 0,
    "ExcludedTaxAmount3": 0,
    "ExcludedTaxAmount4": 0,
    "ExcludedTaxAmount5": 0,
    "IncludedTaxAmount1": 0,
    "IncludedTaxAmount2": 0,
    "IncludedTaxAmount3": 0,
    "IncludedTaxAmount4": 0,
    "IncludedTaxAmount5": 0,
    "Registration1": "",
    "Registration2": "",
    "Registration3": "",
    "Registration4": "",
    "Registration5": "",
    "OrderCompleted": "IncompleteNotIncluded",
    "OrderCompletionDate": null,
    "InvoiceNumber": "",
    "ShipmentDate": null,
    "InvoiceDate": null,
    "InvoiceFiscalYear": "",
    "InvoiceFiscalPeriod": "Num1",
    "NumberOfTermsPayments": 0,
    "TermsPaymentsAsOfDate": null,
    "OrderTotalEstWeight": 0,
    "NextDetailNumber": 0,
    "PostInvoice": false,
    "InvoiceDiscMiscellaneousCharges": false,
    "InvoiceNumberOfPrepayments": 0,
    "NumberLinesQuantityShipped": 0,
    "NumberMiscellaneousChargesLines": 0,
    "OrderTotalBeforeTax": 39.98,
    "OrderInclTaxTotal": 0,
    "OrderItemTotalAmount": 0,
    "OrderDiscountBase": 0,
    "OrderDiscountPercentage": 0,
    "OrderDiscountAmount": 0,
    "OrderTotalMiscellaneousCharges": 0,
    "OrderSubtotalAmount": 39.98,
    "OrderTotalWithInvoiceDisc": 0,
    "OrderExclTaxTotal": 0,
    "OrderTotal": 45.18,
    "OrderAmountDue": 0,
    "INHOMECURR": "",
    "INRATETYPE": "",
    "INSOURCURR": "",
    "INRATEDATE": null,
    "INRATE": 0,
    "INSPREAD": 0,
    "INDATEMTCH": 0,
    "INRATEREP": 0,
    "INRATEOVER": false,
    "ReceiptBatchNumber": 0,
    "BankCode": "",
    "ReceiptType": "",
    "CheckDate": null,
    "CheckFiscalYear": "",
    "CheckFiscalPeriod": "Num1",
    "CheckNumber": "",
    "PaymentAppliedTo": "InvoiceNumber",
    "PaymentInCustomerCurrency": 0,
    "InvoiceTotalTermsDisc": 0,
    "PaymentInBankCurrency": 0,
    "PaymentHomeCurrency": "",
    "PaymentRateType": "",
    "PaymentSourceCurrency": "",
    "PaymentRateDate": null,
    "PaymentRate": 0,
    "PaymentSpread": 0,
    "PaymentRateDateMatching": 0,
    "PaymentRateOperator": 0,
    "PriceListCodeDescription": "",
    "TermsCodeDescription": "",
    "TaxGroupCodeDescription": "",
    "LocationCodeDescription": "",
    "SalespersonName1": "",
    "SalespersonName2": "",
    "SalespersonName3": "",
    "SalespersonName4": "",
    "SalespersonName5": "",
    "TaxAuthority1Description": "",
    "TaxAuthority2Description": "",
    "TaxAuthority3Description": "",
    "TaxAuthority4Description": "",
    "TaxAuthority5Description": "",
    "TaxClass1Description": "",
    "TaxClass2Description": "",
    "TaxClass3Description": "",
    "TaxClass4Description": "",
    "TaxClass5Description": "",
    "OrderSourceCurrencyDescription": "",
    "OrderHomeCurrencyDescription": "",
    "OrderRateTypeDescription": "",
    "InvoiceSourceCurrencyDescription": "",
    "InvoiceHomeCurrencyDescription": "",
    "InvoiceRateTypeDescription": "",
    "PaymentSourceCurrencyDescription": "",
    "PaymentHomeCurrencyDescription": "",
    "PaymentRateTypeDescription": "",
    "TotalTaxAmount1": 0,
    "TotalTaxAmount2": 0,
    "TotalTaxAmount3": 0,
    "TotalTaxAmount4": 0,
    "TotalTaxAmount5": 0,
    "TotalTaxAmount": 0,
    "AuthorizingUserPassword": "",
    "OrderRunningTotal": 0,
    "OrderTotalPayment": 0,
    "OrderTotalPaymentDisc": 0,
    "AmountDueLessCurrencyPrepayment": 0,
    "PerformTaxCalculation": false,
    "PerformCreditLimitCheck": false,
    "OrderSource": "Entered",
    "PerformShipAll": false,
    "DOSConversionInProgress": false,
    "PerformForcedTaxCalculation": false,
    "PerformManualTaxDistribution": false,
    "TaxCalculationInProgress": false,
    "AutoTaxCalculationStatus": false,
    "OriginatingQuoteNumber": "",
    "DisplayRateWarning": false,
    "CustomerExists": false,
    "InvoiceWillBeProduced": false,
    "SecurityEnabled": false,
    "UserCanApproveCreditLift": false,
    "RecalcMultiPaymentDates": false,
    "BillToEmail": "",
    "BillToContactPhone": "",
    "BillToContactFax": "",
    "BillToContactEmail": "",
    "ShipToEmail": "",
    "ShipToContactPhone": "",
    "ShipToContactFax": "",
    "ShipToContactEmail": "",
    "Allowpartialshipments": "No",
    "MultipleQuotes": false,
    "NumberOfQuotes": 0,
    "PerformMultipleQuotesToOrder": false,
    "LastShipmentNumber": "",
    "NumberOfShipments": 0,
    "ShipmentTrackingNumber": "",
    "PostSequenceNumber": 0,
    "ShipmentUniquifier": 0,
    "ShipmentNumber": "",
    "SHIDATE": null,
    "ShipmentHomeCurrency": "",
    "ShipmentRateType": "",
    "ShipmentSourceCurrency": "",
    "ShipmentRateDate": null,
    "ShipmentRate": 0,
    "ShipmentSpread": 0,
    "ShipmentDateMatch": 0,
    "ShipmentRateOperator": 0,
    "ShipmentRateOverrideFlag": false,
    "ShipmentSourceCurrencyDescription": "",
    "ShipmentHomeCurrencyDescription": "",
    "ShipmentRateTypeDescription": "",
    "OrderPartiallyShipped": false,
    "ShipmentTotal": 0,
    "NumberOfOptionalFields": 0,
    "PredecessorUniquifier": 0,
    "PredecessorNumber": "",
    "ProcessOIPCommand": "NothingToProcess",
    "ProcessOECommand": "NoAction",
    "UserEnteredApprovalAmount": 0,
    "CheckingCustomerCreditLimit": false,
    "CheckingCustomerAgingLimit": false,
    "CheckingNatAccountCreditLimit": false,
    "CheckingNatAccountAgingLimit": false,
    "CustomerIsOverCreditLimit": false,
    "CustomerIsOverAgingLimit": false,
    "NatAccountIsOverCreditLimit": false,
    "NatAccountIsOverAgingLimit": false,
    "CustomerCreditLimit": 0,
    "CustomerBalancePosted": 0,
    "CustomerDaysOverdue": 0,
    "CustomerOverdueLimit": 0,
    "CustomerBalanceOverdue": 0,
    "NatAccountCreditLimit": 0,
    "NatAccountBalance": 0,
    "NatAccountDaysOverdue": 0,
    "NatAccountOverdueLimit": 0,
    "NatAccountBalanceOverdue": 0,
    "ARPendingTransactionIncluded": false,
    "OEPendingTransactionIncluded": false,
    "OtherPendingTransactionIncluded": false,
    "ARPendingBalance": 0,
    "OEPendingBalance": 0,
    "OtherPendingBalance": 0,
    "CustomerTotalOutstanding": 0,
    "NatAccountTotalOutstanding": 0,
    "CustomerLimitLeft": 0,
    "NatAccountLimitLeft": 0,
    "CustomerLimitExceeded": 0,
    "NatAccountLimitExceeded": 0,
    "LastInvoiceAmount": 0,
    "LastInvoiceDate": null,
    "LastPaymentAmount": 0,
    "LastPaymentDate": null,
    "DrivenbyUI": false,
    "ItemDetailDiscountTotal": 0,
    "MiscellaneousChargeDetailDiscountTot": 0,
    "DetailDiscountTotal": 0,
    "DetailDiscountPercentage": 0,
    "DocumentNetOfDetailDisc": 0,
    "AutoCalculationTaxReportingAmounts": 0,
    "TaxReportingTRCurrency": "",
    "TRRateType": "",
    "TRRateDate": null,
    "TRRate": 0,
    "TRSpread": 0,
    "TRRateDateMatching": 0,
    "TRRateOperator": 0,
    "TRRateOverrideFlag": false,
    "TRExcludedTaxAmount1": 0,
    "TRExcludedTaxAmount2": 0,
    "TRExcludedTaxAmount3": 0,
    "TRExcludedTaxAmount4": 0,
    "TRExcludedTaxAmount5": 0,
    "TRIncludedTaxAmount1": 0,
    "TRIncludedTaxAmount2": 0,
    "TRIncludedTaxAmount3": 0,
    "TRIncludedTaxAmount4": 0,
    "TRIncludedTaxAmount5": 0,
    "TRTaxAmount1": 0,
    "TRTaxAmount2": 0,
    "TRTaxAmount3": 0,
    "TRTaxAmount4": 0,
    "TRTaxAmount5": 0,
    "TRExcludedTaxTotal": 0,
    "TRIncludedTaxTotal": 0,
    "TRTaxTotal": 0,
    "TaxReportingShipmentTRCurr": "",
    "TRShipmentRateType": "",
    "TRShipmentRateDate": null,
    "TRShipmentRate": 0,
    "TRShipmentSpread": 0,
    "TRShipmentRateDateMatching": 0,
    "TRShipmentRateOperator": 0,
    "TRShipmentRateOverrideFlag": false,
    "TaxReportingInvoiceTRCurre": "",
    "TRInvoiceRateType": "",
    "TRInvoiceRateDate": null,
    "TRInvoiceRate": 0,
    "TRInvoiceSpread": 0,
    "TRInvoiceRateDateMatching": 0,
    "TRInvoiceRateOperator": 0,
    "TRInvoiceRateOverrideFlag": false,
    "TRCurrencyDescription": "",
    "TRShipmentCurrencyDescription": "",
    "TRInvoiceCurrencyDescription": "",
    "TRRateTypeDescription": "",
    "TRShipmentRateTypeDescriptio": "",
    "TRInvoiceRateTypeDescription": "",
    "PaymentType": "None",
    "PendingPrepaymentAmount": 0,
    "OrderDiscountAmountOverride": false,
    "JobRelated": false,
    "JobRelatedDetailLines": 0,
    "ProjectInvoicing": false,
    "InvoiceableDetailLines": 0,
    "HasRetainage": false,
    "RetainageTerms": "",
    "RetainageExchangeRate": "UseOriginalDocumentExchangeRate",
    "RetainageTermsDescription": "",
    "CustomerAccountSet": "",
    "CustomerAccountSetDescription": "",
    "EnteredBy": "",
    "ePOSSegmentLength": 0,
    "ShipmentPostingDate": null,
    "InvoicePostingDate": null,
    "PrepaymentDistributedAmount": 0,
    "PrepaymentUnappliedAmount": 0,
    "SageCRMCompanyID": 0,
    "SageCRMOpportunityID": 0,
    "SageCRMPersonID": 0,
    "IncludeInCRMOpportunityTotal": false,
    "QuoteExpired": false,
    "OrderUniqActivatedFromQuote": 0,
    "OrderNumberActivatedFromQuot": "",
    "PromotedCustomerNumber": "",
    "PaymentTypeOnOrder": "None",
    "PaymentCodeOnOrder": "",
    "PaymentCardID": "",
    "OrderHasPreAuthorization": false,
    "OnholdReason": "",
    "IncompleteShipExistForOrder": false,
    "DateRequested": null,
    "TransactionID": "",
    "XMLString": "",
    "ResponseIndicator": "",
    "ResponseCode": "",
    "ResponseMessage": "",
    "AuthorizationCode": "",
    "AVSResult": "",
    "CVVResult": "",
    "TransactionDate": "",
    "VANReference": "",
    "Last4": "",
    "PaymentDescription": "",
    "PaymentTypeID": "",
    "OrderDetails": [
      {
        "OrderUniquifier": 456,
        "LineNumber": 1,
        "LineType": "Item",
        "Item": "A1-103",
        "MiscellaneousChargesCode": "",
        "Description": "Desk Lamp, Black",
        "ItemAccountSet": "",
        "UserSpecifiedCostingMethod": false,
        "PriceList": "WHSALE",
        "Category": "LIGHT",
        "Location": "1",
        "PickingSequence": "",
        "ExpectedShipmentDate": null,
        "StockItem": true,
        "QuantityOrdered": 2,
        "QuantityShipped": 0,
        "QuantityBackordered": 0,
        "QuantityShippedtodate": 0,
        "OriginalQuantityOrdered": 2,
        "POQuantityOrdered": 0,
        "OrderUnitOfMeasure": "EA",
        "OrderUnitConversion": 1,
        "OrderUnitPrice": 19.99,
        "PriceOverride": false,
        "OrderUnitCost": 0,
        "MostRecentUnitCost": 0,
        "StandardUnitCost": 0,
        "AlternateUnitCost1": 0,
        "AlternateUnitCost2": 0,
        "UnitPriceNumberOfDecimals": 0,
        "PricingUnitOfMeasure": "EA",
        "PricingUnitPrice": 19.99,
        "PricingUnitConversion": 1,
        "PriceDiscountPercentage": 0,
        "PriceDiscountAmount": 0,
        "PricingBaseUnit": "",
        "PricingBaseUnitPrice": 0,
        "PricingBaseUnitConversion": 0,
        "CostingUnitOfMeasure": "",
        "CostingUnitCost": 0,
        "CostingUnitConversion": 0,
        "ExtendedOrderAmount": 39.98,
        "ExtendedOrderCost": 0,
        "ExtendedAmount": 39.98,
        "OrderDiscountAmount": 0,
        "ExtendedDetailCost": 0,
        "ExtendedShippedAmountOverride": false,
        "UnitWeight": 0,
        "ExtendedWeight": 0,
        "DetailCompleted": "Notcompleted",
        "RecognizedInItemLocation": false,
        "LostSalesAmount": 0,
        "TaxAuthority1": "",
        "TaxAuthority2": "",
        "TaxAuthority3": "",
        "TaxAuthority4": "",
        "TaxAuthority5": "",
        "TaxClass1": 0,
        "TaxClass2": 0,
        "TaxClass3": 0,
        "TaxClass4": 0,
        "TaxClass5": 0,
        "TaxIncluded1": false,
        "TaxIncluded2": false,
        "TaxIncluded3": false,
        "TaxIncluded4": false,
        "TaxIncluded5": false,
        "TaxBase1": 0,
        "TaxBase2": 0,
        "TaxBase3": 0,
        "TaxBase4": 0,
        "TaxBase5": 0,
        "TaxAmount1": 0,
        "TaxAmount2": 0,
        "TaxAmount3": 0,
        "TaxAmount4": 0,
        "TaxAmount5": 0,
        "TaxRate1": 0,
        "TaxRate2": 0,
        "TaxRate3": 0,
        "TaxRate4": 0,
        "TaxRate5": 0,
        "DetailNumber": 0,
        "UseCommentsInstructions": false,
        "TotalOrderMostRecentCost": 0,
        "TotalOrderStandardCost": 0,
        "TotalOrderCost1": 0,
        "TotalOrderCost2": 0,
        "TotalInvoiceMostRecentCost": 0,
        "TotalInvoiceStandardCost": 0,
        "TotalInvoiceCost1": 0,
        "TotalInvoiceCost2": 0,
        "PriceListDescription": "",
        "CategoryDescription": "",
        "LocationDescription": "",
        "TaxAuthority1Description": "",
        "TaxAuthority2Description": "",
        "TaxAuthority3Description": "",
        "TaxAuthority4Description": "",
        "TaxAuthority5Description": "",
        "TaxClass1Description": "",
        "TaxClass2Description": "",
        "TaxClass3Description": "",
        "TaxClass4Description": "",
        "TaxClass5Description": "",
        "DrivenbyUI": false,
        "FoundNegativeInventory": false,
        "NonstockClearingAccount": "",
        "NonstockClearingAccountDescription": "",
        "InterprocessCommID": 0,
        "ForcePopupSNOnQuantityOrdered": false,
        "ForcePopupSNOnQuantityShipped": false,
        "PopupSN": "No",
        "CloseSN": false,
        "LTSetID": 0,
        "ForcePopupLTOnQuantityOrdered": false,
        "ForcePopupLTOnQuantityShipped": false,
        "PopupLT": "No",
        "CloseLT": false,
        "AverageUnitCost": 0,
        "LastUnitCost": 0,
        "TotalOrderAverageCost": 0,
        "TotalOrderLastCost": 0,
        "TotalInvoiceAverageCost": 0,
        "TotalInvoiceLastCost": 0,
        "CopyThisDetailLine": false,
        "QuoteNumber": "",
        "QuoteDetailLineNumber": 0,
        "ShipmentTrackingNumber": "",
        "ShipViaCode": "",
        "ShipViaCodeDescription": "",
        "DiscountPercent": 0,
        "ExtendedDiscountedPrice": 0,
        "QuantityCommitted": 0,
        "ManufacturersItemNumber": "",
        "CustomerItemNumber": "",
        "TrueQuantityCommitted": 0,
        "ItemSerialized": false,
        "UnformattedItemNumber": "",
        "NumberOfOptionalFields": 0,
        "KittingBOM": "None",
        "KitBOMNumber": "",
        "BOMBuildQuantity": 0,
        "BOMBuildUnit": "",
        "BOMBuildUnitConversion": 0,
        "PredecessorNumber": "",
        "PredecessorUniquifier": 0,
        "PredecessorLineNumber": 0,
        "ProcessCommand": "NothingToProcess",
        "NextComponentNumber": 0,
        "ePOSPromotionID": 0,
        "ShipmentUniquifier": 0,
        "PricingBaseWeightUnit": "",
        "OrderWeightUOM": "",
        "OrderWeightConversionFactor": 0,
        "PricingWeightUOM": "",
        "PricingWeightConversionFactor": 0,
        "PricingBaseWeightConvFactor": 0,
        "DefWeightUOMUnitWeight": 0,
        "DefWeightUOMExtUnitWeight": 0,
        "PriceBy": "Quantity",
        "PriceCheckPending": false,
        "PriceApprovedBy": "",
        "ApprovingUsersPassword": "",
        "PriceApprovalNeeded": false,
        "WeightUOMDescription": "",
        "HeaderDiscount": 0,
        "TRTaxAmount1": 0,
        "TRTaxAmount2": 0,
        "TRTaxAmount3": 0,
        "TRTaxAmount4": 0,
        "TRTaxAmount5": 0,
        "ExtendedAmountNetOfTax": 0,
        "DiscountedExtendedAmount": 0,
        "TaxTotal": 0,
        "TRTaxTotal": 0,
        "PickingSlipPrinted": false,
        "JobRelated": false,
        "ContractCode": "",
        "ProjectCode": "",
        "CategoryCode": "",
        "CostClass": "None",
        "ProjectStyle": "None",
        "ProjectType": "None",
        "AccountingMethod": "None",
        "BillingType": "None",
        "RevenueBillingAccount": "",
        "COGSWIPAccount": "",
        "RetainagePercent": 0,
        "RetainageDays": 0,
        "DefaultOEPrice": "None",
        "ARItemNumber": "",
        "ARItemUnit": "",
        "Level1Name": "",
        "Level2Name": "",
        "Level3Name": "",
        "UnformattedContractCode": "",
        "PrepaymentDistributed": 0,
        "ExtPriceNetOfDiscIncludeTax": 0,
        "SerialQuantity": 0,
        "LotQuantity": 0,
        "SerialQuantityShipped": 0,
        "LotQuantityShipped": 0,
        "SerialLotQuantityToProcess": 0,
        "NumberOfLotsToGenerate": 0,
        "QuantityperLot": 0,
        "AllocateFromSerial": "",
        "AllocateFromLot": "",
        "ItemSerializedLotted": "None",
        "SerialLotWindowHandle": 0,
        "UseSimplePriceChecking": 0,
        "DateRequested": null,
        "NoninteractivePriceApproval": false,
        "OrderDetailOptionalFields": [],
        "OrderBOMDetails": [],
        "OrderKittingDetails": [],
        "OrderDetailSerialNumbers": [],
        "OrderDetailLotNumbers": [],
        "UpdateOperation": "Unspecified",
        "Warnings": [],
        "ETag": "",
        "IsDeleted": false,
        "IsNewLine": false,
        "HasChanged": false,
        "DisplayIndex": 0,
        "ChangeSequence": 0,
        "PreviousKey": ""
      }
    ],
    "OrderCommentsInstructions": [],
    "OrderPaymentSchedules": [],
    "OrderFromQuotes": [],
    "OrderOptionalFields": [],
    "UpdateOperation": "Unspecified",
    "__cursor": "2026120710014963"
  }
]
```

---

#### Invoice created or updated

The **Invoice created or updated** trigger fires when an invoice for another app's order is created or changed in Sage 300. Use it to send the invoice back to your store, a payment app, or the customer by email. It returns the whole invoice with its lines.

##### Select Credentials and Action Events

<img src="/img/credentials/sage-300/sage-300-trigger-invoice-select-credential.jpg" alt="appse ai Sage 300 Invoice created or updated - Select Credentials and Action Events" width="700" />

Click on **Continue** button

---

##### Configuration Fields

| Field | Description |
|-------|-------------|
| Fetch invoices since | The date to start from on the first poll. (e.g., `2026-12-01`) Leave blank to start from today. |
| Page size | Invoices to fetch per poll, from `1` to `100`. (default: `10`) Keep it small — each invoice carries its lines. |

:::note
**Which records fire:** Only invoices that have a **Customer PO** (`PurchaseOrderNumber`) and an invoice subtotal of `0`. Invoices are read-only: appse ai cannot create or change them. An invoice record has over 300 fields, including detail lines. Map only the ones you need.
:::

Click on **Continue**, then **Run** the node.

---

##### Example Configuration

<img src="/img/credentials/sage-300/sage-300-trigger-invoice-config.jpg" alt="Sage 300 Invoice created or updated - Example Configuration" width="700" />

---

##### Result

```json
[
  {
    "InvoiceUniquifier": 123,
    "OrderNumber": "OE0000456",
    "ICDayEndTransactionNumber": 0,
    "CustomerNumber": "WEB-1001",
    "BillTo": "Northwind Traders",
    "BillToAddress1": "",
    "BillToAddress2": "",
    "BillToAddress3": "",
    "BillToAddress4": "",
    "BillToCity": "",
    "BillToState": "",
    "BillToZipCode": "",
    "BillToCountry": "",
    "BillToPhone": "",
    "BillToFax": "",
    "BillToContact": "",
    "ShipToAddressCode": "",
    "ShipTo": "",
    "ShipToAddress1": "",
    "ShipToAddress2": "",
    "ShipToAddress3": "",
    "ShipToAddress4": "",
    "ShipToCity": "",
    "ShipToState": "",
    "ShipToZipCode": "",
    "ShipToCountry": "",
    "ShipToPhone": "",
    "ShipToFax": "",
    "ShipToContact": "",
    "CustomerDiscountLevel": "Base",
    "PriceListCode": "",
    "PurchaseOrderNumber": "SO-10045",
    "Territory": "",
    "TermsCode": "NET30",
    "TotalTermsAmountDue": 0,
    "TermsRateOverride": false,
    "Reference": "",
    "OrderDate": null,
    "ShipViaCode": "",
    "ShipViaCodeDescription": "",
    "FreeOnBoardPoint": "",
    "TemplateCode": "",
    "Location": "",
    "Description": "",
    "Comment": "",
    "ShipmentDate": "2026-12-07T00:00:00Z",
    "InvoiceDate": "2026-12-07T00:00:00Z",
    "InvoiceFiscalYear": "",
    "InvoiceFiscalPeriod": "Num1",
    "NumberOfLinesInInvoice": 0,
    "NumberOfLabels": 0,
    "NumberOfTermsPayments": 0,
    "TermsPaymentsAsOfDate": null,
    "InvoiceTotalEstimatedWeight": 0,
    "NextDetailNumber": 0,
    "InvoiceStatus": "Documentshippednotcosted",
    "InvoicePrinted": false,
    "InvoiceDiscOnMiscellaneousCharges": false,
    "PostingDate": null,
    "CompletionDate": null,
    "RequiresShippingLabels": false,
    "ShippingLabelsPrinted": false,
    "InvoiceTotalBeforeTax": 0,
    "InvoiceIncludedTaxTotAmount": 0,
    "InvoiceItemTotalAmount": 0,
    "InvoiceDiscountBase": 0,
    "InvoiceDiscountPercentage": 0,
    "InvoiceDiscountAmount": 0,
    "InvoiceTotalMiscellaneousCharges": 0,
    "InvoiceSubtotalAmount": 0,
    "InvoiceTotalWithInvoiceDisc": 0,
    "InvoiceExcludedTaxTotAmount": 0,
    "InvoiceTotalWithTax": 0,
    "InvoiceHomeCurrency": "",
    "InvoiceRateType": "",
    "InvoiceSourceCurrency": "",
    "InvoiceRateDate": null,
    "InvoiceRate": 0,
    "InvoiceSpread": 0,
    "InvoiceRateDateMatching": 0,
    "InvoiceRateOperator": 0,
    "InvoiceRateOverrideFlag": false,
    "Salesperson1": "",
    "Salesperson2": "",
    "Salesperson3": "",
    "Salesperson4": "",
    "Salesperson5": "",
    "SalesPercentage1": 0,
    "SalesPercentage2": 0,
    "SalesPercentage3": 0,
    "SalesPercentage4": 0,
    "SalesPercentage5": 0,
    "TaxOverridden": false,
    "TaxGroup": "ONTARIO",
    "TaxAuthority1": "",
    "TaxAuthority2": "",
    "TaxAuthority3": "",
    "TaxAuthority4": "",
    "TaxAuthority5": "",
    "TaxClass1": 0,
    "TaxClass2": 0,
    "TaxClass3": 0,
    "TaxClass4": 0,
    "TaxClass5": 0,
    "TaxBase1": 0,
    "TaxBase2": 0,
    "TaxBase3": 0,
    "TaxBase4": 0,
    "TaxBase5": 0,
    "ExcludedTaxAmount1": 0,
    "ExcludedTaxAmount2": 0,
    "ExcludedTaxAmount3": 0,
    "ExcludedTaxAmount4": 0,
    "ExcludedTaxAmount5": 0,
    "IncludedTaxAmount1": 0,
    "IncludedTaxAmount2": 0,
    "IncludedTaxAmount3": 0,
    "IncludedTaxAmount4": 0,
    "IncludedTaxAmount5": 0,
    "Registration1": "",
    "Registration2": "",
    "Registration3": "",
    "Registration4": "",
    "Registration5": "",
    "PriceListCodeDescription": "",
    "TermsCodeDescription": "",
    "TaxGroupCodeDescription": "",
    "LocationCodeDescription": "",
    "SalespersonName1": "",
    "SalespersonName2": "",
    "SalespersonName3": "",
    "SalespersonName4": "",
    "SalespersonName5": "",
    "TaxAuthority1Description": "",
    "TaxAuthority2Description": "",
    "TaxAuthority3Description": "",
    "TaxAuthority4Description": "",
    "TaxAuthority5Description": "",
    "TaxClass1Description": "",
    "TaxClass2Description": "",
    "TaxClass3Description": "",
    "TaxClass4Description": "",
    "TaxClass5Description": "",
    "InvoiceSourceCurrencyDescription": "",
    "InvoiceHomeCurrencyDescription": "",
    "InvoiceRateTypeDescription": "",
    "PaymentSourceCurrencyDescription": "",
    "PaymentHomeCurrencyDescription": "",
    "PaymentRateTypeDescription": "",
    "TotalTaxAmount1": 0,
    "TotalTaxAmount2": 0,
    "TotalTaxAmount3": 0,
    "TotalTaxAmount4": 0,
    "TotalTaxAmount5": 0,
    "TotalTaxAmount": 0,
    "InvoicePaymntInCustomerCurrency": 0,
    "InvoicePaymentDiscount": 0,
    "InvoiceAmountDue": 0,
    "AutoTaxCalculationStatus": false,
    "OrderPaymentsTotal": 0,
    "BillToEmail": "",
    "BillToContactPhone": "",
    "BillToContactFax": "",
    "BillToContactEmail": "",
    "ShipToEmail": "",
    "ShipToContactPhone": "",
    "ShipToContactFax": "",
    "ShipToContactEmail": "",
    "RecalculateTax": false,
    "DiscountAvailable": 0,
    "ShipmentHomeCurrency": "",
    "ShipmentRateType": "",
    "ShipmentSourceCurrency": "",
    "ShipmentRateDate": null,
    "ShipmentRate": 0,
    "ShipmentSpread": 0,
    "ShipmentRateDateMatching": 0,
    "ShipmentRateOperator": 0,
    "ShipmentRateOverrideFlag": false,
    "ShipmentNumber": "SH0000789",
    "GenerateFromMultipleShipments": false,
    "FromHowManyShipments": 0,
    "InvoiceNumber": "IN0000123",
    "PrepaymentBatchNumber": 0,
    "PrepaymentBankCode": "",
    "PrepaymentReceiptType": "",
    "PrepaymentCheckDate": null,
    "PrepaymentFiscalYear": "",
    "PrepaymentFiscalPeriod": 0,
    "PrepaymentCheckNumber": "",
    "PrepaymentApplyTo": "InvoiceNumber",
    "PrepaymentInBankCurrency": 0,
    "PrepaymentHomeCurrency": "",
    "PrepaymentRateType": "",
    "PrepaymentSourceCurrency": "",
    "PrepaymentRateDate": null,
    "PrepaymentRate": 0,
    "PrepaymentSpread": 0,
    "PrepaymentDateMatch": 0,
    "PrepaymentRateOperator": 0,
    "GOCALCTAX": false,
    "PerformCreditLimitCheck": false,
    "ShipAll": false,
    "DosConvert": false,
    "ForceTaxCalculation": false,
    "DistributeManualTax": false,
    "TaxCalculationInProgress": false,
    "InvoiceRunningTotal": 0,
    "DisplayRateWarning": false,
    "CustomerExists": false,
    "RecalcMultiPaymentDates": false,
    "GenerateInvoiceFromSingleShip": false,
    "GenerateInvoiceFromMultShips": false,
    "ShipmentRateTypeDescription": "",
    "ShipmentTrackingNumber": "",
    "Allowpartialshipments": "No",
    "OverCreditLimit": false,
    "ApprovedLimit": 0,
    "AuthorizingUserID": "",
    "AuthorizingUserPassword": "",
    "UserCanApproveCreditLift": false,
    "NumberOfOptionalFields": 0,
    "ShipmentUniquifier": 0,
    "ProcessOIPCommand": "NothingToProcess",
    "DocumentDiscountBaseWithTax": 0,
    "DocumentDiscountBaseWithoutTax": 0,
    "ProcessOECommand": "NoAction",
    "UserEnteredApprovalAmount": 0,
    "CheckingCustomerCreditLimit": false,
    "CheckingCustomerAgingLimit": false,
    "CheckingNatAccountCreditLimit": false,
    "CheckingNatAccountAgingLimit": false,
    "CustomerIsOverCreditLimit": false,
    "CustomerIsOverAgingLimit": false,
    "NatAccountIsOverCreditLimit": false,
    "NatAccountIsOverAgingLimit": false,
    "CustomerCreditLimit": 0,
    "CustomerBalancePosted": 0,
    "CustomerDaysOverdue": 0,
    "CustomerOverdueLimit": 0,
    "CustomerBalanceOverdue": 0,
    "NatAccountCreditLimit": 0,
    "NatAccountBalance": 0,
    "NatAccountDaysOverdue": 0,
    "NatAccountOverdueLimit": 0,
    "NatAccountBalanceOverdue": 0,
    "ARPendingTransactionIncluded": false,
    "OEPendingTransactionIncluded": false,
    "OtherPendingTransactionIncluded": false,
    "ARPendingBalance": 0,
    "OEPendingBalance": 0,
    "OtherPendingBalance": 0,
    "CustomerTotalOutstanding": 0,
    "NatAccountTotalOutstanding": 0,
    "CustomerLimitLeft": 0,
    "NatAccountLimitLeft": 0,
    "CustomerLimitExceeded": 0,
    "NatAccountLimitExceeded": 0,
    "LastInvoiceAmount": 0,
    "LastInvoiceDate": null,
    "LastPaymentAmount": 0,
    "LastPaymentDate": null,
    "DrivenbyUI": false,
    "ItemDetailDiscountTotal": 0,
    "MiscellaneousChargeDetailDiscountTot": 0,
    "DetailDiscountTotal": 0,
    "DetailDiscountPercentage": 0,
    "DocumentNetOfDetailDisc": 0,
    "AutoCalculationTaxReportingAmounts": 0,
    "TaxReportingTRCurrency": "",
    "TRRateType": "",
    "TRRateDate": null,
    "TRRate": 0,
    "TRSpread": 0,
    "TRRateDateMatching": 0,
    "TRRateOperator": 0,
    "TRRateOverrideFlag": false,
    "TRExcludedTaxAmount1": 0,
    "TRExcludedTaxAmount2": 0,
    "TRExcludedTaxAmount3": 0,
    "TRExcludedTaxAmount4": 0,
    "TRExcludedTaxAmount5": 0,
    "TRIncludedTaxAmount1": 0,
    "TRIncludedTaxAmount2": 0,
    "TRIncludedTaxAmount3": 0,
    "TRIncludedTaxAmount4": 0,
    "TRIncludedTaxAmount5": 0,
    "TRTaxAmount1": 0,
    "TRTaxAmount2": 0,
    "TRTaxAmount3": 0,
    "TRTaxAmount4": 0,
    "TRTaxAmount5": 0,
    "TRExcludedTaxTotal": 0,
    "TRIncludedTaxTotal": 0,
    "TRTaxTotal": 0,
    "TaxReportingShipmentTRCurr": "",
    "TRShipmentRateType": "",
    "TRShipmentRateDate": null,
    "TRShipmentRate": 0,
    "TRShipmentSpread": 0,
    "TRShipmentRateDateMatching": 0,
    "TRShipmentRateOperator": 0,
    "TRShipmentRateOverrideFlag": false,
    "TRShipmentCurrencyDescription": "",
    "TRInvoiceCurrencyDescription": "",
    "TRShipmentRateTypeDescriptio": "",
    "TRInvoiceRateTypeDescription": "",
    "TaxVersion": 0,
    "PaymentType": "None",
    "InvoiceDiscountAmountOverride": false,
    "JobRelated": false,
    "JobRelatedDetailLines": 0,
    "HasRetainage": false,
    "RetainageTerms": "",
    "RetainageAmount": 0,
    "RetainagePercent": 0,
    "RetainageExchangeRate": "UseOriginalDocumentExchangeRate",
    "RetainageTaxBase1": 0,
    "RetainageTaxBase2": 0,
    "RetainageTaxBase3": 0,
    "RetainageTaxBase4": 0,
    "RetainageTaxBase5": 0,
    "RetainageTaxAmount1": 0,
    "RetainageTaxAmount2": 0,
    "RetainageTaxAmount3": 0,
    "RetainageTaxAmount4": 0,
    "RetainageTaxAmount5": 0,
    "RetainageTermsDescription": "",
    "CustomerAccountSet": "",
    "CustomerAccountSetDescription": "",
    "EnteredBy": "",
    "DATEBUS": null,
    "ShipmentPaymentsTotal": 0,
    "PrepaymentDistributedAmount": 0,
    "PrepaymentUnappliedAmount": 0,
    "TotalRetainageTaxAmount": 0,
    "SageCRMOpportunityLines": 0,
    "PreAuthExistsForInvoice": false,
    "ExportDeclarationNumber": "",
    "InvoiceDetails": [
      {
        "InvoiceUniquifier": 123,
        "LineUniquifier": 1,
        "LineType": "Item",
        "Item": "A1-103",
        "MiscellaneousChargesCode": "",
        "Description": "Desk Lamp, Black",
        "ItemAccountSet": "",
        "UserSpecifiedCostingMethod": false,
        "PriceList": "",
        "Category": "",
        "Location": "1",
        "PickingSequence": "",
        "ShipmentDate": null,
        "StockItem": false,
        "CurrentQuantityOutstanding": 0,
        "QuantityShipped": 2,
        "QuantityBackordered": 0,
        "InvoiceUnitOfMeasure": "EA",
        "UnitConversion": 0,
        "UnitPrice": 0,
        "PriceOverride": false,
        "UnitCost": 0,
        "MostRecentUnitCost": 0,
        "StandardUnitCost": 0,
        "AlternateUnitCost1": 0,
        "AlternateUnitCost2": 0,
        "UnitPriceNumberOfDecimals": 0,
        "PricingUnit": "",
        "PricingUnitPrice": 0,
        "PricingUnitConversion": 0,
        "PriceDiscountPercentage": 0,
        "PriceDiscountAmount": 0,
        "PricingBaseUnit": "",
        "PricingBaseUnitPrice": 0,
        "PricingBaseUnitConversion": 0,
        "CostingUnit": "",
        "CostingUnitCost": 0,
        "CostingUnitConversion": 0,
        "ExtendedDetailCost": 0,
        "ExtendedShippedPriceMiscellaneousCha": 0,
        "InvoiceDiscountAmount": 0,
        "ExtendedAmountOverride": false,
        "UnitWeight": 0,
        "ExtendedWeight": 0,
        "TaxAuthority1": "",
        "TaxAuthority2": "",
        "TaxAuthority3": "",
        "TaxAuthority4": "",
        "TaxAuthority5": "",
        "TaxClass1": 0,
        "TaxClass2": 0,
        "TaxClass3": 0,
        "TaxClass4": 0,
        "TaxClass5": 0,
        "TaxIncluded1": false,
        "TaxIncluded2": false,
        "TaxIncluded3": false,
        "TaxIncluded4": false,
        "TaxIncluded5": false,
        "TaxBase1": 0,
        "TaxBase2": 0,
        "TaxBase3": 0,
        "TaxBase4": 0,
        "TaxBase5": 0,
        "TaxAmount1": 0,
        "TaxAmount2": 0,
        "TaxAmount3": 0,
        "TaxAmount4": 0,
        "TaxAmount5": 0,
        "TaxRate1": 0,
        "TaxRate2": 0,
        "TaxRate3": 0,
        "TaxRate4": 0,
        "TaxRate5": 0,
        "DetailNumber": 0,
        "HaveCommentsInstructions": false,
        "PriceListDescription": "",
        "CategoryDescription": "",
        "LocationDescription": "",
        "TaxAuthority1Description": "",
        "TaxAuthority2Description": "",
        "TaxAuthority3Description": "",
        "TaxAuthority4Description": "",
        "TaxAuthority5Description": "",
        "TaxClass1Description": "",
        "TaxClass2Description": "",
        "TaxClass3Description": "",
        "TaxClass4Description": "",
        "TaxClass5Description": "",
        "NonstockClearingAccount": "",
        "NonstockClearingAccountDescription": "",
        "AverageUnitCost": 0,
        "LastUnitCost": 0,
        "ShipmentNumber": "",
        "ShipmentDetailLineNumber": 0,
        "TotalMostRecentCost": 0,
        "TotalStandardCost": 0,
        "TotalAlternateCost1": 0,
        "TotalAlternateCost2": 0,
        "TotalAverageCost": 0,
        "TotalLastCost": 0,
        "ShipmentTrackingNumber": "",
        "ShipViaCode": "",
        "ShipViaCodeDescription": "",
        "DiscountPercent": 0,
        "ExtendedDiscountedPrice": 0,
        "OrderQuantityOrdered": 0,
        "OrderQuantityBackordered": 0,
        "OrderQuantityCommitted": 0,
        "OrderQuantityTrueCommitted": 0,
        "OrderQuantityShippedtodate": 0,
        "OrderUnitOfMeasure": "EA",
        "OrderUnitConversion": 0,
        "ManufacturersItemNumber": "",
        "CustomerItemNumber": "",
        "QuantityCommitted": 0,
        "QuantityTrueCommitted": 0,
        "OrderNumber": "",
        "OrderDetailNumber": 0,
        "RefreshOrderQuantityatUpdate": false,
        "OriginalQuantityshipped": 0,
        "DrivenbyUI": false,
        "FoundNegativeInventory": false,
        "Action": 0,
        "ShipmentUniquifier": 0,
        "OrderDate": null,
        "SHIDATE": null,
        "NumberOfOptionalFields": 0,
        "KittingBOM": "None",
        "KitBOMNumber": "",
        "BOMBuildQuantity": 0,
        "BOMBuildUnit": "",
        "BOMBuildUnitConversion": 0,
        "UnformattedItemNumber": "",
        "ShipmentLineNumber": 0,
        "ProcessCommand": "NothingToProcess",
        "ePOSPromotionID": 0,
        "SubjectToPaymentDiscount": "No",
        "PaymentDiscountBaseWithTax": 0,
        "PaymentDiscountBaseWithoutTa": 0,
        "PricingBaseWeightUnit": "",
        "WeightUnitOfMeasure": "",
        "WeightConversionFactor": 0,
        "PricingWeightUOM": "",
        "PricingWeightConversionFactor": 0,
        "PricingBaseWeightConvFactor": 0,
        "DefWeightUOMUnitWeight": 0,
        "DefWeightUOMExtUnitWeight": 0,
        "PriceBy": "Quantity",
        "PriceCheckPending": false,
        "PriceApprovedBy": "",
        "ApprovingUsersPassword": "",
        "PriceApprovalNeeded": false,
        "WeightUOMDescription": "",
        "HeaderDiscount": 0,
        "TRTaxAmount1": 0,
        "TRTaxAmount2": 0,
        "TRTaxAmount3": 0,
        "TRTaxAmount4": 0,
        "TRTaxAmount5": 0,
        "ExtendedAmountNetOfTax": 0,
        "DiscountedExtendedAmount": 0,
        "TaxTotal": 0,
        "TRTaxTotal": 0,
        "CostOfGoods": 0,
        "RecordCosted": false,
        "JobRelated": false,
        "ContractCode": "",
        "ProjectCode": "",
        "CategoryCode": "",
        "CostClass": "None",
        "ProjectStyle": "None",
        "ProjectType": "None",
        "AccountingMethod": "None",
        "BillingType": "None",
        "RevenueBillingAccount": "",
        "COGSWIPAccount": "",
        "RetainageAmount": 0,
        "RetainagePercent": 0,
        "RetainageDays": 0,
        "RetainageDueDate": null,
        "RetainageDueDateOverride": false,
        "RetainageAmountOverride": false,
        "RetainageTaxBase1": 0,
        "RetainageTaxBase2": 0,
        "RetainageTaxBase3": 0,
        "RetainageTaxBase4": 0,
        "RetainageTaxBase5": 0,
        "RetainageTaxAmount1": 0,
        "RetainageTaxAmount2": 0,
        "RetainageTaxAmount3": 0,
        "RetainageTaxAmount4": 0,
        "RetainageTaxAmount5": 0,
        "DefaultOEPrice": "None",
        "Level1Name": "",
        "Level2Name": "",
        "Level3Name": "",
        "UnformattedContractCode": "",
        "PrepaymentDistributed": 0,
        "ExtPriceNetOfDiscIncludeTax": 0,
        "DetailAmountDue": 0,
        "SerialQuantity": 0,
        "LotQuantity": 0,
        "SerialLotQuantityToProcess": 0,
        "NumberOfLotsToGenerate": 0,
        "QuantityperLot": 0,
        "AllocateFromSerial": "",
        "AllocateFromLot": "",
        "ItemSerializedLotted": "None",
        "SerialLotWindowHandle": 0,
        "SageCRMCompanyID": 0,
        "SageCRMOpportunityID": 0,
        "NoninteractivePriceApproval": false,
        "InvoiceDetailOptionalFields": [],
        "InvoiceBOMDetails": [],
        "InvoiceKittingDetails": [],
        "InvoiceDetailSerialNumbers": [],
        "InvoiceDetailLotNumbers": [],
        "UpdateOperation": "Unspecified",
        "Warnings": [],
        "ETag": "",
        "IsDeleted": false,
        "IsNewLine": false,
        "HasChanged": false,
        "DisplayIndex": 0,
        "ChangeSequence": 0,
        "PreviousKey": ""
      }
    ],
    "InvoiceCommentsInstructions": [],
    "InvoicePaymentSchedules": [],
    "MultipleShipmentsToInvoice": [],
    "InvoiceOptionalFields": [],
    "UpdateOperation": "Unspecified",
    "__cursor": "2026120710014963"
  }
]
```

---

</TabItem>

<TabItem value="actions" label="Actions">

### Action Events

Actions use the **Sage 300 Web API**.

- **Search**
  - [Search records](#search-records)
- **Customers**
  - [Create customer](#create-customer)
  - [Update customer](#update-customer)
- **Ship-To Addresses**
  - [Create ship-to address](#create-ship-to-address)
  - [Update ship-to address](#update-ship-to-address)
- **Orders**
  - [Create sales order](#create-sales-order)

:::note
Sage rejects the **whole** call if a code you send does not exist in Sage — customer group, terms, tax group, price list, location, unit of measure, or an optional field — or if the customer number or ship-to code already exists. Create or check the code in Sage first.
:::

### Search Actions

#### Search records

The **Search records** action returns a list of Sage 300 records of one type, narrowed with an OData filter.

##### Select Credentials and Action Events

<img src="/img/credentials/sage-300/sage-300-action-search-records-select-credential.jpg" alt="appse ai Sage 300 Search records - Select Credentials and Action Events" width="700" />

Click on **Continue** button

---

##### Configuration Fields

| Field | Description |
|-------|-------------|
| Record type | **AR Customer** (`AR/ARCustomers`, default), **IC Item** (`IC/ICItems`), or **Sales Order** (`OE/OEOrders`). |
| Filter value | OData `$filter` expression without the `$filter=` prefix. Text values go in single quotes. Field names are case-sensitive. |
| Limit of records | Maximum records to return. Defaults to `10`. |
| Select fields to fetch | Comma-separated fields to return, e.g. `CustomerNumber,CustomerName`. Leave blank to return every field. |

**Filter examples**

| Record type | Filter value |
|-------------|--------------|
| AR Customer | `CustomerNumber eq '1200'` |
| IC Item | `UnformattedItemNumber eq 'A1400G'` |
| Sales Order | `PurchaseOrderNumber eq 'SO-10045'` |

:::note
**Record type**, **Filter value**, and **Limit of records** are mandatory. Always set **Select fields to fetch** on anything that runs often — a sales order has 412 fields and an item 106.

Only `$filter`, `$select`, and `$top` are supported — no `$orderby`, no `$expand`. Optional fields cannot be used in a filter.
:::

:::tip
Use this action before **Create customer** or **Create sales order** to check whether the record already exists. Search a sales order by `PurchaseOrderNumber`, which holds your external order ID.
:::

Click on **Continue**, then **Run** the node.

---

##### Example Configuration

<img src="/img/credentials/sage-300/sage-300-action-search-records-config.jpg" alt="Sage 300 Search records - Example Configuration" width="700" />

---

##### Result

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

### Customers Actions

#### Create customer

The **Create customer** action creates an A/R customer in your Sage 300 system, using `POST AR/ARCustomers`. Optional field values can be set in the same call.

##### Select Credentials and Action Events

<img src="/img/credentials/sage-300/sage-300-action-create-customer-select-credential.jpg" alt="appse ai Sage 300 Create customer - Select Credentials and Action Events" width="700" />

Click on **Continue** button

---

##### Configuration Fields

| Field | Description |
|-------|-------------|
| Customer number | The unique customer code. Sage rejects the call if it already exists. It is the record key and **cannot be changed later**. |
| Customer name | Full name as it should appear on documents. |
| Customer group code | The A/R customer group. It supplies account set, terms, and other defaults. Pick from the list of groups in Sage, or type or map a code. |
| Short name | Leave blank and Sage derives one from the name. |
| Status | **Active** (default) or **Inactive**. |
| Address line 1–4 | Customer address lines. |
| City |  |
| State / province |  |
| Zip / postal code |  |
| Country |  |
| Contact name | Primary contact. |
| Phone number |  |
| Fax number |  |
| Email |  |
| Website |  |
| Currency code | For example `CAD` or `USD`. Settable only on a multicurrency company, and not changeable once documents exist. Leave blank to take the group's currency. |
| Account type | **Open Item** (default) keeps each invoice separate until paid. **Balance Forward** carries a running balance. |
| Terms code | Pick from the list of terms in Sage, or type or map a code. Leave blank to inherit the group's terms. |
| Territory code |  |
| Price list code | Default price list when the customer is put on an order. Pick from the I/C price lists in Sage, or type or map a code. |
| Credit limit | In the customer's currency. Enforced only when **Check credit limit** is **Yes**. |
| Check credit limit | **Yes** or **No**. |
| Tax group | Must already exist in Sage. Drives tax on every document for this customer. |
| Salesperson | Primary salesperson. Pick from the A/R salespersons in Sage, or type or map a code. |
| Optional fields: Optional field | Code of the Sage optional field, e.g. `EXTID`. Must already be set up in Sage for A/R customers, or the **whole call is rejected**. |
| Optional fields: Value | The value to store, e.g. `CRM-4471`. |

:::note
**Customer number**, **Customer name**, and **Customer group code** are mandatory. All other fields are optional.

Sage cannot filter on optional fields. If you need to find this customer again by an external ID, store that ID in a filterable field too. To avoid duplicates, run **Search records** on `CustomerNumber` first.
:::

Click on **Continue**, then **Run** the node.

---

##### Example Configuration

<img src="/img/credentials/sage-300/sage-300-action-create-customer-config.jpg" alt="Sage 300 Create customer - Example Configuration" width="700" />

---

##### Result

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

<img src="/img/credentials/sage-300/sage-300-action-update-customer-select-credential.jpg" alt="appse ai Sage 300 Update customer - Select Credentials and Action Events" width="700" />

Click on **Continue** button

---

##### Configuration Fields

| Field | Description |
|-------|-------------|
| Customer number | Identifies the customer to change. It cannot be renamed. A number that does not exist returns `404`. |
| Customer name | New name for the customer. |
| Customer group code | Pick from the list of groups in Sage, or type or map a code. Changing the group does not alter documents already posted. |
| Short name | Abbreviated name used for sorting and lookups. |
| Status | **Active** or **Inactive**. **Inactive** stops new documents but leaves existing ones untouched. |
| Address line 1–4 | Customer address lines. |
| City |  |
| State / province |  |
| Zip / postal code |  |
| Country |  |
| Contact name | Primary contact. |
| Phone number |  |
| Fax number |  |
| Email |  |
| Website |  |
| Terms code | Pick from the list of terms in Sage, or type or map a code. |
| Territory code |  |
| Price list code | Pick from the I/C price lists in Sage, or type or map a code. |
| Credit limit | In the customer's currency. Enforced only when **Check credit limit** is **Yes**. |
| Check credit limit | **Yes** or **No**. |
| Tax group | Must already exist in Sage. Drives tax on every document for this customer. |
| Salesperson | Pick from the A/R salespersons in Sage, or type or map a code. |
| Optional fields: Optional field | Code of the Sage optional field. Must already be set up in Sage for A/R customers, or the **whole call is rejected**. |
| Optional fields: Value | The value to store. |

:::note
**Customer number** is mandatory. All other fields are optional.
:::

:::caution
A blank field is left unchanged. You cannot clear a value by leaving it empty. The update overwrites whatever is in Sage at that moment, with no check for edits made by someone else in between.
:::

Click on **Continue**, then **Run** the node.

---

##### Example Configuration

<img src="/img/credentials/sage-300/sage-300-action-update-customer-config.jpg" alt="Sage 300 Update customer - Example Configuration" width="700" />

---

##### Result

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

### Ship-To Addresses Actions

#### Create ship-to address

The **Create ship-to address** action adds a ship-to location to an existing A/R customer, using `POST AR/ARShipToLocations`. A customer can hold many ship-to addresses, each with its own code.

##### Select Credentials and Action Events

<img src="/img/credentials/sage-300/sage-300-action-create-ship-to-select-credential.jpg" alt="appse ai Sage 300 Create ship-to address - Select Credentials and Action Events" width="700" />

Click on **Continue** button

---

##### Configuration Fields

| Field | Description |
|-------|-------------|
| Customer number | The customer must already exist. Together with the location code it forms the address key — neither can be changed later. |
| Ship-to location code | Short code, unique **within the customer** (e.g., `WAREHOUSE`). Sage rejects a code the customer already has. |
| Description | Name shown when picking a ship-to location. |
| Status | **Active** (default) or **Inactive**. |
| Primary ship-to address | **Yes** or **No**. **Yes** moves the primary flag off whichever address holds it now. |
| Address line 1–4 | Shipping address lines. |
| City |  |
| State / province |  |
| Zip / postal code |  |
| Country |  |
| Contact name |  |
| Phone number |  |
| Fax number |  |
| Email | Email for the location. |
| Contact email | Email of the named contact, when it differs from the location's. |
| Contact phone |  |
| Territory code |  |
| Tax group | Must already exist. Set it when the address is taxed differently from the customer's own — a different state or province usually means a different tax group. |
| Salesperson |  |
| Price list code | Used when this address is selected on an order. |
| Optional fields: Optional field | Code of the Sage optional field. Must already be set up in Sage for ship-to locations, or the **whole call is rejected**. |
| Optional fields: Value | The value to store. |

:::note
**Customer number** and **Ship-to location code** are mandatory. All other fields are optional.
:::

Click on **Continue**, then **Run** the node.

---

##### Example Configuration

<img src="/img/credentials/sage-300/sage-300-action-create-ship-to-config.jpg" alt="Sage 300 Create ship-to address - Example Configuration" width="700" />

---

##### Result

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

<img src="/img/credentials/sage-300/sage-300-action-update-ship-to-select-credential.jpg" alt="appse ai Sage 300 Update ship-to address - Select Credentials and Action Events" width="700" />

Click on **Continue** button

---

##### Configuration Fields

| Field | Description |
|-------|-------------|
| Customer number | Part of the address key, so it cannot be changed. To move an address to another customer, create it there instead. |
| Ship-to location code | Also part of the key. If the customer and code do not match an existing address, Sage returns `404`. |
| Description | Name shown when picking a ship-to location. |
| Status | **Active** or **Inactive**. |
| Primary ship-to address | **Yes** or **No**. **Yes** moves the primary flag off whichever address holds it now. |
| Address line 1–4 | Shipping address lines. |
| City |  |
| State / province |  |
| Zip / postal code |  |
| Country |  |
| Contact name |  |
| Phone number |  |
| Fax number |  |
| Email | Email for the location. |
| Contact email | Email of the named contact, when it differs from the location's. |
| Contact phone |  |
| Territory code |  |
| Tax group | Must already exist. Check it when the address moves to a different state or province, because the tax group drives tax on orders to this address. |
| Salesperson |  |
| Price list code | Used when this address is selected on an order. |
| Optional fields: Optional field | Code of the Sage optional field. Must already be set up in Sage for ship-to locations, or the **whole call is rejected**. |
| Optional fields: Value | The value to store. |

:::note
**Customer number** and **Ship-to location code** are mandatory. All other fields are optional.
:::

:::caution
A blank field is left unchanged. You cannot clear a value by leaving it empty. The update overwrites whatever is in Sage at that moment, with no check for edits made by someone else in between.
:::

Click on **Continue**, then **Run** the node.

---

##### Example Configuration

<img src="/img/credentials/sage-300/sage-300-action-update-ship-to-config.jpg" alt="Sage 300 Update ship-to address - Example Configuration" width="700" />

---

##### Result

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

### Orders Actions

#### Create sales order

The **Create sales order** action creates an O/E sales order in your Sage 300 system, with its lines and optional fields in the same call, using `POST OE/OEOrders`. Sage returns the order number it assigned.

##### Select Credentials and Action Events

<img src="/img/credentials/sage-300/sage-300-action-create-sales-order-select-credential.jpg" alt="appse ai Sage 300 Create sales order - Select Credentials and Action Events" width="700" />

Click on **Continue** button

---

##### Configuration Fields

| Field | Description |
|-------|-------------|
| Customer number | Must be an existing, active customer. Supplies defaults for terms, tax group, price list, and currency. |
| Customer PO / external order number | The customer's own reference. **Put your source system's order ID here.** It is a native Sage field, so **Search records** can filter on it. |
| Order date | Date only, `YYYY-MM-DD`. Blank uses the session date on the Sage server, which may not be your day. |
| Expected ship date | Date only, `YYYY-MM-DD`. |
| Order type | **Active** (default), **Future**, **Standing**, or **Quote**. A quote does not commit stock. |
| Ship-to location code | Must already exist on the customer. Blank uses the primary address. |
| Default warehouse location | I/C location the lines ship from, unless a line sets its own. A wrong code puts the order on the wrong picking list. |
| Default price list | Blank uses the customer's price list. |
| Terms code | Blank inherits the customer's terms. |
| Ship via code | Carrier or shipping method code. |
| Tax group | Blank inherits from the customer or ship-to. A wrong group silently changes the tax. |
| Salesperson | Primary salesperson credited. |
| On hold | Create the order on hold until released. Default `false`. Useful for payment or credit review. |
| Order lines: Item number | Use the **formatted** number with separators, e.g. `A1-103-0`. |
| Order lines: Quantity | Units to order. |
| Order lines: Unit of measure | e.g. `EA`. Must be a unit defined for the item, or the line is rejected. |
| Order lines: Unit price | Leave blank to let Sage price from the price list. |
| Order lines: Warehouse location | Blank uses the order's default location. |
| Order lines: Description | Overrides the item description on this line. |
| Order lines: Discount percent | Line discount as a percentage. |
| Order lines: Price list | Blank uses the order's default price list. |
| Order lines: Line number | Blank and Sage numbers lines in the order sent. |
| Optional fields: Optional field | Code of the Sage optional field, e.g. `SOURCE`. Must already be set up for O/E orders, or the **whole call is rejected**. |
| Optional fields: Value | The value to store, e.g. `WEBSHOP`. |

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

Click on **Continue**, then **Run** the node.

---

##### Example Configuration

<img src="/img/credentials/sage-300/sage-300-action-create-sales-order-config.jpg" alt="Sage 300 Create sales order - Example Configuration" width="700" />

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
    ]
  }
]
```

---

</TabItem>

</Tabs>

## Support

Need help? Contact the support team at [support@appse.ai](mailto:support@appse.ai)
