---
description: Instructions on connecting and configuring ConnectWise PSA.
---

# ConnectWise PSA

## Introduction

Connect COW to ConnectWise PSA, shown in COW as **ConnectWise Manage**, to read your configurations, look up their warranties, and, if you choose, write the warranty dates back to each configuration. You choose which configuration types COW reads, and which companies by their type and status.

## Prerequisites

You need an API member in ConnectWise Manage with a role set up as on [connectwise-permissions.md](connectwise-permissions.md "mention"), and a public and private key pair generated for it. Have these ready:

* **CW Instance URL**: the address of your ConnectWise Manage site, starting with `https://`.
* **Company Id**: the company ID you sign in to ConnectWise Manage with.
* **Public Key**: the API member's public key.
* **Private Key**: the API member's private key.

## Setup

{% @storylane/embed subdomain="app" linkValue="o0opja2qvrze" url="https://app.storylane.io/share/o0opja2qvrze" %}

{% stepper %}
{% step %}
### Enter the connection details

On the **Integrations** page, click the **ConnectWise Manage** card. On the **Credentials** tab, enter the **CW Instance URL**, **Company Id**, **Public Key**, and **Private Key**.
{% endstep %}

{% step %}
### Test the connection

Click **Test**. COW signs in to ConnectWise Manage and checks that it can read at least one company, company type, company status, configuration type, and configuration. A successful test shows **Connection verified** and opens the **Sync Options** tab.
{% endstep %}

{% step %}
### Choose the sync options

The **Sync Options** tab loads your active configuration types, company types, and active company statuses from ConnectWise Manage. Choose the settings in [Sync Options](#sync-options) below.
{% endstep %}

{% step %}
### Preview the result

Click **Test Report** to see which configurations would sync with the settings on screen, and why the rest would be left out. See [Test Report](../README.md#test-report).
{% endstep %}

{% step %}
### Enable and submit

On the **Credentials** tab, turn on **Enable Integration**, then click **Submit**. The integration then appears on the [sync.md](../sync.md "mention") screen as **Queued** until its first sync starts.
{% endstep %}
{% endstepper %}

### Sync Options

| Setting                                           | Description                                                                                                                                                                                              |
| ------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Select Device Types                               | The configuration types to sync. Leave it empty to sync every type.                                                                                                                                     |
| Enable write back to PSA                          | Lets COW write warranty results back to ConnectWise Manage. See [What COW writes back](#what-cow-writes-back).                                                                                          |
| Remove devices that no longer exist in the source | After each complete sync that returns devices, removes devices from COW that ConnectWise Manage no longer returns. Devices from companies or configuration types you no longer sync are removed too. A device with the same serial from another integration is kept. |
| Select Company Types                              | Syncs configurations only from companies of these types. Leave it empty to include every company type.                                                                                                  |
| Select Company Statuses                           | Syncs configurations only from companies with these statuses. Leave it empty to include every status.                                                                                                   |

ConnectWise Manage has no client list: the company types and statuses decide which companies are synced. COW syncs only active configurations, and leaves out configurations that sit under a parent configuration.

### Change the settings later

Click the **ConnectWise Manage** card again. The **Public Key** and **Private Key** fields are blank and show **Leave blank to keep the stored value**. **Test**, the **Sync Options** lists, and **Submit** all use the stored keys while the fields are blank. **Test Report** does not, so enter both keys again before you click it. To remove the integration, see [Delete an Integration](../README.md#delete-an-integration).

## What COW writes back

With **Enable write back to PSA** on, COW updates each synced configuration in ConnectWise Manage with:

* the warranty expiration date
* the purchase date, set to the warranty start date, where COW has one

COW writes back only for configurations that have a warranty end date in COW. When ConnectWise Manage already holds a warranty expiration date at least three days later than the one COW found, COW keeps the ConnectWise Manage date and writes nothing. When the two dates are less than three days apart, COW leaves the configuration alone.

With **Enable write back to PSA** off, COW only reads from ConnectWise Manage.

## Troubleshooting

* **Test fails with "credentials incomplete"**: enter the **CW Instance URL**, **Company Id**, **Public Key**, and **Private Key**.
* **Test fails with "Connected, but could not retrieve a sample of each required ConnectWise entity"**: the API member signed in, but cannot read at least one company, company type, company status, configuration type, and configuration. Check its role against [connectwise-permissions.md](connectwise-permissions.md "mention").
* **Sync Options shows a warning instead of the lists**: COW could not load the lists from ConnectWise Manage. Check the details on the **Credentials** tab, then click **Retry**. You can still change and save the options that do not need the lists.
* **A configuration is missing from COW**: check that it is active, is not under a parent configuration, and belongs to a company whose type and status you sync. **Test Report** lists configurations that were left out for other reasons.
