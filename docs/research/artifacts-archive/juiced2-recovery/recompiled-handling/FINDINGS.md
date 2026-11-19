# Juiced 2 handling recovery

Status: **22 concrete static equations/branches recovered; model incomplete.** This is extraction evidence, not an approved implementation specification. No original game execution or Oversteer implementation occurred.

## Source and artifact identity

- Source repository: https://github.com/anishchandra24/Juiced2-Recompiled/tree/cd5cb875673fa13b0654bed26869341ae30aab19
- Matching vault XEX SHA-256: `ae20f2467cc0535872b18517941ac4434f60408cb6d07bf47da799ce1564e574`.
- Pinned SDK: `c94f5ebdcb3c9d1a460ca48e04f9758448f8d518`. The published repository excludes translated game bodies; its manifest and SDK were used to generate them locally.
- Built only the SDK tool target with existing AppleClang21, CMake4.4.4 and Ninja on mac-arm64. Dependency sources, build output, patches and logs remain under the ignored recovery directory. No system installs or host/client configuration changes.
- Static generation emitted147 files, about73MiB, under `generated/default/`. Reported unresolved branches: `0x820D215C -> 0x820D1374`, `0x821C804C -> 0x821C7F34`.
- `decoded-sections/sections.tsv` binds original decoded section bytes to guest bases. `sdk-recovery.patch` preserves recovery-only exports and the supplied vector-alias correction.

`decoded-memory-image.pe` preserves naturally decoded bytes before import setup, including original PE headers, but its section locations follow RVA memory layout while headers retain differing raw-file pointers. An ordinary PE-file analyzer would therefore mis-map instructions. REA's advertised raw-binary route omits PowerPC. No synthetic container or misleading independent REA analysis was made. `derived-artifact.json` preserves hashes and this limitation; the earlier unsupported-XEX attempt was not repeated.

## Main recovered behavior

`function-equation-map.json` is the detailed offset/address-bound ledger. The actual parser table is decoded `.data` at `0x824AF130–0x824AF2C8`; initial formatting-string references were only leads. `parser-table.json`, `parser-functions/`, `physics-functions/` and `physics-asm/` preserve focused evidence. `global-coefficients.json` traces24 mutable setters and initial decoded values, which are not observed race-time values.

- **Steering:** `8225DDE0` stores MaxSteerAngle at wheel-parameter20. `8225F420` resets smoothed control on sign reversal, slews toward target using mutable SteeringSpeed at `824AF084` times the supplied step, clamps overshoot, and multiplies each wheel's MaxSteerAngle by that control. Initial SteeringSpeed is3; setter `8226C530` can change it.
- **Suspension:** `8225DEC8` and runtime `8226DF90` derive `c=2*zeta*sqrt(P[32]*k)`; P32 remains an unidentified mass-related term. `8226D940` evaluates compression response, subtracts `c*compressionVelocity`, clamps normal load to `[0,1.2*k*maxCompression]`, and multiplies the contact normal by the load.
- **Engine and gearing:** `8225CA98` constructs a five-knot normalized torque curve from peak torque/BHP and their RPMs, with idle1000RPM, extended redline1.12*Redline and BHP conversion7120.75586. `8225B550` interpolates knots. `8225E3B8` accumulates curve-derived torque with throttle, boost/nitro-like gates and throttle-lift friction. `822603E8` combines selected gear ratio with FinalDrive.
- **Inertia:** `8225D638` derives parameter352 as `min(EngineSize,3500)*EngineInertiaScalar`, with reciprocal356 and a zero branch. Displacement in cc is inferred from dataset values, not proved by arithmetic. `8225E8E8` uses inverse356 in one branch; its engaged branch divides by a coupled effective denominator including engine and wheel/drivetrain terms. Torque divided by engine inertia alone is not the complete rule.
- **Tyre slip and force:** `8226D4E0` computes radius/speed-based longitudinal slip below an absolute-angle threshold, otherwise writes100. `8226D6F8` contains the recovered coupled-slip nonlinear force core, with mutable scalars, response curve,0.95 correction cap,2*pi branch, epsilon and sign restoration. Its exact offset algebra is in the map. `8226DA48` adds contact gates, channel scaling, a directional force contribution and residual-friction blend; the full blend-alpha state-writer chain remains open.
- **Tyre response and ABS:** `8226C920` computes a nested-helper response with constants0.714,1.2,0.280112058 and1.4, consistent with a Pacejka-like curve. Names atan/sin remain inferred; guest helper addresses are retained. `8226D028` samples0, float32 increments of0.3 below3.1, integers4–15, and1000; a maximum-ordinate scan initializes ABS threshold `82577B68`. Initialization is gated by offset268 of an object reached through owner+16. Multiple objects can rebuild the shared curve and threshold. `8225F840` releases a brake channel under its ABS/slip gate.

## Vehicle integration and scheduling

Generic body Integrator enum212 selects Euler, improved Euler or RK4. The vehicle parameter constructor defaults it to2, and no Integrator override appears in the94 recovered records. **Vehicles override that generic dispatch slot:** entry `820469D4` points to `82260778`, which directly calls dedicated RK4 routine `8227A088`, including engine and four wheel angular states.

The dedicated routine uses four derivative calls `8225E8E8` and intermediate/final commits `8225E4D8`, half/full-step stages and1,2,2,1 weights divided by6. Each commit calls orientation-normalizing `82265888`, **clamps engine state16 against parameter320/324**, writes engine speed, then branches on drivetrain layout and processes wheel/differential states. Textbook RK4 without these stage effects would change behavior.

Physics-world routine `82272040` caps the incoming interval at0.2, selects3 subdivisions above0.1,2 above0.05, otherwise1, and divides equally. Each local substep runs virtual+32 for all active objects; then **for each object** runs collision routine `8226E990` immediately followed by that object's virtual+36; finally runs virtual+40 for all objects. Vehicle+36 reaches `82260108`, then `8226B088`, then the dedicated RK4 through virtual+28.

These are threshold-based local subdivisions, not adaptive error control. They establish neither a variable upstream cadence nor the absence of a fixed upstream tick. Clock source, cadence and explicit interval units remain unresolved. Launcher timer resolution establishes none of them.

## Independent cross-check and remaining gaps

[Independent static review](independent-review.md) cross-checks selected translation comments against decoded bytes. Its corrections are reconciled here and in the map: stage effects, objectwise scheduling, upstream-cadence limits, branch-specific inertia, object-gated curve rebuilding and narrowed stale unknowns. The helper excerpt `8243AE28` was corrected to stop at its actual emitted function boundary; it previously included following vector-save helpers. The extraction script now recognizes all emitted function declarations before selecting named `sub_` targets.

The review is not a separate disassembler result, whole-program equivalence audit or runtime observation. Remaining concrete gaps:

1. Upstream clock source, cadence and explicit units.
2. Complete contact blend-alpha state writers and coefficient override order.
3. TractionControl flag consumption and external input assists.
4. Independent helper identity proof and complete coupled engine/differential semantics.
5. Physical units, remaining indirect calls and the two codegen branch warnings.

Initial bounded `jg` searches reported request-limit incomplete notices. Claims of source absence rely on the pinned complete Git tree; recovered behavior relies on focused translations, original decoded data and selected byte corroboration. Missing semantic search results were never treated as proof of absence.
