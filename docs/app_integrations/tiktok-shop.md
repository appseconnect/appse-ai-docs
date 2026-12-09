---
title: "TikTok Shop"
description: Step-by-step guide to set up TikTok Shop credentials and automate order, product, inventory, fulfillment, and finance workflows in appse ai.
slug: /app-integrations/tiktok-shop/
---

import Tabs from '@theme/Tabs';
import TabItem from '@theme/TabItem';

TikTok Shop is TikTok's social commerce marketplace. Sellers use it to list products, sell through videos and LIVE streams, fulfil orders, and receive payouts. Connecting TikTok Shop to appse ai lets you automate order processing, product and catalog management, stock and price sync, shipment confirmation, and financial reconciliation, all from your AI-powered workflows.

---

## Set Up Credential

:::info

Before you create a TikTok Shop credential in appse ai, make sure you have a [TikTok Shop Seller Center](https://seller.tiktokshop.com/) account that can authorize apps for the shop you want to connect.

:::

appse ai offers two ways to connect. Pick the one that matches your shop's region:

| Credential Type                           | Use it when                                                                                                                      | What you need                                                                                                      |
| ----------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------ |
| **Public app for US shops (Recommended)** | Your shop sells in the **United States**. You connect through appse ai's own TikTok Shop app, so you don't need to create an app. | Your **Shop code**                                                                                                 |
| **Custom app, any region**                | Your shop sells in the **UK, EU, or any other market**, or you prefer to connect US shops through an app your organization owns. | Your own app from TikTok Shop Partner Center: **App key**, **App secret**, **Service ID**, plus your **Shop code** |

:::note
**One connection works with one shop.** If you run several shops, for example a US shop and a UK shop, create a separate credential for each.
:::

### Find Your Shop Code

Both credential types ask for your **Shop code**. This is a short code such as `ACMEUS`.

1. Log in to [TikTok Shop Seller Center](https://seller.tiktokshop.com/).
2. Click your **shop name** at the top right of Seller Center (1).
3. Copy the **Shop Code** shown under your shop name (2).

<img src="/img/credentials/tiktok-shop/find-shop-code-seller-center.png" alt="appse ai TikTok Shop shop code in the Seller Center shop menu" width="450"/>

You can also find the shop code in Seller Center under **Settings** > **Set up shop**.

appse ai uses this code to choose the right shop after you authorize, so it must match a shop on the TikTok account you sign in with.

<Tabs>
  <TabItem value="public-app" label="Public app for US shops (Recommended)" default>

### Required Fields

| Field               | Description                                                                         |
| ------------------- | ----------------------------------------------------------------------------------- |
| **Connection Name** | A label to identify this credential within appse ai.                                |
| **Shop code**       | Your TikTok Shop shop code, shown under your shop name in Seller Center, for example `ACMEUS`. |

:::note
The Public app works only for shops that sell in the **United States**. For UK, EU, and other shops, use the **Custom app, any region** tab.
:::

### Step-by-Step Guide

#### 1. Open the Credential Form

Go to **Credentials** and click **Add Credentials** (1). Under **Select App**, search for **TikTok** (2) and choose **TikTok Shop** (3).

<img src="/img/credentials/tiktok-shop/select-app-tiktok-shop.png" alt="appse ai TikTok Shop select app" width="700"/>

Under **Select Authentication**, pick **Public app for US shops (Recommended)**.

<img src="/img/credentials/tiktok-shop/select-public-app-tiktok-shop.png" alt="appse ai TikTok Shop select Public app credential" width="700"/>

#### 2. Enter Your Shop Code

On **Configure Credentials**, enter a **Connection Name** (1) and paste the **Shop code** you copied from Seller Center (2).

<img src="/img/credentials/tiktok-shop/enter-shop-code-public-app-tiktok-shop.png" alt="appse ai TikTok Shop enter shop code" width="700"/>

#### 3. Save and Authorize

Click **Save & Authorize**. TikTok opens in a new window.

<img src="/img/credentials/tiktok-shop/click-save-authorize-public-app-tiktok-shop.png" alt="appse ai TikTok Shop Public app save and authorize button" width="700"/>

#### 4. Log In to TikTok

Enter the email or username and password of the TikTok account that owns the shop (1), then click **Log in** (2).

<img src="/img/credentials/tiktok-shop/tiktok-shop-login.png" alt="appse ai TikTok Shop TikTok login" width="500"/>

#### 5. Install appse ai on Your Shop

TikTok Shop Seller Center opens the **Install** page for appse ai.

1. Check that **Authorized shop** is the shop you are connecting (1).
2. Leave **Duration of partner access** set to **Unlimited** (2). If you choose a limited duration, appse ai loses access when it ends and you must reconnect.
3. Click **Install** (3).

<img src="/img/credentials/tiktok-shop/tiktok-shop-install-public-app.png" alt="appse ai TikTok Shop install appse ai on the shop" width="700"/>

:::note
If appse ai was connected to this shop before, TikTok titles this page **Renew**. Keep **Reauthorize only** under **Renew options** and click **Install**.
:::

#### 6. Authorize Access

Review the data appse ai will be able to access, tick the acknowledgement (1), and click **Authorize** (2).

<img src="/img/credentials/tiktok-shop/tiktok-shop-authorize-public-app.png" alt="appse ai TikTok Shop authorize appse ai app" width="700"/>

TikTok confirms with **Authorized** and returns you to appse ai within a few seconds.

<img src="/img/credentials/tiktok-shop/tiktok-shop-authorized.png" alt="appse ai TikTok Shop authorization confirmed" width="700"/>

:::tip
You can stop sharing data with appse ai at any time in TikTok Shop Seller Center under **Apps & services** > **App store** > **My apps and incidents**.
:::

#### 7. Confirm the Connection

appse ai checks that the shop code you entered belongs to the account you signed in with, then validates and saves the credential. The new connection appears under **Credentials** with a green check.

<img src="/img/credentials/tiktok-shop/credential-connected-tiktok-shop.png" alt="appse ai TikTok Shop connection successful" width="700"/>

  </TabItem>
  <TabItem value="custom-app" label="Custom app, any region">

### Required Fields

| Field               | Description                                                                                                                                                                                                                              |
| ------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Connection Name** | A label to identify this credential within appse ai.                                                                                                                                                                                     |
| **Region**          | The TikTok Shop Partner Center your app is registered in:<ul><li>**United States**: for US shops</li><li>**Global**: for UK, EU, and all other markets outside the United States</li></ul>                                                 |
| **App key**         | The App Key of your custom app in TikTok Shop Partner Center.                                                                                                                                                                            |
| **App secret**      | The App Secret shown on the same page as the App Key. The value is masked and saved encrypted.                                                                                                                                       |
| **Service ID**      | The **ID** of your custom app, shown under the app name at the top of its page in Partner Center.                                                                                                                                       |
| **Shop code**       | Your TikTok Shop shop code, shown under your shop name in Seller Center, for example `ACMEUK`.                                                                                                                                                |
| **Redirect URL**    | Read-only. Copy this value into your custom app's Redirect URL in Partner Center **before** you authorize.                                                                                                                                     |

### Step-by-Step Guide

#### 1. Create a Custom App in TikTok Shop Partner Center

TikTok runs a separate Partner Center for each region. An app created in one cannot connect shops from the other.

| Region        | Partner Center                                                     | Covers                                      |
| ------------- | ------------------------------------------------------------------ | ------------------------------------------- |
| United States | [partner.us.tiktokshop.com](https://partner.us.tiktokshop.com/)    | US shops                                    |
| Global        | [partner.tiktokshop.com](https://partner.tiktokshop.com/)          | UK, EU, and every other non-US market       |

In the Partner Center for your shop's region:

1. Go to **App & Service** (1) and create a new app.
2. Under **App & service type**, choose **Custom** (2).
3. Complete the rest of the form and click **Create** (3).

<img src="/img/credentials/tiktok-shop/partner-center-create-custom-app.png" alt="appse ai TikTok Shop create custom app in Partner Center" width="700"/>

#### 2. Copy Your App Credentials and Enable API Scopes

Open your new app in Partner Center. Note these three values; you'll paste them into appse ai later:

- **ID** (1): shown under the app name. This is your **Service ID**.
- **App key** (2).
- **App secret** (3): click the copy icon. The value stays masked on screen.

<img src="/img/credentials/tiktok-shop/partner-center-app-credentials.png" alt="appse ai TikTok Shop App key, App secret and Service ID in Partner Center" width="700"/>

Then click **Manage scope** (4). Search for each scope by name (1) and turn it on (2). Enable the scopes for the operations you plan to use: **orders**, **products**, **fulfillment and logistics**, **finance**, and **returns and refunds**. TikTok Shop sets scopes on the app itself, not in appse ai.

<img src="/img/credentials/tiktok-shop/partner-center-api-scopes.png" alt="appse ai TikTok Shop enable API scopes in Partner Center" width="700"/>

:::note
- If you add a scope after connecting, reconnect the credential in appse ai. TikTok only grants the new scope after the shop authorizes again.
- Until TikTok reviews your custom app, it is a beta app limited to 25 authorized shops.
:::

#### 3. Open the Credential Form

Go to **Credentials** and click **Add Credentials** (1). Under **Select App**, search for **TikTok** (2) and choose **TikTok Shop** (3).

<img src="/img/credentials/tiktok-shop/select-app-tiktok-shop.png" alt="appse ai TikTok Shop select app" width="700"/>

Under **Select Authentication**, pick **Custom app, any region**.

<img src="/img/credentials/tiktok-shop/select-custom-app-tiktok-shop.png" alt="appse ai TikTok Shop select Custom app credential" width="700"/>

#### 4. Enter a Name, Region, and App Key

On **Configure Credentials**:

1. Enter a **Connection Name** (1).
2. Choose your **Region** (2): **United States** or **Global**. It must match the Partner Center where you created the app. If it doesn't, TikTok's authorization page refuses the app.
3. Paste your **App key** (3).

<img src="/img/credentials/tiktok-shop/select-region-tiktok-shop.png" alt="appse ai TikTok Shop connection name, region and App key" width="450"/>

#### 5. Enter Your App Secret and Service ID

Scroll down. Paste your **App secret** (1) and your app's **ID** into **Service ID** (2).

<img src="/img/credentials/tiktok-shop/enter-app-details-custom-app-tiktok-shop.png" alt="appse ai TikTok Shop enter App secret and Service ID" width="450"/>

#### 6. Enter Your Shop Code and Copy the Redirect URL

1. Enter your **Shop code** (1). See [Find Your Shop Code](#find-your-shop-code).
2. Click the copy icon next to **Redirect URL** (2).
3. In Partner Center, open your custom app, scroll to **Basic Information**, paste the value into **Redirect URL**, and save.
4. Back in appse ai, click **Save & Authorize** (3).

<img src="/img/credentials/tiktok-shop/copy-redirect-url-tiktok-shop.png" alt="appse ai TikTok Shop shop code and redirect URL" width="450"/>

:::warning
Save the Redirect URL in Partner Center **before** you click **Save & Authorize**. TikTok sends the authorization only to the address saved on your app, so authorization fails if this step is skipped.
:::

#### 7. Authorize the App in TikTok Shop

TikTok Shop opens in a new window. You'll see the same screens as in the **Public app for US shops (Recommended)** tab (steps 4 to 6), with your custom app's name in place of appse ai:

1. Log in with the TikTok Shop seller account that owns the shop.
2. On the **Install** page, check **Authorized shop**, leave **Duration of partner access** set to **Unlimited**, and click **Install**.
3. Review the permissions, tick the acknowledgement, and click **Authorize**.

#### 8. Confirm the Connection

appse ai checks that the shop code you entered belongs to the account that authorized, then validates and saves the credential. The new connection appears under **Credentials** with a green check.

<img src="/img/credentials/tiktok-shop/credential-connected-tiktok-shop.png" alt="appse ai TikTok Shop connection successful" width="700"/>

  </TabItem>
</Tabs>

### Troubleshooting

| Message or Symptom                                                                       | What to Do                                                                                                                                                                         |
| ---------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **No shop with code … is authorized on this TikTok account. Shops found: …**             | The shop code doesn't match a shop on the account you signed in with. Use one of the codes listed, or sign in with the account that owns the shop, then authorize again.           |
| **Authorization cancelled**                                                              | The TikTok window was closed or access was denied. For a Custom app, also check that the app's Redirect URL in Partner Center matches the appse ai **Redirect URL** exactly.        |
| **That link has already been used. Authorize again.**                                    | The authorization was submitted twice, for example by a double-click. Click **Save & Authorize** again.                                                                         |
| TikTok's authorization page refuses the app                                              | Your **Region** doesn't match the Partner Center your app was created in. Change the region and authorize again.                                                                   |
| **The shop code changed after TikTok Shop was authorized. Open the credential and authorize again.** | You edited the shop code after connecting. Open the credential and click **Save & Authorize** so appse ai links the new shop.                                       |
| **TikTok Shop access was removed or has expired. Reconnect TikTok Shop.**                | The authorization was revoked in Seller Center or has expired. Open the credential and authorize again.                                                                            |
| A step fails with a missing scope or access denied error                                 | Custom app only: enable the required API scope on your app in Partner Center, then authorize again so the new scope is granted.                                                    |

:::tip
appse ai refreshes your TikTok Shop access automatically. You only need to authorize again if the seller account revokes access or you change the shop code.
:::

---

## Triggers and Actions

Here is a list of the available triggers and actions for TikTok Shop:

### Triggers

All triggers below are **polling-based**: appse ai periodically checks TikTok Shop for new or changed records since the last run. Each trigger asks for:

- **Fetch … since**: the date and time to start from. Pick a time a few minutes in the past. Changing it after the workflow is live has no effect.
- **… per check**: how many records to read on each check. Keep the default (the maximum TikTok Shop allows) so records created in the same second are not missed.

To add a trigger, open the TikTok Shop node in your workflow:

1. Under **Account**, choose your TikTok Shop credential (1).
2. Open **Action event** (2).
3. Pick a trigger under **Triggers when** (3). Scroll down for **Product status changed**.

<img src="/img/credentials/tiktok-shop/triggers-list-tiktok-shop.png" alt="appse ai TikTok Shop trigger list" width="700"/>

**Orders**

- **New order**: Starts the workflow once for each new order placed in your TikTok Shop, including unpaid orders, with its items, totals, and shipping details. To sync only paid orders to an ERP, use **Order status changed** with **Awaiting shipment** instead.
- **Order updated**: Starts the workflow whenever any order changes, for example when it is paid, cancelled, or shipped.
- **Order status changed**: Starts the workflow when an order with the status you pick changes: **Unpaid**, **Awaiting shipment**, **Partially shipping**, **Awaiting collection**, **In transit**, **Delivered**, **Completed**, or **Cancelled**. An order that changes again in the same status, for example a new address, starts the workflow again, so check the order ID before you create the order in another system. To act on every change, use **Order updated** instead.

**Returns & Refunds**

- **Order returned**: Starts the workflow when a buyer asks for a return or a refund, with the order, the items, and the amount. For cancelled orders, use **Order status changed** with **Cancelled**.

**Products**

- **Product status changed**: Starts the workflow when TikTok Shop changes a product's status. Pick **Any status**, **Live (approved)**, **Failed review**, **In review**, **Deactivated by seller**, **Deactivated by TikTok Shop**, **Frozen**, or **Deleted**. To see why a product failed review, add a **Get product** step after this trigger. Keep **Products per check** at 100: if more products change between two checks than this number, some changes can be missed.

**Finance**

- **Payment created**: Starts the workflow when TikTok Shop creates a payout to your bank account, with its amount, currency, and date.

### Actions

To add an action, open the TikTok Shop node in your workflow:

1. Under **Account**, choose your TikTok Shop credential (1).
2. Open **Action event** (2).
3. Type part of the action name to filter the list (3), for example **Product**.
4. Pick the action (4).

<img src="/img/credentials/tiktok-shop/actions-list-tiktok-shop.png" alt="appse ai TikTok Shop action list filtered to product actions" width="700"/>

:::tip Your SKU vs. SKU ID
TikTok Shop gives every variant its own **SKU ID**, which is different from **Your SKU** (your own code, usually the ERP item code). **Update inventory**, **Update price**, and **Edit product** need the TikTok Shop **SKU ID**. Use **Search products** to find a product and its SKU IDs from your own SKU codes.
:::

**Orders & Fulfillment**

| Action                        | Description                                                                                                                                                                                                                                    |
| ----------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Get order**                 | Gets the full details of one or more orders: items, prices, buyer address, packages, and payment. Requires **Order IDs**: one order number, or up to 50 separated by commas.                                                                    |
| **Ship package**              | Marks a package as shipped with your own carrier and sends the tracking number, so the buyer can follow the delivery. Requires a **Package ID** (map `packages[].id` from **New order** or **Get order**), a **Tracking number**, and a **Shipping provider ID**. Only for packages you ship with your own carrier: if the order uses TikTok Shipping, TikTok Shop rejects the call and the step fails. |
| **Search shipping providers** | Lists the carriers you can use to ship an order, so you can pick the **Shipping provider ID** for **Ship package**. Requires a **Delivery option ID** (map `delivery_option_id` from **New order** or **Get order**).                       |

**Products**

| Action                 | Description                                                                                                                                                                                                                                                                                                                                                                                   |
| ---------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Search products**    | Finds products by your own SKU codes or by status, so you can link them to the items in your ERP. Remove the **SKUs** field to list every product. Requires a **Status** and a **Page size**.                                                                                                                                                                                              |
| **Get product**        | Gets the full details of one product: title, SKUs, prices, stock, status, and any reason it failed review. Requires a **Product ID**.                                                                                                                                                                                                                                                        |
| **Create product**     | Creates a new product with its variants (SKUs), prices, and starting stock, and returns the new product ID and SKU IDs. Requires a **Title** (25–255 characters), **Description** (simple HTML allowed), **Category ID**, **Category version**, **Images**, **Package weight**, **Package size**, **Save as**, and at least one **Variant** with **Your SKU**, **Price**, and **Stock by warehouse**. Some categories also require **Product attributes**. Use **Product status changed** to follow TikTok Shop's review. |
| **Edit product**       | Changes the title, brand, package weight, package size, attributes, or SKU codes of an existing product. Requires a **Product ID** and **Save as**. Use **Update price** and **Update inventory** for prices and stock. TikTok Shop may review the product again after a title change.                                                                                                    |
| **Activate product**   | Puts deactivated products back on sale. TikTok Shop reviews them again before buyers can see them. Requires **Product IDs** (up to 20 at a time). Products TikTok Shop could not change are listed in `errors` in the output.                                                                                                                                                             |
| **Deactivate product** | Takes products off sale with all their variants, for example when they are out of stock in your ERP. Requires **Product IDs** (up to 20 at a time). Products TikTok Shop could not change are listed in `errors` in the output. To stop selling a single variant, set its stock to 0 with **Update inventory**.                                                                         |
| **Search brands**      | Lists the brands you can use when creating or editing a product, so you can pick the right **Brand ID**. Filter by **Brand name** or **Category ID** (with its **Category version**). Requires a **Page size**.                                                                                                                                                                             |

**Categories**

Type **Cat** in the **Action event** search (1) to find both category actions (2).

<img src="/img/credentials/tiktok-shop/actions-category-tiktok-shop.png" alt="appse ai TikTok Shop category actions" width="700"/>

| Action                      | Description                                                                                                                                                                                                                                                                  |
| --------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Get categories**          | Lists TikTok Shop product categories, so you can find the lowest-level **Category ID** that **Create product** needs. Requires a **Category version**. Add a **Keyword**, for example `T-shirts`: without one, TikTok Shop returns every category in one call, about 12,000 (3 MB). Pick a category where `is_leaf` is `true`. |
| **Get category attributes** | Lists the attributes a category asks for, with their IDs, allowed values, and which ones are required. Requires a **Category ID** (map `id` from **Get categories** where `is_leaf` is `true`) and its **Category version**.                                                   |

:::note Creating and editing products
- **Category**: find a category with **Get categories**, then check which **Product attributes** it requires with **Get category attributes**. Use the same **Category version** in every step: `v2` for US shops, `v1` for UK, EU, and other markets.
- **Images**: each image must already be in TikTok Shop. Map `main_images` `uri` from **Get product**. This app does not upload new images.
- **Units**: package weight and size must use the same system: kilograms with centimetres, or pounds with inches. Pounds and inches work for US shops only. US shops must include a package size.
- **Attribute values**: for a built-in value, enter its **Value name** and add its **Value ID** from **Get category attributes**. For your own value, enter only the **Value name**. In **Edit product**, send every attribute you want to keep: TikTok Shop replaces the whole list.
- **Save as** in **Create product**: **List now** sends the product to TikTok Shop's review. **Save as draft** skips the review, and buyers can't see the product until you list it in Seller Center.
- **Save as** in **Edit product**: **List now** sends the change to review, and lists a draft product too. **Keep as draft** keeps a draft product as a draft. On a live product, it saves the change as a draft: the live listing stays on sale, unchanged, until you list the draft in Seller Center. You can't edit a product while it is in review, and stock changes are not saved in a draft.
- **Keep current values**: in **Edit product**, to keep the current **Title** or **Brand ID**, remove the field from the step instead of leaving it empty.
:::

**Inventory & Pricing**

| Action                | Description                                                                                                                                                                                                                                                                   |
| --------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Update inventory**  | Sets the stock of one or more variants of a product in a warehouse, so TikTok Shop never sells what you don't have. The quantity you send replaces the current number. Requires a **Product ID** and, for each variant, its **SKU ID**, **Warehouse ID**, and **Quantity**. |
| **Update price**      | Changes the selling price of one or more variants of a product. Requires a **Product ID** and, for each variant, its **SKU ID**, **Amount**, and **Currency** (the shop's currency code, for example `USD` or `GBP`).                                                     |
| **Search warehouses** | Lists the warehouses set up in your TikTok Shop, so you can pick the **Warehouse ID** used by **Create product** and **Update inventory**. No input needed.                                                                                                                    |

**Finance**

| Action                         | Description                                                                                                                                                                                                                       |
| ------------------------------ | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Get financial statements**   | Lists your statements between two dates. Each statement shows sales, fees, adjustments, and the net amount paid out. Requires **From**, **To**, and a **Page size**. For yesterday's statements, set From to yesterday 00:00 and To to today 00:00. |
| **Get statement transactions** | Breaks one statement down to each order, with that order's sales, fees, and net amount. Requires a **Statement ID** (map `id` from **Get financial statements**) and a **Page size**.                                             |
| **Search payments**            | Lists the payouts TikTok Shop sent to your bank account between two dates, with amount, currency, and status, one page at a time. Requires **From**, **To**, and a **Page size**.                                                 |

:::note Paging
Search and list actions return one page at a time. To get the next page, pass the `next_page_token` from the previous call into **Next page token**. Leave it empty for the first page. TikTok Shop allows a **Page size** of 1 to 100.
:::

### Check Your Workflow Runs

To see what a TikTok Shop trigger or action did, go to **Workflows** and click **View executions** (1) next to the workflow.

<img src="/img/credentials/tiktok-shop/view-executions-tiktok-shop.png" alt="appse ai TikTok Shop view workflow executions" width="700"/>

The workflow opens with its run history:

1. **List of Executions** shows each run, newest first, with its status (**Executed successfully** or **Failed**), start time in UTC, and duration (1).
2. Each step on the canvas shows its status for the run (2).
3. For a failed run, click **Resync** (3) to run it again, for example after you fix the credential or the step's input.

<img src="/img/credentials/tiktok-shop/execution-history-tiktok-shop.png" alt="appse ai TikTok Shop workflow execution history" width="700"/>

---

## Support

Need help? Contact our support team at [support@appse.ai](mailto:support@appse.ai)
