# Project Limit Five — Changelog

All notable changes to Project Limit Five will
be documented in this file.

Software changes and ruleset changes are
documented separately wherever possible.

> Less Solitaire. More Duel.

---

## [Unreleased] — Public Alpha Preparation

### Documentation

- Established the public GitHub repository.
- Created the official project overview.
- Documented the Summoning Point ruleset.
- Documented the three core design principles.
- Created the installation guide.
- Created the structured playtest guide.
- Created the Frequently Asked Questions.
- Documented known issues and limitations.
- Established the development roadmap.
- Established the public changelog.

### Planned

- Contribution guidelines.
- Structured GitHub issue templates.
- Source code publication.
- Software licence and dependency review.
- Independent installation testing.
- Initial example decks.
- Strategic Duel Puzzles.
- Public Alpha release package.

---


## [0.8.17] — Pre-Alpha Hotfix

### Fixed

- Fixed an SP overflow involving Number 42: Galaxy Tomahawk.
- Added combined SP validation for mandatory maximum-cardinality Token summons.
- Added dynamic recalculation of required SP during Chain resolution.
- Corrected the handling of multiple Lua return values during Monster Zone calculations.

### Validation

- Successful Token summon with sufficient SP.
- Activation blocked when the required SP exceeds the available budget.
- Resolution blocked when changes to available Monster Zones cause the required SP to exceed the remaining budget.
- Correct SP accounting after successful group summons.

All three dedicated regression scenarios passed initial developer testing.

### Ruleset

- No changes to the Summoning Point ruleset.
- No changes to SP budgets or summon cost thresholds.
- No modifications to original card scripts.

---


## [0.8.16] — Pre-Alpha

### Added

- First-launch EDOPro installation directory selection.
- Persistent storage of the selected installation path.
- Option to change the EDOPro installation directory
  through the Control Center.

### Improved

- Installation flexibility.
- Support for individual EDOPro installation locations.
- Convenience during subsequent Control Center launches.

### Ruleset

- No intentional changes to the Summoning Point ruleset.

### Validation

- Initial developer testing completed for the
  installation directory selection.
- Independent installation and compatibility
  testing remains pending.

---

## [0.8.15] — Pre-Alpha

### Changed

- Established the manual SP display perspective
  adjustment as the supported solution.
- Simplified the Control Center following
  experimental perspective detection work.

### Removed

- Temporary diagnostic output.
- Experimental automatic perspective detection.
- Unnecessary packet capture dependencies.

### Retained

- Manual SP display swapping.
- Local, Host and Guest modes.
- Existing SP tracking and ruleset enforcement.

### Ruleset

- No intentional changes to the Summoning Point ruleset.

### Development Note

Experimental automatic perspective detection
approaches did not provide sufficient reliability.

The development branch returned to the functional
manual perspective solution.

Discarded experimental builds are not treated
as supported releases.

---

## [0.8.14] — Internal Development

### Added

- Temporary diagnostic functionality for
  investigating internal player identification.
- Diagnostic investigation of available
  scripting information.

### Investigation

- Evaluated the distinction between internal
  player order and local display perspective.
- Investigated automatic assignment of the
  SP displays.

### Outcome

The investigated scripting information did not
provide a sufficiently reliable solution for
automatic local player identification.

The manual perspective adjustment remained
the functional solution.

---

## [0.8.13] — Internal Development

### Added

- Manual SP display perspective adjustment.
- Control Center option:

  `Opponent went first / Swap SP displays`

### Fixed

- Provided a manual workaround for reversed
  SP display assignments when the opponent
  starts the duel.

### Validation

- Manual perspective adjustment confirmed
  during initial developer testing.

### Ruleset

- Display changes do not modify the underlying
  SP budgets or gameplay rules.

---

## [0.8.12] — Internal Development

### Changed

- Standardised visible Control Center and overlay
  terminology to Summoning Points (SP).
- Replaced previous visible BP terminology
  with the official SP terminology.

### Compatibility

- Existing internal data identifiers were
  retained where necessary to preserve
  compatibility between components.

### Ruleset

- Terminology changes do not modify the
  underlying summoning resource system.

---

## Earlier Development — Concept and Prototype

Earlier internal development versions established
the fundamental ruleset and digital implementation.

The following milestones summarise this
development period without assigning individual
changes to unverified version numbers.

### Ruleset Development

- Introduced a five-SP budget per player.
- Established weighted Special Summoning costs.
- Established independent player budgets.
- Established SP resets at the beginning
  of every turn.
- Preserved unrestricted Normal Summoning
  under the existing Yu-Gi-Oh! rules.
- Established successful summon accounting.
- Established combined costs for simultaneous
  Special Summons.
- Established SP handling during Chain resolution.
- Established SP restrictions for Pendulum Summoning.
- Established the absence of SP carryover
  between turns.

### Technical Development

- Developed the Lua-based ruleset integration.
- Developed SP state tracking.
- Developed the external SP overlay.
- Developed the Limit Five Control Center.
- Developed optional ruleset activation.
- Introduced Local, Host and Guest modes.
- Established the Windows release build process.
- Established integration without replacing
  the original EDOPro executable.

### Initial Testing

Development testing included scenarios involving:

- Fusion Summoning.
- Ritual Summoning.
- Synchro Summoning.
- Xyz Summoning.
- Link Summoning.
- Pendulum Summoning.
- Negated summons.
- Simultaneous Special Summons.
- Multiple summoning effects within a Chain.
- Special Summoning during the opponent's turn.
- Turn-based SP resets.

These milestones represent initial development
progress rather than comprehensive verification
of every possible card interaction.

---

## Current Ruleset Baseline

| Rule | Current Specification |
|---|---|
| SP budget | 5 SP per player |
| Reset | Beginning of every turn |
| Level 1–6 | 1 SP |
| Level 7+ | 2 SP |
| Rank 1–6 | 1 SP |
| Rank 7+ | 2 SP |
| Link-1–2 | 1 SP |
| Link-3+ | 2 SP |
| Normal Summoning | No SP cost |
| Tribute Summoning | No SP cost |
| Flip Summoning | No SP cost |
| Negated summons | No SP cost |
| Successful summons | SP consumed |
| Simultaneous summons | Combined SP cost |
| Unused SP | No carryover |

The complete ruleset is documented in
the official Project Limit Five Rulebook.

---

## Versioning Policy

Project Limit Five currently uses development
version numbers in the `0.x.x` range.

Future version numbers should distinguish
between significant development milestones,
feature additions and corrective updates.

A formal versioning policy may be established
as the project matures.

### Development Stages

| Stage | Description |
|---|---|
| Internal Development | Experimental implementation and feature development. |
| Pre-Alpha | Functional prototype and public testing preparation. |
| Public Alpha | Independent testing and issue discovery. |
| Public Beta | Consolidation, reliability and broader validation. |
| Stable | Mature and documented release. |

A version number alone does not establish
competitive balance or complete compatibility.

---

## Changelog Categories

Future changelog entries may use the following
categories:

| Category | Description |
|---|---|
| Added | New features or functionality. |
| Changed | Modifications to existing functionality. |
| Improved | Usability or reliability improvements. |
| Fixed | Corrected defects. |
| Removed | Removed features or dependencies. |
| Ruleset | Changes to gameplay rules. |
| Documentation | Documentation changes. |
| Compatibility | Supported environments and dependencies. |
| Validation | Relevant testing and verification results. |
| Known Issues | Remaining limitations. |

Ruleset changes should always be documented
explicitly.

Playtesting results must remain associated
with the applicable software and ruleset
versions.

---

## PROJECT LIMIT FIVE

**Limit Execution Complexity.**

**Encourage Decision Complexity.**

**Promote Strategic Uncertainty.**

### Less Solitaire. More Duel.

---

[Return to Project Overview](README.md)

[Read the Rulebook](docs/RULEBOOK.md)

[Read Known Issues](docs/KNOWN_ISSUES.md)

[Read the Development Roadmap](docs/ROADMAP.md)
