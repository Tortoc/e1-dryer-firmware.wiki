# WiFi module (ESP32 mod)

An ESP32-S3-Zero inside the dryer, wired to the main board's debug header
and powered from the dryer's own 12 V supply. With it you can:

- control and monitor both boxes in the browser ([Web interface](Web-Interface)),
- connect Home Assistant via MQTT ([Home Assistant and API](Home-Assistant-and-API)),
- back up, install and restore the dryer firmware without a debugger,
- update the module itself over WiFi.

The module talks to the dryer over its serial console (USART1, 115200 baud)
and can put the STM32 into its built-in ROM bootloader through the `BOOT0`
and `RST` lines. All safety logic stays on the STM32.

![Wiring overview](images/esp32_anschluss_teil_b.png)

> **Mains voltage.** Do all wiring with the mains plug pulled. Keep the
> module and its wires away from the lower part of the main board (triacs,
> mains terminals) and fix them so nothing can move into it.

## Parts

| Part | Notes |
|---|---|
| Waveshare **ESP32-S3-Zero** | ESP32-S3FH4R2, 4 MB flash, 2 MB PSRAM. Other ESP32-S3 boards work if you adapt the GPIOs, but the pictures here show the Zero. A user reports that a Seeed Studio **XIAO ESP32S3** works without firmware changes: wire it to the same GPIO numbers (GPIO4 = D3, GPIO5 = D4, GPIO6 = D5, GPIO7 = D8). |
| **Fixed 5 V** step-down converter, 12 V → 5 V, ≥ 1 A | e.g. Mini560 (5 V version). Adjustable ones (Mini-360) only if you set and **measure** 5 V first. Mini560 boards look the same in 3.3/5/9/12 V: measure before you install. |
| 7 wires | 5 for the header (Dupont female for the header pins), 2 for power. Ferrules for the screw terminal. |
| USB-C cable and a PC | for the first flash of the ESP |
| optional: ST-Link V2 | recovery path and bench test, see [Installing the firmware](Installing-the-Firmware#st-link-swd) |

Do **not** power the ESP from the main board's 3.3 V regulator: the ESP
draws peaks above 300 mA.

## 1. Flash the ESP (on the desk)

The first flash must go over USB-C, because it also writes the ESP
bootloader with the rollback feature. Later updates go over WiFi.

Install [ESP-IDF 5.5](https://docs.espressif.com/projects/esp-idf/en/v5.5/esp32s3/get-started/),
then:

```sh
. ~/esp/esp-idf/export.sh
cd esp32
idf.py -B build/esp -p /dev/ttyACM0 flash monitor
```

Use the port of your ESP (on Linux `/dev/serial/by-id/usb-Espressif_*` is
stable). The log should start without errors.

Optional, before flashing: `idf.py -B build/esp menuconfig` →
**E1-WLAN-Modul** sets the GPIOs, the setup hotspot name and its password.

## 2. Connect it to your WiFi

On first start the module opens the hotspot **E1-Trockner** with password
**`e1-einrichten`**.

1. Connect a phone or PC to it. The page opens as a captive portal;
   otherwise go to <http://192.168.4.1>.
2. Settings (gear) → **Wi-Fi** → *Scan networks*, pick your network, enter
   the password, *Connect*.
3. The module saves the network only after a successful connection and
   shows its new address. The hotspot switches off 2 minutes later.

![Setup in hotspot mode](images/web-hotspot.png)

If the saved network cannot be reached for 30 s **at start-up**, the
hotspot opens again. If the connection drops later, the module just keeps
retrying.

At this point the page shows the dryer as *not connected*. That is expected.

## 3. Wire it (mains unplugged)

The 9-pin debug header sits on the front of the main board, below the MCU
heatsink. Pin 1 is on the side of the display ribbon connector.

| Header pin | Signal | ESP32-S3-Zero | Direction |
|---|---|---|---|
| 1 | `RST` (NRST) | GP7 | ESP → STM32, open-drain (only pulls to GND) |
| 2 | `GND` | GND | common ground |
| 3 | `TX` (PA9) | GP5 (RX) | STM32 → ESP |
| 4 | `RX` (PA10) | GP4 (TX) | ESP → STM32 |
| 5 | `BOOT0` | GP6 | ESP → STM32, idle low |
| 6–9 | `TCK`, `GND`, `DIO`, `3V3` | — | leave free (ST-Link only) |

Power: step-down `IN+`/`IN−` into the green 12 V screw terminal next to the
existing wires (`IN+` where the red wire is, `IN−` where the black one is);
`OUT+` to the ESP's **5V** pin, `OUT−` to the ESP's GND together with
header pin 2.

![ESP32-S3-Zero pads](images/esp32_modul_markiert.png)

![Step-down pads](images/step_down_markiert.png)

Rules:

- **Check the polarity** at the terminal before you connect. Reversed
  polarity destroys the step-down; the wrong orientation of the step-down
  puts 12 V on the ESP.
- **Never** connect USB-C to the ESP while it is powered from the step-down:
  the 5V pin is tied to USB VBUS without a diode.
- Do not use the pins labelled `TX`/`RX` on the ESP. The UART runs on
  GP4/GP5.
- Both sides use 3.3 V logic; no level shifters.
- Only one device can use the dryer's serial port: unplug a USB-UART
  adapter while the module is connected.

### Optional: bench test first (part A)

If you have an ST-Link, you can test everything without mains: the ST-Link
powers the STM32 with 3.3 V, the ESP runs from USB-C. Connect the ST-Link
to pins 6–9 as for the backup, but **without** its RST wire (pin 1 belongs
to the ESP). Plug in the ST-Link first, then the ESP.

![Bench test wiring](images/esp32_anschluss_teil_a.png)

## 4. First start

1. Close the dryer, plug in mains. The dryer starts as usual (original
   firmware). This also confirms that `BOOT0` idles low.
2. Open the web interface at the module's address. With the original
   firmware it shows the dryer as *not connected*: the original has no
   console the module understands. That is expected.
3. **Check once that the heaters stay off in the ROM bootloader.** With
   both boxes empty and cool, note the temperatures, then run *Read backup
   from dryer* (about 1–1.5 minutes in the ROM bootloader). Afterwards the
   temperatures must not have risen. More than about 1 °C → pull the plug
   and do not continue.

## 5. Back up and install

Follow [Installing the firmware → via the WiFi module](Installing-the-Firmware#via-the-wifi-module).
In short: *Read backup from dryer* → *Download backup* (keep it safe) →
upload `e1_firmware.bin` (full variant) → *Install*.

After the install the header shows *Dryer connected* and both boxes with
live values.

## Updating the module

Settings → **Firmware** → *Wi-Fi module firmware*: choose
`esp32/build/esp/e1_wlan.bin`, *Upload and restart*. The dryer keeps
running undisturbed. If the new version is not reachable again within
2 minutes (WiFi or hotspot), or crashes, the module starts the previous
version again.

From the command line:

```sh
curl --data-binary @esp32/build/esp/e1_wlan.bin http://<module-address>/api/ota
```

## Security

The module is meant for a **trusted home network**:

- no login on the web interface,
- no CSRF protection: a web page open in a browser in the same network
  could send commands or firmware uploads,
- the setup hotspot password is fixed in the source (change it in
  `menuconfig` if that matters to you).

Starting a run over WiFi is always allowed. The STM32's limits (ramp,
over-temperature, sensor timeout, box detection, maximum time) still apply.
