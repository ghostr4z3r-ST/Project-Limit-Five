# Project Limit Five — Development Roadmap

**Current Version:** 0.8.16
**Current Phase:** Pre-Alpha

> Less Solitaire. More Duel.

---

## 1. Development Philosophy

Project Limit Five follows an iterative,
evidence-driven development approach.

The project begins with a deliberately simple
ruleset modification and evaluates its consequences
through practical gameplay.

Development is guided by three principles:

- Limit Execution Complexity.
- Encourage Decision Complexity.
- Promote Strategic Uncertainty.

New features and ruleset adjustments should
support these principles without introducing
unnecessary complexity.

Development milestones are based on functional
requirements and testing results rather than
fixed release dates.

---

## 2. Development Overview

| Phase | Objective | Status |
|---|---|---|
| Phase 0 | Concept Development | Completed |
| Phase 1 | Functional Prototype | Completed |
| Phase 2 | Pre-Alpha Preparation | In Progress |
| Phase 3 | Public Alpha | Planned |
| Phase 4 | Format Evaluation | Planned |
| Phase 5 | Public Beta | Planned |
| Phase 6 | Stable Release | Long-Term Goal |

Completion of a development phase does not imply
that every associated feature is free of defects.

---

## 3. Phase 0 — Concept Development

**Status:** Completed

The initial development phase established the
fundamental identity of Project Limit Five.

### Milestones

- [x] Define the central gameplay problem.
- [x] Establish the three design principles.
- [x] Introduce Summoning Points as a shared resource.
- [x] Establish the five-SP budget.
- [x] Define weighted summoning costs.
- [x] Preserve existing summoning mechanics.
- [x] Preserve access to the existing card pool.
- [x] Define independent player budgets.
- [x] Establish turn-based resource resets.
- [x] Define successful summon accounting.

### Outcome

A coherent alternative ruleset that modifies
the conditions under which existing Yu-Gi-Oh!
mechanics operate.

---

## 4. Phase 1 — Functional Prototype

**Status:** Completed

The second development phase focused on
translating the conceptual ruleset into
a playable digital implementation.

### Milestones

- [x] Implement the core SP system.
- [x] Implement weighted summoning costs.
- [x] Implement independent player budgets.
- [x] Implement turn-based SP resets.
- [x] Implement successful summon accounting.
- [x] Implement simultaneous summon restrictions.
- [x] Implement initial Pendulum Summoning support.
- [x] Implement initial Chain resolution support.
- [x] Implement an external SP overlay.
- [x] Implement the Limit Five Control Center.
- [x] Implement optional ruleset activation.
- [x] Implement Local, Host and Guest modes.
- [x] Implement manual SP display perspective.
- [x] Implement configurable EDOPro installation paths.
- [x] Implement persistent installation settings.
- [x] Establish a standalone Windows build process.
- [x] Preserve the original EDOPro executable.

### Outcome

A functional development prototype capable
of demonstrating the alternative ruleset
in practical gameplay.

Further compatibility testing and independent
validation remain necessary.

---

## 5. Phase 2 — Pre-Alpha Preparation

**Status:** In Progress

The current development phase focuses on
preparing Project Limit Five for independent
public testing.

### Documentation

- [x] Establish the public GitHub repository.
- [x] Create the project overview.
- [x] Document the official project ruleset.
- [x] Document the design philosophy.
- [x] Create the installation guide.
- [x] Create the playtest guide.
- [x] Create the FAQ.
- [x] Document known issues and limitations.
- [ ] Complete the development roadmap.
- [ ] Establish a changelog.
- [ ] Establish contribution guidelines.
- [ ] Establish structured issue templates.

### Technical Preparation

- [ ] Review the current source code.
- [ ] Review third-party dependencies.
- [ ] Review applicable software licences.
- [ ] Establish the project licence.
- [ ] Prepare the public source code structure.
- [ ] Prepare the compiled Windows release.
- [ ] Verify the release archive contents.
- [ ] Perform independent installation testing.
- [ ] Verify directory permission handling.
- [ ] Verify returning to standard gameplay.
- [ ] Document a complete removal procedure.
- [ ] Confirm compatibility with the documented
      EDOPro version.

### Gameplay Preparation

- [ ] Prepare initial example decks.
- [ ] Prepare representative testing scenarios.
- [ ] Verify fundamental rules interactions.
- [ ] Prepare the first strategic Duel Puzzle.
- [ ] Establish reproducible testing conditions.

### Community Preparation

- [ ] Prepare the Public Alpha announcement.
- [ ] Establish feedback channels.
- [ ] Prepare release notes.
- [ ] Publish the initial Public Alpha release.

### Exit Criteria

The Public Alpha should begin when:

- The release can be installed independently.
- The fundamental SP system functions reliably
  within the documented testing environment.
- Known limitations are clearly documented.
- Applicable licensing requirements are addressed.
- Users can safely return to standard gameplay.
- Testers can submit reproducible feedback.

Experimental features that have not been
sufficiently validated must be identified
as such.

---

## 6. Phase 3 — Public Alpha

**Status:** Planned

The Public Alpha introduces Project Limit Five
to independent players for the first time.

Its primary purpose is investigation,
not competitive certification.

### Technical Objectives

- [ ] Collect independent installation reports.
- [ ] Identify compatibility problems.
- [ ] Verify SP accounting across different cards.
- [ ] Investigate unexpected summoning interactions.
- [ ] Verify simultaneous summon behaviour.
- [ ] Verify complex Chain interactions.
- [ ] Verify Pendulum Summoning behaviour.
- [ ] Investigate multiplayer synchronisation.
- [ ] Verify consecutive duels and rematches.
- [ ] Resolve critical technical defects.

### Gameplay Objectives

- [ ] Test existing decks without modification.
- [ ] Test decks adapted to the SP system.
- [ ] Compare standard and Limit Five gameplay.
- [ ] Investigate going-first and going-second balance.
- [ ] Investigate resource-efficient strategies.
- [ ] Investigate material-intensive strategies.
- [ ] Evaluate SP preservation.
- [ ] Identify unintended strategic advantages.
- [ ] Evaluate player interaction.
- [ ] Collect qualitative gameplay feedback.

### Community Objectives

- [ ] Establish an initial testing community.
- [ ] Collect structured bug reports.
- [ ] Collect documented duel reports.
- [ ] Encourage independent deckbuilding.
- [ ] Encourage constructive criticism.
- [ ] Maintain transparent development updates.

### Exit Criteria

The Public Alpha should provide sufficient
evidence to identify:

- Major technical weaknesses.
- Important unresolved rules interactions.
- Recurring gameplay concerns.
- Potential structural balancing problems.
- Areas requiring further investigation.

Positive feedback alone is not sufficient
to establish successful format balance.

---

## 7. Phase 4 — Format Evaluation

**Status:** Planned

This phase focuses on analysing the evidence
collected during the Public Alpha.

The initial ruleset should be evaluated
against its original design objectives.

### Evaluation Areas

| Area | Central Question |
|---|---|
| Execution Complexity | Are summoning sequences meaningfully shorter? |
| Decision Complexity | Does SP management create meaningful choices? |
| Strategic Uncertainty | Does gameplay encourage adaptation? |
| Mechanical Diversity | Do existing summoning mechanics remain viable? |
| Interaction | Do players receive meaningful opportunities to respond? |
| Balance | Do particular strategies gain disproportionate advantages? |
| Accessibility | Is the ruleset understandable and practical? |

### Potential Development Actions

- [ ] Resolve outstanding rules questions.
- [ ] Analyse recurring gameplay observations.
- [ ] Compare archetype performance.
- [ ] Investigate structural balancing concerns.
- [ ] Evaluate the five-SP baseline.
- [ ] Evaluate the weighted cost classification.
- [ ] Evaluate turn reset behaviour.
- [ ] Improve documentation where necessary.
- [ ] Publish documented design decisions.
- [ ] Validate proposed adjustments through testing.

Changes should be introduced only when
supported by a clear design rationale
and relevant testing evidence.

The original ruleset should remain available
as a documented reference.

---

## 8. Phase 5 — Public Beta

**Status:** Planned

The Public Beta represents a more mature
development stage.

The focus shifts from establishing fundamental
functionality towards consistency, usability
and broader gameplay evaluation.

### Objectives

- [ ] Establish a consolidated ruleset version.
- [ ] Resolve critical known technical defects.
- [ ] Improve installation reliability.
- [ ] Improve software usability.
- [ ] Expand verified card interaction coverage.
- [ ] Expand example deck availability.
- [ ] Expand the strategic Duel Puzzle collection.
- [ ] Establish reliable multiplayer procedures.
- [ ] Conduct broader cross-archetype testing.
- [ ] Improve community contribution workflows.
- [ ] Establish consistent release documentation.

### Potential Features

- Automated gameplay statistics.
- Extended SP expenditure history.
- Improved diagnostic tools.
- Automated player perspective detection.
- Additional platform support.

These features are optional development
candidates rather than confirmed commitments.

Their implementation depends on technical
feasibility and community requirements.

---

## 9. Phase 6 — Stable Release

**Status:** Long-Term Goal

A stable release represents a documented,
reliable and sufficiently tested version
of Project Limit Five.

### Intended Characteristics

- A coherent and accessible ruleset.
- Reliable SP enforcement.
- Consistent handling of supported interactions.
- Documented compatibility requirements.
- Reliable installation and removal procedures.
- Verified private multiplayer functionality.
- Accessible example decks.
- Comprehensive documentation.
- Established community feedback procedures.
- Transparent version management.

A stable release does not imply that
competitive balance has been permanently solved.

Yu-Gi-Oh! continues to evolve through new
cards, mechanics and strategic developments.

Project Limit Five must remain capable of
evaluating these changes.

---

## 10. Strategic Duel Puzzles

Strategic Duel Puzzles represent a planned
educational component of Project Limit Five.

Unlike conventional combination demonstrations,
these puzzles focus on the strategic consequences
of limited summoning resources.

### Planned Puzzle Categories

- SP preservation.
- Summoning order.
- Opportunity costs.
- Chain resolution.
- Simultaneous Special Summons.
- Pendulum Summoning.
- Recovery after disruption.
- Battle Phase interactions.
- Alternative strategic endpoints.

Each published puzzle should contain:

- A clearly defined initial game state.
- A defined objective.
- All relevant cards and resources.
- The applicable ruleset version.
- A verified solution.
- An explanation of the relevant SP decisions.

Where a puzzle is designed to have a unique
solution, alternative solutions must be
investigated before publication.

The objective is to demonstrate strategic
depth through practical gameplay situations.

---

## 11. Example Deck Development

Example decks are intended to provide
accessible starting points for new players
and reproducible testing references.

### Planned Deck Categories

- Fusion-based strategies.
- Ritual-based strategies.
- Synchro-based strategies.
- Xyz-based strategies.
- Pendulum-based strategies.
- Link-based strategies.
- Control strategies.
- Midrange strategies.
- Hybrid strategies.

Example decks should demonstrate different
approaches to SP management.

They are not intended to define an official
competitive metagame.

Where appropriate, both original and
Limit Five-adapted decklists may be provided
for comparative testing.

---

## 12. Long-Term Community Development

Project Limit Five is intended to develop
through practical participation.

Potential long-term community activities include:

- Community deckbuilding.
- Strategic discussions.
- Collaborative rules investigations.
- Community-created Duel Puzzles.
- Structured playtesting events.
- Experimental format tournaments.
- Comparative gameplay studies.
- Community-maintained documentation.

Competitive events should only be considered
once the relevant ruleset and technical
environment are sufficiently established.

---

## 13. Development Priorities

| Priority | Development Area |
|---|---|
| Critical | Correct SP enforcement |
| Critical | Reliable ruleset activation and deactivation |
| Critical | Safe installation and integration |
| High | Rules consistency |
| High | Independent playtesting |
| High | Multiplayer reliability |
| High | Documentation accuracy |
| Medium | Example decks |
| Medium | Strategic Duel Puzzles |
| Medium | Gameplay statistics |
| Low | Automatic SP display perspective |
| Low | Additional operating systems |
| Low | Cosmetic improvements |

Priorities may change as new evidence
becomes available.

Technical reliability and ruleset consistency
take precedence over cosmetic improvements.

---

## 14. Versioning and Development Transparency

Project Limit Five should maintain a documented
development history.

Future releases should identify:

- Software version.
- Applicable ruleset version.
- New features.
- Resolved issues.
- Known limitations.
- Compatibility requirements.
- Relevant ruleset changes.

Software improvements and ruleset modifications
should be distinguished wherever possible.

This allows playtesting results to be associated
with the correct development conditions.

---

## 15. What Project Limit Five Does Not Promise

Project Limit Five does not currently promise:

- Perfect competitive balance.
- Equal viability for every existing archetype.
- Compatibility with every individual card.
- Support for every operating system.
- Compatibility with public EDOPro servers.
- Fixed release dates.
- The elimination of all dominant strategies.
- The elimination of all predetermined combos.

The project establishes a framework for
investigating these challenges rather than
claiming to have already resolved them.

---

## 16. Long-Term Vision

Project Limit Five explores whether a small,
universally applicable ruleset modification
can create a meaningfully different
Yu-Gi-Oh! gameplay experience.

The project seeks to preserve:

- Existing cards.
- Existing summoning mechanics.
- Mechanical diversity.
- Deckbuilding freedom.
- The fundamental identity of Yu-Gi-Oh!

While encouraging:

- Meaningful resource management.
- Strategic adaptation.
- Relevant individual decisions.
- Player interaction.
- Alternative approaches to established strategies.

The long-term objective is not to recreate
the past or reject the evolution of Yu-Gi-Oh!

It is to explore an alternative direction
for its existing mechanical potential.

---

## PROJECT LIMIT FIVE

### Limit Execution Complexity.

### Encourage Decision Complexity.

### Promote Strategic Uncertainty.

**Less Solitaire. More Duel.**

---

[Return to Project Overview](../README.md)

[Read the Rulebook](RULEBOOK.md)

[Read the Design Philosophy](DESIGN_PHILOSOPHY.md)

[Read the Installation Guide](INSTALLATION.md)

[Read the Playtest Guide](PLAYTEST_GUIDE.md)

[Read the FAQ](FAQ.md)

[Read Known Issues](KNOWN_ISSUES.md)
