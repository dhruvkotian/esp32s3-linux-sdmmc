# Linux Kernel Bring-Up

> Update 2026-12-06: the defects described below were fixed and the driver
> was validated on hardware. See the main README for the current status.

## Objective

Add native ESP32-S3 SDMMC support to Linux and expose the SD card through
the normal Linux MMC block layer.

Intended architecture:

    ESP32-S3 SDMMC peripheral
            |
            v
    ESP32-S3 Linux host driver
            |
            v
       Linux MMC core
            |
            v
       MMC block layer
            |
            v
         mmcblk0

## Device Tree

A new SDMMC node was added to the ESP32-S3 device tree at:

    0x60028000

The DevKit-C configuration used:

    GPIO39 = CLK
    GPIO38 = CMD
    GPIO40 = D0

The bus width was configured as:

    bus-width = <1>

The previous SPI-MMC device was removed from the intended SD storage path.

## Kernel configuration

The relevant configuration was:

    CONFIG_MMC=y
    CONFIG_MMC_BLOCK=y
    CONFIG_MMC_SPI=y
    CONFIG_MMC_ESP32S3_SDMMC=y

## Driver

The experimental driver consisted of:

    drivers/mmc/host/esp32s3_sdmmc.c
    drivers/mmc/host/esp32s3_sdmmc.h

It implemented:

- platform driver registration
- MMC host registration
- controller reset
- clock configuration
- command submission
- response handling
- polling
- PIO FIFO transfers
- GPIO matrix configuration
- IO MUX configuration

The transfer path was deliberately limited to one 512-byte block per
request.

## Buildroot integration

The kernel modification was packaged as:

    patches/04-kernel-esp32s3-sdmmc.patch

The generated Buildroot kernel demonstrated that the driver was included
in the build.

Evidence included:

    CONFIG_MMC_ESP32S3_SDMMC=y

and:

    drivers/mmc/host/esp32s3_sdmmc.o

## Result

The driver successfully reached compilation and kernel integration.

However, reliable Linux SD-card enumeration and block-device operation were
not demonstrated.

The driver should therefore be considered an experimental bring-up
implementation rather than a completed Linux SDMMC driver.
