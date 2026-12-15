---
description: Instructions on connecting and configuring Autotask.
---

# Autotask PSA

## Introduction

Connect COW to Autotask to read your configuration items, look up their warranties, and, if you choose, write the warranty expiration date back to each configuration item. You choose which configuration item categories and companies COW reads.

## Prerequisites

You need an API user in Autotask with the security level on [autotask-permissions.md](autotask-permissions.md "mention"). Have these ready:

* **Autotask API Username**: the API user's username.
* **Autotask API Password**: the API user's password.

## Setup

{% @storylane/embed subdomain="app" linkValue="vjyicbi0m66d" url="https://app.storylane.io/share/vjyicbi0m66d" %}

{% stepper %}
{% step %}
### Enter the connection details

On the **Integrations** page, click the **Autotask PSA** card. On the **Credentials** tab, enter the **Autotask API Username** and **Autotask API Password**.
{% endstep %}

{% step %}
### Test the connection

Click **Test**. COW signs in to Autotask and checks that it can read at least one active company, active configuration item category, and active configuration item. A successful test shows **Connection verified** and opens the **Sync Options** tab.
{% endstep %}

{% step %}
### Choose the sync options

The **Sync Options** tab loads your active configuration item categories and active companies from Autotask. Choose the settings in [Sync Options](#sync-options) below.
{% endstep %}

{% step %}
### Preview the result

Click **Test Report** to see which configuration items would sync with the settings on screen, and why the rest would be left out. See [Test Report](../README.md#test-report).
{% endstep %}

{% step %}
### Enable and submit

On the **Credentials** tab, turn on **Enable Integration**, then click **Submit**. The integration then appears on the [sync.md](../sync.md "mention") screen as **Queued** until its first sync starts.
{% endstep %}
{% endstepper %}

### Sync Options

| Setting                                           | Description                                                                                                                                                                                              |
| ------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Select Device Types                               | The configuration item categories to sync. Leave it empty to sync every category.                                                                                                                       |
| Enable write back to PSA                          | Lets COW write warranty results back to Autotask. See [What COW writes back](#what-cow-writes-back).                                                                                                    |
| Remove devices that no longer exist in the source | After each complete sync that returns devices, removes devices from COW that Autotask no longer returns. Devices from companies or categories you no longer sync are removed too. A device with the same serial from another integration is kept. |
| Sync all clients                                  | Syncs configuration items for every active company. Turn it off to choose companies in **Select Clients**: only the companies you select are synced.                                                    |

COW syncs only active configuration items, and only for active companies.

### Change the settings later

Click the **Autotask PSA** card again. The **Autotask API Password** field is blank and shows **Leave blank to keep the stored value**. **Test**, the **Sync Options** lists, and **Submit** all use the stored password while the field is blank. **Test Report** does not, so enter the password again before you click it. To remove the integration, see [Delete an Integration](../README.md#delete-an-integration).

## What COW writes back

With **Enable write back to PSA** on, COW updates the warranty expiration date on each synced configuration item in Autotask.

COW writes back only for configuration items that have a warranty end date in COW. When Autotask already holds a warranty expiration date at least three days later than the one COW found, COW keeps the Autotask date and writes nothing. When the two dates are less than three days apart, COW leaves the configuration item alone.

With **Enable write back to PSA** off, COW only reads from Autotask.

## Troubleshooting

* **Test fails with "credentials incomplete"**: enter both the **Autotask API Username** and **Autotask API Password**.
* **Test fails with "Connected, but could not retrieve a sample company, device type, and device"**: the API user signed in, but cannot read at least one active company, configuration item category, and configuration item. Check its security level against [autotask-permissions.md](autotask-permissions.md "mention").
* **Sync Options shows a warning instead of the lists**: COW could not load the lists from Autotask. Check the details on the **Credentials** tab, then click **Retry**. You can still change and save the options that do not need the lists.
* **A configuration item is missing from COW**: check that it and its company are active, and that its category and company are in your **Sync Options**. **Test Report** lists configuration items that were left out for other reasons.
