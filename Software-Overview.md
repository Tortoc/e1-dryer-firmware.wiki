# Software overview

The project has two firmwares:

| Part | Runs on | Source | Job |
|---|---|---|---|
| Dryer firmware | STM32F401 on the E1 main board | `firmware/` | Display, touch, sensors, heating, fans, **all safety logic** |
| WiFi module firmware | ESP32-S3 (optional) | `esp32/` | Web interface, MQTT, installing dryer firmware, backups |

The WiFi module only sends commands that are also possible on the display.
Every safety check stays on the STM32, so the dryer is just as safe with or
without the module.

## Dryer firmware

### Each chamber

Both boxes are controlled independently. A box is in one of these states:

| State | Meaning |
|---|---|
| Ready | idle, a run can start |
| Drying | heating to the target temperature until the time runs out |
| Paused | heater off, timer stopped; resumes with a gentle ramp |
| Done | time elapsed, heater off, fans run on |
| Error | latched; heater off until you acknowledge it |

- **PI controller** with anti-windup, one per chamber.
- **Setpoint ramp:** the effective target rises by at most 5 °C per minute
  from the current chamber temperature, which protects the filament.
- **Burst-fire triac control** (whole mains cycles, sigma-delta).
- Target 35–80 °C in 1 °C steps, duration up to 99 h 59 min.
- **Changing a running run:** tap the pencil on the box (or hold the box)
  and press *Apply*. Target and
  time take effect at once (also while paused); the time becomes the new
  remaining time. After a run has finished, *Apply* sets the box back to
  Ready with the new values.

### Protection

These checks run every 100 ms, independent of the display:

| Check | Reaction |
|---|---|
| Sensor missing, implausible or not answering for 5 s | error *Sensor*, heater off |
| Sensor stuck (identical raw values for 2 min while heating) | error *Sensor* |
| Over-temperature (absolute limit, or too far above the target) | error *Over-temperature*, also when idle (e.g. a shorted triac) |
| Heater has no effect (energy delivered without +1 °C) | error *Heater ineffective* |
| Box removed during a run | run ends, heater off, message on the display |
| Main loop hangs | independent watchdog resets the chip (about 2 s) |
| Heater value not refreshed for 1 s | the interrupt switches the heater off by itself |

Errors latch: the heater stays off until you acknowledge the error on the
display, in the web interface or via MQTT.

### Fans

- Chamber fan: 100 % while drying and on error (70 % in silent mode).
  After a run it keeps running at 50 % for at least 1 minute and until the
  chamber is at or below 40 °C. It starts again above 42 °C.
- Heatsink fan: runs for 5 minutes after a run, and as long as a chamber
  is above 40 °C or in error.

### Display

Touch interface in 14 languages: German, English, French, Spanish, Italian,
Portuguese, Turkish, Czech, Polish, Ukrainian, Greek, and in the *full*
build also Simplified Chinese, Japanese and Korean. The CJK translations are
machine-made; corrections by native speakers are welcome.

| | |
|---|---|
| ![Home, drying](images/display-home-drying.png) Home: both boxes across the full width, the pencil button (or holding a box) changes its settings; below start, pause, stop and the System page. | ![Adjust](images/display-adjust.png) Preset with ‹ › (shows “Custom” once the values differ), large −/+ buttons (the resistive touch handles swipes poorly). |
| ![Keypad](images/display-keypad.png) Tap a value to type it in; the old value is highlighted and replaced by the first digit; a value out of range turns red. | ![Stop dialog](images/display-stop-dialog.png) Tap a box to select it (blue frame): start, pause and stop then act on it directly. Without a selection, or when held, they ask which box. |
| ![System 1](images/display-system-1.png) *Temperature & time* with *Box 1*/*Box 2* opens the settings of that box; °C/°F, temperature step 5 or 1 °C (10 or 5 °F), time step 30 or 10 min. | ![System 2](images/display-system-2.png) Language, screen timeout, silent mode, box detection. |
| ![System 3](images/display-system-3.png) Firmware update, touch calibration, address of the Wi-Fi module, version. The house button returns to the home screen. | |
| ![Sensor error](images/display-error-sensor.png) Errors must be acknowledged. | ![Box removed](images/display-box-removed.png) Removing a box ends its run. |

Presets: PLA/PVA 50 °C · 6 h, PETG/TPU 60 °C · 6 h, ABS/ASA 80 °C · 4 h,
PA (Nylon)/PC 80 °C · 12 h. These are guide values from manufacturer data;
check your filament's datasheet.

**Box detection** can be switched off (System page). Then a run does not end
when you lift the box. If the sensor sits in the box, the sensor timeout
still switches the heater off after 5 s.

### Settings storage

Settings and touch calibration are kept in the board's SPI flash, in two
copies with a CRC. A power cut while saving never loses both copies. The
original firmware's data in the same chip is not touched.

### Build variants

| Variant | Languages | Size | Use |
|---|---|---|---|
| **full** (`build/arm-voll/`) | all 14, built in | ≈ 281 KB | **recommended**, required with the WiFi module |
| compact (`build/arm-boot/`) | DE/EN built in, 9 more from a language pack in the SPI flash, no CJK | ≈ 204 KB | fits the original bootloader's USB-stick update |

Both variants start at `0x08008000`, behind the original Chitu bootloader,
which stays on the chip.

## WiFi module firmware

- Web interface in the style of the display, 14 languages, follows the
  display language and temperature unit.
- MQTT with Home Assistant discovery.
- Installs dryer firmware through the STM32's built-in ROM bootloader over
  the serial line. This works whatever is in the STM32 flash, so it doubles
  as a recovery path.
- Reads and restores a complete 512 KiB backup of the STM32 flash.
- Updates itself over WiFi (OTA). If a new version does not come back
  online within 2 minutes, it rolls back to the previous one.

Details: [WiFi module](WiFi-Module), [Web interface](Web-Interface).
