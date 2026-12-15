---
description: Instructions on connecting Hudu to COW and writing warranty dates back to your assets.
---

# Hudu

## Introduction

Connect COW to Hudu to sync the devices you keep as Hudu assets. COW reads each asset's primary serial number, looks up its warranty, and can write the warranty expiry date, and optionally the warranty start date, back into Date fields on the asset.

Each Hudu asset becomes a COW device:

| Hudu                 | COW                                                                                   |
| -------------------- | ------------------------------------------------------------------------------------- |
| Primary serial       | The serial number used to look up the warranty. COW always uses this field.           |
| Primary manufacturer | The manufacturer. If it is blank, COW tries to detect it from the serial number.      |
| Asset name           | The device name.                                                                      |
| Company              | The client the device belongs to.                                                     |
| Asset layout         | The device type, which you can filter on in **Select Device Types**.                  |

Archived assets are never synced.

{% hint style="info" %}
If you also connect a PSA that writes warranties back, choose one of them as the place COW writes warranty dates to. The settings screen recommends a single write-back target.
{% endhint %}

## Prerequisites

Before you begin, have the following ready:

* **Hudu URL**: the address of your Hudu site, for example `https://acme.huducloud.com`. COW only uses the site address, so anything after the domain name is ignored.
* **API Key**: a Hudu API key with the access on [hudu-permissions.md](hudu-permissions.md "mention").
* **Date fields for write-back**: to write warranty dates back, the asset layouts you sync need a Date field for the warranty expiry, and optionally one for the purchase date. Add them in Hudu before you set up write-back.

## Setup

{% stepper %}
{% step %}
### Create an API key in Hudu

In Hudu, create an API key for COW with the access on [hudu-permissions.md](hudu-permissions.md "mention"), and copy it. Hudu's own instructions are linked from the **Hudu REST API** button on the integration's settings screen.
{% endstep %}

{% step %}
### Enter the connection details

On the **Integrations** page, click the **Hudu** card. On the **Credentials** tab, enter the **Hudu URL** and paste the key into **API Key**.
{% endstep %}

{% step %}
### Test the connection

Click **Test**. COW signs in to Hudu and checks that it can read at least one company and one asset that is not archived. A successful test shows **Connection verified** and opens the **Sync Options** tab, which loads your companies, asset layouts, and Date fields from Hudu.
{% endstep %}

{% step %}
### Choose the sync options

Set the options on the **Sync Options** tab. Each one is described under [Sync Options](#sync-options) below. To check which date field holds what, click **Preview fields** next to either date field. See [Preview fields](#preview-fields).
{% endstep %}

{% step %}
### Enable and submit

On the **Credentials** tab, turn on **Enable Integration**, then click **Submit**. The integration then appears on the [sync.md](../sync.md "mention") screen as **Queued** until its first sync starts.
{% endstep %}
{% endstepper %}

To see which assets would sync before you save, click **Test Report**. See [Test Report](../README.md#test-report). In the report, assets from companies left out of **Select Clients** are listed under **No client name**.

To change the settings later, click the card again. The **API Key** field is blank: leave it blank to keep the stored key. If you change the connection details, click **Test** again before you submit. **Test Report** does not use the stored key, so enter it again before you click it. To remove the integration, see [Delete an Integration](../README.md#delete-an-integration).

### Sync Options

| Setting                                            | Description                                                                                                                                                                                 |
| -------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Select Device Types                                | The Hudu asset layouts to sync. Leave it empty to sync assets from every layout. When layouts are selected, the date field lists only offer Date fields from those layouts.                 |
| Warranty Expiration Field                          | The Date field COW writes the warranty expiry date to. Required for write-back: without it, nothing is written to Hudu.                                                                    |
| Purchase Date Field (optional)                     | The Date field COW writes the warranty start date to, alongside the expiry date.                                                                                                             |
| Enable write back to PSA                           | Lets COW write warranty dates back to Hudu. Off by default.                                                                                                                                  |
| Remove devices that no longer exist in the source  | Removes devices from COW when Hudu no longer returns them. Runs after each complete sync that returns devices. Devices from companies or layouts you no longer sync are removed too. The same serial from another integration is kept. |
| Sync all clients                                   | Syncs assets for every Hudu company. Turn it off to choose companies in **Select Clients** instead.                                                                                         |

If the lists cannot be loaded, the tab shows the error and a note that the lists could not be refreshed. You can still change and save the options that do not need the lists.

### Preview fields

**Preview fields** opens the **Hudu Date Field Preview** dialog. It shows up to ten assets from Hudu that are not archived, with the asset's `id`, `name`, and `primary_serial`, and a column for each Date field on your asset layouts. Look down a column to see which field holds the dates you want, then click **Use field** under its heading. That field is placed in the setting you opened the preview from: **Warranty Expiration Field** or **Purchase Date Field (optional)**.

## What COW writes back

With **Enable write back to PSA** on and a **Warranty Expiration Field** chosen, COW writes to each synced asset it has a warranty for:

| Hudu field                      | What COW writes                                              |
| ------------------------------- | ------------------------------------------------------------ |
| Warranty Expiration Field       | The warranty end date.                                       |
| Purchase Date Field (optional)  | The warranty start date, when one is chosen and COW has a start date for the device. |

The rest of the asset, including its other fields, is kept as it is.

COW compares its warranty end date with the date already in the warranty field:

* **The Hudu field is blank, or holds a date at least three days earlier**: COW writes its date to Hudu.
* **The Hudu field holds a date at least three days later**: COW keeps the Hudu date for the device and writes nothing.
* **The two dates are within three days of each other**: they are treated as the same, and nothing is written.

Devices whose warranty COW could not find are not written to.

## Troubleshooting

* **Test fails with "credentials incomplete"**: enter both the **Hudu URL** and the **API Key**.
* **Test fails with "401 Unauthorized"**: Hudu did not accept the API key. Check it was copied in full, or create a new one.
* **Test fails with "403 Forbidden"**: the key does not have the access COW needs, or the key only allows certain IP addresses and COW's is not one of them. Check the key against [hudu-permissions.md](hudu-permissions.md "mention").
* **Test fails with "Connected, but could not retrieve a sample company and asset"**: the key works, but COW could not read at least one company and one asset that is not archived. Check that Hudu has both, and that the key can read them.
* **The date field lists are empty**: none of the asset layouts you sync has a Date field. Add a Date field, for example **Warranty Expiration**, to the layout in Hudu, then open **Sync Options** again. **Preview fields** shows a warning when no Date fields are found.
* **Warranty dates are not written to Hudu**: check that **Enable write back to PSA** is on and **Warranty Expiration Field** is set. If Hudu already holds a later date than COW found, COW keeps the Hudu date and writes nothing.
* **Some assets never appear**: archived assets, and assets with an empty or placeholder primary serial, a duplicate serial, no company, or a manufacturer COW cannot detect are left out. **Test Report** lists each of them with the reason.
