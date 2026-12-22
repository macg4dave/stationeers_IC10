# room_hotter_than_pipe_valve

Opens a Pipe Digital Valve while a room is warmer than the gas in a pipe.

## Pins

| Pin | Name | Device |
| --- | --- | --- |
| `d0` | `room` | Gas Sensor (room) |
| `d1` | `analyzer` | Pipe Analyzer |
| `d2` | `valve` | Pipe Digital Valve |

## What it does

- Opens the valve when the room is more than 2 °C hotter than the pipe (`room - pipe > 2 °C`).
- Closes the valve when the room is less than 1 °C hotter than the pipe (`room - pipe < 1 °C`), including when temperatures equalize or the pipe is hotter.
- Holds the current valve state inside the 1–2 °C band to prevent rapid switching.
- Unlocks the valve if locked (`Lock = 0`) and only writes `Lock`/`On` when they differ.
- If the Pipe Analyzer is switched off (`On = 0`), switches it on and holds the valve closed until a valid reading arrives.
- Closes the valve and reports `9` for a missing device, empty room/pipe (`Temperature <= 0`), or analyzer error.
- Compares `room - pipe` directly in Kelvin (1 K = 1 °C), so it works at any temperature including below 0 °C.

## Settings

Edit the `define` lines at the top of `room_hotter_than_pipe_valve.ic10`.

| Setting | Default | Meaning |
| --- | --- | --- |
| `OPEN_ABOVE_C` | `2` | Open when `room - pipe` exceeds this (°C) |
| `CLOSE_BELOW_C` | `1` | Close when `room - pipe` drops below this (°C) |

Keep `OPEN_ABOVE_C > CLOSE_BELOW_C >= 0` so the valve has hysteresis and still closes before the pipe becomes hotter than the room.

## Status (IC Housing `Setting`)

| Value | Meaning |
| --- | --- |
| `0` | valve closed |
| `1` | valve open |
| `9` | device missing or bad reading |

## Setup

1. Connect the IC Housing, Gas Sensor, Pipe Analyzer and Pipe Digital Valve to one data network.
2. Assign the devices to `d0`, `d1` and `d2` as listed above.
3. Paste `room_hotter_than_pipe_valve.ic10` into the IC Housing.

## Notes

- Device notes: `docs/usage/gas_sensor.md`, `docs/usage/pipe_analyzer.md`, `docs/usage/pipe_digital_valve.md`.
- Static and simulated checks do not replace an in-game test.

## Change history

- 2026-12-22: fixed comparison logic (previous draft opened whenever `|room - pipe| > 1 °C`, including when the pipe was hotter, and had no hysteresis; earlier commit clobbered `cur` before read-before-write and required the pipe to exceed room temperature to close). Added 1–2 °C hysteresis (`OPEN_ABOVE_C`/`CLOSE_BELOW_C`), read-before-write `Lock` unlock, switched-off analyzer recovery, and valve closure on missing sensor/analyzer.

## Status

New; simulated, not yet verified in-game.
