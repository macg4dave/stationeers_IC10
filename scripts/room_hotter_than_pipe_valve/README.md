# room_hotter_than_pipe_valve

Opens a Pipe Digital Valve while a room is warmer than the gas in a pipe.

## Pins

| Pin | Name | Device |
| --- | --- | --- |
| `d0` | `room` | Gas Sensor (room) |
| `d1` | `analyzer` | Pipe Analyzer |
| `d2` | `valve` | Pipe Digital Valve |

## What it does

- Opens the valve when the room is at least 1 °C hotter than the pipe.
- Closes the valve when the pipe is at least 1 °C hotter than the room.
- Holds the current valve state inside the 2 °C gap to prevent rapid switching.
- Unlocks the valve before commanding it, so a previously locked valve can respond.
- Closes the valve and reports `9` for a missing device, invalid temperature, or analyzer error.
- Compares both readings in Kelvin, so no unit conversion is needed.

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

## Settings

`OPEN_MARGIN_C` and `CLOSE_MARGIN_C` are both `1` °C by default. Increase them if the
temperatures still move around the switching point in your installation.

## Notes

- Static and simulated checks do not replace an in-game test.

## Status

New; simulated, not yet verified in-game.
