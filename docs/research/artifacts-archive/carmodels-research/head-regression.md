## Physics regression

| Scenario | Result | Largest change |
|---|---|---|
| phase2_braking_cornering.csv | FAIL | peak_solved_accel_mps2: -4.20% |
| phase2_coast_down.csv | PASS | path_length_m: -0.00% |
| phase2_determinism.csv | FAIL | steady_radius_m: -0.10% |
| phase2_determinism_repeat.csv | FAIL | steady_radius_m: -0.10% |
| phase2_handbrake_entry.csv | PASS | peak_solved_accel_mps2: +0.00% |
| phase2_launch_stop.csv | FAIL | peak_filtered_accel_mps2: -2.41% |
| phase2_power_oversteer.csv | PASS | peak_filtered_accel_mps2: +0.00% |
| scenario_accel-load.csv | FAIL | path_length_m: +0.00% |
| scenario_brake-load.csv | FAIL | peak_solved_accel_mps2: +1.32% |
| scenario_brake-step.csv | FAIL | peak_solved_accel_mps2: +5.46% |
| scenario_brake-turn-left.csv | FAIL | peak_sideslip_rad: +22.27% |
| scenario_brake-turn-right.csv | FAIL | peak_solved_accel_mps2: +3.69% |
| scenario_catchable-drift.csv | FAIL | peak_speed_mps: +0.01% |
| scenario_chicane.csv | PASS | peak_speed_mps: -0.00% |
| scenario_coast-brake-pulse.csv | PASS | path_length_m: -0.01% |
| scenario_coast-down.csv | FAIL | path_length_m: +0.00% |
| scenario_constant-radius-left.csv | PASS | peak_solved_accel_mps2: +0.00% |
| scenario_constant-radius-right.csv | PASS | peak_solved_accel_mps2: +0.00% |
| scenario_double-lane-change.csv | PASS | peak_solved_accel_mps2: -0.00% |
| scenario_emergency-obstacle-left.csv | FAIL | peak_solved_accel_mps2: -3.75% |
| scenario_emergency-obstacle-right.csv | FAIL | peak_filtered_accel_mps2: +3.92% |
| scenario_figure-eight.csv | PASS | peak_solved_accel_mps2: +0.00% |
| scenario_fishhook-recovery.csv | PASS | peak_speed_mps: +0.00% |
| scenario_gear-shift-accel.csv | FAIL | zero_to_100kph_s: -0.05% |
| scenario_j-turn.csv | PASS | min_front_load_n: -0.00% |
| scenario_lift-off-left.csv | FAIL | peak_filtered_accel_mps2: -5.90% |
| scenario_lift-off-right.csv | FAIL | peak_filtered_accel_mps2: -8.87% |
| scenario_lift-off.csv | FAIL | peak_filtered_accel_mps2: -0.35% |
| scenario_low-speed-tight-turn-left.csv | PASS | peak_filtered_accel_mps2: +0.00% |
| scenario_low-speed-tight-turn-right.csv | PASS | path_length_m: +0.00% |
| scenario_power-on-left.csv | PASS | peak_solved_accel_mps2: -0.00% |
| scenario_power-on-right.csv | FAIL | peak_solved_accel_mps2: +0.00% |
| scenario_sine-dwell.csv | PASS | path_length_m: -0.00% |
| scenario_sine-steer.csv | PASS | peak_speed_mps: -0.01% |
| scenario_skidpad.csv | FAIL | peak_speed_mps: -0.00% |
| scenario_slalom.csv | PASS | peak_solved_accel_mps2: +0.00% |
| scenario_steering-pulse.csv | FAIL | peak_solved_accel_mps2: +37.93% |
| scenario_steering-ramp.csv | FAIL | peak_yaw_rate_rad_s: -1.69% |
| scenario_step-steer.csv | PASS | peak_yaw_rate_rad_s: +0.00% |
| scenario_stop-and-go.csv | FAIL | peak_solved_accel_mps2: +1.18% |
| scenario_surface-asymmetry.csv | PASS | peak_solved_accel_mps2: +0.00% |
| scenario_throttle-pulse.csv | PASS | peak_friction_usage: -0.00% |
| scenario_throttle-step.csv | FAIL | path_length_m: +0.12% |
| scenario_trail-brake-left.csv | FAIL | peak_sideslip_rad: +3.03% |
| scenario_trail-brake-right.csv | FAIL | peak_sideslip_rad: -19.11% |
| scenario_transition.csv | PASS | peak_rear_slip_rad: -0.00% |

Tolerance-aware comparison; the state checksum is informational because CI builds with more than one compiler.
