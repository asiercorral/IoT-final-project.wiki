# Hardware and wiring

All pin and address values below are the defaults in `plantpulse/config.py`
and can be overridden with `PLANTPULSE_*` environment variables.

## Components
| Part | Role | Connection |
| --- | --- | --- |
| Raspberry Pi 5 | Runs every program | - |
| Grove Base HAT | Analog-to-digital converter and Grove ports | I2C, address `0x08` |
| Soil moisture sensor | Soil probe voltage (mV), converted to a percentage by calibration | HAT analog port A0 (ADC channel 0) |
| Light sensor | Relative light level, 0 to 100 % | HAT analog port A2 (ADC channel 2) |
| Temperature and humidity sensor | Air temperature and relative humidity | DHT11 on digital port D5 (a DHT20 on I2C is supported with `PLANTPULSE_DHT_TYPE=20`) |
| Grove 16x2 LCD (white on blue) | Shows the plant state | Any I2C port, address `0x3E` |

TO FILL: exact sensor models, and a photo of the finished wiring.

## Readings and validation
Read every 5 minutes. Each value must be a number inside its physical range,
otherwise it is stored as missing (`null`):

| Value | Valid range |
| --- | --- |
| `temperature_c` | -40 to 80 |
| `humidity_pct` | 0 to 100 |
| `soil_moisture_raw` | 0 to 3300 (mV on the 3.3 V converter) |
| `light_pct` | 0 to 100 (relative, not lux) |

The DHT11 often needs several tries: the code retries up to 15 times and
never reuses an older value. The Grove libraries are used on the Pi 5.

## Soil calibration (T-12)
Measured on 2026-11-15 (median mV, data in `docs/calibration/`):
- 0 % = dry substrate = 118 mV
- 100 % = waterlogged substrate = 1989 mV
- normally watered substrate is about 1197 mV, i.e. 58 %

## State screen (LCD)
| State | First row | Second row (bar of 10 cells) |
| --- | --- | --- |
| Normal | All good | 2 cells |
| Check | Check the plant | 5 cells |
| Attention | Plant needs help | 10 cells |
| Fault | Sensor problem | full bar, blinking (0.5 s on, 0.5 s off) |
| No state | No plant state | Tell the teacher |

A fault (a sensor unplugged or giving impossible values, or no recent reading)
is the only screen that moves, so it stands out from the three steady
patterns. Missing data is never shown as "All good". The printed legend is
`docs/led-legend.pdf`.

## Checking the wiring
Enable I2C on the Pi (`sudo raspi-config`, Interface Options, I2C), then run
`i2cdetect -y 1`: it must show `08` (the ADC on the Base HAT) and `3e` (the LCD).
`python -m plantpulse.sensors` prints one reading of the four sensors.
Full setup guide: `run.md` at the repository root.

## Power, protection and outdoor use
TO FILL: how the Pi is powered, how it is protected from rain and sun, and what
would change for a scalable outdoor version (battery or solar, LoRaWAN or NB-IoT).