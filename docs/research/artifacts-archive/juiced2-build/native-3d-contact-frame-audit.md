# Native 3D contact-frame audit

Evidence: exact translated/ASM functions under `artifacts/juiced2-recovery/recompiled-handling/physics-functions` and `physics-asm`, especially8226D560,8226DE08,8226D4E0,8226D6F8,8226D940,8226DA48,8226DF90,82260970,8225BFF0. Angular state is independently retained under `native-angular-momentum` and documented by the primary agent.

| Channel | Native wheel offset | Meaning |
|---|---:|---|
| World normal |72/76/80| Ray/contact WORLD normal |
| Body normal |88/92/96| Inverse-body transformed normal |
| Local contact arm |120/124/128| Raybase68/72/76; do not confuse with wheel normal offsets |
| Body point velocity |136/140/144| BODY linear velocity plus BODY angular velocity cross local arm |
| Suspension force |204/208/212| D940 normal times clamped load |
| Tire force |220/224/228| DA48 explicitly clears this vector before writing tire contributions |
| Lateral/longitudinal basis |304..312 /320..328| D560 BODY basis |
| Plane velocity |344/348/352| DE08 removes BODY-normal velocity |
| Slip/residual |336 /368..376| Angle / full3D velocity residual |
| Contact speed/forward velocity |360 /388| Plane speed norm / signed rolling-forward channel |

D560's nonzero-steer branch projects both independently steered BODY axes onto the BODY contact plane and normalizes each with the recovered float epsilon. They are not Gram-Schmidt orthogonalized. Its literal zero-steer branch writes unitX/unitZ without projection; that branch is preserved.

DE08 projects full BODY point velocity, then derives slip angle from the BODY-XZ heading of the longitudinal axis minus projected velocity heading. Negative wheel angular speed reverses velocity before the heading calculation. Forward contact velocity is plane-speed times cosine(angle), signed by wheel angular speed. This is not replaced by a generic dot-product approximation.

DF90 sets temporary camber28 to BODYnormalX for nonnegative wheel speed, or zero for negative speed, and resets it to zero above abs0.3400000035762787. D6F8 reflects negative camber and angle before the positive0.95 clamp, then reflects lateral force back. A source-branch symmetry fixture covers the saturated negative-camber case.

DA48 gates tire force on positive load, BODYnormalY>0 and WORLDnormalY>=0.1. Its contact blend consumes WORLDnormalY, not constant1. Combined longitudinal and lateral force vectors both follow wheel-omega sign. The residual is the full BODY vector `planeVelocity - longitudinalAxis*(omega*radius)`.

**Correction:** wheel reaction excludes suspension. D940 writes normal force204/208/212; DA48 clears/writes220/224/228; DF90 rotates220 by negative steering and applies its forward component to road reaction260. An earlier interpretation that220 contained total suspension+tire force was wrong. The implementation keeps these vectors separate, adds both to BODY force/torque, and uses tire force only for wheel reaction. Brake/reaction computation remains active without contact, following DF90's compression<=0 jump to its brake block.

Current RK angular channels preserve WORLD angular momentum. Commit derives BODY omega from normalized orientation/inertia; derivative rotates BODY torque to WORLD and uses WORLD-omega quaternion premultiplication. The torque-free anisotropic-body test conserves WORLD momentum and exhibits BODY-omega precession. Public BODY-omega fields remain an external/setter boundary, with a conversion at outer-step entry; this boundary's floating-point roundoff is not claimed bit-identical to native persistent state.

The old yaw wrapper failed bank-normal XYZ force and full-pitch low-speed covariance tests. The source-frame port passes those tests. Source code, not arbitrary coefficient weakening, drives the change.

Remaining bindings include native local wheel/contact arm heights/COM/SHAPE geometry, original ray direction/placement (current generated queries remain world-vertical), native surface-group/material combination, cached runtime helper/update scheduling and complete AI spline assistance. The current local arm uses donor wheelbase/track withY0; recovering the vector algebra does not recover those geometry inputs. No full hidden-model or bit-parity claim follows from this audit.
