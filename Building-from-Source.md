# Building from source

```sh
git clone --recurse-submodules https://github.com/Tortoc/e1-dryer-firmware.git
cd e1-dryer-firmware
sh firmware/test.sh   # host tests (ASan/UBSan) + all device builds
sh esp32/test.sh      # protocol and web tests + ESP-IDF build (if installed)
```

Forgot `--recurse-submodules`? Run `git submodule update --init`.

## Requirements

| Tool | For |
|---|---|
| CMake ≥ 3.20, GCC, Python 3 | host tests, tools |
| `arm-none-eabi-gcc` with newlib-nano | dryer firmware |
| SDL2 (optional) | PC simulator |
| `qemu-system-arm` (optional) | start-up probe in emulation |
| ESP-IDF 5.5 in `~/esp/esp-idf` or `$IDF_PATH` (optional) | WiFi module |
| Pillow (optional) | regenerating fonts, logo and pictures |

Missing optional tools are skipped with a note.

## Outputs

| File | Use |
|---|---|
| `firmware/build/arm-voll/e1_firmware.bin` | **full** variant, all 14 languages. Use this with the WiFi module or ST-Link. |
| `firmware/build/arm-boot/e1_firmware.bin` | compact variant |
| `firmware/build/arm-boot/update.GZH` | compact variant for the original bootloader's USB-stick update |
| `firmware/build/sprachpaket.bin` | language pack for the compact variant |
| `firmware/build/arm-boot/e1_bootloader.bin` | own bootloader (optional) |
| `esp32/build/esp/e1_wlan.bin` | WiFi module firmware (OTA file) |

The version is set in one place: `project(e1_firmware VERSION …)` in
`firmware/CMakeLists.txt`.

## What the tests cover

`firmware/test.sh` builds the core for the PC with AddressSanitizer and
UndefinedBehaviorSanitizer and runs:

- the chamber logic against a simulated thermal chamber (heat-up, ramp,
  overshoot, pause, box removal, fan run-on),
- the protection checks (sensor failure, stuck sensor, over-temperature,
  heater ineffective),
- the UI flows against the real core, the serial console, settings storage
  with power-cut cases, the language pack,
- the bootloader and installer in emulation, a start-up probe in QEMU,
- a publication check (license headers, no original vendor files).

`esp32/test.sh` tests the console protocol, the ROM-bootloader protocol
against a simulated bootloader, and the web page (all texts in all 14
languages, placeholders, presets match the firmware), then builds the ESP
firmware.

## PC simulator

The complete display UI with two simulated chambers:

```sh
./firmware/build/host/e1_simulator              # window, mouse = touch
./firmware/build/host/e1_simulator --zoom 1     # 480×320 pixels 1:1
./firmware/build/host/e1_bildschirmfotos OUT    # screenshots without a window
./firmware/build/host/e1_bildschirmfotos OUT en # the same in English
python3 -I firmware/sim/ppm_zu_png.py OUT/*.ppm
```

Keys in the simulator: `1`/`2` lift or put back box 1/2, `Q`/`W` break a
sensor, `H`/`J` make a heater ineffective, `T` short a triac, `+`/`-` speed
×1/×10/×60/×600. The serial console commands work in the terminal.

![Splash screen](images/display-splash.png)

## Code layout

| Path | Content |
|---|---|
| `firmware/core/` | hardware-independent core in C11: sensor conversion, PI controller, protection, chamber state machine, burst-fire control, settings, storage |
| `firmware/app/` | application: 100 ms control cycle, outputs, watchdog, serial console |
| `firmware/ui/` | LVGL 9 user interface, texts in 14 languages, fonts, logo |
| `firmware/platform/stm32f401/` | device HAL: display (8080 bus), touch (XPT2046), sensors (software I²C), timers, SPI flash, watchdog |
| `firmware/boot/` | own bootloader |
| `firmware/sim/` | PC HAL, simulator, screenshots |
| `firmware/tests/` | host tests |
| `firmware/werkzeuge/` | flashing, restore, packing, checks |
| `esp32/main/` | WiFi module: serial link, protocol, web server and page, MQTT, ROM-bootloader client, WiFi setup |
| `hardware/` | photos, pinout, backup tools, wiring diagrams |

The core uses integers only (1/100 °C, ms, per mille) and no dynamic
allocation. Comments and identifiers are in German.
