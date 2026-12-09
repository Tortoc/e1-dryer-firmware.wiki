# Home Assistant and API

## MQTT and Home Assistant

Enter your broker in the web interface under Settings → **Home Assistant**,
for example `mqtt://192.168.1.10`, plus user and password if your broker
needs them. The module restarts and announces itself through
**Home Assistant MQTT discovery**. The dryer appears as the device
**E1 Trockner**.

Entities per box (names are German):

| Entity | Type | Content |
|---|---|---|
| Box *n* Temperatur | sensor | chamber temperature (°C) |
| Box *n* Feuchte | sensor | relative humidity (%) |
| Box *n* Zustand | sensor | `bereit`, `trocknen`, `pause`, `fertig`, `fehler` |
| Box *n* Restzeit | sensor | remaining time (min) |
| Box *n* Heizleistung | sensor | heater power (%) |
| Box *n* eingesetzt | binary sensor | box detected |
| Box *n* Solltemperatur | number | target for the next start (35–80 °C) |
| Box *n* Dauer | number | duration for the next start (1–5999 min) |
| Box *n* Start, Pause, Weiter, Stopp, Fehler quittieren | buttons | start, pause, resume, stop, acknowledge error |
| Box *n* Ereignis | event | `start`, `fertig` (done), `fehler` (error), `box` (run ended because the box was removed) |

The **event** entity is the easiest way to get a notification when drying is
done:

```yaml
automation:
  - alias: "Filament dryer done"
    triggers:
      - trigger: state
        entity_id: event.e1_trockner_box_1_ereignis
    conditions:
      - condition: template
        value_template: "{{ trigger.to_state.attributes.event_type == 'fertig' }}"
    actions:
      - action: notify.notify
        data:
          message: "Box 1 is done."
```

Check the entity ID in your Home Assistant; it depends on the names.

### Topics

`<id>` is the last three bytes of the module's MAC address, e.g. `e1/a1b2c3`.

| Topic | Direction | Payload |
|---|---|---|
| `e1/<id>/status` | module → broker | the same JSON as `GET /api/status` |
| `e1/<id>/verfuegbar` | module → broker | `online` / `offline` (last will) |
| `e1/<id>/box<k>/ereignis` | module → broker | `{"event_type":"fertig"}`, for errors also `"fehler":<code>`; not retained |
| `e1/<id>/box<k>/soll`, `…/dauer` | module → broker | current target (°C) and duration (min) for the next start |
| `e1/<id>/box<k>/soll/setzen`, `…/dauer/setzen` | broker → module | new value |
| `e1/<id>/box<k>/befehl` | broker → module | `start`, `pause`, `weiter`, `stopp`, `quittieren` |

`start` uses the target and duration from `soll`/`dauer`. **Retained
commands are ignored**, so a command that was accidentally retained does not
start the dryer after every restart.

## HTTP API

All endpoints are on the module, without authentication. Responses are
JSON unless noted. Errors come back as `{"ok":false,"fehler":"<reason>"}`.

### Status and control

| Method and path | Body | Purpose |
|---|---|---|
| `GET /api/status` | | full status, see below |
| `POST /api/befehl` | `{"befehl":"start","box":1,"temp":60,"min":240}` | `start` (needs `temp` and `min`; `"einheit":"f"` for `temp` in °F), `pause`, `weiter`, `stopp`, `quittieren` |
| `GET /api/sprachen` | | available display languages, e.g. `{"sprachen":["de","en",…]}` |
| `POST /api/sprache` | `{"sprache":"en"}` | set the display language |
| `POST /api/einstellung` | `{"name":"einheit","wert":"f"}` | `silent` 0/1, `box` 0/1, `display` 0/1/5/10/30, `einheit` c/f, `tempschritt` 1/5, `zeitschritt` 10/30 |

Example:

```sh
curl -s http://<module>/api/status
curl -s -X POST -d '{"befehl":"start","box":1,"temp":50,"min":360}' http://<module>/api/befehl
```

`GET /api/status` (shortened):

```json
{
  "verbunden": true,
  "boxen": [
    {"zustand": "trocknen", "fehler": 0, "soll": 60, "ist": 59.8, "rf": 9.5,
     "rest_min": 200, "rest_s": 11975, "leistung": 31, "luefter": 100, "box": true},
    {"zustand": "bereit", "fehler": 0, "soll": 0, "ist": 22.1, "rf": 47.0,
     "rest_min": 0, "rest_s": 0, "leistung": 0, "luefter": 0, "box": true}
  ],
  "kuehler": true,
  "wlan": {"verbunden": true, "ssid": "HomeNetwork", "ip": "192.168.1.50", "hotspot": false},
  "e1_update": {"aktiv": false, "aktion": "installieren", "schritt": "Fertig", "prozent": 100,
                "fehler": false, "e1_version": "0.21.0"},
  "mqtt": true,
  "version": "0.21.0",
  "sprache": "en",
  "geraet": {"silent": false, "box_erkennung": true, "display_aus": 5, "fahrenheit": false,
             "temp_schritt": 5, "zeit_schritt": 30,
             "vorgabe": [{"soll": 60, "dauer": 240}, {"soll": 50, "dauer": 360}]}
}
```

| Field | Meaning |
|---|---|
| `verbunden` | the dryer answers on the serial console |
| `zustand` | `bereit` ready, `trocknen` drying, `pause`, `fertig` done, `fehler` error |
| `fehler` | 0 none, 1 sensor, 2 over-temperature, 3 heater ineffective |
| `ist`, `rf` | temperature (°C) and humidity (%); `null` without a valid reading |
| `leistung`, `luefter` | heater power and chamber fan (%) |
| `box` | box detected |
| `kuehler` | heatsink fan on |
| `geraet` | dryer settings; `null` with dryer firmware older than 0.20.0; `temp_schritt` (1/5) and `zeit_schritt` (10/30 min) from 0.21.0 |

### Module and firmware

| Method and path | Purpose |
|---|---|
| `POST /api/wlan` | connect to a network |
| `GET /api/wlan/scan` | scan for networks |
| `POST /api/wlan/hotspot` | open the setup hotspot |
| `GET`/`POST /api/einstellungen` | WiFi and MQTT settings |
| `POST /api/ota` | body = `e1_wlan.bin`, update the module |
| `POST /api/e1/firmware` | body = `e1_firmware.bin`, upload dryer firmware |
| `POST /api/e1/installieren` | install the uploaded dryer firmware |
| `POST /api/e1/backup_lesen` | read the dryer's complete flash into the module |
| `GET /api/e1/backup` | download that backup (`e1_backup.bin`, 512 KiB) |
| `POST /api/e1/backup` | upload a backup |
| `POST /api/e1/wiederherstellen` | write the uploaded backup back (complete flash) |
| `POST /api/e1/bootloader`, `/api/e1/bootloader_installieren` | own bootloader (optional) |
| `GET /api/e1/konsole` | last ~1.5 KB of the serial line as text, for [debugging](Debugging-and-Troubleshooting#the-serial-line-seen-by-the-module) |

Progress of firmware, backup and restore jobs is in `e1_update` of the
status.
