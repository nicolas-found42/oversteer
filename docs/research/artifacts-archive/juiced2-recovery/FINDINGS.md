# Juiced 2 Xbox 360 handling recovery — bounded first pass

The disc contains recoverable handling parameter data. The native handling update equations have **not** been recovered or verified. No game implementation was changed and no original executable was run.

## Identity and provenance

- Source: `resources/games/juiced-2/juiced-2-hot-import-nights.iso`, 7,835,492,352 bytes.
- Full ISO SHA-256: `e2fd26e6a56b204fdacf6f751b520bf1bcc58e54fa7fe4e7b54bdd03640176ef` (also `iso.sha256`).
- UDF video partition label: `XGD2DVD_NTSC`. Read-only XDVDFS parsing finds game partition base 265,879,552; volume descriptor at 265,945,088, with matching end magic. This is Xbox 360 media, not PS2/PSP.
- `xdvdfs-inventory.json` records all 1,220 encountered entries, paths, byte offsets, lengths, and hashes for extracted files.
- `default.xex`: ISO offset 828,153,856; length 5,349,376; SHA-256 `ae20f2467cc0535872b18517941ac4434f60408cb6d07bf47da799ce1564e574`. XEX2 magic; image base declaration `0x82000000`, entry declaration `0x823d7fd8`, execution-info title ID bytes `545107d5`. Exact retail revision/region beyond disc label remains unverified.
- XEX file-format information at 0xb40 declares encryption type 1 and compression type 1. The payload begins at 0x2000. It cannot be treated as a plain PE image by stripping its header. No existing `xextool`/`xex2pe` command was found. No tools, keys, or configuration were installed or downloaded.

## REA result and session lifecycle

REA `open_binary` was called directly on extracted `default.xex` and rejected the format: `target_unavailable`, category `unsupported_target`, constraint `file_format_rejected`, non-retryable. See `rea-unsupported-xex.json`.

There are **no REA Evidence IDs** for this failed open. `rea-evidence.json` was exported and contains zero records. Closing with a requested snapshot returned “No app is open”; therefore there is no native snapshot, target, or native-provider analysis to cite. Remaining facts below are local byte-level extraction/decoding observations, not REA decompilation claims.

## Recovered parameter structures

`scripts.jfshdr` contains count 980 followed by 24-byte big-endian records. Observed fields are identifier/hash, archive offset, compressed size, decoded size, and two trailing words. 958 members successfully zlib-decompress with exact declared decoded size; 22 did not and remain unknown. Keyword screening selected 213 candidate members. It is not proof that all handling data is in those members.

94 selected members have the same typed script representation: magic `02 02 02 02`, string/format/data sections, newline-separated `s`/`i`/`f` signatures, big-endian string offsets/int32/float32 fields. Every decoded parameter record consumes its entire declared payload. `handling-parameters.json` retains all 94, their original identifiers, index record offsets, archive and absolute ISO ranges, compressed/decoded hashes, and decoded values. `decode_parameters.py` reproduces decoding; `inspect_scripts.py` reproduces candidate extraction.

Member 730, identifier `a86bbf42`, contains a global-looking parameter block:

| Field | Decoded value (rounded) |
| --- | ---: |
| Gravity | -9.8 |
| RigidMaxCompression | 0.03 |
| RigidForceScalar | 2.5 |
| TyreMuScalar | 2.5 |
| TyreCorneringMuScalar | 2 |
| TyreSkidMuScalar | 1 |
| TyreSlipMuScalar | 0.4 |
| TyreSlipPoint | 6.4 |
| TyreStiffness | 120000 |
| TyreCorneringStiffness | 270000 |
| TyreCamberStiffness | 80000 |
| EngineTorqueScalar | 1.75 |
| EngineInertiaScalar | 0.00035 |
| EngineFrictionScalar | 0.07 |
| TractionControlStart | 15 |
| ChassisFriction | 0.6 |
| ChassisGravityScalar | 2 |
| ChassisCog | 0.25 |
| SteeringStart | 10 |
| SteeringScalar | 0.12 |
| SteeringSpeed | 3 |

Other records are car-looking definitions with Mass, FrontWeightDistribution, PeakTorque and RPM, PeakBhp and RPM, Redline, EngineSize, GearRatios, FinalDrive, ClutchTime, drivetrain/ABS/traction-control flags, and front/rear wheel blocks. Wheel fields include MaxSteerAngle, MaxSpringCompression, SpringRate, DampingRatio, TyreCode, TyreMu, FootbrakeMu, HandbrakeMu, AxleMu. Example member 7 (`017460ae`) declares mass 1088, front distribution 0.64, torque 250 @ 2200, five forward ratios, FWD, front steering 0.78, and spring rates 98000/117250. This is an unidentified example, not an established car mapping.

## Explicit unknowns and next useful boundary

- Filename hashes have not been reversed to original script names or mapped to specific vehicles; “global-looking” and “car-looking” are structural interpretations.
- Runtime loading and use of these values, units, interpolation/clamping, tyre force equations, slip semantics, steering assists, drift state transitions, integration timestep/order, collisions, and upgrade/tuning effects remain unverified.
- This does not establish equality with PS3 or another Xbox 360 revision, or reproduce the full handling feel.
- Native recovery requires a supported analysis image derived from this encrypted/compressed XEX using an appropriate existing authorized extraction path, followed by focused references to the recovered parameter names and consumers. Neither a guessed raw-PowerPC mapping nor a replacement physics model would supply that missing evidence.
