# Changelog

All notable changes to this package are documented here. This project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

## [1.5.0] - 2026-12-31

Needs `@surea11y/core` 1.22 or a later 1.x (`^1.22.0`), and builds on `@surea11y/pack-rgaa` 1.6. For core 1.21, stay on 1.4.0.

### Changed

- **Works with pack-rgaa 1.6 and core 1.22.** Core 1.22 asks about a link in the same color as the text around it, where it used to fail it, so 10.6.1 leaves it for you to judge.
- The pack's `core` range is `^1.22.0`, as pack-rgaa 1.6 needs.

## [1.4.0] - 2026-12-24

Needs `@surea11y/core` 1.21.0 or a later 1.x release, and builds on `@surea11y/pack-rgaa` 1.5.

### Added

- **3.3.1 asks about faint lines around links.** With pack-rgaa 1.5, the pack runs core 1.21's `link-line-contrast`: a link that only an underline or border under 3:1 sets apart from its text is asked about, never failed.

### Changed

- The pack's `core` range is `^1.21.0`, as pack-rgaa 1.5 needs. A project on core 1.20 stays on pack-raweb 1.3.

## [1.3.1] - 2026-12-24

Needs `@surea11y/core` 1.20 or a later 1.x (`^1.20.0`), as before. Before moving to core 1.21, update `@surea11y/pack-rgaa` to 1.4.1 too: it keeps a skipped heading level a question under 9.1.

### Changed

- **With core 1.21, a page with more than one main landmark fails 9.2** instead of being asked about: 9.2.2 allows a single visible one. The mapping notes for 9.2.2 say so for `main`, `banner` and `contentinfo`.

## [1.3.0] - 2026-12-12

Needs `@surea11y/core` 1.20.0 or a later 1.x release, and builds on `@surea11y/pack-rgaa` 1.4.

### Changed

- **Each finding has its own severity.** With pack-rgaa 1.4, every rule the pack runs grades its findings on core 1.20's severity scale: each failing or undecided finding carries its severity and the reason for it (`severityBasis`), and a result takes the highest among its findings. Default severities follow pack-rgaa 1.4's, so a gate on severity can fail or pass a page it did not before.
- The pack's `core` range is `^1.20.0`, as pack-rgaa 1.4 needs.

## [1.2.0] - 2026-12-05

Needs `@surea11y/core` 1.19.0 or a later 1.x release.

### Changed

- The pack's `core` range is `^1.19.0`. Core 1.19 makes `uses`, which the pack builds on pack-rgaa with, stable, so the pack uses no experimental API and takes later minor releases. A project on core 1.18 stays on pack-raweb 1.1.

## [1.1.0] - 2026-11-22

Needs `@surea11y/core` 1.18.0 or a later 1.18 release.

### Changed

- The pack's `core` range is `~1.18.0`. Core 1.18 makes standard data, its derivation and a profile's laws stable; `uses`, which the pack builds on pack-rgaa with, stays experimental until core 1.19.0, so the range still takes no later minor.
- Needs `@surea11y/pack-rgaa` 1.3 (`~1.3.0`), the release that takes core 1.18: core 1.18 skips pack-rgaa 1.2, and a scan without the pack-rgaa it was made with skips this pack.

## [1.0.0] - 2026-11-14

First release. Needs `@surea11y/core` 1.17.0 or a later 1.17 release, and `@surea11y/pack-rgaa` 1.2.1 or a later 1.2 release, which it builds on and which a scan takes in the same packs (`packs: [rgaa, raweb]`). The pack uses experimental APIs of core (standard data and derivation, laws, `uses`), so its range takes no later minor.

### Added

- RAWeb 1.1's reference files in `data/`, byte for byte, with their licence (CC BY 3.0 LU) and attribution, and the tables built from them (`map.js`, `glossary.js`): 17 themes, 136 criteria, 304 tests and the glossary, in RAWeb's own French wording, and RAWeb's own English version (`RAWEB_TRANSLATIONS`), which the generator checks lines up with the French test for test.
- The standard (`standard-data.js`), derived with core's `deriveStandard` from `@surea11y/pack-rgaa`'s data: RAWeb's 136 criteria and 304 tests, each based on RGAA's where RGAA has it. Each test's procedure is RAWeb's methodology, in French and English, and the themes are its groups. RAWeb publishes no methodology for 8.1.1 and 8.2.1: the pack gives them steps of its own, and says so.
- The rule map: pack-rgaa's, changed where RAWeb differs, each change recorded with its reason in `docs/RULE_MAP_REVIEW.md`. A link that could fail a page RAWeb accepts is dropped or made a question for a person. The pack uses pack-rgaa's rules (core's `uses`) and has none of its own. Core's `page-zones-landmark` asks under 9.2.1, 9.2.3 and 9.2.4, and pack-rgaa's `titleOnly` under 13.5.1.
- The `raweb-1.1` profile, judged by WCAG 2.1 with 4.1.1 Parsing kept, and the law it is used for: the Luxembourg law of 28 May 2019, named with a link to Legilux.
- `docs/RGAA_COMPARISON.md` compares RAWeb's tests, methodology, particular cases, technical notes and glossary with RGAA's.
- Tests: a page for each change to the rule map, a check that every other row is pack-rgaa's, and RGAA's results unchanged when RAWeb is in the scan.
