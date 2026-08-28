# Original Manual SDMMC Bring-Up

This directory records the original manual investigation into native
ESP32-S3 SDMMC support under Linux.

The work was performed in:

`/home/dhruvk/esp/esp32s3-linux-sdmmc/Linux-on-esp32-S3`

Git branch:

`sdmmc-linux`

The work was performed as an experimental kernel bring-up.

## Main work

The investigation covered:

- Linux MMC subsystem configuration
- `CONFIG_MMC_BLOCK`
- ESP32-S3-specific MMC host support
- Device Tree integration
- GPIO matrix and IO MUX configuration
- SDHOST register access
- polling/PIO data transfers
- Buildroot kernel patch integration

The resulting kernel patch is preserved in:

`../../patches/04-kernel-esp32s3-sdmmc.patch`

## Final result

The custom driver successfully reached kernel build integration.

The Buildroot output showed:

`CONFIG_MMC_ESP32S3_SDMMC=y`

and the resulting kernel contained:

`drivers/mmc/host/esp32s3_sdmmc.o`

However, reliable end-to-end Linux SD-card enumeration and block-device operation were not demonstrated.

This experiment is archived and is not being continued.
