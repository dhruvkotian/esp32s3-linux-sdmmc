# Project Overview

## ESP32-S3 Native Linux SDMMC

This project records an attempt to add native SDMMC storage support to
Linux running directly on an ESP32-S3.

The work began from a functioning Linux-on-ESP32-S3 environment and moved
down into the Linux MMC subsystem and ESP32-S3 hardware interface.

## Why native SDMMC?

The initial Linux environment included SPI-based MMC support.

The goal was to use the ESP32-S3's native SDMMC peripheral instead:

    SD card
       |
    SDMMC
       |
    ESP32-S3
       |
    Linux MMC
       |
    /dev/mmcblk*

## Experimental stages

### Stage 1: Hardware validation

ESP-IDF was used to verify native SDMMC operation independently of Linux.

The integrated ESP32-S3-CAM SD interface successfully detected an SDHC card.

### Stage 2: Linux investigation

The Linux MMC subsystem and existing SPI-MMC implementation were studied.

### Stage 3: Kernel integration

An ESP32-S3-specific host driver was implemented with corresponding
Device Tree and Kconfig changes.

### Stage 4: Buildroot integration

The kernel changes were packaged as a Buildroot patch and compiled into the
Linux image.

### Stage 5: Completion

The remaining controller, MMC and block-layer defects were identified and
fixed on 2026-12-06. The native SDHOST controller now enumerates a 32 GB
SDHC card, exposes `/dev/mmcblk0`, mounts a FAT32 filesystem read/write,
and passes a write/read-back checksum test on real hardware.

## Status

**ACTIVE, HARDWARE VALIDATED (2026-12-06)**

This repository documents the defects that were found, the fixes, the
hardware validation, and the lessons learned.
