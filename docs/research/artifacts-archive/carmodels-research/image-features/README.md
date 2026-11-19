# Experimental reference-image features

No implementation code changed. Model: `typesafe/jev-1.14`, response version `typesafe/jev-1.14-20261014`. Exact requests (including images) and raw responses are retained. Images are original 160×160 references, composited on neutral gray and upscaled nearest-neighbor to 480×480. Coordinates are fractions of the unchanged source frame; no physical dimensions are inferred.

## Decision

Do not derive production geometry, actual axle counts, body types, or bed presence automatically from this experiment. Image and Box APIs are expressly experimental in the live official docs retained here. Reliability checks failed, so wholesale 1393-image processing was not performed. `features.json` covers all 1393 included codes, marking untested codes explicitly; experimental features are unapproved. Inclusive probability range [.3,.7] is unresolved. Absent-target boxes must be ignored regardless of confidence.

## Probe and held-out evidence

16 initial/probe cases include a blank negative control, seven representative cars/heavy trucks, and eight additional pickup/SUV references. The blank control correctly gives vehicle .05, bed .03/.06, roof .12 and windshield .09. It nevertheless returns nearly full-frame Boxes with confidence up to .60 and a forced one-axle Choice with .76: null companions are essential.

The 24-reference bed/body-class experiment uses two generic bed wordings in each shared-state request. Unambiguous pixel controls expose errors: Yukon SUV is confidently classified pickup and open bed (.75/.72), so the body-class companion does not repair the error. Sport Trac EXPLORER correctly gives .94/.93. Ford GT gives .27/.27, garbage truck .08/.08, Mack .23/.14, semi .29/.22. F150 .60/.70 remains unresolved. Labels for ambiguous/blank/covered-bed renders are not treated as human ground truth; no aggregate bed accuracy is claimed. No per-car wording was introduced.

Roof localization fails visibly: Ford GT roof Box spans hood, windshield and roof (.03–.64 vertically). F150 alternate roof includes windshield (.23–.57). Mack roof companion .55 is unresolved. All seven representative axle-visibility probabilities are <=.35. A forced count is not actual axle count: Benz selects one visible axle position while its three-wheel geometry cannot be recovered from that answer. Mack splits two=.32/four=.31; actual heavy-truck counts remain unresolved.

## A/B validation controls

Eight held-out reference images, each presented twice with candidate positions swapped. Two separate atomic questions compare (1) front/rear orientation against the exact source and (2) width-to-length proportion against the exact source. Wrong candidates are respectively vertically flipped and horizontally squeezed to 110/160 original width. Scripts and exact image-bearing requests preserve each transformation.

Proportion: 16/16 correct top choices. Orientation: 15/16 correct top choices. The failure is swapped GT_SIMULATION__SSVXN, wrong=.56/correct=.44; this is unresolved under .3/.7 policy. The corresponding un-swapped judgment is correct=.85. These results validate only severe controlled distortions with identical rendering style. They do not establish accuracy for subtle errors, generated silhouettes, or cross-style source/render comparisons.

## Review list

Every experimental geometric Box and axle count; Yukon confident false pickup/bed; blank MC3 Silverado/H3T/shipping assets; historical Benz; Mack, semi and garbage truck source direction/count; swapped GT_SIMULATION__SSVXN orientation. All codes not queried remain explicitly unmeasured.

Usage is recorded in `accounting.json`: 56 requests, 111574 input tokens, 8877 output tokens, exact billed cost $0.004686108. `run.py` defaults to a full run only if explicitly invoked without `probe`; do not run it wholesale given this failed reliability gate.
