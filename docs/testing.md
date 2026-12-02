# Risk-based verification

Choose the highest applicable tier from the actual changes. Existing mandatory checks still apply; the tiers add evidence, not exceptions.

| Tier | Change | Evidence |
|---|---|---|
| 0 | Documentation | Review setup, pin mappings and catalog references. |
| 1 | Rust tooling or internal script cleanup | `cargo fmt`, `cargo clippy --all-targets -- -D warnings` and `cargo test` (runs lint, paste limits and setup contract checks); compare behaviour before/after. |
| 2 | Script behaviour or wiring | Tier 1 plus representative inputs, threshold boundaries, missing devices and complete loop trace in a simulator scenario in `tests/` that fails before the fix; validate in-game if the simulator cannot represent the device. |
| 3 | Multi-chip protocols or critical atmosphere/power/thermal actuation | Tier 2 plus isolated in-game test-world workflow, start/restart, interrupted worker and fail-safe scenarios; compare actual device outputs against documented expected behaviour. |

Trace the actual IC10 loop and register/alias lifetimes, device availability, name/prefab matching, units, thresholds and yield paths. For master/worker changes, verify the entire command/status handshake, initialisation, stale data and missing-device recovery. Prefer simple shared patterns, but never combine independent chips merely to reduce duplication or exceed paste limits. Update player setup alongside wiring changes.

Record the tested commit or dirty source identity, OS/tool/game versions, exact commands and observed exit status, actual passed/failed/ignored/skipped counts (if provided), scenarios and outcomes, baseline comparisons when relevant, missing coverage, full-diff findings and verdict (ready for review or not yet, with reason). Disclose the AI tool/model and role if used. Do not report unrun checks as passes. Required missing evidence blocks a readiness claim.
