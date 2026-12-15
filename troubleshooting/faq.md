# FAQ

Answers to the questions most often asked about signing up, syncing devices, warranty lookups, and plans.

## Account and access

<details>

<summary>How is access controlled?</summary>

* Sign in with a Microsoft work account. Personal email providers cannot register an organisation.
* Each Microsoft tenant has one COW organisation. The first person from the tenant to register creates it and becomes its **Owner**.
* Nobody else joins automatically. An owner adds each person on the **User Management** tab of [settings.md](../using-cow/navigation/settings.md "mention") and gives them a role: **Owner**, **Operator**, or **Readonly**.
* Someone from a tenant that already has an organisation sees that one exists and is asked to have an owner add them.

</details>

## Integrations and syncing

<details>

<summary>Which integrations are supported?</summary>

COW reads devices from these integrations:

* [Halo PSA](../using-cow/navigation/integrations/halopsa/ "mention")
* [ConnectWise Manage](../using-cow/navigation/integrations/connectwise-psa/ "mention")
* [Autotask PSA](../using-cow/navigation/integrations/autotask-psa/ "mention")
* [Hudu](../using-cow/navigation/integrations/hudu/ "mention")
* [Azure Table](../using-cow/navigation/integrations/azure-table.md "mention")
* [Azure Blob CSV](../using-cow/navigation/integrations/azure-blob-csv/ "mention")

You can also add devices from a CSV file with [csv-import.md](../using-cow/navigation/devices/csv-import.md "mention").

</details>

<details>

<summary>What device data does COW keep?</summary>

From your integration or CSV file, COW reads each device's serial number, name, manufacturer, and client, and the warranty end date already held in your PSA.

A warranty lookup adds the warranty description, start date, end date, status, and product number, plus the manufacturer's own response, shown in the **Payload** card on the device's details page. The details vary by manufacturer.

When your PSA holds a later warranty end date than the manufacturer returns, COW keeps the later date and does not overwrite it in your PSA.

</details>

<details>

<summary>Can I import devices in bulk?</summary>

Yes, with **Import CSV** on the [Devices](../using-cow/navigation/devices/ "mention") page. Rows with a blank or placeholder serial, serials repeated in the file, and serials you have already imported are skipped. An import that would take you over your plan's device limit is refused, and the message says how many devices you can still add.

To remove devices, select **Delete Device** on one or more rows. For an integration, turn on **Remove devices that no longer exist in the source** to have each complete sync remove devices the integration no longer returns.

</details>

<details>

<summary>What happens if I start a sync while one is running?</summary>

Each integration runs one sync at a time. Starting a sync for an integration that is already syncing does not start a second one: the result reports it as skipped because it is already active, and you can watch the running sync instead. Different integrations can sync at the same time.

</details>

<details>

<summary>Does COW sync automatically?</summary>

Yes. COW syncs every enabled integration on its own, about once every 24 hours. An automatic sync runs the same steps as **Sync Devices**: it reads your devices from the integration, looks up their warranties, and writes the results back to your PSA when write-back is on.

* A newly saved integration starts its first sync within a few minutes.
* The 24 hours count from when the last sync finished, not when it started. If your first sync finished today, the next one starts about 24 hours after it finished.
* The schedule is the same on every plan and cannot be changed. To sync sooner, click **Sync Devices** on the [Devices](../using-cow/navigation/devices/ "mention") page, or **Sync** on the [sync.md](../using-cow/navigation/integrations/sync.md "mention") page.
* An integration with **Enable Integration** off is not synced automatically.

</details>

<details>

<summary>What happens when a sync fails?</summary>

COW tries again 2 hours after the first failure, then 4 hours after the second. After three failed syncs in a row, the integration shows **Disabled** on the [sync.md](../using-cow/navigation/integrations/sync.md "mention") page and stops syncing automatically. Fix the cause shown in the **Sync Logs** table, then start a sync yourself. Automatic syncs resume once a sync completes.

A sync that stays on one stage for more than an hour is stopped and counts as a failure, with a status such as `Failed - Timed out at Warranty Lookup`. This can happen on the first sync of a large number of devices.

</details>

## Warranties

<details>

<summary>Which manufacturers are supported?</summary>

COW looks up warranties for ASUS, Carbon, Dell, Gigabyte, HP, Lenovo, Microsoft, Toshiba, and Wortmann devices. Apple devices are recognised, but their warranty dates are not returned yet. [supported-device-types.md](supported-device-types.md "mention") lists the names COW recognises for each manufacturer and how it detects a manufacturer from a serial number.

</details>

<details>

<summary>How often are warranties checked again?</summary>

A sync looks up warranties for new devices and devices that have never had a lookup, and for devices whose record in COW has not changed for 30 days. A device that already has warranty data is checked again about once a month, not on every sync.

To check a device straight away, select **Get Warranty** on its row in the **Devices** table. You can select several rows to check them together.

</details>

<details>

<summary>Are lookups rate-limited?</summary>

Yes, for some manufacturers. ASUS, Carbon, and Gigabyte warranties are looked up a few devices at a time in the background, to stay within what each manufacturer allows. On a large sync these devices can take longer to show warranty data than devices from other manufacturers.

</details>

<details>

<summary>What can I do with the device data?</summary>

On the [Devices](../using-cow/navigation/devices/ "mention") page you can:

* see every device and its warranty status, with totals for **Total Devices**, **Active Devices**, **Expired Devices**, and **Percentage OK**
* filter the table, for example to **Active Devices** or **Expired Devices**
* export the table to CSV or PDF
* generate a branded **Device Lifecycle Report** as a PDF

</details>

## Plans and pricing

<details>

<summary>Is there a device limit?</summary>

Yes, set by your plan:

* **Free**: up to 250 devices
* **Pro**: unlimited devices under a fair use policy, with a default limit of 50,000. Contact CyberDrain for more.
* **Vendor**: unlimited devices

When you have 50 or fewer devices left, the **Devices** page shows **Approaching Device Limit**. At the limit it shows **Device Limit Reached**, **Import CSV** is unavailable, and a sync reads no more devices from an integration than your limit allows.

</details>

<details>

<summary>What does COW cost?</summary>

* **Free**: $0, for testing or small organisations
* **Pro**: $69 per month. Taxes apply for businesses based in the Netherlands.
* **Vendor**: custom pricing, and includes API access

Click **Subscribe** on the **Subscription** tab of [settings.md](../using-cow/navigation/settings.md "mention") to start Pro, or **Contact Us** to ask about Vendor. To cancel a paid plan, click **Cancel** on the same tab, which opens an email to request cancellation.

</details>
