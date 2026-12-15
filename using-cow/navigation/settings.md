# Settings

Settings holds your organisation's details, subscription, notifications, scheduled email reports, client maps, report branding, users, roles, and advanced options. Each area is a tab across the top of the screen. Buttons that change a setting appear only when your role allows that change.

## General

The **General Settings** card shows the details of your COW organisation.

| Field           | Description                                                                                                      |
| --------------- | ---------------------------------------------------------------------------------------------------------------- |
| Domain          | The email domain your organisation is registered under.                                                          |
| Owner           | Every user with the **Owner** role. Click the card to open the **Advanced** tab, where ownership is transferred. |
| Tier            | Your current subscription tier. Click the card to open the **Subscription** tab.                                 |
| Organization ID | The unique identifier of your organisation in COW. Click it to copy it.                                          |

## Subscription

The **Subscription Plans** card lists the three tiers and outlines your current one.

| Plan   | Price          | Devices                                                                       | Button                                                                                                                                                 |
| ------ | -------------- | ----------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------ |
| Free   | $0             | 250                                                                           | None.                                                                                                                                                  |
| Pro    | $69 / month    | **Unlimited devices**, under a fair use policy with a default limit of 50,000 | **Subscribe** opens the payment page in a new tab. On the Pro tier the button reads **Cancel** and opens an email to request cancellation.             |
| Vendor | Custom pricing | **Unlimited devices**, and includes API access                                | **Contact Us** opens an email to ask about the Vendor plan. On the Vendor tier the button reads **Cancel** and opens an email to request cancellation. |

Taxes apply to the Pro plan for businesses based in the Netherlands.

## Notifications

The **Notifications** tab sets who is alerted, by email, by webhook, or both, and which events trigger an alert.

| Setting                         | Description                                                                                                                                                                         |
| ------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Notification Email Addresses    | The email recipients. Select a saved address or type a new one. Every address must be on your organisation's domain.                                                                |
| Notification Types              | The events to alert on: **Sync Complete**, **Sync Fail**, and **Warranty Update**. **Warranty Update** can be selected but does not send an alert yet.                               |
| Webhook URL                     | An address that receives each alert as JSON, for example an automation platform. Leave it empty to alert by email only.                                                             |
| Webhook Endpoint Authentication | How COW authenticates to the webhook: **None**, **Bearer Token**, **Basic Auth**, **API Key Header**, or **Custom Headers (JSON)**. The fields for the chosen method appear below it. |
| Use Standardized Alert Schema   | Wraps each webhook alert in a versioned envelope (`schemaVersion` 1.0). Off by default, which sends the simpler raw alert.                                                           |

The fields for each authentication method:

| Method                | Fields                                                                                                                  |
| --------------------- | ----------------------------------------------------------------------------------------------------------------------- |
| Bearer Token          | **Webhook Bearer Token**.                                                                                               |
| Basic Auth            | **Webhook Basic Username** and **Webhook Basic Password**.                                                              |
| API Key Header        | **Webhook API Key Header Name**, for example `x-api-key`, and **Webhook API Key Header Value**.                         |
| Custom Headers (JSON) | **Webhook Custom Headers JSON**, for example `{"Authorization":"Bearer token","x-api-key":"value"}`.                   |

Secrets are kept once saved. Leave a token, password, or header value unchanged to keep the saved one.

Click **Submit** to save. The button is available once you have changed something.

**Send Test Alert** sends a test to the saved email recipients and webhook, and reports for each one whether it was sent, failed, or skipped because it is not configured. Save your changes first: the button is unavailable while the form has unsaved changes.

## Email Reports

The **Email Reports** tab emails the Device Lifecycle report on a schedule, every set number of days. Recipients must be on your organisation's domain. Schedules are checked every 15 minutes, so a report goes out within 15 minutes of its send time. A PDF larger than 4 MB may be left off the email.

### Actions

| Action     | Description                                                       |
| ---------- | ----------------------------------------------------------------- |
| Add Report | Opens the **Add Email Report** dialog to create a new schedule.  |

### Report Settings

**Add Report** and **Edit** open the same fields.

| Field                      | Description                                                                                                                                                       |
| -------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Report name                | The name shown in the table. Required.                                                                                                                            |
| Report type                | The report to send: **Device Lifecycle Report**.                                                                                                                  |
| Attachment format          | **PDF** for the branded report with its narrative, or **CSV** or **JSON** for the device data only.                                                               |
| Recipients                 | The addresses that receive the report. Type each one. At least one is required.                                                                                   |
| Client (optional)          | **All clients**, or one client to report on. The list includes the client maps you set up on the **Clients** tab.                                                 |
| Lifecycle basis            | Whether devices are classified by **Warranty** end date or by **Device Age**. **Warranty** by default.                                                            |
| Currency                   | The currency for replacement cost figures. `USD` by default.                                                                                                      |
| Avg. replacement cost      | The average cost of replacing one device, used for the replacement cost figures. `700` by default.                                                                |
| Branding                   | **Default** for your default branding, or one of the presets from the **Branding** tab.                                                                           |
| Repeat every (days)        | How often the report is sent, from 1 to 365 days. `7` by default.                                                                                                 |
| Send at (local time)       | The time of day to send, in 15-minute steps. `09:00` by default.                                                                                                  |
| Time zone                  | The time zone the send time is in. Your browser's time zone by default.                                                                                           |
| Enabled                    | Whether the schedule is active. Turn it off to pause the report without deleting it.                                                                              |

### Table Details

| Column                | Description                                                                        |
| --------------------- | ---------------------------------------------------------------------------------- |
| Name                  | The report name.                                                                   |
| Report Type Display   | The report being sent.                                                             |
| Report Format Display | The attachment format: `PDF`, `CSV`, or `JSON`.                                    |
| Recipients            | The addresses that receive the report.                                             |
| Schedule Label        | The schedule, for example `Every 7d at 09:00 (Europe/London)`.                     |
| Next Run Display      | The date and time of the next send, in the schedule's time zone.                   |
| Enabled               | Whether the schedule is active.                                                    |
| State                 | The state of the schedule, for example `Planned`, `Running`, or `Failed`.          |

### Table Actions

<table><thead><tr><th>Action</th><th>Description</th><th data-type="checkbox">Bulk Action Available</th></tr></thead><tbody><tr><td>Edit</td><td>Opens the <strong>Edit Email Report</strong> dialog to change the schedule.</td><td>false</td></tr><tr><td>Run now</td><td>Sends the report to its recipients now, after a confirmation prompt.</td><td>true</td></tr><tr><td>Send test</td><td>Sends the report to its recipients straight away, after a confirmation prompt. The schedule is not changed.</td><td>true</td></tr><tr><td>Delete</td><td>Deletes the schedule, after a confirmation prompt. This cannot be undone.</td><td>true</td></tr></tbody></table>

## Clients

The **Clients** tab lists the clients COW has picked up from your integrations. When the same client exists in more than one integration, map those entries together so they appear as one client in this list and in the **Client (optional)** filter on the **Email Reports** tab. A map changes nothing else: devices keep their original PSA client names, and each integration's own sync settings still list its clients separately.

### Actions

| Action      | Description                                                                                                                                                                            |
| ----------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Map clients | Opens the **Map clients** dialog. Enter a **Display name** and choose at least two entries under **Clients to map**. A client can belong to only one map, and a map needs a display name. |

### Table Details

| Column      | Description                                                                 |
| ----------- | --------------------------------------------------------------------------- |
| Client      | The client name, or the display name of a map.                              |
| Mapped      | Whether the row is a map of several clients.                                |
| Mapped from | For a map, the clients it combines and the integration each comes from.     |
| Integration | The integration the client comes from.                                      |
| Company ID  | The client's identifier in that integration.                                |

### Table Actions

<table><thead><tr><th>Action</th><th>Description</th><th data-type="checkbox">Bulk Action Available</th></tr></thead><tbody><tr><td>Edit map</td><td>Changes the display name or the clients in a map. Offered on mapped rows only.</td><td>false</td></tr><tr><td>Unmap</td><td>Removes the map, after a confirmation prompt, so its clients show separately again. Offered on mapped rows only.</td><td>true</td></tr></tbody></table>

## Branding

The **Branding** tab sets the look of the PDF reports COW produces, such as the **Device Lifecycle Report** on the [Devices](devices/ "mention") page and the scheduled reports on the **Email Reports** tab. The default branding applies to every report. A preset is a complete, named set of branding that you can assign to an individual report instead.

### Editing

The **Editing** row shows a **Default** chip and one chip for each preset. Click a chip to load that branding into the editor. The caption under the row confirms whether your changes apply to the default branding or to one preset only.

| Action     | Description                                                                                                                                                     |
| ---------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| New preset | Creates a preset from the branding currently on screen, so you only change what differs. Enter a **Preset name** of up to 128 characters and click **Create**. |
| Rename     | Renames the selected preset. Reports assigned to it stay assigned.                                                                                              |
| Duplicate  | Saves a copy of the selected preset under a new name.                                                                                                           |
| Delete     | Deletes the selected preset straight away, without a confirmation prompt.                                                                                       |

**Rename**, **Duplicate**, and **Delete** appear only while a preset is selected.

### Default Preset Per Report

Each report has a dropdown that sets the branding it uses: **Use default branding**, or one of your presets. A change here is saved as soon as you make it. When you generate a report, its **Branding preset** option overrides this choice for that report only.

### Logo and Cover Image

Uploaded images are shared between the default branding and every preset, so each preset picks from the same library. An upload is stored straight away. The image you select is saved when you save the branding.

| Setting     | Description                                                                                                                                                                                                                                                                                                                                   |
| ----------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Logo        | Shown on the cover and in the page headers. Click **Upload logo** to add one, or select **No logo**. PNG or SVG works best, with JPG and WebP also accepted. A transparent background at around 200 × 100 px is ideal.                                                                                                                         |
| Cover Image | Shown full-bleed at about 50% opacity behind the cover text, on cover pages only. Click **Upload cover** to add one, select **No cover image**, or pick one of the stock images: **SOC**, **Board**, **Glasses**, **Working**, **Laptop**, or **City**. Use a JPG or PNG in portrait, around 1240 × 1754 px, and prefer soft or dark imagery. |

Each image must be under 5 MB, and each library holds up to five uploads. Delete an upload with the bin icon on its tile before adding another. Each uploaded cover has a **Name this cover** field beneath it for a name of up to 64 characters, saved when you click away from the field.

### Preview

The **Cover Preview** updates as you change settings. Click **Preview full report** to page through the whole report rendered with sample data, and **Show cover only** to return. **Report Type Preview** picks which report the preview shows. Sample figures appear only in the preview, never in a real report.

### Colours

| Setting       | Description                                                                                                                                                                                                                 |
| ------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Brand Color   | Your main brand colour, `#F77F00` by default. It sets the cover accent, page rules, section headings, table headers, and the first chart series. Text placed on it switches between white and near-black to stay readable. |
| Accent Color  | Optional. It sets subheadings, callout rules, and the second chart series. Leave it empty to use the brand colour everywhere.                                                                                                |
| Report Colors | Colours for individual parts of a report, listed below. Each part keeps its default until you set it, and parts that follow the brand colour keep following it.                                                            |

| Report colour          | What it colours                                                              |
| ---------------------- | ---------------------------------------------------------------------------- |
| Charts                 | The first series in every donut, bar, and trend chart.                       |
| Chart accent           | The second chart series. The remaining series are built between the two.     |
| Page titles            | The large heading at the top of every content page.                          |
| Cover text             | The title, subtitle, date, and client name on the cover page.                |
| Subtitles              | The line under a page title, and captions beneath charts and stats.          |
| Section headings       | The heading above each block of content, and the rule under the page header. |
| Body text              | Paragraphs, bullet lists, and table cells.                                   |
| Footer                 | Footer text and page numbers.                                                |
| Info cards             | The accent stripe on callout boxes and the rule above each stat card.        |
| Data tables            | The header band across the top of every table. The header text follows it.   |
| Infographic figure     | The large statistic on full-bleed chapter dividers.                          |
| Infographic background | The full-bleed divider page behind the artwork. Its text follows it.         |
| Watermark              | The diagonal mark across each page, drawn at low opacity.                    |

Colours are hex values in the form `#RRGGBB`.

### Client Name Style

Sets how reports name the client on the cover and wherever `%tenantname%` is used: **Client display name** (the default), **Organisation name**, or **Domain**.

### Page Footer and Watermark

| Setting           | Description                                                                                                                                                                                    |
| ----------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Page Footer       | Text at the bottom of every report page. It accepts `%tenantname%`, `%clientname%`, `%orgname%`, `%reportname%`, and `%reportdate%`, and is cut to 200 characters once they are filled in. |
| Cover Note        | Replaces the confidentiality note on cover pages. Leave it empty to keep each report's own wording. Also cut to 200 characters.                                                                |
| Show footer text  | Shows or hides the page footer text.                                                                                                                                                           |
| Show page numbers | Shows or hides page numbers.                                                                                                                                                                   |
| Watermark         | Faint diagonal text across every page, cover included. Use `%tenantname%`, `%clientname%`, or `%orgname%`, or a fixed mark such as `DRAFT`. Cut to 40 characters once filled in.              |
| Show watermark    | Turns the watermark off without losing its text. Entering text is enough to show it.                                                                                                           |

`%tenantname%` and `%clientname%` are replaced by the client the report is for. A placeholder the report cannot fill is printed as written.

### Saving and resetting

Click **Save Branding** to save the default branding. While a preset is selected, the button carries the preset's name, for example **Save "Client facing"**, and saves that preset only.

**Reset** appears only while **Default** is selected.

{% hint style="danger" %}
**Reset** acts immediately, with no confirmation prompt. It restores the default branding, deletes every uploaded image, and clears the **Default Preset Per Report** choices. Presets are kept.
{% endhint %}

## User Management

The **Organization Users** table lists everyone with access to your organisation in COW, and the role each one holds. Roles are set up on the **Roles** tab. At least one user must keep the **Owner** role, so demoting or deleting the last owner is blocked.

### Actions

| Action   | Description                                                                                                                                                                                       |
| -------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Add User | Enter the **User Email**, choose a **Role** (**Readonly** by default), and confirm to give that person access. An address that already belongs to another COW organisation cannot be added. |

### Table Details

| Column | Description                                                                                      |
| ------ | ------------------------------------------------------------------------------------------------ |
| User   | The user's email address.                                                                        |
| Roles  | The user's roles. Built-in roles show as filled chips and custom roles as outlined chips.       |

Click a row to open **User details**, which also shows the role's description.

### Table Actions

<table><thead><tr><th>Action</th><th>Description</th><th data-type="checkbox">Bulk Action Available</th></tr></thead><tbody><tr><td>Change Role</td><td>Gives the user a different role. Custom roles are listed with <code>(custom)</code> after their name.</td><td>true</td></tr><tr><td>Delete User</td><td>Removes the user's access to your organisation, after a confirmation prompt. You cannot delete your own account.</td><td>true</td></tr></tbody></table>

Only an owner can give someone the **Owner** role, or change or delete a user who holds it.

## Roles

The **Roles** table lists the roles you can give users. Three built-in roles come with every organisation and can be assigned but not edited or deleted:

| Role     | Access                                                                                  |
| -------- | --------------------------------------------------------------------------------------- |
| Owner    | Full organisation management, including users, integrations, branding, and ownership.   |
| Operator | Day-to-day device and sync work, without organisation or integration management.         |
| Readonly | Read-only access to organisation data.                                                  |

Add a custom role when none of these fits.

### Actions

| Action   | Description                                     |
| -------- | ----------------------------------------------- |
| Add Role | Opens the **Add Role** page to create a custom role. |

### Table Details

| Column           | Description                                       |
| ---------------- | ------------------------------------------------- |
| Name             | The role name.                                    |
| Type             | `System` for a built-in role, `Custom` for yours. |
| Description      | What the role is for.                             |
| Permission Count | How many permissions the role grants.             |

Click a row to open **Role details**, which shows the role's permission rules and every permission they grant.

### Table Actions

<table><thead><tr><th>Action</th><th>Description</th><th data-type="checkbox">Bulk Action Available</th></tr></thead><tbody><tr><td>Edit</td><td>Opens the role in the editor. Custom roles only.</td><td>false</td></tr><tr><td>Clone</td><td>Creates a custom role with the same permission rules under a <strong>New role name</strong>. Works on built-in roles too.</td><td>false</td></tr><tr><td>Delete</td><td>Deletes a custom role, after a confirmation prompt. Move its users to another role first: a role still assigned to anyone cannot be deleted.</td><td>true</td></tr></tbody></table>

### Creating or editing a custom role

A custom role grants access through **Include** patterns and takes it away through **Exclude** patterns. A pattern names permissions in the form `Category.Object.Action`, and `*` matches anything in its place: `Devices.*` covers every device permission, and `Org.*.Read` covers read access to every organisation area. An exclusion always wins over an inclusion.

| Field                                       | Description                                                                                                                                      |
| ------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------ |
| Role name                                   | Letters, numbers, spaces, hyphens, and underscores, and different from every existing role. It cannot be changed after the role is created.       |
| Description                                 | What the role is for.                                                                                                                            |
| Start from a built-in role (optional)       | Replaces the patterns below with those of **Owner**, **Operator**, or **Readonly**, for you to adjust.                                          |
| Include                                     | The patterns that grant access. At least one is required.                                                                                       |
| Exclude                                     | The patterns that remove access from what is included, for example `Org.User.ReadWrite`.                                                         |

Each pattern shows how many permissions it matches. A pattern that matches nothing is highlighted. The count below the patterns shows how many permissions the role grants in total, and **Preview effective permissions** lists them.

Permissions matching `Admin.*`, `Owner.*`, `Org.Owner.*`, `Provisioning.*`, or `Scheduler.*` cannot be granted to a custom role, so only the built-in **Owner** role can transfer ownership or purge data.

Click **Create role** or **Save role**. Saving a role updates the access of every user who holds it.

## Advanced

The **Advanced Settings** card holds ownership, sync, and data removal options. Only an owner can transfer ownership or purge data.

| Setting                 | Description                                                                                                                                                                                                                                                |
| ----------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Owner Email             | Enter the address of an existing user in your organisation and click **Save**, then confirm in the dialog. That user gets the **Owner** role, and your own role changes to **Readonly**. Add the person on the **User Management** tab first if needed. |
| Clear Sync Status       | Click **Clear Sync Status** to reset the sync status of every integration, so the next sync starts fresh. Use it when a sync appears stuck and new syncs are skipped.                                                                                     |
| Purge Organization Data | Permanently deletes the data you select, after a confirmation prompt. See below.                                                                                                                                                                         |

Turn on the data to delete, then click **Purge Selected**:

* **Purge Devices**: every device record.
* **Purge Logs**: every log entry.
* **Purge Messages**: every message.
* **Purge Credentials**: your integration credentials.
* **Purge PSA Config**: your PSA configuration.
* The final switch removes your organisation from COW completely. Turning it on also turns on every other option.

{% hint style="danger" %}
A purge cannot be undone.
{% endhint %}
