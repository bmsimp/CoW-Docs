---
description: The access the Hudu API key needs for the COW integration, and why.
---

# Hudu Permissions

COW connects to Hudu with a single API key, so the key's access is the only access COW has. It reads companies, asset layouts, and assets, and updates assets only when write-back is on.

| Area          | Permission | Why                                                                                                                         |
| ------------- | ---------- | --------------------------------------------------------------------------------------------------------------------------- |
| Companies     | Read       | To test the connection, list companies in **Select Clients**, and match each asset to its client during a sync.              |
| Asset layouts | Read       | To list layouts in **Select Device Types**, and to find the Date fields offered in **Warranty Expiration Field** and **Purchase Date Field (optional)**. |
| Assets        | Read       | To test the connection, sync devices, and show samples in **Test Report** and **Preview fields**.                            |
| Assets        | Update     | To write warranty dates into the Date fields you map when **Enable write back to PSA** is on. Not needed without write-back. |

The key needs access to every company you want to sync. COW never reads passwords, deletes anything, or exports data, so if Hudu offers those permissions on the key, leave them off.

{% hint style="warning" %}
**Test** only reads from Hudu, so it succeeds with a key that cannot update assets. If you turn on **Enable write back to PSA**, check that the key can update assets as well.
{% endhint %}

{% hint style="info" %}
If the key only allows certain IP addresses, COW's requests are refused with **403 Forbidden** unless COW's address is allowed.
{% endhint %}
