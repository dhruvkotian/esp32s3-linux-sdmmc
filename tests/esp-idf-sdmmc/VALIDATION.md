# ESP-IDF SDMMC Validation

## Purpose

This test was used to validate the ESP32-S3 native SDMMC peripheral
independently of the Linux kernel work.

## Environment

- ESP32-S3
- ESP-IDF v5.4.4
- 1-bit SDMMC configuration

## Result

The integrated SD interface on the ESP32-S3-CAM successfully detected an
SDHC card and accessed a file.

The external SD module used for the Linux experiment did not successfully
initialize.

This test therefore validates the native SDMMC peripheral path on the
known-working integrated hardware, but does not validate the external
breakout used for the Linux experiment.
