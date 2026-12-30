# Source code and assets — synchronization status

## Current state

The public game is available at [DEAD MEMORY V5.2](https://dead-memory-64k.tejasdrive07.chatgpt.site/), with a [39-second trailer](https://dead-memory-64k.tejasdrive07.chatgpt.site/trailer).

**As of 30 December 2026, this repository contains project documentation only.** The original V5.2 hosted project has **not** been exported into a reproducible source tree.

Do not treat the live deployment as proof that the complete project sources are present on GitHub. Do not publish a rewritten prototype and claim that it is the original version.

## Required export inventory

- [ ] Obtain the authoritative source snapshot corresponding to the deployed V5.2 version.
- [ ] Include all HTML, CSS, TypeScript/JavaScript and game logic from that snapshot.
- [ ] Include or correctly reference original visual and sound assets, with the right usage rights.
- [ ] Record exact dependencies, versions, build scripts and deployment instructions from source.
- [ ] Add relevant test files used for campaign-route and puzzle validation.
- [ ] Confirm that the exported build visually and mechanically matches the public release.
- [ ] Run a fresh, documented build without relying on a private development environment.
- [ ] Check for secrets, tokens, personal data and unlicensed third-party assets before committing.
- [ ] Verify keyboard controls, touch controls, saves and all game modes on the exported build.
- [ ] Add screenshots captured from the actual release, without mislabelling concept art as gameplay.
- [ ] Tag a release once reproducibility has been verified.

## Suggested eventual structure

```text
dead-memory/
├── README.md
├── CHANGELOG.md
├── CONTRIBUTING.md
├── docs/
│   ├── GAME_DESIGN.md
│   ├── PLAYTESTING.md
│   └── SOURCE_STATUS.md
├── src/                 # once recovered
├── public/              # original game assets, once recovered
├── tests/               # source-matched regression tests
└── package.json         # only if it matches the original toolchain
```

Do not assume Phaser, Vite or any other framework is in the final deployment without examining the source.

## Reproduction standard

A contributor should be able to clone the repository, install documented dependencies, run the documented build, start the application locally, and obtain the same gameplay as the public V5.2 release. Until that standard is met, this is a **documentation / project showcase repository**, not a complete source-code release.
