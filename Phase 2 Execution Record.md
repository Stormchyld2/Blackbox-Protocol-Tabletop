# Phase 2 Execution Record

Continuation record for Phase 2 mechanical validation (authorized 2026-12-13). Read with the [Validation Matrix](Phase%202%20Validation%20Matrix.md). Findings and decisions are in the [Migration Register](Migration%20Register.md), "Phase 2 findings and decision register". Phase 2 is not closed; Phase 3 has not begun.

## Continuation point

Author decisions D-P2-01 to D-P2-11 are implemented (rule commit `97e26c7`) and the author has accepted the delegated choices. Nothing remains to execute. Phase 2 stays open pending the owner's closure decision; Codex verification is temporarily deferred. Do not begin Phase 3 without authorization. See [Phase 2 Verification Handoff](Phase%202%20Verification%20Handoff.md).

## Work packages

| WP | Status | Commit |
|---|---|---|
| 1 Resolution, attributes, skills | Complete | see git log |
| 2 Character creation, occupations | Complete | see git log |
| 3 Competencies, advancement, assessment | Complete | see git log |
| 4 Inventory and load | Complete | see git log |
| 5 Encounters | Complete | see git log |
| 6 Economy and trade | Complete | see git log |
| 7 Crafting, construction, property | Complete | see git log |
| 8 Agriculture, survival, disease, travel | Complete | see git log |
| 9 Campaign layers | Complete | see git log |
| 10 Optional rules and GM procedures | Complete | see git log |
| 11 Cross-era desk walkthroughs | Complete | see git log |

Latest commit before this record: `8a187dfd91900f768f95997f28c5d8019784e0cc`.

## Verification evidence

Checks were run as desk walkthroughs and arithmetic recomputation. No human playtest.

### WP1

- R06 bands recomputed for every target 1 to 99; all eleven printed rows and six opposed-contest rows match enumeration.
- Attribute worked comparison (three methods, eight derived values each) and age-trade limits recomputed; all match.
- 30 skills, one governing attribute each, 30 example rows; six worked checks recomputed.

### WP2

- 346 occupation profiles with allocations: five distinct valid skills, correct era distribution, grant and target IDs in the 550 catalogue, targets at or above grants. Six status-only profiles carry no allocation by design. All have a primary attribute row summing to 5.
- Creation fixtures A to C recomputed.
- 17 native pregens: ledger 345 plus 5, derived values, carry, walk, skill ratings, caps. Ten Core sheets: competency costs total 10 and CDR matches.
- Boundary: ages under 18 have no trade band; 30 to 49 none; 50 and over reverse direction.

### WP3

- Skill-mark expected gains, the 10 to 100 mark propagation table and attribute pacing months recomputed; all match.
- Training hours for complexities 1 to 7 match the doubling formula and the MC-03 and Competencies tables; CDR and slot charts recomputed.
- 550 catalogue entries: 184 with prerequisites, no missing ID, no cycle, no prerequisite from a later-era group. 549 individual assessment rows plus the G-100 supporting record; 25 families.
- Language ratings, training hours (920 per modality, 3,680 for four), assessment outcomes, G-099 second application and CCDD-22 routes each have inputs, rule and outcome.

### WP4

- Band boundaries: exactly 50, 75 and 100 percent stay in the lower band; capacity examples for STR 30, 50 and 80 and the 1,058 oz boundary recomputed.
- All 352 occupations, ordinary and well-supported totals (mass in ounces and kilograms, price range) recomputed from catalogue items; 704 totals match. EQ-146 was unpriced at that check; D-P2-01 priced it later (see Author decisions).
- Seven era pregen kit masses recomputed from the heaviest catalogue model.

### WP5

- Opposed attack probability table (9 pairs), D20 harm means and ranges, and area-effect expected loss table (16 values) recomputed by enumeration; all match.
- Stress expected values at WIL target 50, band thresholds at resilience 50 and the F14A worked rows recomputed; all match. Initiative conversion bands and fall bands checked at boundaries.
- Weapon class profiles, range bands, load costs against capacities, and Press and Suppress tags are consistent. Range and cover modifiers are outside the -30 cap, which lists only injury, stress and condition penalties.
- GM desk reference examples (elapsed time, finances) recomputed; no conflicting encounter values.

### WP6

- All 198 household affordability and poor-year rows and 39 converted food price rows recomputed; 3 rows are unresolved or not applicable with stated reasons.
- F18C validation cases, lifestyle and financing examples, transaction fixtures and the cross-era paper reconciliation example recomputed; all match.
- Zero, exact and insufficient funds, stock limits, held barter, unavailable stock and financing each end in a defined money, stock and ownership state.

### WP7

- All 50 proposed Core recipes checked: inputs, tools, output definitions, lead competencies and failure handling resolve. CR-BP-045 stays blocked from inventory as recorded.
- Workmanship distribution at target 60 for levels 1 to 5 recomputed; all rows total 100.
- Facility hours, 6.3b elapsed days, repair and restoration examples, maintenance backlog sequences, material budget table, capacity worked checks and rent table recomputed.
- Partial days (7.03125), missing materials, unqualified lead, unusable property and storage reservation have defined outcomes (D8, D9, D10).

### WP8

- Ration conversions, livestock annual water, reference farm scenarios, poor-year, store and deprivation day counts, the fourteen household cases, indivisible-share carry and labor-budget figures recomputed; consistent within stated rounding.
- Packaged ration energy figures, animal stamina and load, foot travel day table, fractional exertion lookup, planning example and example journey times recomputed.
- Zero supplies, competing claims, seller stock, horse water (36 quarts), load-band change while travelling, epidemic clock completion and disease intervals have defined outcomes.

### WP9

- Standing bands cover every integer from -10 to +10; project targets 4/6/8/12 and the untiered 5-step case are defined; command limit and helper figures recomputed; era eligibility counts match the twelve indicators and four essentials.
- Missed clue, barrier, intrusion, operation, social approach, legal consequence, faction project and world turn walked through; each clock and project now has one advance per cause and a defined end.

### WP10

- Twelve NPC archetypes: attribute totals, derived values and tier targets recomputed; eleven D20 tables cover 1 to 20; GM-17 bands and joint probability recomputed.
- Presets, optional modules, layer precedence, incompatible pairs, mid-campaign change and Resolve empty, full and refresh states walked through.

### WP11

- One walkthrough per era and one era transition recorded in Phase 2 Walkthroughs.md; earlier scenario findings PP-003, PP-004, PP-010 and PP-011 regression-checked against Human Playtest.

### Author decisions (2026-12-13, commit 97e26c7fe832721d38894dbd3fb7cac6e7126dca)

- D-P2-01: (6000, 18000) cents for 96 oz scaled to 60 oz = 3750 to 11250, rounded to 4000 to 12000; midpoint 8000. O-080 totals 16500–49000 and 24500–72000 plus the kit give $205–$610 and $285–$840. Shared product and listing counts 2,060 and 2,146.
- D-P2-03: 15 quick-reference journey rows recomputed as distance / speed.
- D-P2-06: no automatic-infection wording remains; D-08 contagion reads Standard (0).
- D-P2-09: 346 fixed profiles carry the fixed label; six status-only profiles choose once. The existing documented, GM-approved listed alternative skill is kept.
- D-P2-11: every vehicle in the F12B Hull table has a cargo row; EQ-117 trailer added.
- Delegated choices: highway 90 km/h; farm tractor 20/10 km/h; off-road 5 km/h; cargo figures; default treatment once per illness; one exposure per continuous condition.

## Carried to later phases

- Phase 3: the supplementary creation worksheet named in Character Creation 7.1.16 is not yet produced.
- Non-mechanical: History, Worldbuilding and some rules files keep relative links to source-repository documents that were not migrated (mostly History provenance links). They do not supply rules; not changed in Phase 2.
