# Introduction

COW (CyberDrain only Warranties) keeps the warranty details of your devices up to date, for the manufacturers listed in [supported-device-types.md](troubleshooting/supported-device-types.md "mention").

## What Does It Do?

### Warranty Tracking

* **Warranty Maintenance**: COW collects and updates the warranty status of each of your devices, so the expiry dates you see are current.
* **Notifications**: The [overview](using-cow/navigation/overview/ "mention") page shows how many warranties expire in the next 30, 60, and 90 days, and how many have already expired. To hear when a sync completes or fails, by email or webhook, set up the **Notifications** tab of [settings.md](using-cow/navigation/settings.md "mention").

### Integration with PSA Tools

* **PSA Synchronisation**: Connect COW to a PSA such as [autotask-psa](using-cow/navigation/integrations/autotask-psa/ "mention"), [connectwise-psa](using-cow/navigation/integrations/connectwise-psa/ "mention"), or [halopsa](using-cow/navigation/integrations/halopsa/ "mention"), and COW reads your devices from it. Turn on write back and COW also writes the warranty details back to the PSA.
* **Flexible Configuration**: Choose which clients and device types each integration covers.

### CSV Import and Export

* **Manual Data Import**: COW supports [csv-import.md](using-cow/navigation/devices/csv-import.md "mention"). Use it for a one-off data reconciliation, or when you do not use one of the supported [integrations](using-cow/navigation/integrations/ "mention").
* **Export Updated CSVs**: Once COW has collected the warranty details, export the updated list from the [devices](using-cow/navigation/devices/ "mention") page.

## What It Does Not Do

COW is _only warranties_. It is a warranty management tool, with these limits:

* **Custom Reporting**: COW does not create extensive vCIO reports.
* **Unlisted Manufacturers**: COW looks up warranties only for the manufacturers in [supported-device-types.md](troubleshooting/supported-device-types.md "mention").

***

## Pricing Tiers

COW has three subscription tiers. You can see your current tier, and subscribe or cancel, on the **Subscription** tab of [settings.md](using-cow/navigation/settings.md "mention"). Your current tier is outlined on that tab.

### Free Tier

* **Up to 250 Devices**: Manage up to 250 devices at no cost, for a smaller MSP or a proof of concept.
* **No Dedicated Support**: The free tier has no email support. Ask questions in the CyberDrain Discord instead.

### Pro Tier

* **$69 per Month**: Taxes apply for businesses based in the Netherlands.
* **Unlimited Devices**: A fair use policy applies, with a default limit of 50,000 devices. Contact CyberDrain if you need more.
* **Email Support**: **Email Support** appears in the help menu on the [menu-bar.md](using-cow/navigation/menu-bar.md "mention").

### Vendor Tier

* **Custom Pricing**: Includes API access and unlimited devices. Click **Contact Us** on the **Subscription** tab to ask about the plan.
