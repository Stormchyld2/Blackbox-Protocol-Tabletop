# Phase 2 Validation Matrix

Prepared 2026-12-13 from existing evidence. The matrix itself ran no validation. See the [Phase 2 execution record](Phase%202%20Execution%20Record.md#phase-2-entry-evidence) for inherited precedence and scope.

## Execution results (2026-12-13)

Executed by Claude under the owner's Phase 2 authorization. Per-scenario results are in the [Scenario Record](Phase%202%20Scenario%20Record.md). Desk checks only; no human playtest. "Pass" means the package criterion is met with the listed corrections, several of which are Proposed wording awaiting the owner.

| WP | Result | Findings | Open decisions |
|---|---|---|---|
| 1 Resolution | Pass | P2-001, 002 | None |
| 2 Creation | Pass | P2-003, 004, 032 | None (D-P2-09 implemented) |
| 3 Competencies | Pass | P2-005, 006 | None |
| 4 Inventory and load | Pass | P2-007 to 009, 033 | None (D-P2-01, 11 implemented) |
| 5 Encounters | Pass | P2-010 | None (D-P2-02 retained as Proposed) |
| 6 Economy | Pass | P2-011, 012 | None (D-P2-10 implemented) |
| 7 Crafting and property | Pass (CO-BP-045 and packages stay on the approved D8 hold) | P2-013 to 015 | None |
| 8 Agriculture to travel | Pass | P2-016 to 021 (018 corrected) | None (D-P2-03 to 06 implemented) |
| 9 Campaign layers | Pass | P2-022 to 027, 035 | None (D-P2-07 reviewed) |
| 10 Optional and GM | Pass | P2-028 (corrected), 029, 034 | None (D-P2-08 reviewed) |
| 11 Walkthroughs | Pass | P2-030 to 032, 036 | None |

Decision remediation verified 2026-12-13 at `97e26c7`; only changed scenarios were rechecked.

Independent verification (`9aef566`) then held WP2, 8, 10 and 11 on four findings. They were corrected at `58a9dfe` and those packages rechecked for the affected criteria only; this recheck was not independent. A later check passed P2-018, P2-028 and P2-032; the two skill values left in P2-036 were corrected at `3b27e2e`.

## Method

- Work packages run in order; inventory now precedes encounters because combat uses item load and armor. Test each rule once, in the package that owns it; later packages test only the handoff between subsystems.
- Mathematical validation: recompute totals, rounding, thresholds and limits. Procedural validation: walk a scenario on paper and confirm each step has an input, a rule and an outcome.
- For every boundary, test below, at and above it.
- Human playtesting (balance feel, comprehension, timing, print use) is the owner's later work. It is not a completion criterion and must not be claimed.
- Record each scenario as pass, fail or blocked, with file and section. Give each failure a persistent ID in the [Migration Register](../Migration%20History/Migration%20Register.md), with correction and acceptance criteria.
- Fix within existing authority. Do not invent a mechanic or promote a Proposed rule; group owner decisions. Numbers below are test inputs; the authoritative file controls.
- Cited PP and AR items are closed. Use them as regression checks, not as open findings.

## Order

| WP | Subsystem | Depends on |
|---|---|---|
| 1 | Resolution, attributes and skills | None. Start here |
| 2 | Character creation and occupations | WP1 |
| 3 | Competencies, advancement and assessment | WP1, WP2 |
| 4 | Inventory and load | WP1, WP2 |
| 5 | Encounters: time, combat, injuries, psychology | WP1 to WP4 |
| 6 | Economy and trade | WP2, WP4 |
| 7 | Crafting, construction and property | WP3, WP4, WP6 |
| 8 | Agriculture, survival, disease and travel | WP1, WP4, WP5, WP6 |
| 9 | Campaign layers | WP1, WP5, WP6, WP7 |
| 10 | Optional rules and game master procedures | All earlier packages |
| 11 | Cross-era desk walkthroughs | All earlier packages |

## WP1. Resolution, attributes and skills

**Documents:** [Game Foundations](../../Rules%20and%20Mechanics/Game%20Foundations.md), [Resolution](../../Rules%20and%20Mechanics/Resolution.md), [Attributes](../../Rules%20and%20Mechanics/Attributes.md), [Skills](../../Rules%20and%20Mechanics/Skills.md)

**Eras:** Core, Signal Lost, Dead Zone

**Depends on:** None. Start here.

**Scenarios**

- Ordinary check, opposed check, extended task, group or assisted check
- Attribute-based skill base after a permanent change and after a temporary modifier
- One untrained and one trained use of a general skill

**Boundaries**

- D100 results at the target, one above, one below, and the extreme rolls
- Halving and rounding of odd scores (example: effective 68 gives skill base 32 from Base, per the two-field rule)
- Modifier stacking, caps and floors; difficulty applied once
- R01 to R06 precedence
- D20 event probability: at, one below and one above the target
- Extended task progress targets 3, 6 and 10; retry only with changed circumstances

**Reuse:** 2026-12-12 two-field attribute verification (Register).

**Concerns:** Base versus Modifier handling; optional rules must not change defaults when off.

**Done when:** Each scenario yields one result from the printed text; no undefined rounding or order of application.

## WP2. Character creation and occupations

**Documents:** [Character Creation](../../Rules%20and%20Mechanics/Character%20Creation.md), [Occupations](../../Rules%20and%20Mechanics/Occupations.md), [Occupational Attribute Development](../../Rules%20and%20Mechanics/Occupational%20Attribute%20Development.md), [Attributes](../../Rules%20and%20Mechanics/Attributes.md), [Pregenerated Characters](../../Characters/Pregenerated%20Characters.md), [Character Sheets](../../Characters/Character%20Sheets.md)

**Eras:** Core, Signal Lost, Dead Zone

**Depends on:** WP1.

**Scenarios**

- Native creation in each era
- Secondary background
- Transitional or replacement character
- Random and standard-array generation; age trade; primary advantage selection

**Boundaries**

- Generate 345, add the five primary Base points once, total 350; one age trade only
- Personal and occupational competency point totals per era; unspent and overspent points
- Secondary backgrounds add no attribute points
- Prerequisites at the exact required level; restricted access

**Reuse:** 352 profiles matched; 1,370 grants resolved; prerequisite and CDR arithmetic checked.

**Concerns:** Earlier findings on per-era point totals and secondary allocations (PP-001, PP-002); O-218 kit and mass basis (PP-005). Closed: regression-test only.

**Done when:** A legal character can be built for each path using only vault text, with every total reproducible.

## WP3. Competencies, advancement and assessment

**Documents:** [Competencies](../../Rules%20and%20Mechanics/Competencies.md), [Advancement and Training](../../Rules%20and%20Mechanics/Advancement%20and%20Training.md), [Competency Assessment Approval](../../Rules%20and%20Mechanics/Competency%20Assessment%20Approval.md)

**Eras:** Core, Signal Lost, Dead Zone

**Depends on:** WP1, WP2.

**Scenarios**

- Level I to V progression for one competency of each complexity
- Training with and without an instructor, interrupted training, concurrent projects
- Assessment pass, fail and scoped equivalency
- Language ratings and the G-099 two applications; G-100

**Boundaries**

- CDR = sum of 100 x complexity x (2^level - 1) per unique grant; zero-baseline profiles
- Complexity 2 hours 8/16/32/64/128; check other complexities against their table
- Zero training time, unavailable slot, unmet prerequisite, level V ceiling
- Shared hour credited once

**Reuse:** 550 assessment records, 550 resource rows, 1,370 practice links, 352 adaptations; 25 evidence families accepted.

**Concerns:** Low CDR alone does not block training. Language rating while training levels III to V (AR-02 to AR-04 dispositions). 17 reassigned families remain Proposed.

**Done when:** Any competency can be trained and assessed end to end; no missing resource, time or evidence entry.

## WP4. Inventory and load

**Documents:** [Inventory Rules](../../Rules%20and%20Mechanics/Inventory%20Rules.md), [Core Inventory](../../Inventory/Core%20Inventory.md), [Signal Lost Inventory](../../Inventory/Signal%20Lost%20Inventory.md), [Dead Zone Inventory](../../Inventory/Dead%20Zone%20Inventory.md)

**Eras:** Each inventory is era-specific; Core and Signal Lost share identities, Dead Zone is independent

**Depends on:** WP1, WP2.

**Scenarios**

- Occupational kit totals
- Carry, drop, pack and vehicle load
- Restricted item access
- Kit items without a catalogue row

**Boundaries**

- Band edges including the 50-51% and 75-76% fractions of capacity (PP-009)
- Capacity and ounce rounding; zero and over-capacity load
- Effective STR applied to capacity once

**Reuse:** 9,693 loads checked for unique band assignment (2026-12-12).

**Concerns:** EQ-146 variants; equipment versus pricing visibility (Proposed handling); EQ-082 Binoculars.

**Done when:** Every load maps to exactly one band and every kit totals from listed masses.

## WP5. Encounters: time, combat, injuries, psychology

**Documents:** [Time and Actions](../../Rules%20and%20Mechanics/Time%20and%20Actions.md), [Combat](../../Rules%20and%20Mechanics/Combat.md), [Injuries and Recovery](../../Rules%20and%20Mechanics/Injuries%20and%20Recovery.md), [Psychology](../../Rules%20and%20Mechanics/Psychology.md)

**Eras:** Core, Signal Lost, Dead Zone

**Depends on:** WP1 to WP4.

**Scenarios**

- Initiative, surprise, delay, ready, late joiner
- Attack, defense, harm, armor, recovery
- Suppress: success, failure, support weapon area, condition expiry
- Reload and ammunition use; area effect; vehicle collision; NPC group and force conflict; grappling; chase

**Boundaries**

- One main action per turn; effect ending at the shooter's next turn
- Suppress costs 6 loads: test with 7, 6, 5 and 0 loads; reload capped at capacity and loads held
- -10 attack penalty applied once
- Harm class thresholds; armor reducing harm to zero; incapacitation and stress limits
- Range band edges; critical success and failure

**Reuse:** F12A 24 entries matched; F12B reconciled; balance figures reproduced.

**Concerns:** F12A and F12 precedence (settled). Analytical balance is indicative, not playtest. Encounter clock link to investigation (PA-02).

**Done when:** Each scenario runs turn by turn with every state change defined and no conflicting modifier.

## WP6. Economy and trade

**Documents:** [Economics and Trade](../../Rules%20and%20Mechanics/Economics%20and%20Trade.md), [Inventory Rules](../../Rules%20and%20Mechanics/Inventory%20Rules.md)

**Eras:** Core, Signal Lost, Dead Zone; each keeps its own market procedure

**Depends on:** WP2, WP4.

**Scenarios**

- Purchase, sale, barter, wage and living costs
- Scarcity market in Signal Lost; Dead Zone exchange
- Financing or unavailable stock

**Boundaries**

- Zero funds, exact funds, insufficient funds
- Cent and unit rounding; market stock limits
- Held barter requires an explicit agreed exchange

**Reuse:** Reference fixture: 3 units at 400 cents from 2,000 leaves 800.

**Concerns:** 40 barter holds; 145 versus 146 equipment counts; price-visibility differences.

**Done when:** Every transaction type ends with defined money, stock and ownership.

## WP7. Crafting, construction and property

**Documents:** [Crafting](../../Rules%20and%20Mechanics/Crafting.md), [Construction](../../Rules%20and%20Mechanics/Construction.md), [Property and Facilities](../../Rules%20and%20Mechanics/Property%20and%20Facilities.md)

**Eras:** Core, Signal Lost, Dead Zone

**Depends on:** WP3, WP4, WP6.

**Scenarios**

- Craft an item from materials; a held package
- Build a structure with and without a qualified lead
- Maintain, deteriorate, restore and value a property

**Boundaries**

- Partial days and rounding (225 hours, four workers, 8-hour days = 7.03125)
- Missing materials, zero output, non-transferable output (CO-BP-045)
- Condition at, above and below 50% deterioration threshold
- Storage capacity and reserved bay

**Reuse:** Package holds state their effect on play (D8); author rulings D9 and D10.

**Concerns:** Incomplete bills set by GM from actual quantities; displayed durations (PP-017); Proposed valuation assumptions.

**Done when:** Each project can start, stop and finish with defined cost, time and output, or a stated hold.

## WP8. Agriculture, survival, disease and travel

**Documents:** [Agriculture](../../Rules%20and%20Mechanics/Agriculture.md), [Survival](../../Rules%20and%20Mechanics/Survival.md), [Disease](../../Rules%20and%20Mechanics/Disease.md), [Travel and Environment](../../Rules%20and%20Mechanics/Travel%20and%20Environment.md)

**Eras:** Core, Signal Lost, Dead Zone

**Depends on:** WP1, WP4, WP5, WP6.

**Scenarios**

- One full production year with quarterly declaration
- Multi-day journey with a horse
- Water and food shortage
- Exposure and an illness clock

**Boundaries**

- Water 33.6 oz per quart; horse 36 quarts per day
- Seller stock and competing claims; four quarterly ceilings
- Zero supplies; partial days; load band change while travelling
- Disease clock at and past the final mark

**Reuse:** Authors' rulings D6, D10, D11; earlier arithmetic in the audit register.

**Concerns:** Indivisible food and tenant shares; unverified seed yields; disease parameters optional and Proposed; horses only for riding.

**Done when:** A year and a journey can be resolved with no undefined quantity or double-counted supply.

## WP9. Campaign layers

**Documents:** [Social Interaction](../../Rules%20and%20Mechanics/Social%20Interaction.md), [Investigation](../../Rules%20and%20Mechanics/Investigation.md), [Factions and Followers](../../Rules%20and%20Mechanics/Factions%20and%20Followers.md), [World Simulation](../../Rules%20and%20Mechanics/World%20Simulation.md)

**Eras:** Core, Signal Lost, Dead Zone; test era transition separately

**Depends on:** WP1, WP5, WP6, WP7.

**Scenarios**

- Social approach and legal consequence
- Investigation with a missed clue; barrier, intrusion, operation
- Faction project and standing change
- Persistent-world turn

**Boundaries**

- Project tiers 4/6/8/12 and a 5-step target with no automatic tier
- Indicator 0 and 6; clamping
- Simultaneous events, causal loops, duplicate effects

**Reuse:** PP-025 and PP-026 reconciliations; D6 scale.

**Concerns:** Open acceptance gates in World Simulation; procedures marked Proposed stay Proposed.

**Done when:** Each clock and project advances and resolves once per cause, with a defined end.

## WP10. Optional rules and game master procedures

**Documents:** [Optional Rules](../../Rules%20and%20Mechanics/Optional%20Rules.md), [Game Master Rules](../../Game%20Master/Game%20Master%20Rules.md), [Campaign Management](../../Game%20Master/Campaign%20Management.md), [NPCs](../../Game%20Master/NPCs.md)

**Eras:** Core, Signal Lost, Dead Zone

**Depends on:** All earlier packages.

**Scenarios**

- Each preset, then each optional module switched on alone
- Known dependent and incompatible pairs
- Custom combination and mid-campaign change at a boundary
- Resolve points if enabled

**Boundaries**

- Module off leaves base rules unchanged
- F27 layer precedence; F28 dependency closure
- Resolve pool empty, full and refresh

**Reuse:** D5 (Resolve status).

**Concerns:** Open acceptance gates in Optional Rules; F28 verification; helper limits are not default entitlements (PP-027).

**Done when:** Every module has defined prerequisites, conflicts and fallback; no hidden default.

## WP11. Cross-era desk walkthroughs

**Documents:** [Human Playtest](../../Game%20Master/Human%20Playtest.md), [Pregenerated Characters](../../Characters/Pregenerated%20Characters.md)

**Eras:** Core, Signal Lost, Dead Zone

**Depends on:** All earlier packages.

**Scenarios**

- One full walkthrough per era with a pregenerated character: creation, encounter, injury, shopping, travel, advancement
- Character transition across eras

**Boundaries**

- Totals carried between sessions; no lost or duplicated resources

**Reuse:** A2.2 replacement scene (Proposed).

**Concerns:** Earlier scenario arithmetic findings (PP-003, PP-004, PP-010, PP-011).

**Done when:** All three walkthroughs complete from printed text; findings list is empty or escalated.

## Phase completion

- Every package meets its criterion in all applicable eras.
- No failed or blocked scenario remains; each finding has verified evidence of correction.
- Proposed and playtest-required labels are unchanged unless the owner rules otherwise.
- Closure needs explicit owner approval. Character sheet reconciliation is Phase 3.
