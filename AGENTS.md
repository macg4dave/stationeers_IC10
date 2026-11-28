# AI agent instructions (stationeers_IC10)

This repo is a **paste-ready IC10 script library** plus **stdlib-only Python tools**.
Start with `README.md`, then `scripts/README.md` and `modular scripts/README.md`.

## Layout & what to touch

- `scripts/<name>/<name>.ic10` + `scripts/<name>/README.md` (player setup and `d0..d5`).
- `modular scripts/<feature>/` (master + workers + feature `README.md` + player `Setup.md`).
- Checklists/patterns/templates: `docs/ic10_script_checklist.md`, `docs/modular_master_worker_pattern.md`, `scripts/_template/`, `modular scripts/_template/`.
- Setup playbooks: `docs/usage/*.md`.
- Device source of truth: `catalog/devices/*.json` + `catalog/index.json` (schema: `catalog/README.md`).
- Tooling: `tools/ic10_size_check.py`, `tools/wiki_import.py`.
- VS Code IC10 debugging: `.vscode/extensions.json` + `.vscode/launch.json` (`type: "ic10"`, `Traineratwot.stationeers-ic10`).

## Non-obvious conventions

- IC10 comments use `#`; labels end with `:`; keep `alias` names short (paste limits count everything).
- Gate required devices with `bdns` + `yield`; keep in-loop guards before critical `l` reads.
- Example: `scripts/pipe_temp_hot_cold_valves/pipe_temp_hot_cold_valves.ic10`.
- Many temperatures are Kelvin; convert with $C = K - 273.15$ before threshold logic.
- Avoid label/alias names that shadow LogicType-like identifiers (example to avoid: `Temperature:`).
- Avoid redundant writes (`On`, `Open`, `Setting`): read first, write only on change.
- `sbn/lbn` name hashes are exact/case-sensitive (`HASH("IN")` matches `IN`, not `IN_1`).
- Default to name-targeting for device ops (`sbn/lbn` with exact `HASH("name")`) to keep scripts portable and setup/debug simple.
- For Solar Panel naming/orientation in this repo, assume only the four cardinal directions are supported: `0`, `90`, `180`, `270` (north/east/south/west). Do not propose diagonal groups like `45`, `135`, `225`, or `315` unless the user explicitly asks for a custom convention.
- For safety-critical actuation paths, prefer combining prefab hash + exact name (example: Pipe Digital Valve `-1280984102` + `HASH("Hot_Out")`).
- Use prefab-only targeting only as a fallback when names are unavailable/ambiguous.
- For any device `Mode`/enum field, read `modeValues` from `catalog/devices/<Device>.json` first; never guess defaults.
- If a device "does nothing", assume missing in-game settings first: check `docs/usage/README.md` then the device playbook (Active Vent commonly needs **both** `On=1` and `Open=1` plus correct `Mode`/pressure: `docs/usage/active_vent.md`).

## Modular rules (master + workers)

- Prefer folder-local modular architecture: `modular scripts/<feature>/`, `<feature>_master.ic10`, `<feature>_worker_<task>.ic10`, `README.md` (wiring + command/data contract + status table), and player-facing `Setup.md`.
- For modular `Setup.md`, always include `IC Housing:` name entries in `Name contract` for each non-deprecated feature chip script (end-user setup clarity).
- For modular `Setup.md`, use `modular scripts/_template/Setup.md` and keep only player actions (build list, setup steps, wiring map, controls).
- Master handles orchestration/input edges; workers stay single-purpose and publish status via each chip's `db Setting`.
- Prefer Logic Memory token/data channels; wiring order is inter-chip links from `d0` downward, then user inputs, then feature devices.
- For modular IC10 scripts, any unused device pin should be explicitly aliased as its short placeholder name: `d0 -> n0`, `d1 -> n1`, ... `d5 -> n5`. This keeps the in-game pin labels up to date for end users after script changes.

## Critical workflows and guardrails

- Validate paste limits for shipped IC10 (**128 lines**, **90 chars/line**, including comments/blanks):
  - `python tools/ic10_size_check.py scripts/ --ext .ic10`
  - `python tools/ic10_size_check.py "modular scripts/" --ext .ic10`
- If a correct IC10 fix does not fit comfortably within paste limits, it is acceptable to minify or compress the IC10 code (including merging labels/branches and shortening comments) as long as behavior stays correct and the final script remains paste-ready.
- Validate modular setup docs stay in sync with scripts:
  - `python tools/setup_contract_check.py`
- Update catalog from wiki when I/O names or modes are unclear:
  - `python tools/wiki_import.py https://stationeers-wiki.com/Pipe_Analyzer`
  - Section import supported: `.../Sensors#Gas_Sensor`
- Keep outputs paste-ready `.ic10`; avoid opportunistic renames; if scope is unclear between tooling/catalog vs gameplay IC10, preserve existing IC10 patterns and call out paste-limit impact.

## Engineering scope and evidence

- Inspect the implementation, tests, current diff and relevant open issues/PRs before changing code. Preserve unrelated work and report when GitHub is unavailable.
- Keep one owner for each policy or operation. Search for reusable helpers before adding code; combine real duplication and remove superseded implementations without breaking public contracts.
- Make only the requested change and necessary tests/docs. Prefer one logical change per PR; around 400 changed lines is a review signal, not a hard limit. Explain larger reviewable stages first.
- Add a regression test that fails before a bug fix where the available tooling permits; new behaviour needs verification. Never weaken assertions, hide failures or invent test results.
- Review the entire diff. Record exact commands, source identity, environment, actual pass/fail/ignored/skipped counts where available, missing coverage and a readiness verdict. A successful build or static check alone is not functional verification.
- Commit, push, publish or open/merge PRs only within the user's authorisation. Do not make live system changes to prove a fix.
- Record durable discoveries and decisions in the handoff; avoid duplicating existing contracts, and keep user documentation consistent with visible behaviour.

Trace the actual IC10 loop and register/alias lifetimes, device availability, name/prefab matching, units, thresholds and yield paths. For master/worker changes, verify the entire command/status handshake, initialisation, stale data and missing-device recovery. Prefer simple shared patterns, but never combine independent chips merely to reduce duplication or exceed paste limits. Update player setup alongside wiring changes.

Read [testing](docs/testing.md) and [handoff](docs/handoff.md) before changing or verifying behaviour. Preserve all existing project-specific contracts and checks.
