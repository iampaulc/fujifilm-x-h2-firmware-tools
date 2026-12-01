# fujifilm-x-h2-firmware-tools

Reverse-engineering & Ghidra 12.2 decompilation artifacts for **Fujifilm X-H2** (`FWUP0028.DAT`, v5.51).

> Part of the **[open-camera-firmware](https://github.com/iampaulc/open-camera-firmware)** project.
> **No proprietary firmware binaries are hosted in this repository.**

## Firmware Summary

| Field | Value |
| :--- | :--- |
| **Camera Model** | Fujifilm **X-H2** |
| **Processor** | Unknown |
| **Firmware File** | `FWUP0028.DAT` (v5.51, 110.30 MB) |
| **Container Type** | Type 6 |
| **Support Status** | **READ-ONLY (XP5 Signed Setup Envelope)** |
| **SHA-256** | `6f9d3d86e5a93ffc3666712e31c9bb83cb798bfaec581fa27fc5a21882546d58` |
| **Decompiled Functions** | **2** (Ghidra 12.2 Headless) |

## Executable Code Streams

| Stream | DAT Offset | Arch | Base Address | Entry Point | Functions | Decompiled C |
| :--- | :---: | :---: | :---: | :---: | :---: | :--- |
| `stream_00_0x300274.bin` | `0x300274` | 64-bit | `0x1101000` | `0x14d8c7c` | 1 | `decompiled/stream_00_0x300274.c.gz` |
| `stream_01_0x840274.bin` | `0x840274` | 64-bit | `0x29aa000` | `0x29eefa4` | 1 | `decompiled/stream_01_0x840274.c.gz` |

## Usage

Inspect or unpack your own official `FWUP0028.DAT` with [open-camera-firmware](https://github.com/iampaulc/open-camera-firmware):

```bash
node open-camera-firmware.mjs info FWUP0028.DAT
node open-camera-firmware.mjs unpack FWUP0028.DAT unpacked/
```
