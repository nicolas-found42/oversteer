# Resumed ordinary-license and career-field investigation

This is static source analysis of retained generated Xbox 360 translations plus
an independent branch transcription. No reference-game execution, runtime content
publication, Godot compilation or release acceptance occurred.

## Ordinary-license result predicates

`820D8F00` is a threshold-result path. It truncates binary32 race-data field `+12`
toward zero into a signed integer. `-1` exits without awarding. It reads an unsigned
measurement from participant-table `+52 -> +636 -> +124`. A strict unsigned
`measurement > u32(target)` selects `JTV_Challenge_Complete`. Equality and smaller
values select `JTV_Challenge_Failed`. On the complete branch, active configuration
`+52 != 0` permits the license-bit writer. Therefore neither an invented `>=`
threshold nor a universal first-place predicate matches this result path.

`820D9970` is a separate participant-status result path. It calls
`821DD510(participant_table, 0)` and reads the returned record's `+12`. Nonzero
selects `JTV_Challenge_Failed` and returns before any license write. Zero selects
`JTV_Challenge_Complete`; the license write then requires application `+1048 != 0`.
This guard is nonzero, rather than equality to one. The earlier mode branches
(configuration `+24 == 1`, `3`, `6`, or other) affect displayed score/result widgets,
but converge before this predicate. Do not infer a universal finishing-position
rule or assume these modes award from sponsor-event order.

Both paths select profile-manager slot `0` or `4` according to application `+1076`
and set the exact pending triple's bit:

```text
bit = ((profile[2132] * 3 + profile[2124]) * 3) + profile[2128]
profile[2112 + 4 * (bit >> 5)] |= 1 << (bit & 31)
```

The pending triple itself is already source-bound in `821CA528`: ordinary
unlicensed selection writes shop category `260`, item `256`, league `248` into
profile `2124`, `2128`, `2132` and opens `mod_tuning_challenge` / `CarChallengeSelect`.
This is the correct reward identity; an ordering among the sixty offline sponsor
contests is not established.

`821DD510` is an indexed human-participant lookup: it scans 128-byte records,
checks the descriptor reached through table record `+24` for type `+4 == 1`,
counts only those matches, and returns table `+8 + 128 * matched_record_index`
for the requested human ordinal. Failure returns null. Calling it with ordinal
zero identifies the first human record; it is not a winner lookup.

## Source strings independently decoded

The retained decoded `.rdata` bytes contain:

- `820365ec`: `JTV_Challenge_Complete`
- `82036604`: `JTV_Challenge_Failed`

`check_contract.py` verifies these bytes, writer instruction anchors, all ninety
ordinary-license bit indices, eight threshold boundary cases and twelve
participant-status/application-mode combinations. The branch cases are an
independent transcription, explicitly not execution of PPC or the original game.
`branch-checks.json` retains source/producer hashes and results.

## Selected and highest-unlocked league fields

Two distinct source fields are established. Profile constructor `82217870` writes
zero separately to `+0` and `+4`. `82221018` passes profile `+0` as `r5` into
`822192F0`; that function indexes completion bits as `league*45 + goal_index`.
Promotion writer `8221AF00` compares the new league with profile `+4`, updates only
when higher, caps it at nine, and grants the initial prototype choice when the new
highest value is three. Its beginning does not write profile `+0`.
Prototype chooser `8220EED0` uses profile `+4` as its unlocked-league guard, rather
than the goal-completion field at `+0`.

The current Rust `Career.league` conflates these roles. The source supports
separating a selected goal/event context from highest progression; it does not yet
prove the complete selection UI lifecycle, allowed backtracking transitions or
which selection callback writes `+0`. Those bindings remain unresolved. The
existing `selected-league-discovery/` filenames mostly identify parser/UI helpers;
they must not be treated as proof solely from their address proximity.

## Implementation boundaries still open

1. Bind the ordinary challenge selector/generator and its result-page dispatch to
   concrete native event/configuration modes. `+52` and application `+1048` are
   retained as offsets here; their complete lifecycle and names are not invented.
2. Bind producer(s) of the first-human participant status `+12` for each license
   challenge before translating the complete result predicate into core state.
3. Trace the selected-league writer/UI and its relationship to profile `+4`.
4. Validate prerequisite licenses, tokens, prices, all thirty corrected donor
   ranges and all 463 event reachability together before publishing content.
5. Run a fresh legal career after those bindings are implemented. Reachability
   assuming money/licenses/tokens is not that playthrough.

## Retained inputs

`function-inputs.json` identifies initially extracted functions by original file,
line and exact extracted-body SHA256. `manifest.json` covers every retained file
and the relevant prior contract/source inputs. The generated translations are
static evidence from the previously matched XEX, whose SHA256 is
`ae20f2467cc0535872b18517941ac4434f60408cb6d07bf47da799ce1564e574`.
The local generated source is used directly; no new REA binary analysis session
was opened (REA reported no active target). Prior REA evidence and retained
translations are not relabeled as new original-game runtime observations.
