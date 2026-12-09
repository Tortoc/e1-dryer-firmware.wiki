# Debugging and troubleshooting

## Ways to look inside

| Tool | Needs | Shows |
|---|---|---|
| [Diagnostics page](#diagnostics-page) | nothing | chip, display, flash, sensors, touch, switch outputs by hand |
| [Serial console](#serial-console) | USB-UART adapter (3.3 V) **or** the WiFi module | status, commands, diagnostics, receive errors |
| [Serial line seen by the module](#the-serial-line-seen-by-the-module) | WiFi module | the last ~1.5 KB exchanged with the dryer |
| [ESP log](#esp-log) | USB-C on the bench | module start, WiFi, MQTT, firmware jobs |
| [RAM log via ST-Link](#ram-log-via-st-link) | ST-Link, special build | early start-up messages |

## Diagnostics page

On the display: System → page 3 → **long press** on the firmware line
(only when no box is drying).

![Diagnostics](images/display-diagnostics.png)

It shows the clock source, chip ID, flash size, display controller ID,
SPI flash ID, touch state, both sensors with raw bytes, temperature,
humidity and box switch, and the state, heater and fan of each box.
The buttons switch `PB10`, `PB12`, `PB13` and `PB14` one at a time (fans,
LED, extension output); the heaters stay locked. A fan that a chamber needs
(warm, run-on, error) cannot be switched off here.

The text on this page is German, on purpose: it is meant for bug reports.

## Serial console

The dryer's console runs on the debug header, USART1 at **115200 8N1**:
header pin 3 `TX`, pin 4 `RX`, pin 2 `GND`. Use a **3.3 V** USB-UART
adapter (TX ↔ RX crossed):

```sh
picocom -b 115200 /dev/ttyUSB0
```

The WiFi module uses the same port: disconnect it (or its TX/RX wires)
while an adapter is connected.

| Command | Purpose |
|---|---|
| `status` (also `M105`) | readings and state of both boxes |
| `diag` | hardware and sensor diagnostics (same as the page) |
| `touch` | raw touch values |
| `start 1\|2 <°C> <min>` | start a box, with the same checks as the display; Fahrenheit with `f`, e.g. `start 1 110f 240` |
| `pause 1\|2`, `weiter 1\|2`, `stopp 1\|2`, `quittieren 1\|2` | pause, resume, stop, acknowledge an error |
| `st` | machine-readable status (`@G` and `@S` lines) |
| `test an\|aus` | test mode: heaters locked |
| `ausgang PB10\|PB12\|PB13\|PB14 an\|aus` | switch an output (test mode only) |
| `sprache [<code>]`, `sprachen` | show or set the display language |
| `einstellung [<name> <value>]` | `silent 0\|1`, `box 0\|1`, `display 0\|1\|5\|10\|30`, `einheit c\|f`, `tempschritt 1\|5`, `zeitschritt 10\|30` |
| `wlan [hotspot] <IP>\|-` | address of the Wi-Fi module for the System page (sent by the module every 10 s; `wlan` alone shows it) |
| `bild` | check the firmware image in flash (length, CRC) |
| `neustart` | restart |
| `version`, `hilfe` | version, help |

Answers are `ok` or `Fehler: <reason>`. Test mode only works without a
running job; it ends when a job starts or after 5 minutes without a test
command.

### Machine-readable status

```
@G sp=en si=0 be=1 da=5 fa=0 ts=5 zs=30 v1=6000,240 v2=5000,360
@S1 z=trocknen f=0 soll=6000 ist=5980 rf=950 rest=12000 p=310 l=100 box=1 kl=1
```

| Field | Meaning |
|---|---|
| `sp si be da fa ts zs` | language, silent, box detection, screen off (min), Fahrenheit, temperature step (1 = fine, 5 = coarse), time step (min) |
| `v1`, `v2` | stored target (1/100 °C) and duration (min) per box |
| `z` | state: `bereit`, `trocknen`, `pause`, `fertig`, `fehler` |
| `f` | error code, see below |
| `soll`, `ist`, `rf` | target, temperature, humidity in 1/100; `-` without a reading |
| `rest` | remaining time in s |
| `p` | heater power in per mille |
| `l`, `kl` | chamber fan (%), heatsink fan on |

The dryer also sends event lines by itself: `@E1 start`, `@E1 fertig`,
`@E1 fehler f=<code>`, `@E1 box` (`@E2 …` for box 2).

### Receive errors

If characters are lost on the way in, the line is discarded with
`Fehler: Empfangsfehler` and a line `# RX ORE=… FE=… NE=… voll=…` counts
the error types. With the WiFi module the noise flag `NE` is set on many
characters; that alone loses nothing and is harmless.

## The serial line seen by the module

```sh
curl http://<module>/api/e1/konsole
```

Returns the last ~1.5 KB of the serial line as text: lines the module sent
start with `>> `, control characters appear as `\xNN`. Useful when the web
interface says *not connected* or a command fails.

## ESP log

Only on the bench with USB-C (never while the ESP is powered from the
step-down):

```sh
. ~/esp/esp-idf/export.sh && cd esp32 && idf.py -B build/esp -p /dev/ttyACM0 monitor
```

## RAM log via ST-Link

The firmware writes start-up messages into a RAM buffer.
`firmware/werkzeuge/lies_log.sh <elf>` reads it with an ST-Link without
resetting the chip. Because the firmware takes over the SWD pins for the box
switches right after start, build with `-DE1_SWD_FENSTER_MS=30000` to keep
SWD free for 30 s after power-up. Manual OpenOCD sessions in this project use
telnet port 4142 and GDB port 4143.

## Error codes

| Code | Display | Typical causes |
|---|---|---|
| 1 | Sensor error | sensor cable loose or broken; sensor reads `ff ff ff ff`/`00 00 00 00`; no answer for 5 s; identical raw values for 2 min while heating |
| 2 | Over-temperature | chamber far above the target, or above the absolute limit (also when idle: possibly a shorted triac → unplug!) |
| 3 | Heater ineffective | sensor not in the chamber, lid open, heater or triac faulty, thermal fuse blown |

Errors latch. Fix the cause, then acknowledge (display, web, MQTT or
`quittieren <box>`).

## Troubleshooting

| Symptom | Check |
|---|---|
| *No answer from the ROM bootloader* | TX/RX swapped? `BOOT0` or `RST` wire loose? Nothing on the dryer was changed; fix the wiring and retry. |
| Install or restore failed half-way | Run it again. The ROM bootloader is always reachable. |
| Web interface: dryer *not connected* | Original firmware still installed? Look at `/api/e1/konsole`: no traffic → TX/RX wiring; garbage → baud rate or ground. |
| Start refused | The reason is shown: `keine Box` (no box), `Sensor` (no valid reading), `Parameter` (out of range), `Zustand` (wrong state), `Diagnose-Seite offen` (diagnostics page open). |
| Setup hotspot appears again | The saved WiFi was not reachable within 30 s after start. Reconnect via the hotspot. |
| Module went back to the old version after OTA | The new version did not reach WiFi or the hotspot within 2 minutes, or crashed. Check with the ESP log on the bench. |
| Touch is offset | System → *Calibrate touch*. |
| `flashen.sh` reports *SWD locked* | Use the BOOT0 jumper ([ST-Link](Installing-the-Firmware#st-link-swd)). |
| ESP cannot reach the STM32 at all | Recovery with ST-Link and BOOT0 jumper: first unplug the ESP's BOOT0 wire. Then `wiederherstellen.sh` or `flashen.sh firmware-voll`. |
| Display stays dark or has wrong colours | The firmware detects ILI9488, ST7796 and ILI9486; only the ILI9488 is verified. Please report the display ID from `diag`. |

## Reporting a problem

Please include: firmware version (System page or `version`), the output of
`status` and `diag`, `/api/e1/konsole` if you use the module, and what you
did. Remove your WiFi name and IP address from `/api/status` before
posting it.
