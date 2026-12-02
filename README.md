# Nikon D5200 — Full Firmware Reverse Engineering, Decompilation & Modding Toolkit

Complete reverse engineering, 3-table XOR decryption, CRC-16 (`0x1021`) re-signing, and **Ghidra 12.2 C decompilation (24777 functions)** for the **Nikon D5200** (`D5200_0103.bin`) — powered by **[open-camera-firmware](https://github.com/iampaulc/open-camera-firmware)** (`open-camera-firmware.mjs`).

## Highlights

- **Support Status**: **CFW-FULL (100% Bit-for-Bit Roundtrip Verified)**
- **Firmware Tested**: `D5200_0103.bin` (22.63 MB)
- **SHA-256**: `b9db6ceb47dd0b1c2f5812eb2409db915a1a634c49a353fa0d4b9a400c9d1f6c`
- **Modules**: `a970m010300.bin`, `b970103a.bin`
- **Ghidra 12.2 Decompilation**: **24777 functions** exported.

---

## Repository Structure

| Path | Description |
| :--- | :--- |
| `decompiled/` | Ghidra 12.2 C decompilation (2 `.c.gz` file(s)) |
| `README.md` | Firmware summary, module map, and quick usage |

---

## Quick Usage

```bash
node open-camera-firmware.mjs info D5200_0103.bin
node open-camera-firmware.mjs unpack D5200_0103.bin unpacked/
node open-camera-firmware.mjs repack unpacked/ D5200_0103_mod.bin --brand nikon
```
