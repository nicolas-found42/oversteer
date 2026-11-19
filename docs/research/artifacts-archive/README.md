# Artifacts research archive

The local `artifacts/` folder (git-ignored, ~28 GB) was deleted on 2026-11-19 to
free disk space. This folder keeps the research write-ups that were in it, at
their original paths relative to `artifacts/`.

The final car-model data from `carmodels-research` is already committed in
[`data/carmodels/`](../../../data/carmodels/). The rest of `artifacts/` was
generated output (builds, renders, sprites, captures, logs, intermediate JSON),
so it was not kept.

## Write-ups

- [`carmodels-research/current-versus-head.md`](carmodels-research/current-versus-head.md) — Physics regression
- [`carmodels-research/head-regression.md`](carmodels-research/head-regression.md) — Physics regression
- [`carmodels-research/image-features/README.md`](carmodels-research/image-features/README.md) — Experimental reference-image features
- [`juiced2-build/creator-camera-20261104/documentation/docs/game/HANDOFF.md`](juiced2-build/creator-camera-20261104/documentation/docs/game/HANDOFF.md) — Paused implementation handoff
- [`juiced2-build/creator-camera-20261104/documentation/docs/game/SPEC.md`](juiced2-build/creator-camera-20261104/documentation/docs/game/SPEC.md) — Godot/Rust Juiced 2 reconstruction
- [`juiced2-build/native-3d-contact-frame-audit.md`](juiced2-build/native-3d-contact-frame-audit.md) — Native 3D contact-frame audit
- [`juiced2-build/native-class-entry-audit.md`](juiced2-build/native-class-entry-audit.md) — Class entry / accepted donor availability
- [`juiced2-build/native-endurance-current-proof.md`](juiced2-build/native-endurance-current-proof.md) — Current native endurance input proof
- [`juiced2-build/native-endurance-input-proof.md`](juiced2-build/native-endurance-input-proof.md) — Historical native endurance input proof
- [`juiced2-build/native-oblit-final-lap-audit.md`](juiced2-build/native-oblit-final-lap-audit.md) — Obliterator final lap score
- [`juiced2-build/native-paint-cart-audit.md`](juiced2-build/native-paint-cart-audit.md) — Native paint cart binding
- [`juiced2-build/native-performance/core-port-audit.md`](juiced2-build/native-performance/core-port-audit.md) — Native performance port checkpoint
- [`juiced2-build/native-solo-termination-audit.md`](juiced2-build/native-solo-termination-audit.md) — Solo drift termination / career payout correction
- [`juiced2-build/resume-career-rules/findings.md`](juiced2-build/resume-career-rules/findings.md) — Resumed ordinary-license and career-field investigation
- [`juiced2-build/spec-issue.md`](juiced2-build/spec-issue.md) — Godot/Rust Juiced 2 reconstruction
- [`juiced2-recovery/FINDINGS.md`](juiced2-recovery/FINDINGS.md) — Juiced 2 Xbox 360 handling recovery — bounded first pass
- [`juiced2-recovery/diverse-30-proposal.md`](juiced2-recovery/diverse-30-proposal.md) — Accepted initial 30 vehicles
- [`juiced2-recovery/recompiled-handling/FINDINGS.md`](juiced2-recovery/recompiled-handling/FINDINGS.md) — Juiced 2 handling recovery
- [`juiced2-recovery/recompiled-handling/independent-review.md`](juiced2-recovery/recompiled-handling/independent-review.md) — Independent static handling cross-check
- [`juiced2-vault/metadata/README-before-resume.md`](juiced2-vault/metadata/README-before-resume.md) — Juiced 2 visual research vault
- [`juiced2-vault/metadata/interview-before-round05.md`](juiced2-vault/metadata/interview-before-round05.md) — Juiced 2 Rust reconstruction interview

## Third-party sources not committed

This repository is public, so the downloaded third-party documents
(manufacturer manuals, brochures and saved web pages) were not committed.
Their source URLs for the car-model research are in
[`carmodels-research/sources/additional-source-urls.json`](carmodels-research/sources/additional-source-urls.json).
Also excluded: vendored SDK and tool docs (`rexglue-sdk`, `juiced2-recompiled`,
glslang), third-party dataset READMEs, and copies of external API docs.

<details>
<summary>Deleted third-party PDF and HTML files</summary>

- `carmodels-research/benchmarks/bmw_csl2003.html`
- `carmodels-research/benchmarks/celica1994.html`
- `carmodels-research/benchmarks/mack-wheelbase-manual.pdf`
- `carmodels-research/benchmarks/mr2_2000.html`
- `carmodels-research/benchmarks/prius-p112-toyota-review.pdf`
- `carmodels-research/benchmarks/prius2004-canada.pdf`
- `carmodels-research/benchmarks/prius2004-uk-power.html`
- `carmodels-research/benchmarks/prius2004.html`
- `carmodels-research/benchmarks/r32_1989.html`
- `carmodels-research/benchmarks/r34_2000.html`
- `carmodels-research/benchmarks/silvia1989.html`
- `carmodels-research/benchmarks/supra1993.html`
- `carmodels-research/benchmarks/viper2005.pdf`
- `carmodels-research/benchmarks/z32_1992.html`
- `carmodels-research/sources/audi-r8lmp.html`
- `carmodels-research/sources/benz-specs.html`
- `carmodels-research/sources/daihatsu-midget2.html`
- `carmodels-research/sources/eunos-cosmo.html`
- `carmodels-research/sources/ford-torino76.pdf`
- `carmodels-research/sources/ford1949-museum.html`
- `carmodels-research/sources/ginetta-g4.html`
- `carmodels-research/sources/honda-stepvan.html`
- `carmodels-research/sources/lotus-carlton.html`
- `carmodels-research/sources/mack1979.html`
- `carmodels-research/sources/mazda-l10b-museum.html`
- `carmodels-research/sources/mitsubishi-fto.html`
- `carmodels-research/sources/road-extra/daihatsu-mira97.html`
- `carmodels-research/sources/road-extra/nissan280z-service.pdf`
- `carmodels-research/sources/road-extra/suzuki-kei-primary.html`
- `carmodels-research/sources/toyota-bb.html`
- `carmodels-research/sources/toyota-chaser90.html`
- `carmodels-research/sources/toyota-coronaexiv.html`
- `carmodels-research/sources/toyota-gtone.html`
- `carmodels-research/sources/toyota-ist.html`
- `carmodels-research/sources/toyota-markii90.html`
- `carmodels-research/sources/toyota-rsc-primary.pdf`
- `carmodels-research/sources/toyota-sports800.html`
- `juiced2-build/checkpoints/168892b6/checkpoint-168892-all30/index.html`
- `juiced2-build/checkpoints/168892b6/checkpoint-168892-paint-repeat-green/index.html`
- `juiced2-build/checkpoints/168892b6/checkpoint-168892-stock-nos-observed/index.html`
- `juiced2-build/checkpoints/168892b6/checkpoint-168892-ui-regression/index.html`
- `juiced2-build/checkpoints/4bd8a7b/checkpoint-4bd8-b748-native-normals/index.html`
- `juiced2-build/checkpoints/4bd8a7b/checkpoint-4bd8-d5f6-earned-mustang-bound/index.html`
- `juiced2-build/checkpoints/4bd8a7b/checkpoint-4bd8-d5f6-earned-oblit-bound/index.html`
- `juiced2-build/checkpoints/9535d0b0/checkpoint-9535-earned-mustang-nos89/index.html`
- `juiced2-build/checkpoints/9535d0b0/checkpoint-9535-earned-oblit-nos89/index.html`
- `juiced2-build/checkpoints/9535d0b0/checkpoint-9535-paint-avatar-regression/index.html`
- `juiced2-build/checkpoints/9535d0b0/checkpoint-9535-paint-complex/index.html`
- `juiced2-build/checkpoints/9535d0b0/checkpoint-9535-performance/index.html`
- `juiced2-build/checkpoints/9535d0b0/checkpoint-9535-stock-nos89/index.html`
- `juiced2-build/creator-camera-20261104/gallery.html`
- `juiced2-build/creator-camera-20261104/run/index.html`
- `juiced2-build/donor-stock-audit-resume-20261104/sources/audi-r8-2008.pdf`
- `juiced2-build/donor-stock-audit-resume-20261104/sources/audi-r8-history.html`
- `juiced2-build/donor-stock-audit-resume-20261104/sources/buick-gnx.html`
- `juiced2-build/donor-stock-audit-resume-20261104/sources/ford-lightning-2002.pdf`
- `juiced2-build/donor-stock-audit-resume-20261104/sources/gm-gnx.html`
- `juiced2-build/donor-stock-audit-resume-20261104/sources/honda-civic-1998-release.html`
- `juiced2-build/donor-stock-audit-resume-20261104/sources/honda-civic-engine.html`
- `juiced2-build/donor-stock-audit-resume-20261104/sources/honda-civic-index.html`
- `juiced2-build/donor-stock-audit-resume-20261104/sources/honda-civic-specs.html`
- `juiced2-build/donor-stock-audit-resume-20261104/sources/honda-civic-specs11.html`
- `juiced2-build/donor-stock-audit-resume-20261104/sources/honda-civic-specs12.html`
- `juiced2-build/donor-stock-audit-resume-20261104/sources/honda-civic-specs13.html`
- `juiced2-build/donor-stock-audit-resume-20261104/sources/honda-integra-1998-release.html`
- `juiced2-build/donor-stock-audit-resume-20261104/sources/nissan-s15.html`
- `juiced2-build/donor-stock-audit/sources/mitsubishi-evo-viii-technical.pdf`
- `juiced2-build/donor-stock-audit/sources/nissan-s15-1999.html`
- `juiced2-build/donor-stock-europe-20261104/sources/aston2005.pdf`
- `juiced2-build/donor-stock-europe-20261104/sources/gallardo-press-mirror.html`
- `juiced2-build/donor-stock-europe-20261104/sources/mini2001.html`
- `juiced2-build/donor-stock-europe-20261104/sources/mini2002.html`
- `juiced2-build/resume-20261104T021055Z/gallery.html`
- `juiced2-build/resume-20261104T021055Z/retained-runs/resume-20261104-aligned-all30/index.html`
- `juiced2-build/resume-20261104T021055Z/retained-runs/resume-20261104-avatar-comparisons/index.html`
- `juiced2-build/resume-20261104T021055Z/retained-runs/resume-20261104-avatar/index.html`
- `juiced2-vault/index.html`

</details>
