---
description: Follow each integration's sync, start a new one, and read the sync logs.
---

# Sync Status

The **Sync Status** page shows where each integration's sync has got to, and lists the log entries recorded while syncing. Open it with **Sync Status** on the [integrations](./ "mention") page. **← Back to Integrations** returns you there.

COW syncs every enabled integration automatically, about once every 24 hours after its last sync finished. Use **Sync** to start one sooner. See [Does COW sync automatically?](../../../troubleshooting/faq.md#does-cow-sync-automatically).

## Actions

| Action           | Description                                                                                                                                                                                  |
| ---------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Refresh          | Reloads the sync status cards.                                                                                                                                                               |
| Sync             | Opens **Trigger Sync**. Pick one or more integrations under **Integrations**, or leave it empty to sync every enabled integration, then click **Sync**. An integration with **Enable Integration** off, or one whose sync is already in progress, is skipped. |
| Integration sync | An icon beside **Refresh**, shown while a sync runs and after you start one. Click it to open a **Sync Status** panel with the overall progress and a progress bar for each integration. Expand an integration to see each step of its sync. |

While a sync is in progress, the cards update by themselves every few seconds.

## Dashboard

There is one card for each integration that has a sync status. A saved integration with **Enable Integration** on gets its card when you save it, and importing devices from a CSV file adds a `ManualCSV` card. With no cards, the page shows **No sync states found, please configure an integration first.** with a **Go to Integrations** button and a **Refresh** button.

| Card detail | Description                                                                                                                  |
| ----------- | ---------------------------------------------------------------------------------------------------------------------------- |
| Name        | The integration's short name: `Halo`, `CWM`, `AT`, `AzureTable`, `BlobCSV`, `Hudu`, or `ManualCSV`.                          |
| Status      | Where the sync is. See the status table below.                                                                               |
| Progress    | How far through the sync is, as a percentage. Shown while a sync is in progress.                                            |
| Stage       | The step the sync is on, for example `PSA Fetch` or `Warranty Lookup`.                                                       |
| Devices     | Devices processed so far out of the total found. Shown once the total is known.                                              |
| Last Sync   | How long ago the status last changed, for example `2h 10m ago`, or `Never`.                                                  |
| Failures    | How many syncs in a row have failed. Shown only after a failure.                                                             |

The status chip on each card shows one of these:

| Status      | Description                                                                                       |
| ----------- | ------------------------------------------------------------------------------------------------- |
| Queued      | The sync is waiting to start. A newly saved integration shows this until its first sync starts.   |
| In Progress | The sync is starting or running.                                                                  |
| Completed   | The last sync finished.                                                                           |
| Failed      | The last sync failed. Check the **Sync Logs** table for the reason.                               |
| Disabled    | The integration has failed three syncs in a row.                                                  |

Any other status is shown as written, for example `Completed - No devices found in PSA` when the source returned no devices.

A sync that makes no progress for an hour is marked **Failed**. After a failure, COW tries the sync again automatically: two hours after the first failure, and four hours after the second.

{% hint style="warning" %}
After three failed syncs in a row, the card shows **Disabled** and COW stops syncing the integration automatically. Fix the cause shown in the **Sync Logs** table, then use **Sync** to start a new sync, or save the integration again from its settings screen.
{% endhint %}

## Table Details

The **Sync Logs** table lists the log entries from the last 7 days that relate to syncing. The full log for your organisation is on the [logs.md](../logs.md "mention") page.

| Column    | Description                                                                                 |
| --------- | ------------------------------------------------------------------------------------------- |
| Timestamp | When the event happened.                                                                    |
| Message   | The details of the log entry.                                                               |
| Severity  | The type of entry, for example `Info` or `Error`.                                           |
| User      | The user whose action led to the entry, where there is one.                                 |
| Type      | The part of the sync the entry came from: `Sync`, `Fetch`, `Process`, `Warranty`, or `Writeback`. |
