# liquid_pipe_heaters_hold_100c

Keeps a liquid pipe warm: **every Liquid Pipe Heater on the data network** turns on when a **Liquid Pipe Analyzer** reads at least 1 L of liquid (`VolumeOfLiquid >= 1`) and a temperature below 100 °C, and off again above 102 °C.

## Pins

| Pin | Name | Device |
| --- | --- | --- |
| `d0` | `liquid` | Liquid Pipe Analyzer |

**Network devices:** every Liquid Pipe Heater on the IC Housing's data network, found by type (prefab hash `-287495560`, `StructureLiquidPipeHeater`). No names needed.

## What it does

- Less than 1 L of liquid (`VolumeOfLiquid < 1`): heaters OFF, status 2 (hard minimum so heaters do not run dry).
- At least 1 L of liquid and below 100 °C: heaters ON.
- Above 102 °C: heaters OFF.
- 100–102 °C (with ≥ 1 L): keeps whatever it is doing (no flicker).
- Analyzer `Error`, empty pipe (`Temperature <= 0 K`) or unplugged analyzer: heaters OFF, status 9.
- Heaters are written only when one of them differs from the wanted state, so a heater switched by hand is put back on the next tick.
- At start the chip picks up the current state: if any heater is on, it holds "on" until the liquid passes 102 °C.
- The pin is checked inside the main loop: unplug the analyzer and the chip turns heaters off and waits instead of halting.

## Settings

Edit the `define` lines at the top of `liquid_pipe_heaters_hold_100c.ic10`.

| Setting | Default | Meaning |
| --- | --- | --- |
| `HEAT_ON_BELOW_C` | `100` | Heaters turn on below this (°C) |
| `HEAT_OFF_ABOVE_C` | `102` | Heaters turn off above this (°C) |
| `MIN_LIQUID_L` | `1` | Minimum `VolumeOfLiquid` (L) required to heat |
| `HEATER_HASH` | `-287495560` | `StructureLiquidPipeHeater` prefab hash |

## Status (IC Housing `Setting`)

| Value | Meaning |
| --- | --- |
| `0` | heaters off |
| `1` | heaters on |
| `2` | low liquid (`VolumeOfLiquid < 1` L), heaters off |
| `9` | fault or device missing |

## Setup

1. Build the devices and connect them, the IC Housing and power to one data network.
   Every Liquid Pipe Heater on that network is controlled, so keep heaters for other pipe loops on another network.
2. In the IC Housing screen, set `d0` (`liquid`) to the Liquid Pipe Analyzer.
3. Paste `liquid_pipe_heaters_hold_100c.ic10` into the chip and run it.

## Notes

- Device notes: `docs/usage/liquid_pipe_analyzer.md`, `docs/usage/pipe_heater.md`
- `StructureLiquidPipeHeater` (`-287495560`) is not yet in `catalog/devices/`; verify in-game that the placed Liquid Pipe Heater reacts to this prefab hash.
- Because the script uses a 2 °C hysteresis band (`100` / `102` °C), edit `HEAT_OFF_ABOVE_C` if you want a narrower or wider band.

## Status

New (simulated; not yet tested in-game).
