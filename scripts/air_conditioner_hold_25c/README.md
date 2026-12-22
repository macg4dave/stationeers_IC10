# air_conditioner_hold_25c

Keeps one **Air Conditioner** switched on and set to a 25 °C target, and idles it (`Mode` = 0) on fire or when the waste pipe is over pressure.

*Previously called `air_conditioner_25c`.*

## Pins

| Pin | Name | Device |
| --- | --- | --- |
| `db` | `ac` | The Air Conditioner itself (the chip goes in the AC's own IC slot) |

## What it does

- Writes `Setting` = 25 °C (in Kelvin) when it is more than 0.5 K off, when it is off.
- Waste pipe (`PressureOutput2`) over `MAX_KPA`: `Mode` = 0 (Idle) until it drops below `ON_KPA` (hysteresis).
- Any of `CombustionInput`, `CombustionOutput`, `CombustionOutput2`: `Mode` = 0 while it lasts.
- Otherwise `Mode` = 1 (Active). `On` = 1 always. Each is written only when it differs.
- It never writes `On` = 0: a chip in the AC's own slot stops running while the AC is off, so it could not switch it back on.

## Settings

Edit the `define` lines at the top of `air_conditioner_hold_25c.ic10`.

| Setting | Default | Meaning |
| --- | --- | --- |
| `TARGET_C` | `25` | Target temperature (°C) |
| `MODE_ACTIVE` | `1` | Mode value that runs the AC |
| `MODE_IDLE` | `0` | Mode value that stops the AC |
| `MAX_KPA` | `60000` | AC stops above this waste-pipe pressure (kPa) |
| `ON_KPA` | `55000` | AC restarts below this waste-pipe pressure (kPa) |

## Setup

1. Build the devices and connect them, the IC Housing and power to one data network.
2. Put an IC10 chip in the device's own IC slot.
3. Paste `air_conditioner_hold_25c.ic10` into the chip and run it.

## Notes

- No status number: `db` is the AC, so writing a status would overwrite its target.
- `MAX_KPA`/`ON_KPA` = 60/55 MPa: just under where a standard gas pipe bursts (about 60795 kPa, 600 atm; from game knowledge, not checked in-game or in the catalog). Lower them for liquid or weaker pipes.
- The combustion and `PressureOutput2` LogicTypes come from the catalog (wiki); not yet seen working in-game.
- The catalog lists AC Mode 0 = Idle (stopped), 1 = Active (running). Stopping with Idle is not yet confirmed in-game; if the AC sets `Mode` itself, it may undo the stop.

## Change history

- 2026-12-06: waste limit raised from 50000/45000 kPa to 60000/55000 kPa: the user wants the AC to run up to the safe limit of the pipes (burst at about 60795 kPa).
- 2026-12-02: `Setting` is compared within 0.5 K. The catalog types AC `Setting` as integer; if the game rounds 298.15 to 298 the old exact compare rewrote it every tick.
- 2026-12-02: waste limit raised from 20000/15000 kPa to 50000/45000 kPa: at 20 MPa the AC stayed idle in-game.
- 2026-12-02: stop with `Mode` = 0 instead of `On` = 0. In-game the AC turned off and never came back on: the chip in the AC's slot stops when the AC is off.
- 2026-12-02: added waste-pipe over-pressure stop (with hysteresis) and fire shutdown.
- 2026-11-21: remade and renamed. Tidied: the target is computed once; the loop is shorter. Behaviour unchanged.

## Status

Functional (author's label from before the remake; re-test in-game).
