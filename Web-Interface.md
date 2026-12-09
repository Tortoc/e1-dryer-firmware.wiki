# Web interface

Served by the [WiFi module](WiFi-Module) at its address in your network
(or <http://192.168.4.1> in hotspot mode). It works offline: everything,
including the font, comes from the module's flash. The page refreshes the
status every 0.5 s.

![Home page](images/web-start.png)

## Home page

One card per box, like the display:

- state, temperature, humidity, target and remaining time,
- heater power and fan speed while a box is running,
- for an idle box: **preset**, target temperature and duration, then
  *Start*, *Pause* and *Stop*.

The preset list matches the display; changed values show *Custom*. Click a
value to type it in, like the keypad on the display: the old value is
selected and replaced, a value out of range turns red and is not taken
(temperature 35–80 °C or 95–176 °F, duration as h:mm or whole hours up to
99:59). Enter or clicking elsewhere applies it, Esc discards it. The values
start with the dryer's own setting for that box and follow it when you
change it on the display.
Temperatures use the dryer's unit (°C or °F).

Top right: dryer connection, WiFi state and IP address, and the gear for
the settings.

| | |
|---|---|
| ![Phone layout](images/web-start-mobile.png) | On narrow screens the boxes stack and the settings menu shows icons only. |

![Box done](images/web-done.png)

## Settings

The gear opens the settings over the home page. Each page has its own
address (`#einstellungen/wlan`, `…/mqtt`, `…/sprache`, `…/system`,
`…/firmware`), so you can bookmark one. Esc, × or a click outside closes it.

### Wi-Fi

Scan for networks, connect to another network. See
[WiFi module → connect it to your WiFi](WiFi-Module#2-connect-it-to-your-wifi).

![Wi-Fi page](images/web-wifi.png)

### Home Assistant

MQTT broker address (empty = MQTT off), user and password. Saving restarts
the module. See [Home Assistant and API](Home-Assistant-and-API).

![MQTT page](images/web-mqtt.png)

### Language

Switches the language of the display **and** the web page. Without a
connected dryer it changes only the page (remembered in the browser).
Error reasons reported by the module or dryer stay in German.

![Language page](images/web-language.png)

### System

The same settings as on the display's System page, in the same order:
temperature unit, temperature step (5 or 1 °C, in Fahrenheit 10 or 5 °F)
and time step (30 or 10 min) for the −/+ buttons on the display and in the
web interface, then screen timeout, silent mode and box detection. They are stored on the dryer.

![System page](images/web-system.png)

### Firmware

| Section | What it does |
|---|---|
| Wi-Fi module firmware | OTA update of the module (`e1_wlan.bin`) |
| Dryer firmware | upload and install `e1_firmware.bin` |
| Backup | read the dryer's complete flash, download it, upload a backup, restore it |
| Bootloader | install the project's own bootloader (optional, untested on hardware) |

Each section shows a progress bar: while uploading the browser's transfer,
then the module's progress, then the result or the error.

![Firmware page during an install](images/web-firmware.png)

![Backup section](images/web-backup.png)

Step by step: [Installing the firmware](Installing-the-Firmware#via-the-wifi-module).
