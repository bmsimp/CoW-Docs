---
description: Instructions on connecting and configuring Halo.
---

# HaloPSA

## Introduction

Connect COW to HaloPSA to read your assets, look up their warranties, and, if you choose, write the warranty end date back to each asset in HaloPSA. You choose which asset types and clients COW reads, and which HaloPSA field holds the serial number.

## Prerequisites

You need an API application in HaloPSA that signs in with a client ID and secret, and has the permissions on [halo-psa-permissions.md](halo-psa-permissions.md "mention"). Have these ready:

* **HaloPSA URL**: the address of your HaloPSA instance, for example `https://yourhaloinstance.halopsa.com`.
* **HaloPSA Client ID**: the client ID of the API application.
* **HaloPSA Secret**: the client secret of the API application.

## Setup

{% @storylane/embed subdomain="app" linkValue="xmyh2w67fya7" url="https://app.storylane.io/share/xmyh2w67fya7" %}

{% stepper %}
{% step %}
### Enter the connection details

On the **Integrations** page, click the **Halo PSA** card. On the **Credentials** tab, enter the **HaloPSA URL**, **HaloPSA Client ID**, and **HaloPSA Secret**.
{% endstep %}

{% step %}
### Test the connection

Click **Test**. COW signs in to HaloPSA and checks that it can read at least one asset, asset type, and client. A successful test shows **Connection verified** and opens the **Sync Options** tab.
{% endstep %}

{% step %}
### Choose the sync options

The **Sync Options** tab loads your asset types and clients from HaloPSA. Choose the settings in [Sync Options](#sync-options) below. **Select Serial Number Field** decides which HaloPSA field COW reads as the serial number, so check it before you save.
{% endstep %}

{% step %}
### Preview the result

Click **Test Report** to see which assets would sync with the settings on screen, and why the rest would be left out. See [Test Report](../README.md#test-report).
{% endstep %}

{% step %}
### Enable and submit

On the **Credentials** tab, turn on **Enable Integration**, then click **Submit**. The integration then appears on the [sync.md](../sync.md "mention") screen as **Queued** until its first sync starts.
{% endstep %}
{% endstepper %}

### Sync Options

| Setting                                            | Description                                                                                                                                                                                              |
| -------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Select Device Types                                | The asset types to sync. Leave it empty to sync every asset type. Syncing asset types COW does not support can make syncs take longer.                                                                  |
| Select Serial Number Field                         | The HaloPSA field that holds each asset's serial number: `Fields_Serial_Number`, `inventory_number`, `key_field`, `key_field2`, or `key_field3`. `Fields_Serial_Number` reads the asset field named **Serial Number**. |
| Preview fields                                     | Opens **Halo Serial Field Preview**. See [Choose the serial number field](#choose-the-serial-number-field).                                                                                             |
| Enable write back to PSA                           | Lets COW write warranty results back to HaloPSA. See [What COW writes back](#what-cow-writes-back).                                                                                                     |
| Remove devices that no longer exist in the source  | After each complete sync that returns devices, removes devices from COW that HaloPSA no longer returns. Devices from clients or asset types you no longer sync are removed too. A device with the same serial from another integration is kept. |
| Sync all clients                                   | Syncs assets for every client. Turn it off to choose clients in **Select Clients**: only the clients you select are synced.                                                                             |

### Choose the serial number field

**Preview fields** opens **Halo Serial Field Preview**, a sample of up to 10 assets from HaloPSA showing the value of each candidate serial number field side by side, with the asset type of each one. If you have chosen asset types, the sample comes from those types. Find the column that holds your serial numbers, then click **Use field** under its heading to select it.

The **Fields_Serial_Number** column is filled from HaloPSA reports. If the API application cannot run reports, that column stays empty in the preview, and a sync with `Fields_Serial_Number` selected fails. See [halo-psa-permissions.md](halo-psa-permissions.md "mention").

### Change the settings later

Click the **Halo PSA** card again. The **HaloPSA Secret** field is blank and shows **Leave blank to keep the stored value**. **Test**, **Preview fields**, the **Sync Options** lists, and **Submit** all use the stored secret while the field is blank. **Test Report** does not, so enter the secret again before you click it. To remove the integration, see [Delete an Integration](../README.md#delete-an-integration).

## What COW writes back

With **Enable write back to PSA** on, COW updates each synced asset in HaloPSA with:

* the warranty end date
* the warranty note, set to the warranty description from the manufacturer

COW writes back only for assets that have a warranty end date in COW, and only when that date or the description has changed. When HaloPSA already holds a warranty end date at least three days later than the one COW found, COW keeps the HaloPSA date and writes nothing. When the two dates are less than three days apart, COW leaves the asset alone.

With **Enable write back to PSA** off, COW only reads from HaloPSA.

## Troubleshooting

* **Test fails with "credentials incomplete"**: enter the **HaloPSA URL**, **HaloPSA Client ID**, and **HaloPSA Secret**.
* **Test fails with "Connected, but could not retrieve a sample device, device type, and client"**: the API application signed in, but cannot read at least one asset, asset type, and client. Check its permissions against [halo-psa-permissions.md](halo-psa-permissions.md "mention").
* **Sync Options shows a warning instead of the lists**: COW could not load the asset types and clients from HaloPSA. Check the details on the **Credentials** tab, then click **Retry**. You can still change and save the options that do not need the lists.
* **Few or no assets sync**: if **Test Report** lists them as **Empty serial number**, the wrong **Select Serial Number Field** is chosen. Use **Preview fields** to find the field that holds your serial numbers.
* **Test Report or a sync fails with `Fields_Serial_Number` selected**: the API application cannot run HaloPSA reports. Grant it, as on [halo-psa-permissions.md](halo-psa-permissions.md "mention"), or choose another serial number field.
