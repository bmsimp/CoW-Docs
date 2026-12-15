# Overview

The **Overview** page gives a snapshot of your devices, warranties, and integration syncs. Which cards appear depends on whether you have integrations, devices, and unread messages yet.

## Dashboard

| Card                          | Description                                                                                                                                                                                                                                              |
| ----------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| No integrations corralled yet | Shown until you set up an integration. Click **Wrangle Integrations** to open the [integrations](../integrations/ "mention") page.                                                                                                                        |
| Sync health                   | A strip showing the overall state of your integration syncs: **Healthy**, **In progress**, **Failed**, or **Needs attention** when no sync has completed yet. It also shows how many integrations you have, how many syncs have failed, how many are running, and how long ago the last sync ran. Click **Sync Status** to open the [sync.md](../integrations/sync.md "mention") page. Shown once an integration has a sync status. |
| Devices                       | The total number of devices. Click **View all** to open the [devices](../devices/ "mention") page.                                                                                                                                                       |
| Expiring in 30 days           | Devices whose warranty expires in the next 30 days. Click **View all** to open the devices page filtered to those devices.                                                                                                                              |
| Expiring in 60 days           | Devices whose warranty expires in the next 60 days, including those in the 30-day count. Click **View all** to open the devices page filtered to those devices.                                                                                          |
| Expiring in 90 days           | Devices whose warranty expires in the next 90 days, including those in the 30-day and 60-day counts. Click **View all** to open the devices page filtered to those devices.                                                                              |
| Expired warranties            | Devices whose warranty has expired. Click **View all** to open the devices page filtered to those devices.                                                                                                                                               |
| Messages                      | Your three most recent unread messages. Shown only when you have unread messages. When more than one is listed, click **View all** to open the [messages.md](messages.md "mention") page.                                                                 |
| Warranty Status               | A donut chart of your devices by warranty category. The categories are described in [#warranty-status-categories](./#warranty-status-categories "mention").                                                                                              |

The **Devices**, **Expiring in 30 days**, **Expiring in 60 days**, **Expiring in 90 days**, **Expired warranties**, and **Warranty Status** cards appear once you have at least one device.

### Warranty Status Categories

Each device is counted in exactly one category.

| Category                           | Description                                                  |
| ---------------------------------- | ------------------------------------------------------------ |
| Current                            | Devices whose warranty has more than 30 days left.           |
| Almost Expired (less than 30 Days) | Devices whose warranty expires in the next 30 days.          |
| Expired                            | Devices whose warranty has already expired.                  |
| Unknown                            | Devices whose warranty status COW could not determine.       |
