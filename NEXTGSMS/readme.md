# NEXTGSMS for ZX Spectrum Next KS1 15Khz CRT & HDMI

NEXTGSMS is a Sega Master System FPGA core for the ZX Spectrum Next KS1. It
boots into a FAT32 SD card browser for `.sms` cartridges and supports PAL and
NTSC timing over RGB SCART. NTSC is the power-on default.

## Set up the SD card

1. Install the NEXTGSMS core in a KS1 core slot using the Next's core installer.
2. Copy your `.sms` files to a FAT32 SD card. Games can live in subfolders.
3. To save a start folder or screen settings, copy the bundled
   `SD-CARD/SMSSTART.CFG` to the root of the SD card. Keep an existing copy
   to retain your settings.

`CHECK.SMS` is optional. Launch it to verify cartridge loading. It displays
a green screen.

## Browser and gameplay

| Control | Action |
| --- | --- |
| **Up / Down** | Move the highlight |
| **True Video / Inv Video** | Previous / next page |
| **Enter** or controller **Button 1** | Open a folder or launch a game |
| **Break** or controller **Button 2** | Go back within the browser |
| **O** | Open Options |
| **H** | Open the saved start folder |
| **Graph+0** | Switch PAL/NTSC in the browser or in a game |
| Case **NMI** button | Return from a game to the browser |

Open the folder you want to start in, then press **O**, **F**. Wait for
**START FOLDER SAVED**. **O**, **R** opens the physical SD root.

Pages update the file rows in place. The list shows up to 28 filename
characters at once, and longer names scroll when highlighted.

During a game, the membrane **arrows** act as the D-pad, **Z** is Button 1,
**X** is Button 2, and **Enter** is Pause. The physical controller also works
for Player 1.

## Screen setup

Press **O**, then **V** in the browser. PAL and NTSC start at native game
size unless there is a saved profile for the selected mode.

Boots natively into HDMI mode, press **D** to change to CRT, you will see the
difference and it will automatically save.

| Control | Action |
| --- | --- |
| **Left / Right** | Resize width and height together within their limits |
| **Up / Down** | Fine-tune height in eight-scanline steps |
| **A / D** | Move the picture left / right |
| **J / K** | Move the picture up / down |
| **Graph+0** | Switch profiles between PAL and NTSC |
| **R** | Restore native size and centred placement for the current profile |
| **S** | Save both profiles to `SMSSTART.CFG` |
| **Break** | Return to Options |

Height adjustment applies to standard 192-line games. Games using 224 or
240 lines keep their native height.

## FM Sound & Mouse Gun

FM Sound is working, in options press M to enable
Mouse Gun is kinda working....

## Cartridge compatibility

The loader supports 8 KiB mirrored ROMs, 48 KiB ROMs, and power-of-two ROMs
from 16 KiB to 1 MiB with standard Sega banking. It also accepts an optional
512-byte copier header.

## Source and licenses

The upstream source and license notices are in `upstream/` in the archive,
including the GPLv3 text in `upstream/COPYING`. Upstream components include
the T80 Z80 core and Jose Tejada Gomez's JT89 sound core. See the source
headers for copyright and licensing details.
