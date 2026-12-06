# Hardware Validation

> Update 2026-12-06: native Linux SDMMC operation was validated on hardware.
> See the main README for the boot log and read/write integrity results.

## ESP-IDF SDMMC Test

Before implementing the Linux host driver, the ESP32-S3 SDMMC peripheral
was tested using Espressif's ESP-IDF.

The ESP-IDF environment used was:

`ESP-IDF v5.4.4`

The ESP-IDF SD card example was configured for 1-bit SDMMC operation.

## Successful validation

The integrated SD interface on an ESP32-S3-CAM successfully initialized an
SD card.

The card was detected as:

`SDHC`

A file was successfully accessed through the ESP-IDF SDMMC stack.

This established that native ESP32-S3 SDMMC functionality exists and is
usable through Espressif's software stack.

## External SD module

A separate external SD module was tested for the Linux experiment.

That hardware path did not successfully initialize through the ESP-IDF
test. Observed symptoms included SD initialization failure and no useful
MISO activity.

Therefore the external SD hardware path was never conclusively validated.

## Important conclusion

The later Linux failure cannot be attributed exclusively to the Linux
driver because two variables remained unresolved:

1. correctness of the experimental Linux host driver
2. correctness of the external SD module/wiring/power path

This distinction is retained deliberately in the final project record.
