# Logs

The **Logs** page lists the events recorded for your organisation, such as syncs, imports, and settings changes, newest first.

## Log Filters

Expand **Log Filters** to narrow the table, then click **Apply Filters**. **Clear Filters** removes every filter. With the panel collapsed, its heading shows the filters in use, or `Last 7 days` when there are none.

| Filter              | Description                                                                                  |
| ------------------- | -------------------------------------------------------------------------------------------- |
| Select Start Date   | The first day to show. Required when you set an end date.                                    |
| Select End Date     | The date to show entries up to. It must be after the start date.                             |
| Filter by User      | Shows only entries for the user name you enter. The name must match exactly.                 |
| Filter by Severity  | Shows only entries of the severity you pick: **Info**, **Warning**, **Error**, **Critical**, **Alert**, or **Debug**. Picking more than one severity returns no entries. |

Click **Now** beside a date to set it to the current date and time.

{% hint style="info" %}
With no filter applied, the table shows the last 7 days, based on UTC time. The filter panel shows how many hours your local time is offset from UTC. A date range longer than 10 days shows a warning, because a large range can time out.
{% endhint %}

## Table Details

| Column    | Description                                                            |
| --------- | ---------------------------------------------------------------------- |
| Timestamp | When the event happened.                                               |
| Message   | The details of the log entry.                                          |
| Severity  | The type of entry, for example `Info` or `Error`.                      |
| User      | The user whose action led to the entry, where there is one.            |
