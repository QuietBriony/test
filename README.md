# test

# Status

This repository is no longer an active music runtime.

Current music-stack direction:
- Experimental / edge generative rig: QuietBriony/Music
- Public-friendly ambient player: QuietBriony/namima
- Band groove generator: QuietBriony/drum-floor
- Visual / conceptual reference: QuietBriony/hazama

This repository is kept as an archive candidate unless a clear active purpose is intentionally defined later.

## Harvest status (2026-05-25)

The dormant-asset audit cycle for `test` is **harvest-complete**.
Concrete harvest deliverables (1 PR = 1 idea, translated, not copied):

- **Style archetype (Ambient / Lo-Fi / Goa / HardTechno + BPM + swing + dist)**
  from `engine.js` `ARCH` constant translated into Music's reference-gradient
  vocabulary.
  - Deliverables: `QuietBriony/Music`
    `references/style-archetype-from-test.json` and
    `docs/test-style-archetype-translation.md`
    (shipped via Music PR #249, 2026-05-25)
  - Status: docs / reference-only, no runtime preset-morph wiring (deferred
    behind human listening review).
- **16-step probability vector lerp interpolation + per-step rand gate**
  from `engine.js` `computeStyleBlend` translated into drum-floor's groove
  grammar vocabulary.
  - Deliverable: `QuietBriony/drum-floor`
    `docs/probability-interpolation-from-test.md`
    (shipped via drum-floor PR #52, 2026-05-25)
  - Status: docs-only, raw `Math.random() < prob` explicitly rejected for
    drum-floor's deterministic / seeded contract.

Tracking: `QuietBriony/Music` `docs/autonomy/BACKLOG.md` BL-019,
`docs/archive-repo-harvest-audit.md` §4, and
`docs/test-style-blend-preset-morph-decision.md`.

`test` no further harvest is pending. The repo may remain an archive
candidate. Formally toggling the GitHub archive setting, or defining a
new active purpose, requires separate human approval.

## Rules

- Do not add audio files or samples
- Do not add dependencies
- Do not add GitHub Actions
- Do not use this repo as a primary music runtime
- Useful ideas have been harvested; further harvest is not pending — any
  new harvest idea should go through `Music/docs/archive-repo-harvest-audit.md`
  review first
