# Project Limit Five — Rulebook

**Ruleset Version:** 0.8.16  
**Status:** Pre-Alpha  
**Classification:** Alternative Yu-Gi-Oh! Ruleset

> Less Solitaire. More Duel.

---

## 1. Scope

Project Limit Five introduces an additional resource system
to the existing Yu-Gi-Oh! ruleset.

This resource is called Summoning Points (SP).

Unless explicitly modified by this document, the existing
rules of Yu-Gi-Oh! remain applicable.

Project Limit Five does not introduce its own card pool
or mandatory Forbidden & Limited List.

Players may apply the ruleset to an agreed card pool
and Forbidden & Limited List.

---

## 2. Summoning Points (SP)

### 2.1 Definition

Summoning Points are a limited resource used to perform
Special Summons.

Each player possesses an independent SP budget.

### 2.2 Maximum Budget

Each player receives 5 SP at the beginning of every turn.

### 2.3 Turn Reset

At the beginning of every turn, both players' SP budgets
are reset to 5.

This applies regardless of which player controls the turn.

If the Draw Phase is skipped, the reset still occurs
at the beginning of the first applicable phase.

### 2.4 Unused Summoning Points

Unused SP do not carry over to subsequent turns.

### 2.5 Independent Resources

A player's Special Summons do not consume the other
player's Summoning Points.

SP cannot be transferred between players.

---

## 3. Summoning Costs

Special Summons consume SP according to the classification
of the summoned monster.

### 3.1 Monsters with Levels

| Monster Level | SP Cost |
|---|---:|
| Level 1–6 | 1 SP |
| Level 7 or higher | 2 SP |

### 3.2 Xyz Monsters

| Monster Rank | SP Cost |
|---|---:|
| Rank 1–6 | 1 SP |
| Rank 7 or higher | 2 SP |

### 3.3 Link Monsters

| Link Rating | SP Cost |
|---|---:|
| Link-1 | 1 SP |
| Link-2 | 1 SP |
| Link-3 or higher | 2 SP |

### 3.4 Normal and Tribute Summons

Normal Summons and Tribute Summons do not consume SP.

Normal Sets and Flip Summons do not consume SP.

All existing restrictions concerning these actions
remain applicable.

### 3.5 Summoning Methods

The SP system applies to all forms of Special Summoning,
including:

- Fusion Summons
- Ritual Summons
- Synchro Summons
- Xyz Summons
- Pendulum Summons
- Link Summons
- Special Summons performed by card effects
- Special Summons performed by summoning procedures
- Special Summons of Tokens

The summoning method does not independently determine
the SP cost.

The cost is determined by the classification of the
monster being summoned.

### 3.6 Summoning Location

The location from which a monster is Special Summoned
does not change its SP cost.

This includes Special Summons from:

- The hand
- The Main Deck
- The Extra Deck
- The Graveyard
- Banishment

A previously summoned monster does not become exempt
from SP costs when Special Summoned again.

---

## 4. Consumption of Summoning Points

### 4.1 Successful Summons

SP are consumed only when a Special Summon is successful.

### 4.2 Negated Summons

If a Special Summon is negated, no SP are consumed
for that summon.

### 4.3 Negated Effects

If a card or effect that would perform a Special Summon
is negated and no summon occurs, no SP are consumed.

### 4.4 Subsequent Removal

If a monster is successfully Special Summoned and is
subsequently destroyed, banished, returned to the hand
or otherwise removed from the field, its SP cost is
not refunded.

### 4.5 Repeated Special Summons

Every successful Special Summon is evaluated separately.

Special Summoning the same monster multiple times
during a turn consumes SP each time.

### 4.6 Insufficient Summoning Points

A Special Summon cannot be successfully performed
if its required SP cost exceeds the available budget.

A player's SP budget cannot become negative.

### 4.7 Zero Summoning Points

A player with 0 SP cannot perform additional
Special Summons during the current turn.

Other legal game actions remain available.

---

## 5. Simultaneous Special Summons

### 5.1 Combined Cost

When multiple monsters are Special Summoned
simultaneously, their individual SP costs are added together.

The total cost must not exceed the player's available SP.

### 5.2 Mandatory Summoning Groups

If an effect requires a fixed number of monsters to be
Special Summoned simultaneously, the player must have
sufficient SP for the complete mandatory group.

The group cannot be arbitrarily reduced to bypass
the SP restriction.

Existing activation requirements, including available
Monster Zones, remain applicable.

### 5.3 Variable Summoning Groups

If an effect or summoning procedure permits the player
to choose the number of monsters being summoned,
the selected group must remain within the available
SP budget.

All existing selection requirements remain applicable.

### 5.4 Example — Scapegoat

Scapegoat Special Summons four Level 1 Sheep Tokens.

| Monster | SP Cost |
|---|---:|
| Sheep Token 1 | 1 |
| Sheep Token 2 | 1 |
| Sheep Token 3 | 1 |
| Sheep Token 4 | 1 |
| **Total** | **4** |

A player requires at least 4 SP to perform the
complete summon.

The player cannot choose to summon only three Sheep
Tokens to reduce the SP cost.

---

## 6. Chains and Effect Resolution

### 6.1 No SP Reservation

Activating a card or effect does not reserve or
immediately consume Summoning Points.

SP consumption occurs only when a Special Summon
is successfully performed.

### 6.2 Chain Resolution Order

Chains continue to resolve according to the existing
rules of Yu-Gi-Oh!, beginning with the highest Chain Link.

Project Limit Five does not change Chain resolution order.

### 6.3 Available Resources

The available SP budget is evaluated when the relevant
Special Summon is performed.

A summon performed by a higher Chain Link may consume
SP that would otherwise have been available to a lower
Chain Link.

### 6.4 Insufficient SP During Resolution

If insufficient SP remain when an effect attempts to
perform a Special Summon, that summon cannot be performed.

The remaining effect resolution follows the applicable
card text and existing game rules.

### 6.5 Activation Legality

The SP system does not generally reserve resources
or prohibit the formation of Chains merely because
their combined potential summoning costs exceed
the available SP budget.

Mandatory summoning groups remain subject to their
specific requirements.

Detailed activation and resolution edge cases will be
evaluated during Alpha testing.

### 6.6 Example — Multiple Revival Effects

A player has 5 SP and activates three revival effects
in the same Chain.

Each effect would Special Summon one Level 8 monster.

| Resolution | SP Cost | Remaining SP |
|---|---:|---:|
| Chain Link 3 | 2 | 3 |
| Chain Link 2 | 2 | 1 |
| Chain Link 1 | Summon cannot be performed | 1 |

The first two summons are successful.

The final summon cannot be performed because only
1 SP remains available.

---

## 7. Pendulum Summoning

Pendulum Summoning remains available under
Project Limit Five.

Each selected monster contributes its individual
SP cost to the total summoning cost.

The selected group must not exceed the available
SP budget.

All existing Pendulum Summoning requirements
remain applicable.

### Example

A player has 5 SP available.

| Selected Monster | SP Cost |
|---|---:|
| Level 4 monster | 1 |
| Level 4 monster | 1 |
| Level 6 monster | 1 |
| Level 8 monster | 2 |
| **Total** | **5** |

This group may be Pendulum Summoned if all other
summoning requirements are satisfied.

Adding another monster would exceed the available
SP budget.

---

## 8. Summoning During the Opponent's Turn

Both players may use their available SP during
either player's turn.

A player is not restricted to spending SP during
their own turn.

Existing timing restrictions and card activation
requirements remain applicable.

### Example

During Player A's turn:

- Player A spends 5 SP.
- Player B spends 2 SP.
- Player A has 0 SP remaining.
- Player B has 3 SP remaining.

At the beginning of Player B's turn, both players'
SP budgets are reset to 5.

---

## 9. Strategic Resource Management

Summoning Points are available throughout the
entire current turn.

Players are not required to spend their full budget.

Preserving SP may allow a player to perform additional
Special Summons during later phases of the same turn,
including summons triggered by an opponent's actions.

However, preserved SP cannot be carried over into
the next turn.

### Example — Blue-Eyes Jet Dragon

A player has 2 SP remaining during their turn.

Instead of performing another Special Summon during
Main Phase 1, the player preserves those points.

If the conditions for the Special Summon of
Blue-Eyes Jet Dragon are met during the Battle Phase,
the player can spend the remaining 2 SP to summon it.

Had the player exhausted their SP budget earlier,
that Special Summon would no longer be available.

This illustrates the opportunity cost introduced
by the SP system.

---

## 10. Complete Turn Example

A player begins their turn with 5 SP.

| Action | SP Cost | Remaining SP |
|---|---:|---:|
| Start of turn | 0 | 5 |
| Attempt to revive a Level 8 monster; summon negated | 0 | 5 |
| Ritual Summon a Level 8 monster | 2 | 3 |
| Normal Summon a Level 4 monster | 0 | 3 |
| Link Summon a Link-1 monster | 1 | 2 |
| Fusion Summon a Level 12 monster | 2 | 0 |

The player has exhausted their SP budget.

Additional Special Summons cannot be performed
during the current turn.

Other legal game actions remain available.

At the beginning of the next turn, both players
receive a new budget of 5 SP.

---

## 11. Physical Play

Project Limit Five is a ruleset rather than an
exclusively digital game mode.

Players may track their Summoning Points using:

- Dice
- Counters
- Written records
- Digital counters

Both players should be able to verify the current
SP budgets throughout the duel.

Each successful Special Summon should be recorded
immediately.

At the beginning of every turn, both players
reset their counters to 5.

---

## 12. Digital Implementation

Project Limit Five is being implemented as an optional
extension for Project Ignis EDOPro.

The implementation provides automated SP tracking
and enforcement of the additional summoning restrictions.

A dedicated overlay displays the available SP
for both players.

The current implementation uses manual player
perspective adjustment.

Technical limitations or implementation errors do not
automatically constitute changes to the intended ruleset.

Any discrepancy between the documented rules and
observed software behaviour should be reported.

---

## 13. Unresolved Rulings and Edge Cases

Project Limit Five is currently under development.

Yu-Gi-Oh! contains a large number of complex card
interactions and exceptional summoning procedures.

Not every possible interaction has been independently
verified.

Unresolved cases should be documented and investigated
during Alpha testing.

Potential areas of investigation include:

- Unusual monster classifications
- Effects that summon monsters to the opponent's field
- Complex mandatory summoning effects
- Multi-stage effect resolution
- Exceptional summoning procedures
- Interactions involving modified monster characteristics

Unresolved cases must not be interpreted as confirmed
rulings until they have been reviewed.

---

## 14. Ruleset Development

The initial values of 5 SP and the weighted summoning
costs represent the current design baseline.

Their effectiveness will be evaluated through
structured playtesting and community feedback.

Potential future adjustments will be documented
and associated with the relevant ruleset version.

The objective is to preserve the identity and
mechanical diversity of Yu-Gi-Oh! while introducing
meaningful strategic resource management.

---

## Quick Reference

| Rule | Value |
|---|---|
| SP per player | 5 |
| Reset | Both players, every turn |
| Carryover | None |
| Level 1–6 | 1 SP |
| Level 7+ | 2 SP |
| Rank 1–6 | 1 SP |
| Rank 7+ | 2 SP |
| Link-1–2 | 1 SP |
| Link-3+ | 2 SP |
| Normal Summon | 0 SP |
| Tribute Summon | 0 SP |
| Flip Summon | 0 SP |
| Negated Special Summon | 0 SP |
| Simultaneous Summons | Combined cost |
| SP reservation | None |

---

## PROJECT LIMIT FIVE

**Limit Execution Complexity.**

**Encourage Decision Complexity.**

**Promote Strategic Uncertainty.**

### Less Solitaire. More Duel.

[Return to Project Overview](../README.md)
