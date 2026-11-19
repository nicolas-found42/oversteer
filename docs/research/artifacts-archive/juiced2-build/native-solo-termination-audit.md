# Solo drift termination / career payout correction

2026-11-03. Native mode8 Solo Drift previously inherited a reconstruction-only180-second timeout. Production Solo events instead contain explicit stage laps and target scores with no configured time limit. Native TIP_SOLODRIFT (English globalStrings key9108c6c7,line663) describes beating a drift-score target and losing the live chain on a wall; it does not establish an180-second limit. General configured-lap completion is recovered in821370B8 (retained native-eliminator/config24). No mode8 timeout consumer has been recovered.

Removed only the fallback180s for Solo. Explicit event time limits, configured lap completion and the existing banked-target termination remain. Banked-target early termination is still a reconstruction rule pending exact mode8 consumer proof: native82113FA8 explicitly signals bank completion only for mode9 Endurance. This audit does not equate the two families.

A legal Rookie Solo run also reproduced a settlement defect: failed lone-player score challenges had ordinal position1 and received the sole native winner prize. Settlement now denies that winner prize when `won` is false; genuine lower-place configured prizes remain available. The failed probe's5000 cash must not count as earned career progression.

Focused regression was observed failing before the change (unsourced timeout), then passed afterward. It checks stationary Solo remains active after185seconds without explicit time limit, configured lap completion still ends, explicit .1-second limit still ends, and both failed challenges pay0/cash unchanged. Scenario placement in this test isolates the lap-ending branch; it is not career-playthrough evidence.
