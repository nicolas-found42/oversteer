# Historical native endurance input proof

This records the pre-curvature checkpoint. Current source uses `rome-drift-1m-host-latest-*`; older controls do not replay against the corrected curved query surface. See `native-endurance-current-proof.md`.

The Rust game completed the original Rome endurance contests using only `Game::advance(1/60, PlayerInput)`. No scenario placement hook, pose/velocity write, score mutation, geometry padding, or force change was used during these runs.

| Original event | Initial league fixture | Banked score | Race seconds | Reward | Input ticks |
|---|---:|---:|---:|---:|---:|
| native_ca32970d_010 | 2 | 508,145 | 56.16598 | 10,000 | 3,551 |
| native_c8c48fc7_035 | 3 | 1,004,988 | 76.768585 | 12,000 | 4,787 |

Both use accepted donor `GT4_SUBR0017`, native `rome_drift_drift1` CLD, genuine BTF grid seed and source-derived human drift assistance/grip switch. All recorded handbrake values are exactly zero or one. Each tick after the countdown retained at least two contacting wheels. Recorded controls include the initial countdown; `*-initial-snapshot.json` is immediately after StartRace and before the first advance.

`rome-drift-{500k,1m}-binary-evidence.json` links SHA256s for controls, initial save, initial snapshot and independently replayed final snapshot. Companion `*-career.log` records the winning result, and `*-save.json` records normal event completion, rewards and native goal progress. Initial league is an explicit fixture precondition, not evidence of playing the entire preceding career.

`cargo test -p oversteer-core recorded_binary_controls` independently replays both recordings without invoking the predictive controller and checks binary input legality, wheel support, native target, victory, reward, goal completion and save/reload persistence. Both cases pass in about 0.22 seconds. `cargo run -p oversteer-core --example drift_replay` reproduces their exact final results and writes initial/final fixture snapshots.

The separate `scenario_endurance_predictive_input` experiment generated these controls by discarding cloned candidate trajectories and returning a legal input. It preserves the same physics, source assistance and native CLD queries. It is validated for this AWD/Rome case only; the normal scenario controller remains unchanged. Candidate evaluation cost was approximately 7.3 ms per outer call including frame snapshots on this machine. This is not a gameplay performance certification. Native viewport input replay remains a separate integration check.

FWD/RWD high-target endurance, other arenas, complete native AI steering/assistance and the two required all-route/all-donor driving regressions remain open. These results establish causal attainability of the two native targets, not full hidden-model parity or complete career playthrough.
