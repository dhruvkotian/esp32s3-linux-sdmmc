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

### Stage 1 — Hardware validation

ESP-IDF was used to verify native SDMMC operation independently of Linux.

The integrated ESP32-S3-CAM SD interface successfully detected an SDHC card.

### Stage 2 — Linux investigation

The Linux MMC subsystem and existing SPI-MMC implementation were studied.

### Stage 3 — Kernel integration

An ESP32-S3-specific host driver was implemented with corresponding
Device Tree and Kconfig changes.

### Stage 4 — Buildroot integration

The kernel changes were packaged as a Buildroot patch and compiled into the
Linux image.

### Stage 5 — Closure

Reliable end-to-end SD-card operation under Linux was not demonstrated.

The investigation was intentionally stopped rather than expanded into a
larger low-level controller-porting project.

## Status

**ARCHIVED — EXPERIMENTAL / INCOMPLETE**

This repository documents what was attempted, what was successfully
integrated, what was not proven, and the lessons learned.
