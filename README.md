# Fujifilm X-H2 — Full Firmware Reverse Engineering & Decompilation

Reverse engineering, unpacking, and **Ghidra 12.2 C decompilation (2 functions)** for the **Fujifilm X-H2** (Unknown, Type 6) — powered by **[open-camera-firmware](https://github.com/iampaulc/open-camera-firmware)** (`open-camera-firmware.mjs`).

> **No proprietary firmware binaries are hosted in this repository.** Bring your own official `.DAT` update file.

## Highlights

- **Support Status**: **READ-ONLY (XP5 Signed Setup Envelope)**
- **Firmware Tested**: `FWUP0028.DAT` (v5.51, 110.30 MB)
- **SHA-256**: `6f9d3d86e5a93ffc3666712e31c9bb83cb798bfaec581fa27fc5a21882546d58`
- **Ghidra 12.2 Decompilation**: **2 functions** exported across 2 executable code stream(s).

---

## Repository Structure

| Path | Description |
| :--- | :--- |
| `decompiled/` | Ghidra 12.2 C decompilation (2 compressed `.c.gz` stream(s)) |
| `README.md` | Firmware summary, stream map, and quick usage |

## Executable Code Streams

| Stream | DAT Offset | Arch | Base Address | Entry Point | Functions | Decompiled C |
| :--- | :---: | :---: | :---: | :---: | :---: | :--- |
| `stream_00_0x300274.bin` | `0x300274` | 64-bit | `0x1101000` | `0x14d8c7c` | 1 | `decompiled/stream_00_0x300274.c.gz` |
| `stream_01_0x840274.bin` | `0x840274` | 64-bit | `0x29aa000` | `0x29eefa4` | 1 | `decompiled/stream_01_0x840274.c.gz` |
---

## Quick Usage

```bash
node open-camera-firmware.mjs info FWUP0028.DAT
node open-camera-firmware.mjs unpack FWUP0028.DAT unpacked/
```
