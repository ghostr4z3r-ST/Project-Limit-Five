
# PROJECT LIMIT FIVE

### Less Solitaire. More Duel.

**A new way to experience modern Yu-Gi-Oh!**

![Status](https://img.shields.io/badge/Status-Public%20Alpha-orange)
![Version](https://img.shields.io/badge/Version-0.8.17-blue)
![Platform](https://img.shields.io/badge/Platform-EDOPro-green)

[Download Public Alpha](https://github.com/ghostr4z3r-ST/Project-Limit-Five/releases/tag/v0.8.16-alpha) • [Latest Hotfix](https://github.com/ghostr4z3r-ST/Project-Limit-Five/releases/tag/v0.8.17) • [Report an Issue](https://github.com/ghostr4z3r-ST/Project-Limit-Five/issues/new/choose)

---

## What is Project Limit Five?

Project Limit Five is an alternative Yu-Gi-Oh! ruleset that introduces a strategic resource called **Summoning Points (SP)**.

Instead of removing modern summoning mechanics, restricting individual archetypes or introducing a custom card pool, Limit Five regulates how much Special Summoning a player can perform within a single turn.

Powerful monsters, complex strategies and modern card interactions remain part of the game.

The difference is that players must decide when and how to use them.

> Five SP are not an action limit. They are a resource for Special Summoning.

---

## Download and Play

Project Limit Five is already available for public playtesting through Project Ignis EDOPro.

| Download | Description |
|---|---|
| [v0.8.16 — Windows Public Alpha](https://github.com/ghostr4z3r-ST/Project-Limit-Five/releases/tag/v0.8.16-alpha) | Base installation with Control Center and SP overlay |
| [v0.8.17 — Hotfix](https://github.com/ghostr4z3r-ST/Project-Limit-Five/releases/tag/v0.8.17) | Latest rules engine correction. Requires v0.8.16. |
| [All Releases](https://github.com/ghostr4z3r-ST/Project-Limit-Five/releases) | Complete release history |

### Getting Started

1. Download and extract the v0.8.16 Windows release.
2. Launch the Limit Five Control Center.
3. Select your existing EDOPro installation directory.
4. Close EDOPro and the Control Center after installation.
5. Apply the v0.8.17 hotfix to your EDOPro installation directory.
6. Activate Limit Five through the Control Center and start an intended local or private duel.

If the Control Center reinstalls the original scripts, reapply the hotfix before playing.

Both players should use matching versions when testing private multiplayer duels.

**An existing EDOPro installation is required.**

See the [Installation Guide](docs/INSTALLATION.md) for additional information.

---

## The Core Rules

Both players receive **5 Summoning Points at the beginning of every turn.**

Each player has an independent SP budget, including during the opponent's turn.

### Summoning Costs

| Summon type | Classification | SP Cost |
|---|---|---:|
| Normal Summon | All Levels | 0 |
| Tribute Summon | All Levels | 0 |
| Flip Summon | All Levels | 0 |
| Special Summon | Level 1–6 | 1 |
| Special Summon | Level 7+ | 2 |
| Xyz Monster | Rank 1–6 | 1 |
| Xyz Monster | Rank 7+ | 2 |
| Link Monster | Link-1–2 | 1 |
| Link Monster | Link-3+ | 2 |

### Additional Rules

- SP are consumed only by successful Special Summons.
- Negated summons do not consume SP.
- Simultaneous Special Summons require sufficient SP for their combined cost.
- Mandatory summon groups must satisfy their full required cost.
- SP are not reserved when an effect is activated.
- During Chain resolution, available SP are evaluated when the relevant summon is performed.
- Unused SP do not carry over to subsequent turns.
- Existing card effects and summoning requirements remain applicable, subject to the SP restriction.

### What does not consume SP?

- Drawing cards
- Searching cards
- Activating Spells and Traps
- Activating monster effects
- Preparing resources in the Graveyard
- Normal Summoning
- Attacking
- Negating or interrupting opposing effects

A player with zero remaining SP can still perform all otherwise legal actions that do not require a Special Summon.

---

## A Simple Example

A player begins their turn with 5 SP.

| Action | Cost | Remaining SP |
|---|---:|---:|
| Normal Summon a Level 4 monster | 0 | 5 |
| Special Summon a Level 4 monster | 1 | 4 |
| Link Summon a Link-2 monster | 1 | 3 |
| Special Summon a Level 8 monster | 2 | 1 |

The player still has one SP available.

They can continue searching, drawing, activating effects and preparing resources without consuming it.

The remaining decision is whether another Special Summon is worth the investment.

---

## Why Limit Five?

Modern Yu-Gi-Oh! offers an enormous variety of strategies, mechanics and card interactions.

However, executing a predetermined combination is fundamentally different from making a difficult strategic decision in response to an evolving game state.

Project Limit Five explores whether a limited summoning resource can shift the balance between these two forms of complexity.

### 1. Limit Execution Complexity

Reduce excessively long summoning sequences without removing modern summoning mechanics or eliminating powerful combinations.

### 2. Encourage Decision Complexity

Introduce meaningful opportunity costs.

Players must decide which monsters, effects and strategic options are worth investing in.

### 3. Promote Strategic Uncertainty

Encourage interaction, adaptation, resource management and strategic decisions across multiple turns.

The strongest available play is not necessarily the best play.

---

## Why Weighted Summoning Costs?

Not every Special Summon represents the same strategic investment.

Lower-Level monsters often function as starters, extenders or materials. Higher-Level monsters frequently represent strategic endpoints.

Weighted costs allow players to distribute their SP across different summoning strategies.

This classification is a design hypothesis, not a claim that every higher-Level monster is stronger than every lower-Level monster.

Its effectiveness must be evaluated through practical playtesting.

---

## What Does Limit Five Change?

Limit Five does not aim to prevent powerful boards from existing.

It aims to regulate how quickly they can be established.

A powerful board developed over multiple turns creates opportunities for opponents to respond, adapt and recover.

The project investigates whether this can increase the importance of:

- Long-term resource management
- Individual card effects
- ATK and DEF values
- Battle Phase decisions
- Extra Deck toolbox strategies
- Comeback opportunities
- Going-second strategies
- Deck-building creativity

These are design objectives, not claims of universally verified balance.

---

## Development and Playtesting

The project is currently in its **Public Alpha testing phase**.

Initial developer testing has demonstrated that different archetypes can continue to perform substantial plays within the five-SP budget.

### Example: Ultimate Blue-Eyes vs. Kashtira

During a developer test duel, Kashtira successfully established extensive Monster Zone restrictions and a powerful field.

The Blue-Eyes player eventually recovered by using high-ATK monsters to stabilize the field and Dragon Tyrant to overcome the opposing board.

The duel also led to the discovery of an SP overflow involving Number 42: Galaxy Tomahawk.

This issue was reproduced through dedicated regression puzzles and corrected in version 0.8.17.

The example illustrates an observed gameplay experience and the development process. It does not establish general archetype balance.

---

## Help Test Project Limit Five

You do not need programming experience to contribute.

**Simply play your favourite decks and report what happens.**

We are particularly interested in:

- Unexpected card interactions
- Incorrectly prevented Special Summons
- SP accounting errors
- Decks that struggle within the budget
- Decks that appear disproportionately powerful
- Going-first and going-second experiences
- Interesting tactical decisions
- Overall enjoyment and duel progression

Positive and negative observations are equally valuable.

### Found an SP Overflow?

The rules engine includes an automatic overflow diagnostic.

If a Special Summon exceeds the available SP budget due to an unhandled interaction, an error message appears in the duel log.

If you encounter this message, please report the situation.

Include:

- Your Limit Five version
- The card or effect involved
- A screenshot of the error
- A replay, if available
- A short description of the situation

[Submit a Bug Report](https://github.com/ghostr4z3r-ST/Project-Limit-Five/issues/new/choose)

Every reproducible bug helps improve the implementation.

### Regression Testing

Technical bugs can be converted into dedicated Duel Puzzles that reproduce specific situations.

These scenarios allow previously discovered issues to be tested again after future updates.

Strategic gameplay puzzles and technical regression tests serve different purposes and will be developed alongside the rules engine.

---

## Technical Implementation

Project Limit Five is implemented as an optional extension for Project Ignis EDOPro.

The current implementation includes:

- Lua-based SP rules engine
- Automatic SP accounting and turn resets
- Weighted summoning restrictions
- Simultaneous group summon handling
- Chain resolution support
- Pendulum Summoning support
- Real-time SP overlay
- Dedicated Control Center
- Configurable EDOPro installation directory
- Local, Host and Guest modes
- Manual SP display perspective adjustment
- Automatic SP overflow diagnostics

No separate EDOPro executable is required.

Independent multiplayer and installation testing remain ongoing development priorities.

Use Limit Five only in intended local or private duels. Disable the ruleset before joining public servers.

---

## Project Status

| Component | Status |
|---|---|
| Core ruleset | Implemented |
| Control Center | Implemented |
| SP overlay | Implemented |
| Windows Public Alpha | Released |
| v0.8.17 Hotfix | Released |
| Developer playtesting | Ongoing |
| Regression testing | Ongoing |
| Community playtesting | Open |
| Competitive balance evaluation | Pending |
| Full source publication | Planned |

Project Limit Five is an experimental ruleset, not a finished competitive format.

---

## Documentation

- [Installation Guide](docs/INSTALLATION.md)
- [Changelog](CHANGELOG.md)
- [Development Documentation](docs/)
- [Contributing](CONTRIBUTING.md)
- [Build Documentation](BUILDING.md)
- [Third-Party Notices](THIRD_PARTY_NOTICES.md)
- [License](LICENSE)
- [GitHub Issues](https://github.com/ghostr4z3r-ST/Project-Limit-Five/issues)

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

