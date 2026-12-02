# Architecture and code structure

## Data flow

    Sensors (soil, light, temperature, humidity)
      -> plantpulse/acquisition.py    every 5 min: CSV first, then MQTT telemetry
      -> local MQTT broker (Mosquitto)
            -> plantpulse/subscriber.py   stores every reading in SQLite
            -> rule_engine.py             readings + plant profile + forecast -> state
                  -> state topic (retained)
                        -> plantpulse/led_service.py   shows the state on the LCD
                        -> web page                    shows the state
      -> SQLite database (data/plantpulse.db)
            -> web/web_server.py          Flask: page and REST API (read-only)
            -> Grafana                    teacher dashboard (read-only)

The forecast is downloaded by `plantpulse.forecast` into a local cache file
(`data/forecast_cache.json`). Euskalmet is tried first, Open-Meteo is the
fallback. Everything else works without Internet.

## Python programs (`plantpulse/`)
| Program | Role |
| --- | --- |
| `config.py` | Shared settings: topics, intervals, ports, paths. Overridable with environment variables or `.env` |
| `sensors.py` | Reads the four sensors and validates every value; a failed or out-of-range value becomes `None` (JSON `null`), never 0 |
| `acquisition.py` | Reads on a fixed schedule, appends to `data/readings.csv`, publishes on MQTT |
| `subscriber.py` | Follows the telemetry topic and writes each reading to SQLite |
| `storage.py` | Creates and opens the SQLite database |
| `rule_engine.py` | Turns readings, plant profile and forecast into a state and a reason |
| `profile.py` | Loads the plant profile from `config/plants/<name>.json` (default: basil) |
| `forecast.py` | Downloads and caches the weather forecast |
| `state.py` | State format and MQTT client helper |
| `lcd.py`, `led_service.py` | 16x2 LCD driver and the program that follows the state topic |
| `status.py` | Basic soil status published as state |

## Other folders
| Folder | Content |
| --- | --- |
| `web/` | Flask server (`web_server.py`), data access (`data.py`), page (`templates/`, `static/`) |
| `scripts/` | `fill_demo_db.py`, `setup_grafana.sh`, `install_services.sh`, `check_system.py`, `make_led_legend.py` |
| `systemd/` | Service templates: acquisition, store, rules, screen, web, grouped by `plantpulse.target` |
| `config/` | Mosquitto, Grafana and plant profiles |
| `docs/` | `openapi.yaml`, decisions (database, forecast), calibration data, printed legend |
| `tests/` | Automated tests (`python -m pytest`) |

## MQTT topics
| Topic | Published by | Retained | Payload |
| --- | --- | --- | --- |
| `plantpulse/school01/plant01/telemetry` | `acquisition.py` | no | One timestamped reading (JSON) |
| `plantpulse/school01/plant01/state` | `rule_engine.py` | yes | State, status code, reason |
| `plantpulse/school01/plant01/status` | `acquisition.py` | yes | `online` / `offline` (last will) |

## Behaviour worth knowing
- **Nothing is lost without the broker:** the CSV is written first, and MQTT readings are queued and sent when the broker is back.
- **Storage:** QoS 1 and a persistent session; invalid messages are skipped, out-of-range values stored as `NULL`, duplicates stored once.
- **Faults:** a missing or invalid sensor, or telemetry older than 10 minutes, gives a Fault state.
- **Forecast:** older than 6 hours = never used. Rain only delays advice for a plant exposed to rain.
- **Start at boot:** every program is a systemd service (see `run.md`).
- **Secrets** stay in `.env` and `secrets/` (ignored by Git).

## REST API
`GET /`, `GET /api/status`, `GET /api/history?hours=24` (add `&format=csv`).
Full description: `docs/openapi.yaml`.