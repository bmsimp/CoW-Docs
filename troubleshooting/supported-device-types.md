# Supported Device Types

COW looks up warranties on a best effort basis for the device manufacturers below. The manufacturer comes from your integration or CSV file, and COW recognises the common ways each one is written.

| Manufacturer | Also recognised as                                     |
| ------------ | ------------------------------------------------------ |
| ASUS         | ASUSTeK                                                |
| Carbon       | Carbon Systems                                         |
| Dell         | Dell Inc., Dell Computer Corporation                   |
| Gigabyte     | AORUS                                                  |
| HP           | HP Inc., Hewlett-Packard                               |
| Lenovo       | IBM, LENOVO Group Limited                              |
| Microsoft    | Microsoft Corporation                                  |
| Toshiba      | dynabook, Toshiba Client Solutions                     |
| Wortmann     | TERRA                                                  |

Hewlett Packard Enterprise (HPE) is not the same manufacturer as HP, and its devices are not looked up.

ASUS, Carbon, and Gigabyte warranties are looked up gradually in the background, a few devices at a time, so on a large sync they can take longer to appear than the others.

## Apple devices

COW recognises Apple devices but does not yet return their warranty dates. After a lookup, an Apple device shows the status `Placeholder` and no start or end date.

## Other manufacturers

A device from any other manufacturer, such as Acer or Samsung, is still listed on the [Devices](../using-cow/navigation/devices/ "mention") page with its manufacturer, but COW does not look up its warranty. It keeps the status `No lookup performed`.

## Detecting the manufacturer from a serial number

When a device has no manufacturer, or its manufacturer is `Unknown`, COW works it out from the serial number and marks the result with `(Autodetect)`, for example `Dell (Autodetect)`. Spaces at either end of the serial are ignored.

| Serial number                                                  | Detected manufacturer |
| -------------------------------------------------------------- | --------------------- |
| `R` followed by seven digits                                   | Wortmann              |
| 12 characters in the Carbon format                             | Carbon                |
| 12 digits, or 14 letters and digits                            | Microsoft             |
| 7 characters                                                   | Dell                  |
| Any other 8 characters                                         | Lenovo                |
| 9 characters                                                   | Toshiba               |
| 10 characters                                                  | HP                    |
| 15 characters                                                  | ASUS                  |

A serial that matches none of these is left as `Unknown`, and so are virtual machine serials and MAC addresses reported in place of a serial. Apple, Gigabyte, and Hewlett Packard Enterprise serials are not detected this way.

During a sync from an integration, a device whose manufacturer is missing and cannot be detected from its serial is not brought into COW. Devices added through [csv-import.md](../using-cow/navigation/devices/csv-import.md "mention") are kept even with no manufacturer.

## Serials COW ignores

A device is not brought into COW, either from an integration or from a CSV file, when its serial is:

* blank
* a placeholder such as `To Be Filled By O.E.M.`, `System Serial Number`, `Default string`, `N/A`, or `Unknown`
* one character repeated, such as `0000000` or `XXXXXXXX`
* a duplicate of a serial already in the same sync or file
