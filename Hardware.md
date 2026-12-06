# Hardware

Supported: Chitu E1 with main board **`PJ0001_DYBOX V1.2.0`** and an
**STM32F401xE** (512 KiB flash, 96 KiB RAM, 84 MHz). Other board
revisions are untested. The diagnostics page and `diag` show the chip ID
and flash size, so you can check yours before installing.

> **Mains voltage.** The lower part of the main board carries 230 V AC
> (optotriacs, triacs, mains terminals). Unplug the dryer and wait a few
> minutes before touching anything.

![Main board, front](images/board-front.png)

## What the firmware uses

| Function | Part / pins |
|---|---|
| MCU | STM32F401xE, 25 MHz crystal → 84 MHz |
| Display | 480×320, 16-bit 8080 parallel bus (`PC0`–`PC15`), ILI9488 (ST7796/ILI9486 detected, untested) |
| Touch | XPT2046, resistive |
| Sensors | one HDC1080-compatible temperature/humidity sensor per box, software I²C: box 1 `PA5`/`PA15`, box 2 `PA7`/`PA8` (SCL/SDA) |
| Box switches | `PA14` (box 1), `PA13` (box 2); these are also the SWD pins |
| Heaters | `PB8` (box 1), `PB9` (box 2) → MOC3063 optotriac → triac; level 0 = off |
| Fans | `PB12`, `PB14` chamber fans, `PB13` heatsink fan, `PB10` not populated |
| SPI flash | W25Q32-type on SPI3 (`PB3`–`PB6`); settings at `0x3FE000`–`0x3FFFFF` |
| Console | USART1 `PA9`/`PA10` on the debug header |
| USB-C | USB OTG FS host (USB stick for the bootloader update) |

## Debug header

Nine pins on the front, below the MCU heatsink. Pin 1 is on the side of the
display ribbon connector, pin 9 on the side of the green 12 V terminal.

![Debug header](images/st-link_anschluss.png)

| Pin | Signal | Used by |
|---|---|---|
| 1 | `RST` | WiFi module (GP7) or ST-Link RST |
| 2 | `GND` | WiFi module, ST-Link, USB-UART adapter |
| 3 | `TX` (PA9) | WiFi module (GP5) or USB-UART RX |
| 4 | `RX` (PA10) | WiFi module (GP4) or USB-UART TX |
| 5 | `BOOT0` | WiFi module (GP6); jumper to pin 9 for the ROM bootloader |
| 6 | `TCK` (SWCLK, PA14) | ST-Link |
| 7 | `GND` | ST-Link |
| 8 | `DIO` (SWDIO, PA13) | ST-Link |
| 9 | `3V3` | ST-Link 3.3 V supply, only without 12 V/mains |

The pinout was derived from the silkscreen on the back and confirmed by
the backup, the ST-Link and the WiFi module working through it.

## Flash layout (STM32)

| Range | Content |
|---|---|
| `0x08000000`–`0x08007FFF` | bootloader (Chitu original, or the project's own) |
| `0x08008000`–`0x0807FFFF` | application (this firmware, at most 480 KiB) |

The repository's `hardware/` folder has more photos, the full pin
assignment with evidence and the backup tools (German).
