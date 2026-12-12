# PROJECT LIMIT FIVE

### Less Solitaire. More Duel.

**An alternative Yu-Gi-Oh! ruleset.**

![Development Status](https://img.shields.io/badge/Status-Public%20Alpha-orange)
![Version](https://img.shields.io/badge/Version-0.8.16-blue)
![Platform](https://img.shields.io/badge/Platform-EDOPro-green)
[![Download Public Alpha](https://img.shields.io/badge/Download-Public%20Alpha%20v0.8.16-brightgreen?style=for-the-badge&logo=github)](https://github.com/ghostr4z3r-ST/Project-Limit-Five/releases/tag/v0.8.16-alpha)

---

## Introduction

Project Limit Five is an alternative ruleset for Yu-Gi-Oh! that introduces a new strategic resource: Summoning Points (SP).

Rather than restricting the available card pool, Project Limit Five changes the rules under which existing cards are played.

The objective is to preserve the identity, diversity and mechanical depth of Yu-Gi-Oh! while encouraging more interactive, adaptive and strategically meaningful duels.

Project Limit Five is not intended to replace the official game. It is an alternative way to experience it.

---

## Why Limit Five?

Modern Yu-Gi-Oh! has developed into a highly complex trading card game with an enormous variety of cards, mechanics and strategies.

However, complexity can take different forms.

Executing a long, predetermined combination is fundamentally different from making a difficult strategic decision in response to an evolving game state.

Project Limit Five explores whether limiting the resources available for Special Summoning can shift the balance between these two forms of complexity.

The objective is not to eliminate combos, powerful monsters or modern summoning mechanics.

The objective is to make their use a meaningful strategic decision.

---

## Design Philosophy

Project Limit Five is built around three fundamental design principles.

### 1. Limit Execution Complexity

Reduce excessively long summoning sequences and the reliance on predetermined combo execution.

Powerful combinations remain possible, but their execution requires careful resource allocation.

### 2. Encourage Decision Complexity

Introduce meaningful opportunity costs.

Every Special Summon consumes a limited resource. Players must decide which monsters, effects and strategic options are worth investing in.

The most powerful available play is not necessarily the best play.

### 3. Promote Strategic Uncertainty

Encourage adaptation, interaction and strategic flexibility.

Players should consider not only their immediate objectives, but also potential responses, future developments and alternative lines of play.

---

## Core Rules

Each player receives **5 Summoning Points (SP)** at the beginning of every turn.

Both players have independent SP budgets.

Unused Summoning Points do not carry over to the next turn.

### Summoning Costs

| Summon Type | Classification | SP Cost |
|---|---|---:|
| Normal Summon | All Levels | 0 |
| Tribute Summon | All Levels | 0 |
| Special Summon | Level 1–6 | 1 |
| Special Summon | Level 7 or higher | 2 |
| Xyz Monster | Rank 1–6 | 1 |
| Xyz Monster | Rank 7 or higher | 2 |
| Link Monster | Link-1–2 | 1 |
| Link Monster | Link-3 or higher | 2 |

### Additional Rules

- SP are consumed only when a Special Summon is successful.
- Negated summons do not consume SP.
- Simultaneous Special Summons require sufficient SP for the combined summoning cost.
- SP are not reserved when an effect is activated.
- During Chain resolution, available SP are evaluated when the relevant summon is performed.
- Both players' SP budgets reset at the beginning of every turn.
- Normal and Tribute Summons remain unaffected.
- Existing summoning requirements and card effects remain applicable, subject to the SP restriction.

The complete ruleset and detailed rulings will be provided in the project documentation.

---

## Why Weighted Summoning Costs?

Not every Special Summon represents the same strategic investment.

Lower-Level monsters frequently serve as starters, extenders or materials for additional summons, while higher-Level monsters often represent more powerful strategic endpoints.

The weighted SP system is designed to reflect this distinction without individually assigning costs to thousands of cards.

This classification is a design hypothesis rather than a claim that every higher-Level monster is stronger than every lower-Level monster.

Its effectiveness will be evaluated through playtesting.

---

## A Simple Example

A player begins their turn with 5 SP.

| Action | Cost | Remaining SP |
|---|---:|---:|
| Normal Summon a Level 4 monster | 0 | 5 |
| Special Summon a Level 4 monster | 1 | 4 |
| Special Summon a Link-2 monster | 1 | 3 |
| Special Summon a Level 8 monster | 2 | 1 |

The player now has one remaining Summoning Point.

Instead of automatically continuing a combination, the player must decide whether to spend the remaining SP or preserve it for a potential opportunity later in the turn.

This introduces an additional strategic dimension without removing the existing summoning mechanics.

---

## What Project Limit Five Is

- An alternative ruleset for Yu-Gi-Oh!
- A resource-based approach to Special Summoning.
- An experiment in strategic game design.
- A format designed to preserve access to the existing card pool.
- A community-driven playtesting project.

## What Project Limit Five Is Not

- A replacement for official Yu-Gi-Oh!
- A traditional retro format.
- A custom banlist.
- A restriction to specific summoning mechanics.
- A claim that modern Yu-Gi-Oh! is inherently bad.
- A finished or fully balanced competitive format.

---

## Technical Implementation

Project Limit Five is being developed as an optional extension for Project Ignis EDOPro.

The implementation does not require a separate fork of the EDOPro client.

The current implementation includes:

- Summoning Point rules engine.
- Weighted Special Summoning costs.
- Automatic SP reset and tracking.
- Real-time SP overlay.
- Dedicated Limit Five Control Center.
- Local and network play functionality.
- Configurable EDOPro installation directory.
- Persistent configuration.
- Manual player perspective adjustment.

The technical implementation exists to make the alternative ruleset accessible and playable.

The ruleset itself is the central focus of the project.

---

## Development Status

**Current development version: 0.8.16**

**Current phase: Public Alpha Preparation**

The core ruleset has been implemented and tested in a range of controlled gameplay scenarios.

The next major milestone is the release of a publicly accessible Alpha version.

The Alpha will focus on:

- Technical stability.
- Rules consistency.
- Accessibility.
- Archetype diversity.
- Strategic resource management.
- Going-first and going-second balance.
- Player interaction.
- Community feedback.

The current version is not considered a finished competitive format.

---

## Getting Started

Project Limit Five is now available for public playtesting.

### Download

[Download Project Limit Five v0.8.16 Public Alpha](https://github.com/ghostr4z3r-ST/Project-Limit-Five/releases/tag/v0.8.16-alpha)

### Installation

1. Download the Windows release package.
2. Extract the ZIP archive.
3. Launch the Project Limit Five Control Center.
4. Select your existing EDOPro installation directory.
5. Follow the installation instructions.
6. Activate Project Limit Five and start playing.

An existing EDOPro installation is required.

For detailed instructions, see the
[Installation Guide](docs/INSTALLATION.md).

### Public Alpha

Project Limit Five is currently available as an
experimental Public Alpha.

Community playtesting, constructive criticism,
strategic discoveries and bug reports are welcome.

Help us explore a different way to play Yu-Gi-Oh!

**Less Solitaire. More Duel.**

---

## Community and Playtesting

Project Limit Five is intended to evolve through practical testing, constructive criticism and community participation.

Feedback is particularly valuable in the following areas:

- Unexpected card interactions.
- Rules inconsistencies.
- Technical issues.
- Archetype performance.
- Strategic diversity.
- Potential balancing problems.
- Overall gameplay experience.

Players are encouraged to test their existing decks, experiment with alternative strategies and challenge the underlying design assumptions.

The objective is not to prove that the initial ruleset is perfect.

The objective is to discover what works, what does not, and why.

---

## Roadmap

### Phase 1 — Concept and Prototype

- [x] Define the core ruleset.
- [x] Establish the design philosophy.
- [x] Implement the SP system.
- [x] Implement weighted summoning costs.
- [x] Develop the SP overlay.
- [x] Develop the Control Center.
- [x] Implement configurable installation paths.
- [x] Establish a public project repository.

### Phase 2 — Public Alpha

- [ ] Publish the complete ruleset.
- [ ] Publish installation instructions.
- [ ] Prepare the public Windows release.
- [ ] Provide example decks.
- [ ] Provide a structured playtesting guide.
- [ ] Collect community feedback.
- [ ] Investigate technical and gameplay issues.

### Phase 3 — Evaluation and Development

- [ ] Evaluate archetype performance.
- [ ] Investigate competitive balance.
- [ ] Analyse summoning cost distribution.
- [ ] Develop strategic Duel Puzzles.
- [ ] Refine rules and documentation.
- [ ] Evaluate potential format adjustments.

---

## Disclaimer

Project Limit Five is an independent, unofficial and non-commercial fan project.

It is not affiliated with, endorsed by or sponsored by KONAMI or the Project Ignis development team.

Yu-Gi-Oh! and its associated intellectual property belong to their respective rights holders.

---

## PROJECT LIMIT FIVE

**Limit Execution Complexity.**

**Encourage Decision Complexity.**

**Promote Strategic Uncertainty.**

### Less Solitaire. More Duel.
