---
description: The HaloPSA permissions the COW integration needs, and why.
---

# Halo PSA Permissions

COW signs in to HaloPSA as an API application with a client ID and secret. Give that application its own role, set default access to none, and grant only the permissions below. A role named `COW Warranty Sync` makes it easy to find later.

| Area                         | Permission  | Why                                                                                                                                                   |
| ---------------------------- | ----------- | ----------------------------------------------------------------------------------------------------------------------------------------------------- |
| Assets / Configuration Items | View All    | To read your assets during **Test**, **Test Report**, **Preview fields**, and every sync.                                                            |
| Asset Types                  | View All    | To list asset types on the **Sync Options** tab, and to sync only the types you choose.                                                               |
| Clients / Companies          | View All    | To list clients on the **Sync Options** tab, and to match each asset to its client.                                                                    |
| Suppliers                    | View All    | To read an asset's manufacturer from its supplier, when the asset does not name one itself. Without it, COW works out the manufacturer from the serial number. |
| Reports                      | Run reports | To read the **Serial Number** field when **Select Serial Number Field** is `Fields_Serial_Number`. Not needed with any other serial number field.      |
| Assets / Configuration Items | Edit        | To write the warranty end date and note back to each asset when **Enable write back to PSA** is on. Not needed without write-back.                     |

{% hint style="warning" %}
**Test** checks only that COW can read at least one asset, asset type, and client. It does not check supplier, report, or edit access, so a missing permission there shows up later, in **Test Report** or a sync.
{% endhint %}
