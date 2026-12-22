# room_hotter_than_pipe_valve

Opens a **Pipe Digital Valve** while a room is warmer than the gas in a pipe.

## Pins

| Pin | Name | Device |
| --- | --- | --- |
| `d0` | `room` | Gas Sensor (room) |
| `d1` | `analyzer` | Pipe Analyzer |
| `d2` | `valve` | Pipe Digital Valve |

## What it does

- Valve ON when the room is more than 1 °C warmer than the pipe (`room - pipe > 1`).
- Valve OFF as soon as the pipe is as warm as the room (`room - pipe < 0`).
- Between the two it leaves the valve as it is (hysteresis), so it does not flap.
- Reads `valve On` first and writes only when it changes.
- Analyzer `Error`, empty pipe or vacuum room (`Temperature <= 0`): status `9` at once,
  valve left alone; valve OFF only if the bad reading lasts 3 s (`FAULT_TICKS = 6`).
- Missing device: chip waits with status `9` instead of halting.
- Compares in Kelvin (1 K = 1 °C), so it works below 0 °C too.

## Settings

Edit the `define` lines at the top of `room_hotter_than_pipe_valve.ic10`.

| Setting | Default | Meaning |
| --- | --- | --- |
| `OPEN_ABOVE_C` | `1` | Open when `room - pipe` is above this (°C) |
| `CLOSE_BELOW_C` | `0` | Close when `room - pipe` is below this (°C) |
| `FAULT_TICKS` | `6` | Ticks (2 per second) a bad reading must last before the valve closes |

Keep `OPEN_ABOVE_C > CLOSE_BELOW_C`.

## Status (IC Housing `Setting`)

| Value | Meaning |
| --- | --- |
| `0` | valve closed |
| `1` | valve open |
| `9` | fault or device missing |

## Setup

1. Build the devices and connect them, the IC Housing and power to one data network.
2. Make sure the Pipe Analyzer is switched on and the Pipe Digital Valve is unlocked.
3. In the IC Housing screen, set each pin as listed above.
4. Paste `room_hotter_than_pipe_valve.ic10` into the chip and run it.

## Notes

- Put the Pipe Analyzer on the pipe whose gas you are comparing with the room. If the
  status flashes `9` whenever the valve opens, the analyzer is seeing an empty or
  erroring pipe at that moment: check where it sits.
- Device notes: `docs/usage/gas_sensor.md`, `docs/usage/pipe_analyzer.md`,
  `docs/usage/pipe_digital_valve.md`.
- Static and simulated checks do not replace an in-game test.

## Change history

- 2026-12-22: rewritten from scratch in the `pipe_valve_open_when_methane` style.
  Earlier drafts flapped in-game (on/off every second, then open ~1 s every 10 s). The
  likely cause, simulated: one bad reading right after the valve opened closed it at
  once. Now a bad reading must last 3 s before the valve closes. The 10 s hold timer
  from the last draft is gone; the valve follows the temperatures straight away, with
  the 0–1 °C band against flapping.

## Status

New; simulated, not yet verified in-game.
