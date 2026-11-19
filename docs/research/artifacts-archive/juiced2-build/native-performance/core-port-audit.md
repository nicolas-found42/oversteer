# Native performance port checkpoint

This records the source interpretation used by `crates/oversteer-core/src/performance.rs`; it is not a claim that the replacement performance shop or complete live spawn tuning is implemented.

## Retained consumers

- `821064C8`: installed fields76/80/84, top-two-bit marker, signed five-bit league and low25 item. Stock returns1. Handling uses ordered league/index arithmetic with original globals. Power/weight search advances by original f32 .001 and returns the previous step, including the negative first-step edge. It must not be replaced by a clamped analytic inverse.
- `8210AAA8` / `8210A968`: minimum and maximum potential use native catalog stock and maximum power/mass respectively, strict interval boundaries, different fallback values0/9. These are counterpart-relative classification inputs, not proof of donor tune identity.
- `8210AB70`: any installed component at max-potential league with item3 is prototype eligible.
- `8210CFA0`: original packed writer uses marker0x40000000 for both ordinary/prototype; item3, not a different marker, identifies a prototype. The item upper bound is steps-1; -1 clears.
- `821CB9D0`: normal quote uses signed integer division `(high-low)*item/steps`, then f32 addition/truncation. No item+1 and no steps-1 denominator. Prototype prices are league3 default12000, then20000/26000/40000/56000/82000/150000 for4..9. Car cost_modifier is not read by this quote block.
- `82217870`: prototype masks/tokens initialize zero; ordinary90 license bits are cleared and then0,3,6,...87 set. These are licenses, not installed parts. `8221AF00` gives one choice at promotion3. `822192F0` awards a choice for completed ProtUnlock goals.
- `8220EED0`: prototype choice checks existing unlock, nonzero token and target league<=profile league; writes one `(league*4+category)` bit and decrements the byte. Categories0..3 include separate EXTREME NITRO. No capacity mapping from its9644 league to float9640 is inferred.

## Source UI state matters

`821C9E28` state244 is not a boolean owned flag. Exact installed selection is3. Licensed upward selection is1, a licensed lower selection4, unlicensed selection with prerequisite available2, otherwise0. `821C9138` sends state1 to confirmation/`821CA168`, state2 to `821CA528`; ordinary state2 stores the pending category/item/league and opens `mod_tuning_challenge` / `CarChallengeSelect`. A locked prototype/NOS state2 does not buy directly. Thus general free cross-car reuse and cash purchase of unlicensed state2 are incorrect interpretations.

The ordinary license reward writers use the pending triple rather than an inferred position among the sixty sponsor events. That event/reward binding is still being traced. Global ownership does not mean every upward installation is free: only state4 is directly applied without a queued price by the retained accept routine.

## Human live endpoint producer

Independent reading of the beginning of `8210C558` gives human `f31 = (nativeStockPower * PowerFactor) / (nativeStockMass / WeightFactor)`. A matching human participant branches directly to `loc_8210C8A4`, bypassing the subsequent NPC context substitutions and clamp. The five source engine endpoint lerps write PeakTorque300, torqueRPM304, PeakBhp308, powerRPM312 and redline316; body mass220 is another shared endpoint lerp. Therefore filename-bound93 configuration records alone do not establish complete live stock tuning.

A donor-relative implementation can normalize those original endpoint lerps against the source stock ratio while keeping the accepted donor stock baseline, geometry and drivetrain. That remains a reconstruction adapter, not original per-donor tune parity. P348/352, final-drive/gears/clutch and NPC balancing need their own complete field/context bindings before replacement. NOS extra force must retain exact PowerFactor from821064C8, not derive it from the resulting shared-endpoint peakBhp ratio.

Late handling uses human global1.3, brake factor, front-only damping change and tire factors1.05/.95. The original Drift discipline suppresses only the tire handling-gain term, not brake/damping. Rear damping is recomputed from the original FRONT ratio in both stock/upgraded paths, so its upgrade delta cancels when normalized to preserve donor baseline. Mutable global startup writers are not established merely by decoding original `.data` bytes.

## Current implementation boundary

Exact helpers and source fixtures, initial licenses, one-choice currency/selection, and an absent-fields-only migration of actually earned historical choices are implemented. Migration never installs or selects parts and preserves fields already present. Existing historical prototype-context wins remain bounded by their original eligibility implementation; they are not relabeled as source-correct installed-prototype wins. Physical package installation, sponsor challenge selection/reward integration, fourth-category runtime meaning and the replacement shop remain pending at this checkpoint.
