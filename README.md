# ESP32-S3 Native Linux SDMMC

Experimental investigation into adding native SDMMC support to Linux
running on the ESP32-S3.

> **Status: ARCHIVED — EXPERIMENTAL / INCOMPLETE**

A native ESP32-S3 SDMMC host driver was implemented, integrated into the
Linux/Buildroot build, and successfully compiled into the kernel.

However, reliable end-to-end SD-card enumeration and block-device operation
were not demonstrated.

This repository therefore documents a **kernel bring-up experiment**, not a
finished SDMMC driver.

## Architecture

    ESP32-S3 SDMMC peripheral
             |
             v
    experimental Linux host driver
             |
             v
        Linux MMC core
             |
             v
        MMC block layer
             |
             v
          SD card

## Hardware

The intended DevKit-C 1-bit configuration was:

    GPIO39 -> CLK
    GPIO38 -> CMD
    GPIO40 -> D0

The SD interface uses 3.3 V signalling.

## What was implemented

- Linux MMC subsystem configuration
- MMC block layer
- ESP32-S3-specific Kconfig entry
- Device Tree SDMMC node
- GPIO matrix / IO MUX handling
- SDHOST register access
- polling/PIO command and data handling
- Buildroot kernel patch integration

## Build evidence

The generated kernel successfully contained:

    CONFIG_MMC_ESP32S3_SDMMC=y

and:

    drivers/mmc/host/esp32s3_sdmmc.o

## Hardware validation

ESP-IDF v5.4.4 successfully accessed an SDHC card through the integrated
SD interface of an ESP32-S3-CAM.

The external SD module used for the Linux experiment did not successfully
initialize through the ESP-IDF test, so the external hardware path was not
conclusively validated.

## What was not proven

This project did not establish reliable:

- Linux SD-card enumeration
- `/dev/mmcblk0`
- block reads
- block writes
- filesystem mounting

## Repository contents

    docs/
        project.md
        kernel-bringup.md
        hardware-validation.md
        lessons-learned.md

    patches/
        04-kernel-esp32s3-sdmmc.patch

    tests/
        esp-idf-sdmmc/

    experiments/
        manual/
        codex/

## Why the project stopped

Further progress would require additional low-level investigation into the
ESP32-S3 SDHOST peripheral, GPIO routing, clocking, hardware configuration,
and Linux MMC behaviour.

The work was intentionally stopped at the experimental bring-up stage and
preserved as a technical record.

## Final status

**Native Linux SDMMC driver: experimental / incomplete**

**Kernel integration: successful**

**End-to-end SD-card operation: not demonstrated**
