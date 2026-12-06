# ESP32-S3 Native Linux SDMMC

A native SDMMC host driver for the ESP32-S3 SDHOST controller on Linux,
including the kernel-side MMC/block integration needed to expose the card as
`/dev/mmcblk0`.

> **Status: ACTIVE, hardware validated on 2026-12-06 and submitted upstream**
>
> The driver now enumerates a 32 GB SDHC card, exposes `/dev/mmcblk0` and
> `/dev/mmcblk0p1`, mounts a FAT32 filesystem read/write, and passes a
> write/read-back checksum test on real hardware.

## Architecture

    ESP32-S3 SDMMC peripheral (Synopsys DesignWare MSHC)
             |
             v
    Linux MMC host driver (esp32s3_sdmmc)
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

DevKit-C / ESP32-S3-CAM, 1-bit SD mode, 3.3 V signalling:

    GPIO39 -> CLK
    GPIO38 -> CMD
    GPIO40 -> D0

The ESP32-S3 has no dedicated IOMUX function for the SDMMC pins, so CLK, CMD
and D0 are routed through the GPIO matrix (peripheral signals 172/178/180 for
slot 0) after putting the pads into GPIO function.

## What was implemented

- Linux MMC subsystem and MMC block layer configuration
- ESP32-S3-specific Kconfig entry and Makefile hook
- Device Tree SDMMC node and board pin configuration
- GPIO matrix / IO MUX handling for CLK, CMD and D0
- SDHOST register access and clock/reset control
- Polled/PIO command and single-/multi-block data handling
- Buildroot kernel patch integration

## Root causes fixed

Six distinct defects prevented the original bring-up from working:

1. **SDHOST peripheral clock and reset were never enabled.** The SYSTEM
   `PERIP_CLK_EN1` bit 7 (`sdio_host_clk_en`) is zero at reset, and the module
   reset (`PERIP_RST_EN1` bit 7) was never released.
2. **The SDHOST clock register was programmed incorrectly.** `CLK_SEL` is
   bit 23 (not the mask that was used); the first-stage divider and phases
   were never programmed; and `TMOUT` was never set.
3. **`mmc->ocr_avail` was unset**, so the MMC core could not select a valid
   operating voltage for the card.
4. **A 64-bit division pulled in `__udivdi3`**, which this kernel does not
   provide, breaking the final link.
5. **The block-layer request limits were too small.** With
   `max_req_size = 512` and `max_blk_count = 1`, `max_hw_sectors` was below
   `PAGE_SECTORS`; `blk_mq_alloc_disk()` warned and `mmcblk` probe failed with
   `-EINVAL`.
6. **The data path only accepted 512-byte single-block transfers**, which
   rejected the 8-byte SCR read used during card identification and could not
   service normal multi-block block-layer requests.

## Fixes by layer

### Controller (SDHOST)

- Enable the peripheral clock and release the module reset through the SYSTEM
  registers.
- Reset the controller, FIFO and DMA blocks and poll for completion.
- Program the two-stage clock: 160 MHz first stage divided to 80 MHz, then
  the card divider (`div0`), with `clk_sel` bit 23 set and the required
  phases; program `TMOUT` for data and response timeouts.
- Detect the FIFO depth from `FIFOTH` (512 bytes on this SoC) and set the
  watermarks.
- Configure the pads and GPIO matrix for CLK/CMD/D0, including pull-ups on
  CMD and D0.
- Use 1-bit `CTYPE`, FIFO reset before each transfer, and polled status
  registers (`INTMASK = 0`, `RINTSTS` write-1-to-clear).

### MMC core integration

- Set `ocr_avail` for 3.2–3.4 V.
- Handle short and long responses in the correct register order.
- Set the correct command flags: `STOP` for CMD12/CMD15, `SEND_INIT` for
  CMD0, `PRV_DAT_WAIT` for data commands, and `USE_HOLD_REG`.
- Accept any block size up to 512 bytes so SCR (8 B) and switch (64 B)
  transfers work.
- Implement open-ended multi-block reads/writes followed by an explicit
  CMD12, matching the generic `dw_mmc` flow.

### Block layer

- `max_seg_size = max_req_size = PAGE_SIZE`.
- `max_blk_count = PAGE_SIZE / 512` (8 blocks on this port), which satisfies
  the block layer's `max_hw_sectors >= PAGE_SECTORS` requirement.
- Single scatter-gather segment, with the driver copying through a temporary
  buffer for PIO.

## Hardware validation, 2026-12-06

### Test environment

| Item | Value |
| --- | --- |
| Board | ESP32-S3-CAM / DevKit-C, QFN56 rev v0.2, 16 MB flash, 8 MB octal PSRAM |
| Card | SK32G, 32 GB SDHC, FAT32 (LBA) partition |
| Host connection | USB serial `/dev/ttyACM0` |
| Kernel | Linux 6.11.0, `xtensa-esp32s3-linux-uclibcfdpic-gcc` 14.2.0 |
| Flash tool | esptool 5.7.0, kernel written at `0x140000` |
| Console | 115200 8N1 |

### Boot log and card detection

Verbatim excerpts from the serial console:

    [    3.659748] esp32s3-sdmmc 60028000.sdmmc: ESP32-S3 SDHOST registered (1-bit, polled PIO, FIFO 512 B)
    [    3.752760] mmc0: host does not support reading read-only switch, assuming write-enable
    [    3.767538] mmc0: new SDHC card at address aaaa
    [    3.796466] mmcblk0: mmc0:aaaa SK32G 29.7 GiB
    [    3.856972]  mmcblk0: p1

The kernel reaches the Buildroot login prompt with the card already
enumerated.

### Card and filesystem

`fdisk -l /dev/mmcblk0`:

    Disk /dev/mmcblk0: 30 GB, 31914983424 bytes, 62333952 sectors
    Units: sectors of 1 * 512 = 512 bytes

    Device       Boot StartCHS    EndCHS        StartLBA     EndLBA    Sectors  Size Id Type
    /dev/mmcblk0p1    4,4,1       1023,254,2        2048   62332927   62330880 29.7G  c Win95 FAT32 (LBA)

The partition table was read through normal multi-block block-layer I/O.

### Mount and read/write integrity

Mounted read-only first, then remounted read/write:

    mount -t vfat -o ro /dev/mmcblk0p1 /tmp/sd     # rc=0
    mount -o remount,rw /tmp/sd                     # rc=0
    df -h /tmp/sd
    Filesystem                Size      Used Available Use% Mounted on
    /dev/mmcblk0p1           29.7G     40.2M     29.7G   0% /tmp/sd

Write/read-back test (16 blocks of random data):

    dd if=/dev/urandom of=/tmp/sd/__sdtest.bin bs=512 count=16
    16+0 records in
    16+0 records out
    md5sum /tmp/sd/__sdtest.bin
    ea763f229ec2bcfa8f5cd28905c4c0db  /tmp/sd/__sdtest.bin
    sync

    dd if=/tmp/sd/__sdtest.bin of=/tmp/sdtest.read bs=512 count=16
    16+0 records in
    16+0 records out
    md5sum /tmp/sdtest.read
    ea763f229ec2bcfa8f5cd28905c4c0db  /tmp/sdtest.read
    cmp /tmp/sd/__sdtest.bin /tmp/sdtest.read && echo CMP_OK
    CMP_OK

The test file was removed, the filesystem was unmounted (`umount_rc=0`), and
`dmesg` showed no MMC or block I/O errors.

## Upstream Linux 7.2.4 validation, 2026-12-06

The same driver was built and run against the upstream kernel tree,
Linux 7.2.4 from `paulneja/linux-esp32s3` branch `esp32s3-7.2`.

Environment:

- Board: ESP32-S3-CAM, 16 MB flash, 8 MB octal PSRAM
- Card: 32 GB SDHC (SK32G), FAT32 LBA partition
- Userland: Linux-on-ESP32-S3 0.9.1 release image
- Kernel config: 0.9.1 board config with `CONFIG_BLOCK`, `CONFIG_MMC`,
  `CONFIG_MMC_BLOCK`, `CONFIG_MMC_ESP32S3_SDMMC`, `CONFIG_VFAT_FS` and the
  FAT NLS options enabled
- Toolchain: ESP-IDF GCC 14.2 for Xtensa plus the `esp32s3` dynconfig

The kernel built cleanly, booted to the login prompt, and detected the card:

    [    0.000000] Linux version 7.2.4-forkbank (dhruvk@dhruvkarch) ...
    [    1.011036] esp32s3-sdmmc 60028000.mmc: ESP32-S3 SDHOST registered (1-bit, polled PIO, FIFO 512 B)
    [    1.231474] mmc0: host does not support reading read-only switch, assuming write-enable
    [    1.235466] mmc0: new SDHC card at address aaaa
    [    1.261722] mmcblk0: mmc0:aaaa SK32G 29.7 GiB
    [    1.316082]  mmcblk0: p1

Read-only mount, read/write remount, and capacity:

    /dev/mmcblk0p1 /tmp/sd vfat ro,relatime,...
    Filesystem                Size      Used Available Use% Mounted on
    /dev/mmcblk0p1           29.7G     40.2M     29.7G   0% /tmp/sd

Integrity test with 16 blocks of 512 bytes, written, synced, read back and
compared:

    md5sum /tmp/sd/__sdtest.bin
    bd3a5575f75ae86fd220a6081607a18a  /tmp/sd/__sdtest.bin
    md5sum /tmp/sdtest.read
    bd3a5575f75ae86fd220a6081607a18a  /tmp/sdtest.read
    cmp /tmp/sd/__sdtest.bin /tmp/sdtest.read && echo CMP_OK
    CMP_OK

The test file was removed, the filesystem unmounted cleanly (`NOT_MOUNTED`),
and `dmesg` showed no MMC or block I/O errors. Console, login, networking
and the 0.9.1 userland continued to work.

The in-tree `esp32s3_devkit_c1_defconfig` also builds with the driver
enabled. That configuration sets `CONFIG_KERNEL_LOAD_ADDRESS=0x42120000` and
produces a 4.4 MB image, which does not fit the 4 MB `linux` partition at
`0x140000` used by the 0.9.1 release. It was therefore compile-tested rather
than booted, and the hardware run used the 0.9.1 board config.

## Patch and validation procedure

The driver is contained in:

    patches/04-kernel-esp32s3-sdmmc.patch

Hashes of the validated patch:

    SHA-256  83043fbcc9a2b971b25c545ec3ceb3f91f40b809aa49d7a9506f318ac16234a3
    MD5      185f4fc14d5cef8b7a01bffdbeeae7af

Validation procedure:

1. Reconstruct the pre-patch tree and verify a clean reverse/forward
   round-trip with GNU `patch -R -p1` / `patch -p1`; the forward result must
   reproduce the tested driver byte-for-byte.
2. Build the kernel with the Xtensa ESP-IDF GCC 14.2 toolchain plus the
   `esp32s3` Xtensa dynconfig, producing `arch/xtensa/boot/xipImage`.
3. Flash the kernel at offset `0x140000` with esptool.
4. Capture the serial console at 115200 8N1 and confirm `mmc0` and
   `mmcblk0` enumeration.
5. Read the partition table with `fdisk`, mount the FAT32 partition, then
   mount read/write.
6. Write 16 blocks of random data, `sync`, read the file back, compare MD5
   checksums and run `cmp`.
7. Remove the test file, unmount, and check `dmesg` for MMC/block errors.

## Known limitations

- **1-bit PIO only.** No 4-bit bus, no DMA, no interrupt-driven transfers, no
  tuning or high-speed/UHS modes.
- **One card tested.** Validation used a single 32 GB SDHC card (SK32G) with a
  FAT32 partition; other cards, capacities and filesystems are untested.
- **No performance characterization.** Throughput, latency, CPU utilization
  and behaviour under sustained or concurrent I/O have not been measured.
- Requests are limited to one page and transfers are CPU-polled.
- Card-detect and read-only-switch inputs are not wired; the driver reports a
  card as always present and write-enabled.
- No suspend/resume or runtime power management.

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

## Upstream status

Submitted to [`paulneja/linux-esp32s3`](https://github.com/paulneja/linux-esp32s3)
against branch `esp32s3-7.2` (Linux 7.2.4):

- Kernel pull request: https://github.com/paulneja/linux-esp32s3/pull/1
  (`sdmmc-native` in `dhruvkotian/linux-esp32s3`, commit
  `ab39c21b62890e419dafb3dc48e1a9bf3fdf50ff`)
- Distro pull request: https://github.com/paulneja/Linux-on-ESP32-S3/pull/33
  (`sdmmc-native` in `dhruvkotian/Linux-on-ESP32-S3`, commit
  `76328909963610bd69171e4fbe3df7fb5d2d8a1c`)

The kernel submission uses the registered `esp` device-tree vendor prefix
(`esp,esp32s3-sdmmc`, `esp,gpio-pins`), keeps the existing `mmc_spi@0` node,
and includes a device-tree binding. The distro submission adds the driver as
kernel patch `0063` and enables `CONFIG_BLOCK`, `CONFIG_MMC`,
`CONFIG_MMC_BLOCK`, `CONFIG_MMC_ESP32S3_SDMMC`, `CONFIG_VFAT_FS` and the FAT
NLS options in the board kernel config, so release images can ship with SD
storage enabled.

That distro path was validated end to end. The 62 board patches plus `0063`,
followed by `experiments/mmu-poc/fork/kernel.patch` with
`CONFIG_XTENSA_NOMMU_FORK=y` and `LOCALVERSION=-forkbank`, produced a
2,680,992-byte `xipImage` (SHA-256
`bff750a19110496f708d2920f9079d39e4248634e9b0d874907520c158b1c2cd`). It booted
`Linux 7.2.4-forkbank`, exposed `mmcblk0` and `mmcblk0p1`, mounted the FAT32
partition read/write, passed a 16-block write and read-back MD5 comparison,
and unmounted cleanly with no I/O errors in `dmesg`. The 6.11 Buildroot patch in this repository keeps the
earlier `espressif` strings and remains the hardware-validated 6.11 artifact.

## Final status

**Native Linux SDMMC driver: working on tested hardware**

**Kernel integration: complete for Linux 6.11, submitted for Linux 7.2.4**

**End-to-end SD-card operation: demonstrated on Linux 6.11 and 7.2.4**
