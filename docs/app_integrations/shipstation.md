---
title: "ShipStation"
slug: /app-integrations/shipstation/
description: Connect ShipStation to appse ai with a V2 API key to automate shipments, fulfillments and inventory.
---

ShipStation is a multi-carrier, multi-channel shipping solution designed to expedite the shipping process for online retailers. With appse ai, you can connect your ShipStation account to automate order fulfillment, shipment tracking, and inventory management.

## Setup Credential

To connect ShipStation, you need to provide an **API Key** generated from your ShipStation account.

### Required Fields

| Field           | Description                                          |
| --------------- | ---------------------------------------------------- |
| Connection name | A name to help you identify this connection.         |
| API Key         | The V2 API Production Key from ShipStation Settings. |

### Step-by-Step Guide

1.  **Log in to ShipStation**: Access your ShipStation account at `https://ss.shipstation.com/`.
2.  **Navigate to API Settings**:
    - Click on the **Settings** icon (wrench/gear) in the top right corner.
    - Go to **Account > API Settings**.
3.  **Get the Production Key**:

    - Look for the **API Keys** section.
    - In **Select API Version**, choose **V2 API**.
    - Your **Production Key** appears automatically. There is no key to generate. This is the key you need for this connection.

    :::note

    V1 API keys (API Key and API Secret) will not work with this connection.

    :::

    <img src="/img/credentials/shipstation/shipstation-api-settings.png" alt="ShipStation API Settings" width="700" style={{border: '1px solid #d0d7de'}}/>

4.  **Connect to appse ai**:
    - Click the copy icon next to the **Production Key**.
    - In appse ai, paste it into the **API Key** field.
    - Click **Save**.

    <img src="/img/credentials/shipstation/shipstation-credential-modal.png" alt="ShipStation Credential Fields" width="700" style={{border: '1px solid #d0d7de'}}/>

---

## Triggers and Actions

Every application has a pre-defined set of triggers and actions that allow users to perform application specific activities within the platform. Here is a list of all the actions and triggers available:

### Triggers

- Fulfillments shipped - Trigger when fulfillments are shipped in ShipStation.
- New fulfillments created - Trigger when new fulfillments are created in ShipStation.
- New shipments created - Trigger when new shipments are created in ShipStation.
- Shipments modified - Trigger when shipments are modified in ShipStation.

### Actions

> Shipment Actions

- Cancel Shipment - Cancel a shipment by its ID. Any associated label must be voided first.
- Create Shipment - Create one or more shipments in ShipStation.
- Get Shipment By External ID - Get a shipment by its external (user-defined) ID.
- Get Shipment By ID - Get an individual shipment by its ShipStation ID.
- Get Shipping Rates - Get shipping rates for a shipment to compare carrier options.

> Fulfillment Actions

- Create Fulfillments - Create one or more fulfillments to mark shipments as shipped with tracking information.

> Inventory Actions

- List All Inventory Locations - Retrieve a list of all inventory locations.
- List Warehouses - Retrieve a list of warehouses associated with the ShipStation account.
- Update SKU Stock Levels - Update SKU stock levels and related properties (increment, decrement, adjust, or modify).

---

## Support

Need help? Contact our support team at [support@appseconnect.com](mailto:support@appseconnect.com).
