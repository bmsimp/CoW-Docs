# Lookup

The **Lookup** page checks the warranty of a single device by serial number, whether or not the device is one of your synced devices.

## Looking up a device

Enter the serial in **Serial Number** and click **Get Warranty**.

While you type, COW guesses the manufacturer from the length of the serial, and shows the guess when you hover over **Get Warranty**:

| Serial length       | Detected manufacturer   |
| ------------------- | ----------------------- |
| 7 characters        | Dell (Autodetect)       |
| 8 characters        | Lenovo (Autodetect)     |
| 9 characters        | Toshiba (Autodetect)    |
| 10 characters       | HP (Autodetect)         |
| 12 or 14 characters | Microsoft (Autodetect)  |
| 15 characters       | Asus (Autodetect)       |

For a serial of any other length, the hover text reads `We can't determine the manufacturer from your input` and **Get Warranty** stays unavailable.

## Results

The **Results** panel shows the outcome. When the serial is already in the COW warranty database, the result appears straight away under **Device found in warranty database!**:

| Field          | Description                                                                                          |
| -------------- | ---------------------------------------------------------------------------------------------------- |
| Serial Number  | The serial you looked up.                                                                            |
| Manufacturer   | The manufacturer of the device.                                                                      |
| Product Number | The manufacturer's product number for the device.                                                    |
| Status         | The warranty status, shown green for `Active` and red for `Expired`.                                 |
| Warranty Type  | The type of warranty.                                                                                |
| Start Date     | The start date of the warranty.                                                                      |
| Device Age     | The number of days since the warranty start date.                                                    |
| End Date       | The expiry date of the warranty.                                                                     |
| Days Remaining | The days left on the warranty, `Expires today`, or how many days ago it expired.                     |

A field with no value shows `N/A`.

When the manufacturer returns raw warranty data, it appears under **Raw Warranty Data**. This is the data exactly as the manufacturer sent it, so its layout varies by manufacturer and device. Click the copy icon beside the heading to copy it to your clipboard.

## Serials not yet in COW

A serial COW has not seen before is queued for lookup. The button changes to **Processing...** and the panel shows that the device has been queued for warranty processing.

A queue tracker icon appears beside the **Warranty Lookup** heading. Hover over it to see the progress of the lookup, or click it to open the **Queue Status** panel, which shows the progress, the task counts (**Total Tasks**, **Completed**, **Running**, and **Failed**), and the status of the lookup.

When the lookup finishes, the result appears in the **Results** panel. If the manufacturer returned no warranty data for the serial, the panel says so instead. Check the serial and the queue tracker, then try again.
