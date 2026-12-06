# Lessons Learned

> Update 2026-12-06: the project was completed after the lessons below were
> recorded. See the main README for the fixes and hardware validation.

## 1. Validate from the bottom upward

For low-level hardware work, the preferred progression is:

    physical hardware
        ->
    known-good vendor software
        ->
    register-level understanding
        ->
    Linux hardware description
        ->
    Linux driver
        ->
    subsystem enumeration
        ->
    block layer
        ->
    filesystem

The SDMMC investigation reached the Linux driver stage while the external
hardware path was still not conclusively validated.

## 2. Compilation is not functionality

A driver compiling successfully proves that the source integrates with the
kernel build.

It does not prove:

- correct register semantics
- correct GPIO routing
- correct clock operation
- correct card initialization
- correct data transfers
- filesystem functionality

## 3. Separate hardware and software failures

The external SD module was not independently demonstrated to work through
ESP-IDF.

This means that the Linux failure could not be cleanly assigned to the
kernel driver.

## 4. Experimental drivers need explicit scope

The first implementation was intentionally small and polling-based.

It supported only a single 512-byte block per transfer.

Such an implementation is appropriate as a bring-up experiment, but should
not be described as a complete Linux storage driver.

## 5. Finishing is part of engineering

The project was stopped deliberately once the learning objective had been
met.

Instead of continuing indefinitely into increasingly low-level debugging,
the implementation and failure modes were documented and preserved.

## Final lesson

The valuable outcome of this project is not a claim of a finished SDMMC
driver.

It is the experience of tracing a hardware peripheral through:

    ESP32-S3 hardware
        ->
    ESP-IDF
        ->
    Linux Device Tree
        ->
    Linux Kconfig
        ->
    Linux MMC subsystem
        ->
    custom host driver
        ->
    Buildroot

and learning where the implementation stopped being sufficiently verified.
