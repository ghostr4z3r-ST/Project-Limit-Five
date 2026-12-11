# Project Limit Five — Known Issues and Limitations

**Development Version:** 0.8.16  
**Status:** Pre-Alpha

> Less Solitaire. More Duel.

---

## 1. Purpose

This document provides an overview of known
limitations, unresolved questions and areas
requiring further investigation.

Project Limit Five is currently an experimental
alternative ruleset with a functional digital
implementation.

The existence of documented limitations does
not necessarily prevent public playtesting.

Transparency is an essential part of the
development process.

---

## 2. Status Classification

| Status | Description |
|---|---|
| Known Limitation | A confirmed limitation of the current implementation. |
| Pending Validation | A function requiring additional independent testing. |
| Open Ruling | A rules interaction requiring clarification. |
| Design Risk | A potential unintended gameplay consequence. |
| Deferred | A feature intentionally postponed. |

Potential issues should not be presented as
confirmed defects without supporting evidence.

---

## 3. Known Technical Limitations

### KI-001 — Manual SP Display Perspective

**Status:** Known Limitation  
**Priority:** Low  
**Affected Component:** Control Center / SP Overlay

The current implementation does not automatically
identify the local player's perspective.

By default, the SP displays follow the internal
player order rather than the local player's
visual perspective.

#### Workaround

Use the following Control Center option:

**Opponent went first / Swap SP displays**

- Unchecked when you go first.
- Checked when your opponent goes first.

Configure this option at the beginning of each duel.

Do not change the setting when the turn changes.

#### Gameplay Impact

None on the underlying ruleset.

The limitation affects only the visual assignment
of the SP displays.

Automatic perspective detection has been investigated
but is currently deferred in favour of a reliable
manual solution.

---

### KI-002 — Windows Platform Support

**Status:** Known Limitation  
**Priority:** Low  
**Affected Component:** Distribution

The initial public software release targets Windows.

Compatibility with Linux, macOS and other operating
systems has not been established.

The underlying ruleset remains platform-independent.

Physical play does not require the digital
implementation.

---

### KI-003 — EDOPro Directory Permissions

**Status:** Pending Validation  
**Priority:** Medium  
**Affected Component:** Installation

Project Limit Five requires write access to
the selected EDOPro installation directory.

Installations located in protected Windows
directories may require additional permissions.

The behaviour of the installer under restricted
directory permissions requires further validation.

#### Recommended Workaround

Use an EDOPro installation directory that is
writable by the current Windows user.

Administrator privileges should not be required
for normal operation in a user-writable directory.

Do not disable operating system security features
to bypass permission restrictions.

---

### KI-004 — Independent Multiplayer Validation

**Status:** Pending Validation  
**Priority:** High  
**Affected Component:** Host / Guest

Private multiplayer functionality is implemented.

However, additional independent testing across
different computers and network environments
is required.

Testing should include:

- Host and Guest synchronisation.
- SP display consistency.
- Different starting players.
- Consecutive duels.
- Rematches.
- Interrupted connections.
- Session termination.
- Returning to standard gameplay.

Private multiplayer should currently be treated
as an experimental Alpha feature.

---

### KI-005 — EDOPro Version Compatibility

**Status:** Pending Validation  
**Priority:** Medium  
**Affected Component:** Integration

Project Limit Five is designed as an optional
extension to an existing EDOPro installation.

Compatibility with every historical or future
EDOPro version cannot be guaranteed.

Updates to EDOPro or its scripting environment
may affect the integration.

When reporting an issue, always include the
EDOPro version and Project Limit Five version.

---

### KI-006 — Complete Uninstallation

**Status:** Pending Validation  
**Priority:** Medium  
**Affected Component:** Installation

Disarming Project Limit Five allows users to
return to standard gameplay.

However, disabling the ruleset and completely
removing its installed integration files are
different operations.

A complete and independently verified
uninstallation procedure has not yet been
documented.

---

## 4. Deferred Features

### DF-001 — Automatic Player Perspective Detection

Automatic identification of the local player's
SP display perspective has been investigated
during development.

Experimental approaches introduced additional
technical dependencies without providing
sufficient reliability.

The feature has therefore been postponed.

The current implementation does not require
Scapy or Npcap.

The existing manual perspective adjustment
remains the supported solution.

This feature is not considered a requirement
for the initial Public Alpha.

---

### DF-002 — Additional Operating Systems

Support for operating systems other than
Windows may be investigated in a future
development phase.

No release date or compatibility guarantee
is currently provided.

---

### DF-003 — Extended Playtesting Tools

Additional tools may be considered following
the initial Public Alpha.

Potential features include:

- Automated gameplay statistics.
- Extended duel reports.
- SP expenditure history.
- Dedicated strategic testing scenarios.
- Additional diagnostic tools.

These features are not part of the current
release requirements.

---

## 5. Rules Interactions Requiring Investigation

The Yu-Gi-Oh! card pool contains numerous
exceptional mechanics and complex interactions.

The following areas require additional
verification.

### RI-001 — Summoning to the Opponent's Field

Effects that Special Summon monsters to the
opponent's field require explicit verification
of SP ownership and resource consumption.

Relevant questions include:

- Which player performs the Special Summon?
- Which player's SP budget is evaluated?
- Which player consumes the corresponding SP?

Individual interactions should be evaluated
according to their applicable card text and
existing game rules.

---

### RI-002 — Modified Monster Characteristics

Interactions involving modified Levels, Ranks
or other monster characteristics require
additional clarification.

The project must establish consistent
evaluation rules for exceptional cases.

---

### RI-003 — Unusual Monster Classifications

Certain monsters may possess unusual or
exceptional classifications.

Their interaction with the weighted SP system
requires individual verification where the
general classification rules are insufficient.

---

### RI-004 — Complex Effect Resolution

Some card effects perform multiple actions
within a single resolution.

Further testing is required to verify behaviour
when a Special Summon cannot be performed
because of insufficient SP.

Relevant considerations include:

- Mandatory effect components.
- Sequential effect resolution.
- Simultaneous actions.
- Optional effect components.
- Effects involving multiple summons.

The existing rules of Yu-Gi-Oh! remain
applicable wherever they are not explicitly
modified by Project Limit Five.

---

### RI-005 — Exceptional Activation Requirements

The SP system does not reserve Summoning Points
when an effect is activated.

However, mandatory summoning groups and
exceptional activation requirements may
require additional clarification.

These interactions should be investigated
individually rather than resolved through
unsupported general assumptions.

---

## 6. Potential Design Risks

The following points represent design risks,
not confirmed balancing failures.

### DR-001 — Low-Summon Strategies

Strategies requiring relatively few Special
Summons may gain a structural advantage
under the SP system.

The magnitude of this advantage must be
evaluated through comparative playtesting.

---

### DR-002 — Material-Intensive Strategies

Strategies requiring multiple intermediate
summons may be disproportionately affected.

This may particularly influence certain
Synchro, Link and multi-stage combo strategies.

The project must investigate whether these
strategies can adapt without losing their
fundamental identity.

---

### DR-003 — Floodgates and Persistent Restrictions

Cards that restrict the opponent without
requiring substantial SP expenditure may
gain relative strategic value.

The SP system does not automatically resolve
existing card balance problems.

---

### DR-004 — Hand Trap Efficiency

Interrupting a resource-intensive summoning
sequence may have different consequences
under a limited SP budget.

The relative effectiveness of hand traps
requires further evaluation.

---

### DR-005 — Going-First and Going-Second Balance

Reducing the complexity of opening boards
does not necessarily guarantee improved
going-second performance.

The SP system also restricts the resources
available to players attempting to break
established boards.

Both effects must be investigated.

---

### DR-006 — Resource-Efficient Dominant Strategies

Players may discover highly optimised
strategies that operate efficiently within
the five-SP budget.

The existence of optimised combinations is
not itself considered a design failure.

However, combinations that consistently
undermine strategic diversity or meaningful
interaction require investigation.

---

## 7. Public Alpha Validation Priorities

| Priority | Area |
|---|---|
| High | Rules consistency |
| High | Independent multiplayer testing |
| High | SP tracking and enforcement |
| High | Unexpected card interactions |
| Medium | Installation reliability |
| Medium | EDOPro compatibility |
| Medium | Complete uninstallation |
| Medium | Cross-archetype balance |
| Low | Automatic SP display perspective |
| Low | Additional operating systems |

These priorities may change as new issues
are identified.

---

## 8. Reporting New Issues

New issues should be submitted through
the GitHub Issues section.

Reports should include:

- Project Limit Five version.
- EDOPro version, if applicable.
- Operating system.
- Relevant cards or game state.
- Expected behaviour.
- Observed behaviour.
- Reproduction steps.
- Screenshots, logs or replays where available.

Remove personal information, private network
addresses and session tokens before submitting
supporting files.

Please distinguish between:

- Confirmed technical defects.
- Unexpected rules interactions.
- Balancing observations.
- Feature requests.
- Personal gameplay preferences.

All categories of constructive feedback
are welcome.

---

## 9. Development Policy

Known limitations will be documented openly.

The project does not aim to conceal technical
or conceptual weaknesses.

Issues should be investigated, prioritised
and resolved according to their actual impact
on gameplay and accessibility.

Experimental features that introduce unnecessary
complexity or insufficient reliability may
be postponed or removed.

A reliable manual solution is preferable
to an unreliable automated solution.

---

## PROJECT LIMIT FIVE

**Limit Execution Complexity.**

**Encourage Decision Complexity.**

**Promote Strategic Uncertainty.**

### Less Solitaire. More Duel.

---

[Return to Project Overview](../README.md)

[Read the Rulebook](RULEBOOK.md)

[Read the Design Philosophy](DESIGN_PHILOSOPHY.md)

[Read the Installation Guide](INSTALLATION.md)

[Read the Playtest Guide](PLAYTEST_GUIDE.md)

[Read the FAQ](FAQ.md)
