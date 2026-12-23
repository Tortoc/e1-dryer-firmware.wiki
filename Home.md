# e1-dryer-firmware wiki

Open-source replacement firmware for the **Chitu E1** two-chamber filament
dryer, plus an optional **ESP32-S3 WiFi module** that you build into the
dryer yourself. The module adds a web interface, MQTT/Home Assistant
integration and lets you install dryer firmware without a debugger.

![Display: both boxes ready](images/display-home-ready.png)
![Web interface](images/web-start.png)

> **Safety.** The E1 switches its heaters directly from **mains voltage
> (230 V AC)**. Unplug the dryer before you open it. Never leave a dryer
> running test firmware unattended. No warranty (GPL-3.0, sections 15–16).

> **Disclaimer.** Any modification of your dryer is done entirely **at your
> own risk and responsibility**. The authors and contributors accept **no
> liability** for damage to the device, other property, injury, fire or data
> loss, or for any lost warranty.

This project is not affiliated with Chitu Systems. The original firmware is
not included.

## Where to start

| I want to … | Read |
|---|---|
| understand what the firmware does | [Software overview](Software-Overview) |
| add WiFi to my dryer (the ESP32 mod) | [WiFi module](WiFi-Module) |
| use the web interface | [Web interface](Web-Interface) |
| connect Home Assistant or script the dryer | [Home Assistant and API](Home-Assistant-and-API) |
| put the firmware on my dryer, or go back to the original | [Installing the firmware](Installing-the-Firmware) |
| build it myself | [Building from source](Building-from-Source) |
| find out why something does not work | [Debugging and troubleshooting](Debugging-and-Troubleshooting) |
| know where things are on the board | [Hardware](Hardware) |

## The short version

1. **Back up the original firmware first.** It is the only way back.
   The WiFi module can do this for you.
2. Build and install the [WiFi module](WiFi-Module): an ESP32-S3-Zero,
   a 12 V → 5 V step-down converter and 7 wires.
3. Open the web interface, read the backup, then upload and install
   `e1_firmware.bin`.

The detailed developer documentation in the repository is in German. This
wiki is the English guide for users.
