# Project Limit Five — Design Philosophy

**Development Version:** 0.8.16
**Status:** Pre-Alpha

> Less Solitaire. More Duel.

---

## 1. Fundamental Motivation

Yu-Gi-Oh! has evolved significantly throughout its history.

New summoning mechanics, increasingly interconnected
card effects and sophisticated archetypes have created
a game with remarkable mechanical depth.

Project Limit Five does not seek to reverse this evolution.

Instead, it explores whether the existing mechanics
can operate within a different strategic framework.

The central question is:

**Can Yu-Gi-Oh! retain its mechanical complexity while
placing greater emphasis on strategic decision-making
and player interaction?**

Project Limit Five approaches this question through
the introduction of a limited summoning resource.

---

## 2. A Different Approach to Alternative Formats

Alternative formats frequently modify the available
card pool through:

- Historical card pools.
- Alternative Forbidden & Limited Lists.
- Restrictions on specific cards.
- Restrictions on particular summoning mechanics.

These approaches can create enjoyable and distinct
gameplay experiences.

However, Project Limit Five explores a different approach.

Rather than primarily changing which cards players
are allowed to use, it changes the conditions under
which those cards are used.

**The ruleset changes. The card pool remains accessible.**

This allows existing cards, archetypes and mechanics
to be explored within a new strategic environment.

Project Limit Five is therefore designed as a
rules-based alternative format rather than a
card-pool-based alternative format.

---

## 3. Understanding Complexity

Complexity is not a single characteristic.

For the purposes of Project Limit Five, three
dimensions of gameplay are particularly important:

| Dimension | Description |
|---|---|
| Execution Complexity | The complexity involved in performing a sequence of actions. |
| Decision Complexity | The complexity involved in choosing between meaningful alternatives. |
| Strategic Uncertainty | The difficulty of predicting future developments and optimal responses. |

These dimensions are interconnected, but they are
not identical.

A mechanically demanding sequence can involve
relatively few meaningful decisions if its optimal
execution is already established.

Conversely, a situation involving only a few available
actions can require considerable strategic reasoning.

Project Limit Five does not aim to reduce complexity
as a whole.

It aims to change how complexity is distributed.

---

## 4. The Three Design Principles

### 4.1 Limit Execution Complexity

The first principle aims to limit excessively long
summoning sequences.

Modern archetypes frequently contain interconnected
effects that allow players to perform numerous
Special Summons within a single turn.

These sequences can require considerable knowledge
and technical proficiency.

However, once an optimal sequence has been established,
its repeated execution may involve fewer meaningful
decisions than its mechanical length suggests.

The SP system introduces a finite resource that
prevents unrestricted continuation of such sequences.

Combos remain possible.

Players must instead determine which parts of a
combination are worth their available resources.

The objective is not to eliminate combo strategies,
but to introduce meaningful limitations to their
execution.

### 4.2 Encourage Decision Complexity

The second principle introduces opportunity costs.

Every Special Summon consumes a portion of the
player's available Summoning Points.

Spending SP on one monster reduces the resources
available for another.

Players must therefore consider questions such as:

- Which monster provides the greatest strategic value?
- Should I extend my current board?
- Should I prioritise protection or offensive pressure?
- Should I preserve SP for a later phase?
- How might my opponent respond?
- Is an additional summon worth its opportunity cost?

The SP system is intended to make these decisions
relevant throughout the duel.

The strongest available monster is not necessarily
the most valuable investment.

### 4.3 Promote Strategic Uncertainty

The third principle encourages adaptation.

When resources are limited, players may be unable
to execute every available strategic option.

The optimal use of SP can depend on:

- The opponent's strategy.
- Available cards.
- Current field conditions.
- Potential interruptions.
- Remaining resources.
- The current phase of the turn.

The same opening hand may therefore lead to
different decisions under different circumstances.

Project Limit Five aims to encourage players to
evaluate the evolving game state rather than
relying exclusively on predetermined sequences.

Strategic uncertainty does not mean introducing
additional randomness.

It means increasing the relevance of decisions
whose optimal outcomes depend on changing
circumstances.

---

## 5. Why Summoning Points?

Special Summoning is a central mechanic connecting
many different Yu-Gi-Oh! strategies.

Fusion, Ritual, Synchro, Xyz, Pendulum and Link
Summoning all operate within this broader category.

Rather than introducing separate restrictions for
each mechanic, Project Limit Five establishes a
shared resource system.

Summoning Points provide:

- A transparent resource budget.
- A common framework across summoning mechanics.
- Predictable resource consumption.
- Meaningful opportunity costs.
- A restriction that does not require individual
  adjustments to thousands of cards.

The system is intended to be simple to understand
while allowing complex strategic applications.

---

## 6. Why Five Summoning Points?

Five SP represent the initial design baseline.

The budget is intended to provide sufficient freedom
for meaningful combinations while limiting the
ability to establish multiple powerful monsters
through extended summoning sequences.

For example, a player may allocate five SP in
different ways:

| Resource Allocation | Total Cost |
|---|---:|
| Five low-cost monsters | 5 SP |
| Three low-cost monsters and one high-cost monster | 5 SP |
| One low-cost monster and two high-cost monsters | 5 SP |

These examples describe resource allocations,
not guaranteed legal summoning sequences.

Existing material requirements and summoning
conditions remain applicable.

The value of five SP is not presented as a
mathematically proven optimal balance point.

It is a deliberately selected starting point
that will be evaluated through practical testing.

---

## 7. Why Weighted Summoning Costs?

A simple numerical summon limit would treat every
Special Summon as an equivalent investment.

However, Special Summoned monsters frequently
perform different strategic roles.

Some monsters primarily function as:

- Starters.
- Extenders.
- Searchers.
- Summoning materials.
- Intermediate combo components.

Others frequently function as:

- Boss monsters.
- Disruption tools.
- Defensive endpoints.
- Offensive threats.
- Persistent sources of advantage.

Higher Levels, Ranks and Link Ratings often
correspond to monsters intended to represent
more substantial strategic investments.

Project Limit Five uses these existing monster
classifications as a generalised cost framework.

| Classification | SP Cost |
|---|---:|
| Level 1–6 | 1 SP |
| Level 7+ | 2 SP |
| Rank 1–6 | 1 SP |
| Rank 7+ | 2 SP |
| Link-1–2 | 1 SP |
| Link-3+ | 2 SP |

This classification does not assume that every
higher-Level monster is more powerful than every
lower-Level monster.

Individual exceptions are inevitable.

The weighted system represents a compromise between
individual card balancing and universal simplicity.

Its effectiveness remains a subject of playtesting.

---

## 8. Why Normal Summoning Remains Unrestricted

Normal Summoning already operates under established
limitations within the existing ruleset.

Project Limit Five does not introduce additional
SP costs for Normal or Tribute Summons.

This preserves the existing role of Normal Summoning
and avoids unnecessarily restricting strategies
that rely less heavily on Special Summoning.

It may also increase the relative strategic value
of Normal Summoning and Tribute Summoning.

Whether this produces desirable outcomes across
different archetypes will be evaluated during
playtesting.

---

## 9. Why Both Players Receive SP Every Turn

Player interaction should not be limited to the
turn player's actions.

Many Yu-Gi-Oh! strategies rely on Special Summoning
during the opponent's turn.

Providing both players with independent SP budgets
allows these strategies to remain available.

Both budgets reset at the beginning of every turn.

This ensures that each player has access to a
fresh resource budget during both offensive and
defensive gameplay.

However, the system does not guarantee equal
strategic opportunities.

The actual balance between going first and going
second remains an important subject of evaluation.

---

## 10. Why SP Do Not Carry Over

Allowing unused SP to accumulate would introduce
the possibility of resource stockpiling.

A player could potentially avoid Special Summoning
for several turns before performing an exceptionally
large summoning sequence.

This would conflict with the intended limitation
of execution complexity.

Project Limit Five therefore treats SP as a
turn-specific resource.

Preserving SP remains strategically relevant
within the current turn, but does not increase
future summoning budgets.

---

## 11. Why Only Successful Summons Consume SP

Summoning Points represent successfully performed
Special Summons.

They are not activation costs.

If a summon is negated or an effect fails to
perform a Special Summon, no SP are consumed
for that unsuccessful summon.

This distinction prevents the resource system
from automatically imposing an additional penalty
on every interrupted summoning attempt.

However, successfully summoned monsters do not
refund their SP costs when subsequently removed
from the field.

This preserves the importance of interaction
without allowing unlimited resource recycling.

---

## 12. Preserving Mechanical Diversity

Project Limit Five does not seek to remove
modern summoning mechanics.

All existing summoning methods remain available
under the additional SP restriction.

The intention is to encourage players to explore
how different mechanics can be combined efficiently.

A Fusion-based strategy may approach its resource
budget differently from a Link-based strategy.

A Ritual strategy may require different resource
allocation from a Pendulum strategy.

These differences are not considered problems
by default.

They are part of the mechanical diversity that
Project Limit Five seeks to preserve.

Whether individual mechanics are disproportionately
affected must be investigated through playtesting.

---

## 13. Deckbuilding as Resource Optimisation

The introduction of Summoning Points creates
an additional consideration during deck construction.

Players must evaluate not only whether a card
contributes to a combination, but also how much
of the available summoning budget that combination
requires.

Potential considerations include:

- Resource-efficient summoning sequences.
- Flexible strategic endpoints.
- Alternative lines of play.
- Monsters that provide value without additional summons.
- Recovery options.
- Interaction during the opponent's turn.
- The opportunity cost of individual summons.

Previously established deckbuilding assumptions
may change under the alternative ruleset.

Cards that are inefficient in the official format
may become strategically relevant.

Conversely, some established strategies may lose
part of their effectiveness.

These are potential outcomes, not confirmed
balancing results.

---

## 14. Interaction and Board Development

One of the intended effects of Project Limit Five
is to reduce the ability to establish extensive
boards through uninterrupted summoning sequences.

A limited SP budget may require players to choose
between different forms of board development.

For example:

- Multiple smaller monsters.
- A single powerful boss monster with supporting cards.
- Defensive interaction.
- Offensive pressure.
- Preserved resources for later phases.

The objective is to encourage meaningful trade-offs
rather than universally optimal board configurations.

However, a summoning restriction alone does not
guarantee balanced or interactive gameplay.

Powerful low-cost monsters, efficient engines and
strategies that require few Special Summons may
retain significant advantages.

These possibilities must be investigated rather
than dismissed.

---

## 15. Design Hypotheses

Project Limit Five is built around several
testable hypotheses.

| Hypothesis | Expected Effect |
|---|---|
| H1 | Shorter Special Summoning sequences. |
| H2 | Greater importance of individual summoning decisions. |
| H3 | Reduced average complexity of established opening boards. |
| H4 | Increased relevance of resource-efficient strategies. |
| H5 | Greater strategic relevance of preserving SP. |
| H6 | Increased adaptation to changing game states. |
| H7 | Greater opportunities for interaction across multiple turns. |

These hypotheses represent intended outcomes.

They must not be interpreted as scientifically
established results.

The Public Alpha exists to evaluate them.

---

## 16. Potential Risks

Every modification to an established ruleset
can introduce unintended consequences.

Potential risks include:

- Disproportionate advantages for low-summon strategies.
- Excessive restrictions on material-intensive mechanics.
- Increased relative strength of floodgates.
- Increased relative strength of certain hand traps.
- New resource-efficient dominant strategies.
- Unintended advantages for going first.
- Reduced effectiveness of particular archetypes.
- Excessively defensive or prolonged duels.

Project Limit Five does not assume that these
risks will automatically resolve themselves.

Identifying unintended consequences is a central
objective of the Public Alpha.

---

## 17. Evaluation Through Playtesting

The project will evaluate both quantitative
and qualitative gameplay characteristics.

Potential quantitative measurements include:

- Special Summons per turn.
- SP expenditure per player.
- Average turn duration.
- Average duel duration.
- Going-first and going-second win rates.
- Archetype performance.
- Frequency of unused SP.
- Frequency of summons prevented by insufficient SP.

Qualitative evaluation may include:

- Perceived strategic freedom.
- Relevance of individual decisions.
- Quality of player interaction.
- Perceived fairness.
- Enjoyment.
- Diversity of viable strategic approaches.

Meaningful conclusions require sufficient data,
consistent testing conditions and transparent
documentation.

The project welcomes results that challenge
its initial design assumptions.

---

## 18. Community-Driven Development

Project Limit Five is not intended to establish
its initial ruleset as an unquestionable solution.

The project provides a functional framework
that can be tested, criticised and refined.

Constructive criticism is essential.

Community participation can help identify:

- Unanticipated card interactions.
- Strategic exploits.
- Technical limitations.
- Balancing problems.
- Alternative design approaches.
- Opportunities for improvement.

Future adjustments should be based on documented
observations and reasoned evaluation.

The objective is not to defend every initial
design decision.

The objective is to develop a coherent and
enjoyable alternative ruleset.

---

## 19. The Long-Term Vision

Project Limit Five explores whether a relatively
small modification to the existing ruleset can
produce meaningful changes in gameplay.

The project seeks to preserve the identity of
Yu-Gi-Oh! while encouraging a different distribution
of complexity.

Mechanical knowledge remains important.

Deckbuilding remains important.

Combos remain important.

But the allocation of limited resources should
become an additional strategic consideration.

The ultimate objective is not fewer possibilities.

It is more meaningful choices between them.

---

## PROJECT LIMIT FIVE

### Limit Execution Complexity.

### Encourage Decision Complexity.

### Promote Strategic Uncertainty.

**Less Solitaire. More Duel.**

---

[Return to Project Overview](../README.md)

[Read the Rulebook](RULEBOOK.md)
