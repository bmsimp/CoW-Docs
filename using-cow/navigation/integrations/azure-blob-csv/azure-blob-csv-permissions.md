---
description: The SAS permissions the Azure Blob CSV integration needs, and why.
---

# Azure Blob CSV Permissions

The Azure Blob CSV integration reaches your CSV file through a SAS URL, so the SAS is the only access COW has. Scope it to the one file and grant only the permissions below.

| Area                | Permission | Why                                                                                   |
| ------------------- | ---------- | ------------------------------------------------------------------------------------- |
| The CSV file (blob) | Read       | To download the file during **Test**, **Test Report**, and every sync, and before each write-back. |
| The CSV file (blob) | Write      | To upload the updated file when **Write Back to CSV** is on. Not needed without write-back. |

The SAS must also:

* allow HTTPS, because the URL must start with `https://`
* expire at least 12 months from the day you save the integration, because the settings screen rejects an earlier expiry

{% hint style="warning" %}
**Test** only reads the file, so it succeeds with a read-only SAS. If you turn on **Write Back to CSV**, check that the SAS includes **Write** as well.
{% endhint %}

{% hint style="info" %}
Syncs fail once the SAS expires. Before then, create a new SAS with the same permissions and paste the new URL into the integration's settings. The stored URL is not shown when you reopen the settings, so keep a note of its expiry.
{% endhint %}
