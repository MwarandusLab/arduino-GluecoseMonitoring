# Glucose Monitoring (Arduino — experimental)

An experimental Arduino sketch exploring **non-invasive glucose monitoring** using touch electrodes and an IR sensor, with readings on a character LCD.

---

## What it does

Reads two touch inputs and an IR sensor and displays values on a 16x2 LCD. A research/prototype sketch, not a calibrated medical device.

## Tech stack

| | |
|---|---|
| MCU | Arduino |
| Inputs | Two touch pins, IR sensor |
| Display | `LiquidCrystal` 16x2 (parallel) |

## Project structure

```
GluecoseMonitoring.ino   Touch + IR reads → LCD display
```

## Getting started

1. Open in Arduino IDE and wire the LCD, touch pins and IR sensor.
2. Upload and view readings on the LCD.

## Notes

- Experimental prototype — not for clinical or diagnostic use.

---

© MwarandusLab. All rights reserved.
