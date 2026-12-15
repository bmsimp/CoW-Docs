# Azure Table

## Introduction

Connect COW to an **Azure Table Storage** table of your devices. It is the self-serve option for technical MSPs who want to push and pull data programmatically. You run the table in your own Azure tenant and fill it however you like, for example from a script, Rewst, Power Automate, or a PSA export. COW reads your devices, looks up their warranties, and can write the results back into the same rows.

## Prerequisites

### The table

Your table must have these columns. All of them are required, and **Test** fails if any are missing from the first row:

| Column               | What it holds                                                                                 |
| -------------------- | --------------------------------------------------------------------------------------------- |
| `ClientName`         | The end client each device belongs to. A row without one is not synced.                       |
| `DeviceSerial`       | The device serial number, which COW uses to look up the warranty.                             |
| `DeviceManufacturer` | The manufacturer. If it is blank or `Unknown`, COW tries to detect it from the serial number. |
| `DeviceName`         | A friendly name for the device.                                                               |
| `CompanyId`          | Your identifier for the client.                                                               |
| `DeviceId`           | Your identifier for the device.                                                               |

{% hint style="info" %}
`StartDate` and `EndDate` are optional. If a row already holds an `EndDate`, COW shows that date until its own warranty lookup returns one. Write-back uses each row's `PartitionKey` and `RowKey` to find the row again, so do not change them while a sync is running.
{% endhint %}

### The SAS token

COW reaches the table through a shared access signature (SAS) token. It needs these permissions on the table:

| Permission     | Why                                                                                  |
| -------------- | ------------------------------------------------------------------------------------ |
| Read (query)   | To read your devices during **Test**, **Test Report**, and every sync.               |
| Add and Update | To write warranty results into your rows when **Write Back to Table** is on. Not needed without write-back. |

## Setup

{% stepper %}
{% step %}
### Create a SAS token

Follow Microsoft's documentation to create a [shared access signature (SAS) token](https://learn.microsoft.com/en-us/azure/ai-services/translator/document-translation/how-to-guides/create-sas-tokens?tabs=Containers) with the permissions above. When you copy it from Azure, paste the **SAS token string** (the part after the `?`), not the full SAS URL.
{% endstep %}

{% step %}
### Enter the SAS details

On the **Integrations** page, click the **Azure Table** card, then enter the **Storage Account Name**, **Table Name**, and **SAS Token**. The storage account name is 3 to 24 lowercase letters and numbers. The table name is 3 to 63 letters and numbers, starting with a letter.
{% endstep %}

{% step %}
### Test the connection

Click **Test** to confirm the token authenticates, the table is readable, and all required columns are present. The test reads only the first row, so the table needs at least one row, and the success message reports one row found. To see which rows would sync before you save, click **Test Report**. See [Test Report](README.md#test-report).
{% endstep %}

{% step %}
### Choose the options

Turn on **Enable Integration**. Optionally turn on:

* **Write Back to Table**, to save warranty results onto your existing rows. See [What COW writes back](#what-cow-writes-back).
* **Remove devices that no longer exist in the source**, to delete devices from COW once they are no longer in the table. See [Removing missing devices](#removing-missing-devices).
{% endstep %}

{% step %}
### Submit

Click **Submit** to save the integration. It then appears on the [sync.md](sync.md "mention") screen as **Queued** until its first sync starts. After that, COW syncs the table again about every 24 hours. To start a sync sooner, use **Sync** on that screen.
{% endstep %}
{% endstepper %}

To change the settings later, click the **Azure Table** card again. The **SAS Token** field is blank: leave it blank to keep the stored token, or enter a new one and click **Test** before you submit. **Test Report** does not use the stored token, so enter it again before you click **Test Report**. To remove the integration, see [Delete an Integration](README.md#delete-an-integration).

### Removing missing devices

With **Remove devices that no longer exist in the source** on, COW deletes this integration's devices that the latest sync no longer found, after each complete sync. A row that is still in the table but is now left out, for example because its `ClientName` is blank, counts as missing too. A device with the same serial number from another integration is kept.

COW skips the removal for a sync that found no devices, or that reached your plan's device limit.

## What COW writes back

With **Write Back to Table** on, COW updates the device's existing row, matched on its `PartitionKey` and `RowKey`, with:

| Column         | What COW writes                                                         |
| -------------- | ----------------------------------------------------------------------- |
| `StartDate`    | The warranty start date, as `YYYY-MM-DD`.                               |
| `EndDate`      | The warranty end date, as `YYYY-MM-DD`.                                 |
| `Warranty`     | The warranty description.                                               |
| `Status`       | The warranty status.                                                    |
| `WarrantyJSON` | All of the above, plus the time of the lookup, as one line of JSON.     |

Other columns are left as they are. COW writes back only devices where its lookup found a warranty with an end date, and only when the row's `EndDate` is blank or at least three days earlier than the date COW found. If the row's `EndDate` is at least three days later, COW keeps your date and does not write back. Devices without a warranty are left untouched and tried again at the next sync, as are rows that could not be written.

## Troubleshooting

* **Test fails with "missing required columns"**: add the exact column names above to the first row.
* **Test fails with "Table is empty"**: the column check needs at least one row.
* **Test fails to authenticate**: make sure you pasted the SAS **token string** (the part after the `?`), not the full SAS URL.
* **Test Report fails on a saved integration**: enter the **SAS Token** again. **Test Report** does not use the stored token.
* **Some devices never appear**: rows with an empty or placeholder `DeviceSerial`, a duplicate serial, a blank `ClientName`, or a manufacturer COW cannot detect are left out. **Test Report** lists each of them with the reason. Devices over your plan's device limit are also left out; upgrade to raise it.
* **Warranties are not written back**: confirm **Write Back to Table** is on and the SAS has **Add** and **Update**. **Test** only reads the table, so it passes without them.

{% hint style="warning" %}
Set the SAS token's expiry well into the future. Syncs stop the moment it expires, and you have to generate a new one.
{% endhint %}
