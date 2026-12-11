# Contributing to Project Limit Five

> Less Solitaire. More Duel.

Thank you for your interest in Project Limit Five.

This project explores an alternative Yu-Gi-Oh!
ruleset through practical gameplay, technical
development and constructive community feedback.

Contributions are welcome from players, developers,
deckbuilders and anyone interested in game design.

You do not need programming experience to make
a valuable contribution.

---

## 1. Core Design Principles

Project Limit Five is guided by three principles:

- Limit Execution Complexity.
- Encourage Decision Complexity.
- Promote Strategic Uncertainty.

Contributions should consider these principles
and their intended effects on gameplay.

However, contributors are encouraged to challenge
existing design assumptions when supported by
reasoned arguments or practical observations.

Agreement with every design decision is not
a requirement for participation.

---

## 2. Ways to Contribute

| Contribution | Description |
|---|---|
| Playtesting | Test the ruleset under practical gameplay conditions. |
| Bug Reporting | Identify reproducible technical defects. |
| Rules Investigation | Examine complex or unresolved card interactions. |
| Balance Analysis | Investigate strategic advantages and disadvantages. |
| Deckbuilding | Develop and evaluate SP-efficient strategies. |
| Duel Puzzles | Create strategic gameplay scenarios. |
| Software Development | Improve the technical implementation. |
| Documentation | Improve accuracy, clarity and accessibility. |
| Translation | Help make the project accessible internationally. |

Every contribution should aim to improve
understanding, reliability or accessibility.

---

## 3. Before Contributing

Please familiarise yourself with the relevant
project documentation:

- [Rulebook](docs/RULEBOOK.md)
- [Design Philosophy](docs/DESIGN_PHILOSOPHY.md)
- [Installation Guide](docs/INSTALLATION.md)
- [Playtest Guide](docs/PLAYTEST_GUIDE.md)
- [FAQ](docs/FAQ.md)
- [Known Issues](docs/KNOWN_ISSUES.md)
- [Development Roadmap](docs/ROADMAP.md)
- [Changelog](CHANGELOG.md)

Before opening a new issue, check whether
the same topic has already been reported.

Existing discussions may contain relevant
information or proposed solutions.

---

## 4. Reporting Technical Bugs

Technical bug reports should contain enough
information to reproduce the observed behaviour.

Please include:

- Project Limit Five version.
- EDOPro version.
- Operating system.
- Local, Host or Guest mode.
- Cards involved.
- Relevant game state.
- Available SP before the action.
- Expected behaviour.
- Observed behaviour.
- Reproduction steps.

Screenshots, logs and replay files may help
identify the underlying problem.

Avoid combining unrelated technical issues
into a single report.

Do not include personal information,
private network addresses or session tokens.

---

## 5. Reporting Rules Questions

The Yu-Gi-Oh! card pool contains numerous
complex and exceptional interactions.

When reporting a rules question, distinguish
between:

- Existing official Yu-Gi-Oh! rules.
- Explicit Project Limit Five modifications.
- Observed software behaviour.
- Your proposed interpretation.

The software implementation does not
automatically establish a correct ruling.

If the implementation contradicts the
documented ruleset, the discrepancy must
be investigated.

Unresolved interactions should remain open
until a consistent interpretation is established.

---

## 6. Providing Balance Feedback

Balance feedback is particularly valuable
when supported by documented gameplay.

Useful information includes:

- Decklists.
- Matchup information.
- Number of duels played.
- Starting player.
- Applicable card pool and banlist.
- Relevant SP expenditure.
- Specific strategic observations.
- Potential balancing concerns.

Distinguish between individual experiences
and broader conclusions.

A single duel may reveal an interesting
interaction, but does not establish the
overall balance of an archetype.

Negative results and unsuccessful strategies
are equally valuable to the development process.

---

## 7. Proposing Ruleset Changes

Ruleset changes should be discussed before
being implemented.

A proposal should explain:

1. The problem being addressed.
2. The current ruleset behaviour.
3. The proposed modification.
4. The intended gameplay effect.
5. Potential unintended consequences.
6. Relevant supporting observations.
7. Possible alternative solutions.

### Evaluation Criteria

Proposed changes should be evaluated according to:

- Ruleset simplicity.
- Strategic depth.
- Mechanical diversity.
- Player interaction.
- Consistency.
- Technical feasibility.
- Accessibility.
- Potential balancing consequences.

A proposed change should not introduce
additional complexity without a clear benefit.

Changes to the SP budget, weighted costs
or resource reset behaviour require particular
consideration because they affect the
fundamental identity of the format.

---

## 8. Software Contributions

Software contributions should preserve the
optional nature of Project Limit Five.

The project currently prioritises integration
with an existing EDOPro installation without
replacing or modifying the original executable.

### Development Principles

- Preserve existing standard gameplay.
- Avoid unnecessary dependencies.
- Maintain transparent SP accounting.
- Keep gameplay enforcement separate from
  visual presentation where practical.
- Prefer reliable solutions over unnecessary
  automation.
- Document changes to existing functionality.
- Avoid introducing unrelated modifications.

### Source Code Changes

When modifying the implementation:

- Keep changes focused on a specific objective.
- Use clear and descriptive identifiers.
- Document non-obvious behaviour.
- Preserve compatibility between components.
- Avoid unrelated formatting changes.
- Update relevant documentation.
- Identify any new dependencies.

The official project terminology is:

**SP — Summoning Points**

New user-facing features and documentation
should consistently use this terminology.

Existing internal identifiers should not be
renamed without considering compatibility
between components.

---

## 9. Testing Software Changes

Changes affecting gameplay should be tested
against the documented ruleset.

Relevant regression tests include:

- Successful Special Summons.
- Negated summons.
- Weighted summoning costs.
- Independent player budgets.
- Turn-based SP resets.
- Simultaneous summons.
- Mandatory summoning groups.
- Pendulum Summoning.
- Chain resolution.
- Special Summoning during the opponent's turn.
- Optional ruleset activation.
- Returning to standard gameplay.

Changes affecting the Control Center should
also consider:

- Installation directory selection.
- Persistent configuration.
- Local, Host and Guest modes.
- Manual SP display perspective.
- Consecutive duels.
- Application termination.

Clearly distinguish between completed tests
and tests that remain pending.

Do not describe untested functionality
as verified.

---

## 10. Pull Request Workflow

Once the project source code and applicable
licence have been published, software contributions
may follow this proposed workflow:

1. Identify or discuss the relevant issue.
2. Fork the repository.
3. Create a dedicated development branch.
4. Implement the proposed changes.
5. Test the affected functionality.
6. Update relevant documentation.
7. Submit a pull request.
8. Participate in the review process.

### Suggested Branch Names

- `fix/sp-accounting`
- `feature/overlay-improvement`
- `docs/rules-clarification`
- `test/pendulum-summoning`
- `feature/installation-improvement`

### Pull Request Information

Each pull request should describe:

- The problem or objective.
- The implemented changes.
- Affected components.
- Completed tests.
- Remaining limitations.
- Potential compatibility concerns.
- Related GitHub issues.

Pull requests may require revisions before
being accepted.

---

## 11. Example Deck Contributions

Community-created example decks are welcome.

Submitted decks should include:

- Deck name.
- Decklist.
- Applicable card pool and banlist.
- Ruleset version.
- General strategic approach.
- Relevant SP-efficient combinations.
- Alternative strategic options.
- Known weaknesses.
- Available playtesting observations.

Example decks do not need to be competitively
optimised.

Decks demonstrating unusual or creative
approaches to resource management may be
particularly valuable.

---

## 12. Strategic Duel Puzzle Contributions

Strategic Duel Puzzles should demonstrate
meaningful decisions involving Summoning Points.

Each proposed puzzle should include:

- Initial game state.
- Current turn and phase.
- Both players' remaining SP.
- Relevant cards in all applicable locations.
- Relevant previous actions.
- Active effects and restrictions.
- Defined objective.
- Intended solution.
- Explanation of the strategic decisions.

Where hidden information is relevant,
its role must be explicitly defined.

### Puzzle Verification

Before publication, puzzles should be checked for:

- Legal card interactions.
- Correct SP accounting.
- Correct effect resolution.
- Reproducible starting conditions.
- Achievability of the stated objective.
- Unintended alternative solutions.

If a puzzle is presented as having a unique
solution, that claim must be investigated
before publication.

The objective is to demonstrate strategic
decision-making rather than simply reproduce
a predetermined combination.

---

## 13. Documentation Contributions

Documentation should remain:

- Accurate.
- Accessible.
- Consistent.
- Transparent.
- Associated with the applicable project version.

Avoid presenting design hypotheses as
established gameplay results.

Distinguish between:

- Implemented functionality.
- Verified functionality.
- Planned features.
- Known limitations.
- Proposed ruleset changes.

English is the primary language of the
public project documentation.

Additional translations may be introduced
as the community develops.

The terminology Summoning Points (SP)
should remain consistent across translations.

---

## 14. Community Conduct

Project Limit Five welcomes constructive
discussion and disagreement.

Contributors are expected to:

- Treat other participants respectfully.
- Discuss arguments rather than personalities.
- Provide evidence where practical.
- Remain open to alternative interpretations.
- Acknowledge uncertainty.
- Correct identified mistakes.
- Respect the work of other contributors.

Harassment, personal attacks, deliberate
misrepresentation and disruptive behaviour
are not acceptable.

Criticism of the project, its implementation
or its design philosophy is welcome.

---

## 15. Development Decisions

Not every contribution or proposal will
necessarily be incorporated into the project.

Development decisions should consider:

- Alignment with the core design principles.
- Available testing evidence.
- Technical reliability.
- Maintenance requirements.
- Ruleset consistency.
- Community accessibility.

Where practical, significant decisions should
be accompanied by an explanation.

The objective is not to preserve every
initial design decision indefinitely.

The objective is to develop a coherent,
reliable and enjoyable alternative ruleset.

---

## 16. Licensing and Third-Party Content

Project Limit Five is an independent,
unofficial and non-commercial fan project.

Contributors must respect applicable
third-party intellectual property rights
and software licences.

Do not submit material that you do not
have permission to distribute.

This includes proprietary game assets,
restricted third-party code and other
unauthorised content.

The project licence and third-party dependency
requirements are currently under review.

Until the applicable licence and contribution
terms have been established, source code
contributions should remain proposals rather
than being merged into the project.

Playtesting, bug reports and design discussions
remain welcome during this preparation phase.

---

## 17. Recognition of Contributions

Meaningful community contributions should
receive appropriate recognition.

Future release notes may acknowledge:

- Bug reporters.
- Playtesters.
- Software contributors.
- Documentation contributors.
- Deck creators.
- Duel Puzzle creators.
- Contributors to rules investigations.

Recognition should respect individual
preferences regarding public attribution.

---

## 18. Final Principle

Project Limit Five is an experiment in
alternative game design.

Successful development requires more than
agreement with its original concept.

It requires testing, criticism, investigation
and the willingness to reconsider assumptions.

Every well-documented observation can help
the project move forward.

---

## PROJECT LIMIT FIVE

### Limit Execution Complexity.

### Encourage Decision Complexity.

### Promote Strategic Uncertainty.

**Less Solitaire. More Duel.**

---

[Return to Project Overview](README.md)

[Read the Development Roadmap](docs/ROADMAP.md)

[Read the Playtest Guide](docs/PLAYTEST_GUIDE.md)
