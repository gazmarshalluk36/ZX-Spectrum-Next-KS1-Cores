# ZX Spectrum Next KS1 Cores

A collection of alternative FPGA cores built and ported for the **ZX Spectrum Next KS1 (Issue 2 / Spartan-6)** hardware.

## Included Cores

| Folder | System | Notes / Required Files |
| :--- | :--- | :--- |
| **`NES`** | Nintendo Entertainment System | Copy folder to `c:/machines/NES/` |
| **`NEXTG130XE`** | Atari 130XE (8-bit) | Copy folder to `c:/machines/NEXTG130XE/` |
| **`NEXTG64`** | Commodore 64 | Copy folder to `c:/machines/NEXTG64/` |
| **`NEXTGBOY`** | Nintendo Game Boy | Copy folder to `c:/machines/NEXTGBOY/` |
| **`NEXTGSMS`** | Sega Master System | Copy folder to `c:/machines/NEXTGSMS/` |
| **`[OTHER_FOLDER]`** | [System Name] | [Add any extra cores from your repo here] |

## Hardware Compatibility

* **Supported:** ZX Spectrum Next Kickstarter 1 (KS1 / Issue 2 board with Xilinx Spartan-6 FPGA).
* **Not Supported:** KS2 or KS3 boards (Artix-7 FPGA)—these require cores compiled specifically for Issue 4/5 hardware.

## Installation & Flashing Instructions

1. **Copy Core Files:** Copy the desired core folder (containing `core.bit` and `core.cfg`) into the `c:/machines/` directory on your ZX Spectrum Next SD card (for example: `c:/machines/NEXTGBOY/core.bit`).
2. **Add ROMs / BIOS:** Place any required system ROMs, BIOS files, or game images into the paths expected by that core (check individual subfolders for specific details).
3. **Open the Core Menu:** Power on or hard-reset your Next while holding down the **`C`** key (or press **`C`** at the boot menu) to open the Flash/Core configuration screen.
4. **Flash to an Extra Slot:** Select an available user slot (**Slots 8–31**—do not overwrite Slots 0–7), point it to your `core.bit` file, and confirm flashing.
5. **Launch the Core:** Reboot and select the core from the boot menu (`Space` during boot) or switch to it from NextBASIC using the `.CORE` dot command.

## Credits & Acknowledgments

* Based on open-source FPGA core implementations by their respective original authors and the ZX Spectrum Next community.
