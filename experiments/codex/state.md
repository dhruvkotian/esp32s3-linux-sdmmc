# Codex Working Tree State

Repository:
/home/dhruvk/esp/Linux-on-esp32-S3

## Git status

 M README.md
 M new-files/board/espressif/esp32s3/devkit_c1_16m_linux.config
 M new-files/configs/esp32s3_devkit_c1_16m_defconfig
 M patches/00-esp32-linux-build.patch
?? build-output/
?? buildroot-build.sh
?? buildroot-output/
?? buildroot/
?? flash-buildroot.sh
?? new-files/board/espressif/esp32s3/patches/linux/04-kernel-esp32s3-sdmmc.patch

## Recent commits

912634f (HEAD -> main, tag: 0.6, origin/main, origin/HEAD) CHANGELOG: give 0.6 the entry it earned
41bfe08 Merge 0.6: the clock sets itself over NTP, and the web page stays on
02e05e7 (origin/clock-ntp-and-web-server) Release 0.6
4808071 CI: check the build against the images in the repository, not just that it builds
62d8727 docs: record the bare-board verification, and the jffs2 CRC message
6ea072f images: rebuild with the NTP clock and the web-server helper
fc891b1 docs: the clock, the web-server helper, and one shell oddity
ff45f98 flash.sh: read the partition offsets from the table, not from memory
6f3a1ef Add web-server on|off|status so the status page survives a reboot
c1fc247 Set the clock over NTP as soon as the board joins a network
