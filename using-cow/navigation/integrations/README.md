# Integrations

The **Integrations** page lists every system COW can read devices from. Each card shows whether that integration is set up for your organisation, and clicking a card opens its settings.

## Actions

| Action      | Description                                                                                                  |
| ----------- | ------------------------------------------------------------------------------------------------------------ |
| Sync Status | Opens [sync.md](sync.md "mention"), where you can follow each integration's sync and start a new one. |
| All, PSA, RMM | Filters the cards by kind. **All** shows every integration. **PSA** and **RMM** show only the integrations of that kind. No RMM integrations are available yet, so **RMM** shows no cards. |

## Integration Cards

Each card shows the integration's logo, its name, a one-line description, and its status. Click a card to open its settings screen.

| Integration        | Card description                                                                 | Setup guide                                                                       |
| ------------------ | -------------------------------------------------------------------------------- | --------------------------------------------------------------------------------- |
| Halo PSA           | Sync device and warranty information from your HaloPSA system.                   | [halopsa](halopsa/ "mention")                                                     |
| ConnectWise Manage | Sync device and warranty information from your ConnectWise PSA system.           | [connectwise-psa](connectwise-psa/ "mention")                                     |
| Autotask PSA       | Sync device and warranty information from your Autotask PSA system.              | [autotask-psa](autotask-psa/ "mention")                                           |
| Azure Table        | Sync device and warranty information from an external Azure Table Storage table. | [azure-table.md](azure-table.md "mention")                                        |
| Azure Blob CSV     | Sync device and warranty information from a CSV file in Azure Blob Storage.      | [azure-blob-csv](azure-blob-csv/ "mention")                                       |
| Hudu               | Sync device and warranty information from Hudu assets.                           | [hudu](hudu/ "mention")                                                           |

The status at the bottom of each card is one of:

| Status       | Description                                                                 |
| ------------ | --------------------------------------------------------------------------- |
| Unconfigured | The integration has never been saved. The dot is amber.                     |
| Disabled     | The integration is saved but **Enable Integration** is off. The dot is amber. |
| Enabled      | The integration is saved with **Enable Integration** on. The dot is green.  |

## Integration Settings

Clicking a card opens the settings screen for that integration. It shows the integration's logo, a short explanation, and a button for each vendor documentation link, which opens in a new tab. Some integrations also show a warning under the explanation: Azure Blob CSV, for example, is marked as beta. **Integrations** at the top returns to the previous page.

The settings are split into tabs:

* **Credentials**: the connection details and the **Enable Integration** switch. The fields for each integration are on its setup guide. For Azure Table and Azure Blob CSV, this tab also has **Remove devices that no longer exist in the source**.
* **Sync Options**: Halo PSA, ConnectWise Manage, Autotask PSA, and Hudu only. It chooses which devices are synced, for example by device type or client, whether COW writes warranty dates back, and whether devices that no longer exist in the source are removed from COW. The options differ for each integration and are described on its setup guide.

The lists on the **Sync Options** tab are loaded from the connected system when you open it. If they cannot be loaded, the tab shows a warning with a **Retry** button, and you can still change and save the options that do not need those lists.

**Remove devices that no longer exist in the source** is off by default. When it is on, COW deletes devices the integration no longer returns, after each complete sync that returns devices. A device with the same serial number from another integration is kept.

The buttons at the bottom of the screen are:

| Action             | Description                                                                                                                                                              |
| ------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| Test               | Checks the connection details on the **Credentials** tab. Only shown on that tab. For Azure Table and Azure Blob CSV, a successful test says how many rows it found. For an integration with a **Sync Options** tab, a successful test opens that tab. |
| Test Report        | Previews which devices would sync with the settings on screen, and why the rest would be left out. See [Test Report](#test-report).                         |
| Submit             | Saves the settings. It stays disabled until every required connection field is filled in.                                                                              |
| Delete Integration | Only shown once the integration is saved. See [Delete an Integration](#delete-an-integration).                                                              |

**Submit** does not wait for a successful **Test**, so click **Test** first to catch wrong connection details before you save.

When you save an integration with **Enable Integration** on, it appears on the [sync.md](sync.md "mention") screen as **Queued** until its first sync starts.

{% hint style="info" %}
When you reopen a saved integration, the secret fields are blank and show **Leave blank to keep the stored value**. These are the password, secret, key, and token fields, the ConnectWise Manage **Public Key**, and the Azure Blob CSV **Azure Blob Storage URL**. **Test** and **Submit** use the stored value for a blank field. **Test Report** does not, so enter the secret fields again before you click it.
{% endhint %}

### Test Report

**Test Report** opens the **Integration Test Report** dialog. It reads the devices from the source with the settings currently on screen, including unsaved **Sync Options**, and shows what would happen to each one. Nothing is saved or synced. The dialog marks the report as beta, and its counts and details may change.

The report shows a **Report ID** and three summary cards. Click a card to filter the table below it.

| Card            | Description                                                              |
| --------------- | ------------------------------------------------------------------------ |
| Raw devices     | Every device row returned by the source.                                 |
| Filtered out    | Devices with a filter reason. These are not available for sync.          |
| Visible devices | Devices with no filter reason. These would sync with the current settings. |

**Why devices were filtered out** shows a count for each reason. Click a reason to show only those devices in the table.

| Reason                   | Description                                                                                                       |
| ------------------------ | ----------------------------------------------------------------------------------------------------------------- |
| Device type not selected | The device type is not in your **Select Device Types** list.                                                      |
| Client not selected      | The device belongs to a client, or for ConnectWise Manage a company, that your **Sync Options** leave out.        |
| Empty serial number      | The device has no serial number.                                                                                  |
| Excluded serial          | The serial number is a placeholder, such as `To Be Filled By O.E.M.`, `0123456789`, or one character repeated.    |
| Invalid serial           | The serial number contains characters COW cannot store.                                                           |
| Duplicate serial         | An earlier device already has the same serial number, so this one is skipped.                                     |
| Unknown manufacturer     | The manufacturer is not in the source data and cannot be worked out from the serial number.                       |
| No client name           | The device could not be matched to a client or company name in the source.                                        |

The table lists each device with its **FilterReason**, **DeviceSerial**, **DeviceId**, **CompanyId**, **ClientName**, **DeviceName**, and **DeviceManufacturer**. **FilterReason** is empty for a device that would sync.

### Delete an Integration

Click **Delete Integration**, then confirm. COW removes the integration's credentials and settings, its sync status, and the client list saved from its **Sync Options**, then returns you to the **Integrations** page. The card shows **Unconfigured** again. Devices the integration has already synced stay on the Devices page.

{% hint style="danger" %}
Deleting an integration cannot be undone. To set it up again, you have to re-enter every credential.
{% endhint %}
