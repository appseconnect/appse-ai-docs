---
title: "TikTok Shop"
description: Step-by-step guide to set up TikTok Shop credentials and automate order, product, inventory, fulfillment, and finance workflows in appse ai.
slug: /app-integrations/tiktok-shop/
unlisted: true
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

| Credential Type                           | Use it when                                                                                                                       | What you need                                                                                                      |
| ----------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------ |
| **Public app for US shops (Recommended)** | Your shop sells in the **United States**. You connect through appse ai's own TikTok Shop app, so you don't need to create an app. | Your **Shop code**                                                                                                 |
| **Custom app, any region**                | Your shop sells in the **UK, EU, or any other market**, or you prefer to connect US shops through an app your organization owns.  | Your own app from TikTok Shop Partner Center: **App key**, **App secret**, **Service ID**, plus your **Shop code** |

:::note
**One connection works with one shop.** If you run several shops, for example a US shop and a UK shop, create a separate credential for each.
:::

### Find Your Shop Code

Both credential types ask for your **Shop code**. This is a short code such as `ACMEUS`.

1. Log in to [TikTok Shop Seller Center](https://seller.tiktokshop.com/).
2. Click your **shop name** at the top right of Seller Center (1).
3. Copy the **Shop Code** shown under your shop name (2).

<img src="/img/credentials/tiktok-shop/find-shop-code-seller-center.png" alt="appse ai TikTok Shop shop code in the Seller Center shop menu" width="450"/>

You can also find it in Seller Center under **Settings**: open **Set up shop** (1), and the **Shop Code** is shown under your shop name (2).

<img src="/img/credentials/tiktok-shop/find-shop-code-settings-tiktok-shop.png" alt="appse ai TikTok Shop shop code on the Seller Center Set up shop page" width="700"/>

appse ai uses this code to choose the right shop after you authorize, so it must match a shop on the TikTok account you sign in with.

<Tabs>
  <TabItem value="public-app" label="Public app for US shops (Recommended)" default>

### Required Fields

| Field               | Description                                                                                    |
| ------------------- | ---------------------------------------------------------------------------------------------- |
| **Connection Name** | A label to identify this credential within appse ai.                                           |
| **Shop code**       | Your TikTok Shop shop code, shown under your shop name in Seller Center, for example `ACMEUS`. |

:::note
The Public app works only for shops that sell in the **United States**. For UK, EU, and other shops, use the **Custom app, any region** tab.
:::

### Step-by-Step Guide

#### 1. Open the Credential Form

Go to **Credentials** and click **Add Credentials** at the top right. Under **Select App**, search for **TikTok** (1) and choose **TikTok Shop** (2).

<img src="/img/credentials/tiktok-shop/select-app-tiktok-shop.png" alt="appse ai TikTok Shop select app" width="450"/>

Under **Select Authentication**, pick **Public app for US shops (Recommended)**.

<img src="/img/credentials/tiktok-shop/select-public-app-tiktok-shop.png" alt="appse ai TikTok Shop select Public app credential" width="365"/>

#### 2. Enter Your Shop Code

On **Configure Credentials**, enter a **Connection Name** (1) and paste the **Shop code** you copied from Seller Center (2).

<img src="/img/credentials/tiktok-shop/enter-shop-code-public-app-tiktok-shop.png" alt="appse ai TikTok Shop enter shop code" width="450"/>

#### 3. Save and Authorize

Click **Save & Authorize**. TikTok opens in a new window.

<img src="/img/credentials/tiktok-shop/click-save-authorize-public-app-tiktok-shop.png" alt="appse ai TikTok Shop Public app save and authorize button" width="450"/>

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

| Field               | Description                                                                                                                                                                                |
| ------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| **Connection Name** | A label to identify this credential within appse ai.                                                                                                                                       |
| **Region**          | The TikTok Shop Partner Center your app is registered in:<ul><li>**United States**: for US shops</li><li>**Global**: for UK, EU, and all other markets outside the United States</li></ul> |
| **App key**         | The App Key of your custom app in TikTok Shop Partner Center.                                                                                                                              |
| **App secret**      | The App Secret shown on the same page as the App Key. The value is masked and saved encrypted.                                                                                             |
| **Service ID**      | The **ID** of your custom app, shown under the app name at the top of its page in Partner Center.                                                                                          |
| **Shop code**       | Your TikTok Shop shop code, shown under your shop name in Seller Center, for example `ACMEUK`.                                                                                             |
| **Redirect URL**    | Read-only. Copy this value into your custom app's Redirect URL in Partner Center **before** you authorize.                                                                                 |

### Step-by-Step Guide

#### 1. Create a Custom App in TikTok Shop Partner Center

TikTok runs a separate Partner Center for each region. An app created in one cannot connect shops from the other.

| Region        | Partner Center                                                  | Covers                                |
| ------------- | --------------------------------------------------------------- | ------------------------------------- |
| United States | [partner.us.tiktokshop.com](https://partner.us.tiktokshop.com/) | US shops                              |
| Global        | [partner.tiktokshop.com](https://partner.tiktokshop.com/)       | UK, EU, and every other non-US market |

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
- Until TikTok reviews your custom app, it is a beta app. Beta apps are limited to 25 authorized users.
  :::

#### 3. Open the Credential Form

Go to **Credentials** and click **Add Credentials** at the top right. Under **Select App**, search for **TikTok** (1) and choose **TikTok Shop** (2).

<img src="/img/credentials/tiktok-shop/select-app-tiktok-shop.png" alt="appse ai TikTok Shop select app" width="450"/>

Under **Select Authentication**, pick **Custom app, any region**.

<img src="/img/credentials/tiktok-shop/select-custom-app-tiktok-shop.png" alt="appse ai TikTok Shop select Custom app credential" width="365"/>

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

| Message or Symptom                                                                                   | What to Do                                                                                                                                                                   |
| ---------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **No shop with code … is authorized on this TikTok account. Shops found: …**                         | The shop code doesn't match a shop on the account you signed in with. Use one of the codes listed, or sign in with the account that owns the shop, then authorize again.     |
| **Authorization cancelled**                                                                          | The TikTok window was closed or access was denied. For a Custom app, also check that the app's Redirect URL in Partner Center matches the appse ai **Redirect URL** exactly. |
| **That link has already been used. Authorize again.**                                                | The authorization was submitted twice, for example by a double-click. Click **Save & Authorize** again.                                                                      |
| TikTok's authorization page refuses the app                                                          | Your **Region** doesn't match the Partner Center your app was created in. Change the region and authorize again.                                                             |
| **The shop code changed after TikTok Shop was authorized. Open the credential and authorize again.** | You edited the shop code after connecting. Open the credential and click **Save & Authorize** so appse ai links the new shop.                                                |
| **TikTok Shop access was removed or has expired. Reconnect TikTok Shop.**                            | The authorization was revoked in Seller Center or has expired. Open the credential and authorize again.                                                                      |
| A step fails with a missing scope or access denied error                                             | Custom app only: enable the required API scope on your app in Partner Center, then authorize again so the new scope is granted.                                              |

:::tip
appse ai refreshes your TikTok Shop access automatically. You only need to authorize again if the seller account revokes access or you change the shop code.
:::

---

## Triggers and Actions

Here is a list of the available triggers and actions for TikTok Shop:

### Triggers

All triggers below are **polling-based**: appse ai periodically checks TikTok Shop for new or changed records since the last run. Each trigger asks for:

- **Fetch … since**: the date and time to start from. Pick a time a few minutes in the past. Changing it after the workflow is live has no effect.
- **Limit**: how many records to read on each check. Keep it at the maximum TikTok Shop allows, 100 (50 for **Order returned**), so records with the same time are not missed.

To add a trigger, open the TikTok Shop node in your workflow:

1. Under **Account**, choose your TikTok Shop credential (1).
2. Open **Action event** (2).
3. Pick a trigger under **Triggers when** (3). Scroll down to see the rest of the triggers.

<img src="/img/credentials/tiktok-shop/triggers-list-tiktok-shop.png" alt="appse ai TikTok Shop trigger list" width="700"/>

**Orders**

| Trigger                  | Description                                                                                                                                                                                                                                                                                                                                                                                                                                               |
| ------------------------ | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **New order created**    | Starts the workflow once for each new order placed in your TikTok Shop, including unpaid orders, with its items, totals, and shipping details. To sync only paid orders to an ERP, use **Order status changed** with **Awaiting shipment** instead.                                                                                                                                                                                                       |
| **Order updated**        | Starts the workflow whenever any order changes, for example when it is paid, cancelled, or shipped.                                                                                                                                                                                                                                                                                                                                                       |
| **Order status changed** | Starts the workflow when an order with the status you pick changes: **Unpaid**, **Awaiting shipment**, **Partially shipping**, **Awaiting collection**, **In transit**, **Delivered**, **Completed**, or **Cancelled**. An order that changes again in the same status, for example a new address, starts the workflow again, so check the order ID before you create the order in another system. To act on every change, use **Order updated** instead. |

**Returns**

| Trigger            | Description                                                                                                                                                                       |
| ------------------ | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Order returned** | Starts the workflow when a buyer asks for a return or a refund, with the order, the items, and the amount. For cancelled orders, use **Order status changed** with **Cancelled**. |

**Products**

| Trigger                    | Description                                                                                                                                                                                                                                                                                                                                                                                                                                                                         |
| -------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Product status changed** | Starts the workflow when TikTok Shop changes a product's status. Pick **Any status**, **Live (approved)**, **Failed review**, **In review**, **Deactivated by seller**, **Deactivated by TikTok Shop**, **Frozen**, or **Deleted**. To see why a product failed review, add a **Get records by ID** step after this trigger with **Record type** set to **Product**. Set **Limit** to 100: if more products change between two checks than this number, some changes can be missed. |

**Finance**

| Trigger               | Description                                                                                                                                                                                                                                  |
| --------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Payment created**   | Starts the workflow when TikTok Shop creates a payout to your bank account, with its amount, currency, and date.                                                                                                                             |
| **Statement created** | Starts the workflow when TikTok Shop creates a daily statement, with its statement ID, amounts, currency, and payment status. To break a statement down to each order, add a **Get statement transactions** step and map the statement `id`. |

### Actions

To add an action, open the TikTok Shop node in your workflow:

1. Under **Account**, choose your TikTok Shop credential (1).
2. Open **Action event** (2).
3. Type part of the action name to filter the list (3), for example **Product**.
4. Pick the action (4).

<img src="/img/credentials/tiktok-shop/actions-list-tiktok-shop.png" alt="appse ai TikTok Shop action list filtered to product actions" width="700"/>

:::tip Your SKU vs. SKU ID
TikTok Shop gives every variant its own **SKU ID**, which is different from **Your SKU** (your own code, usually the ERP item code). **Update inventory**, **Update price**, and **Update product** need the TikTok Shop **SKU ID**. Use **Search records** with **Record type** set to **Products** to find a product and its SKU IDs from your own SKU codes.
:::

**Search & Lookup**

| Action                | Description                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                             |
| --------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Search records**    | Searches one type of TikTok Shop record. Pick the **Record type** first: only the fields for that type are shown.<ul><li>**Products**: requires a **Status**. Add **SKUs** (your own SKU codes) to find products you sell, or remove the field to list every product.</li><li>**Orders**: add an **Order status** to return only those orders, or remove the field to return every status.</li><li>**Brands**: requires a **Category version**. Filter by **Brand name** (the first few letters) or by a lowest-level **Category ID**.</li><li>**Categories**: requires a **Category version** and a **Keyword**, for example `T-shirts`. Only lowest-level categories (`is_leaf` is `true`) are returned.</li><li>**Warehouses**: no other fields.</li></ul>Products, Orders, and Brands also require a **Page size**. |
| **Get records by ID** | Gets the full details of one product, order, or package. Pick the **Record type** (**Product**, **Order**, or **Package**), then enter its **ID** (**Order ID** for an order). For a product, the output includes its SKUs, prices, stock, status, and any reason it failed review.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                     |

**Orders & Fulfillment**

| Action                            | Description                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                       |
| --------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Create packages**               | Buys the TikTok Shipping label and creates the package, so you can print the label and hand the package to the carrier. Returns the package ID, the carrier, and the shipping price. Choose **What to ship**:<ul><li>**Whole order in one package**: requires an **Order ID**.</li><li>**Selected items from the order**: requires an **Order ID** and the **Order lines** to put in the package. Each package gets its own tracking number.</li><li>**Combine orders in one package**: requires at least two **Order IDs** that TikTok Shop allows to be combined.</li></ul>Only for orders in **Awaiting shipment** that use TikTok Shipping, in the US, UK, EU, and Japan. **Package weight**, **Package size**, and **Shipping service ID** are optional: leave them empty to use the values TikTok Shop has for the products and the shop's default service. |
| **Ship package**                  | Ships a package. For TikTok Shipping orders, it books the carrier pickup or drop-off (**Handover method**), so you can then get the shipping label. For orders you ship with your own carrier, fill in **Shipment** with the **Tracking number** and **Shipping provider ID**. Requires a **Package ID** (map `packages[].id` from **New order created** or **Get records by ID**).                                                                                                                                                                                                                                                                                                                                                                                                                                                                               |
| **Mark package as shipped**       | Ships an order, or some of its items, with your own carrier and sends the tracking number, so the buyer can follow the delivery. TikTok Shop creates the package and returns its package ID. Requires an **Order ID** (one order in **Awaiting shipment**) and a **Shipment** row with a **Tracking number** and **Shipping provider ID**. To ship only some items, add **Order lines**; leave them empty to ship the whole order. For shops in the US, UK, Spain, Ireland, Italy, Germany, France, and Japan. For other markets, use **Ship package**.                                                                                                                                                                                                                                                                                                           |
| **Get shipping providers**        | Lists the carriers you can use to ship an order, so you can pick the **Shipping provider ID** for **Ship package** or **Mark package as shipped**. Requires a **Delivery option ID** (map `delivery_option_id` from **New order created** or **Get records by ID**).                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                              |
| **Get package shipping document** | Gets a link to the shipping label or packing slip for a TikTok Shipping package, with its tracking number, so you can print it before the carrier picks the package up. Requires a **Package ID** and a **Document type**: shipping label (PDF or PNG image), packing slip, both together, or hazmat label. **Paper size** is A6 (default) or A5. Only after the label is bought with **Create packages** (US) or **Ship package** (other markets). For orders you ship with your own carrier, TikTok Shop rejects the call.                                                                                                                                                                                                                                                                                                                                      |
| **Get order tracking**            | Gets the delivery tracking events for an order, such as picked up, in transit, and delivered, so you can follow the shipment or update the buyer. Requires one **Order ID**. The list is empty until the order is shipped and the carrier scans the package.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                      |

**Products**

| Action                      | Description                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                   |
| --------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Create product**          | Creates a new product with its variants (SKUs), prices, and starting stock, and returns the new product ID and SKU IDs. Requires a **Title**, **Category version**, **Category**, **Images**, **Save as**, and at least one **Variant** with **Your SKU**, **Price**, and **Stock by warehouse**. Select the **Category version** first, then type part of the name to search for the **Category**; **Brand**, **Attribute**, and **Warehouse** are also dropdowns. Some categories also require **Product attributes**. Optional: **External product ID** saves your own system's product ID on the product, and **Idempotency key** (for example your ERP item code) stops the same product from being created twice if the step is retried. Use **Product status changed** to follow TikTok Shop's review. |
| **Update product**          | Changes the title, brand, package weight, package size, attributes, or SKU codes of an existing product. Requires a **Product ID** and **Save as**. To list the right options in **Brand** and **Attribute**, set **Category version** and **Category ID** first; they are not sent to TikTok Shop. Use **Update price** and **Update inventory** for prices and stock. TikTok Shop may review the product again after a title change.                                                                                                                                                                                                                                                                                                                                                                        |
| **Update product status**   | Activates or deactivates products. Requires **Change status to** and **Product IDs** (up to 20 at a time).<ul><li>**Deactivate**: takes products off sale with all their variants, for example when they are out of stock in your ERP. To stop selling a single variant, set its stock to 0 with **Update inventory** instead.</li><li>**Activate**: puts deactivated products back on sale. TikTok Shop reviews them again before buyers can see them.</li></ul>Products TikTok Shop could not change are listed in `errors` in the output.                                                                                                                                                                                                                                                                  |
| **Get category attributes** | Lists the attributes a category asks for, with their IDs, allowed values, and which ones are required. Requires a **Category ID** (a lowest-level category, for example from **Search records** with **Record type** set to **Categories**) and its **Category version**.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                     |

:::note Creating and editing products

- **Category**: in **Create product**, select the **Category version**, then search for the **Category**: only lowest-level categories are listed. To see which **Product attributes** a category requires, check the **Attribute** dropdown, where required attributes are marked (required), or use **Get category attributes**. Use the same **Category version** in every step: `v2` for US, EU, and Southeast Asia shops, `v1` for other regions.
- **Images**: each image must already be in TikTok Shop. Up to 9 images. Map `main_images` `uri` from **Get records by ID** with **Record type** set to **Product**. This app does not upload new images.
- **Units**: package weight and size must use the same system: kilograms with centimetres, or pounds with inches. Pounds and inches work for US shops only. **Package weight** and **Package size** show as optional, but TikTok Shop requires the weight for every product except virtual products, and the size for every shop except those in Indonesia, Thailand, and Vietnam. TikTok Shop uses them to work out the shipping fee.
- **Attribute values**: for a built-in value, enter its **Value name** and add its **Value ID** from **Get category attributes**. For your own value, enter only the **Value name**. In **Update product**, send every attribute you want to keep: TikTok Shop replaces the whole list.
- **Save as** in **Create product**: **List now** sends the product to TikTok Shop's review. **Save as draft** skips the review, and buyers can't see the product until you list it in Seller Center.
- **Save as** in **Update product**: **List now** sends the change to review, and lists a draft product too. **Keep as draft** keeps a draft product as a draft. On a live product, it saves the change as a draft: the live listing stays on sale, unchanged, until you list the draft in Seller Center. You can't edit a product while it is in review, and stock changes are not saved in a draft.
- **Keep current values**: in **Update product**, to keep the current **Title** or **Brand**, remove the field from the step instead of leaving it empty.
  :::

**Inventory & Pricing**

| Action               | Description                                                                                                                                                                                                                                                                                                      |
| -------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Update inventory** | Sets the stock of one or more variants of a product in a warehouse, so TikTok Shop never sells what you don't have. The quantity you send replaces the current number. Requires a **Product ID** and, for each variant, its **SKU ID**, **Warehouse** (a dropdown of active sales warehouses), and **Quantity**. |
| **Update price**     | Changes the selling price of one or more variants of a product. Requires a **Product ID** and, for each variant, its **SKU ID**, **Amount**, and **Currency** (the shop's currency code, for example `USD` or `GBP`).                                                                                            |

**Finance**

| Action                         | Description                                                                                                                                                                                |
| ------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| **Get statement transactions** | Breaks one statement down to each order, with that order's sales, fees, and net amount. Requires a **Statement ID** (map `id` from the **Statement created** trigger) and a **Page size**. |

:::note Paging
**Search records** and **Get statement transactions** return the first page of results, up to the **Page size** you set. TikTok Shop allows a **Page size** of 1 to 100.
:::

---

## Support

Contact the support team at [support@appseconnect.com](mailto:support@appseconnect.com).
