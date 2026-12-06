# Installing the firmware

> **Make a full backup first.** It contains the original bootloader and
> firmware and is the only way back. Keep a copy on a second drive.

| Path | State | Needs |
|---|---|---|
| [Via the WiFi module](#via-the-wifi-module) | **used on the author's device**, recommended | the [WiFi module](WiFi-Module) |
| [ST-Link (SWD)](#st-link-swd) | tools with mandatory backup | ST-Link V2, OpenOCD |
| [USB stick with `update.GZH`](#usb-stick-not-yet-confirmed) | prepared, **not yet confirmed on a device** | USB stick |
| [Own bootloader with `E1_FW.BIN`](#own-bootloader-optional) | implemented, **not yet tested on a device** | one of the above first |

Which file: with the WiFi module always the **full** variant
`firmware/build/arm-voll/e1_firmware.bin`. The compact variant needs its
language pack installed over the same serial port the module uses, so
the module cannot install it. See [Building from source](Building-from-Source)
for how to get the files.

The firmware starts at `0x08008000`. The original Chitu bootloader in the
first 32 KiB stays untouched on every path except a full restore.

## Via the WiFi module

The module puts the STM32 into its built-in **ROM bootloader** (`BOOT0`
high, reset) and talks to it over the serial line (ST AN3155). The ROM
bootloader is part of the chip and cannot be overwritten, so this path works
whatever is in the flash, even after a failed install.

In the web interface, Settings → **Firmware**:

![Firmware page](images/web-firmware.png)

1. **Backup** → *Read backup from dryer*. Takes about 1–1.5 minutes; the
   dryer restarts afterwards.
2. *Download backup* and keep `e1_backup.bin` (512 KiB) safe.
3. **Dryer firmware** → choose `e1_firmware.bin` → *Upload*. The module
   checks the vector table and the size (at most 480 KiB).
4. *Install*. Stop running drying jobs first. The module erases and writes
   only the application sectors from `0x08008000`, verifies the image,
   restarts the dryer and reads the version. Takes about 20 seconds; if
   the fast pass fails, it falls back to 115200 baud with a full read-back
   (about 90 s).
5. The page reports *Done* with the new version, and the header shows
   *Dryer connected*.

If an install fails: just run it again. The ROM bootloader is always
reachable.

### Back to the original firmware

![Backup section](images/web-backup.png)

*Upload backup* (your `e1_backup.bin`, or a `flash.bin` from the ST-Link
tools), then *Restore complete backup*. This writes all 512 KiB including
the original bootloader and takes about 2–3 minutes.

Option bytes and read/write protection are never touched.

## ST-Link (SWD)

Needs an ST-Link V2 (clones work), OpenOCD and 4–5 female–female Dupont
wires. Do it **without mains**: the ST-Link powers the STM32 with 3.3 V.

![Debug header with ST-Link](images/st-link_anschluss.png)

| ST-Link | Header pin |
|---|---|
| SWCLK | 6 `TCK` |
| SWDIO | 8 `DIO` |
| GND | 2 or 7 |
| 3.3V | 9 `3V3` (only without 12 V/mains!) |
| RST | 1 `RST` (many clones do not drive it; then hold the `RST1` button instead) |

1. **Backup** (read-only, writes nothing):
   ```sh
   sh hardware/backup_tools/check_setup.sh   # tools, USB, permissions
   sh hardware/backup_tools/identify.sh      # chip and read protection
   sh hardware/backup_tools/dump_flash.sh    # only if it reports "RDP Level 0"
   ```
   The backup lands in `hardware/backup/<date-time>/`.
2. **Install**: the firmware reads the box switches on the SWD pins
   (PA13/PA14) right after start, so SWD is locked while it runs. Use the
   **BOOT0 jumper**: a wire from header pin 5 `BOOT0` to pin 9 `3V3`, then
   power up. The chip starts in the ROM bootloader and SWD is free.
   ```sh
   E1_RESET_MANUELL=1 sh firmware/werkzeuge/flashen.sh firmware-voll   # full variant
   E1_RESET_MANUELL=1 sh firmware/werkzeuge/flashen.sh firmware        # compact variant
   ```
   `flashen.sh` refuses to run without a verified backup. Remove the jumper
   afterwards.
3. **Restore the original**: `E1_RESET_MANUELL=1 sh firmware/werkzeuge/wiederherstellen.sh`.

If the WiFi module is connected: **unplug its BOOT0 wire** before using the
jumper, otherwise the jumper shorts the ESP's output to 3.3 V.

The compact variant then needs its language pack (9 more languages) over a
USB-UART adapter on the header (`TX`/`RX`, 3.3 V, 115200 baud):

```sh
python3 -I firmware/ressourcen/installiere_sprachen.py /dev/ttyUSB0 firmware/build/sprachpaket.bin
```

## USB stick (not yet confirmed)

`firmware/build/arm-boot/update.GZH` is the compact variant packed in
the original update format. The original bootloader looks for `update.GZH`
on a USB stick for about 1.2 s at every start. Copy the file to the
stick, plug it in, restart the dryer (in this firmware: System → *Firmware
update*). Back to the original works the same way with an original
`update.GZH`.

The format is verified against three original updates, but this path has
**not yet been confirmed on a device**.

## Own bootloader (optional)

`firmware/boot/` contains a replacement for the Chitu bootloader that
updates from `E1_FW.BIN` on a USB stick and can take the full variant. It is
implemented and tested in emulation, **not on a device**. Install it only if
you have a working recovery path (WiFi module or ST-Link). Details are in
`firmware/boot/README.md` (German).

## After installing

- The first start without a touch calibration shows the calibration
  screen: tap the three crosses.
  ![Calibration](images/display-calibration.png)
- Check that both boxes show plausible temperatures and humidity.
- Run a first heat-up **under supervision**, with empty boxes.
