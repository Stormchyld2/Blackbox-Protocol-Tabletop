# Phase 2 Handoff

For Codex. Written 2026-12-13. **Phase 2 is not authorized to start until the owner says so.**

## Phase 1 closure

- Status: closed under the author's conditional authorization of 2026-12-13.
- Closure commit: `08016bd9448e814f6d7bcb5135a8fc57899a8203`. This handoff is committed after it.
- Evidence: [Migration Register](../Migration%20Register.md), "Phase 1 formal closure" and the "Phase 1" sections before it.

## Read first

1. [AGENTS](../AGENTS.md): repository isolation, standing instructions, Phase Completion and Advancement Governance, Anti-Hamster Protocol, owner directive on tabletop completion (five phases).
2. The closure section of the Migration Register. Earlier sections are history; where they say "pending" or "open", the later section controls.

## Source hierarchy and precedence

1. Explicit owner rulings and the AGENTS.md directives.
2. This vault on `main`: one authoritative file per subject.
3. Among approved provisions, the later explicitly approved specification controls a conflicting earlier one.
4. Approved material controls Proposed material. Proposed material never overrides or is promoted by use.
5. The source repository `Stormchyld2/Blackbox-Protocol` at `c7802a998b21f92d883dadb69f96e56fb7d1db89` is provenance. Do not read it without new owner authorization. Earlier read permissions were specific to their assignments.

Established determinations:

| Matter | Ruling |
|---|---|
| Suppress load cost | F12A (6 loads) supersedes F12's six-load non-adoption; automatic free attack stays not adopted |
| Standard-mode ammunition | The vault carries F12A's one abstract use per firing encounter. F12's Press paragraph also lets the GM require an extra use; it was not transferred, and the later F12A governs |
| Low CDR | Does not by itself block a training project (PP-007 clarification) |
| Condition Rating | Retired (N-011) |
| G-063 prerequisite | CCDD-22 adopted |
| Occupational attributes | Primary occupation only |

## Authoritative documents

| Subject | Location |
|---|---|
| Dice, attributes, skills | [Resolution](../Rules%20and%20Mechanics/Resolution.md), [Attributes](../Rules%20and%20Mechanics/Attributes.md), [Skills](../Rules%20and%20Mechanics/Skills.md), [Game Foundations](../Rules%20and%20Mechanics/Game%20Foundations.md) |
| Character creation | [Character Creation](../Rules%20and%20Mechanics/Character%20Creation.md), [Occupations](../Rules%20and%20Mechanics/Occupations.md), [Occupational Attribute Development](../Rules%20and%20Mechanics/Occupational%20Attribute%20Development.md) |
| Competencies and advancement | [Competencies](../Rules%20and%20Mechanics/Competencies.md), [Advancement and Training](../Rules%20and%20Mechanics/Advancement%20and%20Training.md), [Competency Assessment Approval](../Rules%20and%20Mechanics/Competency%20Assessment%20Approval.md) |
| Encounters | [Time and Actions](../Rules%20and%20Mechanics/Time%20and%20Actions.md), [Combat](../Rules%20and%20Mechanics/Combat.md), [Injuries and Recovery](../Rules%20and%20Mechanics/Injuries%20and%20Recovery.md), [Psychology](../Rules%20and%20Mechanics/Psychology.md) |
| Equipment and economy | [Inventory Rules](../Rules%20and%20Mechanics/Inventory%20Rules.md), [Core Inventory](../Inventory/Core%20Inventory.md), [Signal Lost Inventory](../Inventory/Signal%20Lost%20Inventory.md), [Dead Zone Inventory](../Inventory/Dead%20Zone%20Inventory.md), [Economics and Trade](../Rules%20and%20Mechanics/Economics%20and%20Trade.md) |
| Production and survival | [Crafting](../Rules%20and%20Mechanics/Crafting.md), [Construction](../Rules%20and%20Mechanics/Construction.md), [Property and Facilities](../Rules%20and%20Mechanics/Property%20and%20Facilities.md), [Agriculture](../Rules%20and%20Mechanics/Agriculture.md), [Survival](../Rules%20and%20Mechanics/Survival.md), [Disease](../Rules%20and%20Mechanics/Disease.md), [Travel and Environment](../Rules%20and%20Mechanics/Travel%20and%20Environment.md) |
| Campaign layers | [Social Interaction](../Rules%20and%20Mechanics/Social%20Interaction.md), [Investigation](../Rules%20and%20Mechanics/Investigation.md), [Factions and Followers](../Rules%20and%20Mechanics/Factions%20and%20Followers.md), [World Simulation](../Rules%20and%20Mechanics/World%20Simulation.md), [Optional Rules](../Rules%20and%20Mechanics/Optional%20Rules.md) |
| Game master | [Game Master Rules](../Game%20Master/Game%20Master%20Rules.md), [Campaign Management](../Game%20Master/Campaign%20Management.md), [Human Playtest](../Game%20Master/Human%20Playtest.md) |
| Sheets and pregens | [Character Sheets](../Characters/Character%20Sheets.md), [Pregenerated Characters](../Characters/Pregenerated%20Characters.md), `Characters/Printable/` |

## Classifications

- Approved and Proposed labels are stated beside the rule. Keep them.
- Proposed, accepted by the author as mechanically complete: 347 occupational practice links, 65 adaptation examples, playtest scene A2.2, 17 assessment family reassignments, and the barrier, intrusion and operation procedures in Investigation.
- Proposed or provisional by author decision: Resolve values, disease profile parameters, the 0 to 6 world indicator scale, general skill example difficulties.
- Approved rules may still say playtest required. That is not a missing specification.

## Verification to reuse

Do not repeat these without a material change or specific contradictory evidence. Details are in the Migration Register.

| Verified | Result |
|---|---|
| Competency records | 550 assessment records and 550 resource rows; 25 shared evidence families accepted |
| Occupations | 352 profiles match the source; 1,370 grants have practice links; 352 have adaptation examples |
| Grant arithmetic | Grants resolve to catalogue IDs; prerequisite levels and CDR totals checked (2026-12-12 entry) |
| DESIGN-NOTES | Clause comparison and method accepted |
| F12A and F12B | 24 firearm entries match; F12B differences reconciled; balance figures reproduced |

## Phase 2: dependencies and areas to validate

Mechanical validation has not been done as a whole. These are the known places to start; they are not Phase 1 findings.

- Attribute Base and Modifier feed skill bases, load capacity and derived values.
- Competency level, complexity, prerequisites, training hours, CDR and resources must agree across Competencies, Advancement and Training, and Occupations.
- Combat depends on Time and Actions, Resolution, Injuries and Recovery, and the F12A, F12B and F12C sections. Check ammunition, reload, conditions and area effects together.
- Load bands depend on item masses in the three inventories. Kit items without a catalogue row are listed in Inventory Rules.
- Crafting and Construction use non-transferable holds for unresolved packages; held barter needs an explicit agreed exchange. Confirm that play proceeds without them.
- "Open acceptance gates" listed in Construction, Optional Rules (including F27 precedence and F28 verification) and World Simulation.
- Era differences across Core, Signal Lost and Dead Zone, including transitional characters.

## Do not reopen without contradictory evidence

- Author decisions D1 to D13 and Q1 (Register, "Phase 1 remediation under author decisions").
- PP-029 permanent exclusions, and the targeted-remediation and AR-17 author dispositions.
- Excluded operational weapon, security and intrusion detail stays excluded. Use abstract game mechanics only.
- Five-page character sheet layout is frozen.
- Publication manuscripts, Quick Start, artwork, software and website work are suspended.
- Human playtesting and print testing belong to the owner and are not gates.

## Unresolved items

- No Phase 1 finding is open.
- Not findings, not re-audited: 2026-12-12 notes on further history and setting editorial comparison (overlapping GE03 accounts, name screening, corporate family continuity). See the note in the closure section.
- File banners such as "migration draft" or "reconciliation remains pending" date from migration; they do not change approval status.

## Recommended Phase 2 order

1. Obtain the owner's authorization and record the starting commit.
2. Resolution, attributes, skills and character creation.
3. Competencies, occupations, advancement and assessment.
4. Encounter chain: time, combat, injuries, psychology.
5. Inventory, load and economy.
6. Production and survival subsystems.
7. Campaign layers and optional rules, including dependency closure.
8. Cross-era desk walkthroughs using the pregenerated characters and Human Playtest scenes.

Give each deficiency a persistent ID in the Migration Register, fix it where authority exists, verify the fix, and group owner decisions. Sheet reconciliation is Phase 3.
