# Phase 2 Verification Handoff (for Codex)

Updated 2026-12-13 after the targeted remediation. **Independent verification (`9aef566`) upheld 32 resolutions and raised four findings; all four are corrected at `58a9dfe`. Those corrections have not been independently re-verified. Phase 2 remains open pending the owner's closure authorization. Phase 3 has not begun.**

- Baseline: `610bedd0e4ea2c28ea7cf1d838fe2cf4007fac08`
- Decision remediation: `97e26c7fe832721d38894dbd3fb7cac6e7126dca`
- Earlier Phase 2 work: commits `387f5e1` to `610bedd` (`git log --grep "Phase 2"`)

## Read in this order
1. [Validation Matrix](Phase%202%20Validation%20Matrix.md): criteria and results.
2. [Scenario Record](Phase%202%20Scenario%20Record.md): one result per scenario.
3. [Migration Register](Migration%20Register.md), "Phase 2 findings and decision register".
4. [Walkthroughs](Phase%202%20Walkthroughs.md) and [Execution Record](Phase%202%20Execution%20Record.md): evidence.

## Author decisions: final disposition

| ID | Question | Disposition | Affects |
|---|---|---|---|
| D-P2-01 | EQ-146 dollar price | Implemented: $40–$120, reference 8000 cents, Core and Signal Lost; DZ 5.62 BVU unchanged; O-080 totals updated | Inventory Rules; inventories; Character Creation |
| D-P2-02 | Attack on a vehicle at engaged range | Retained: +10, still Proposed. Consistent with R03: one difficulty step applied once, target clamped 1–99 | Combat F12B section 4 (no change) |
| D-P2-03 | Travel speeds | Implemented: F19B controls; highway 90, ordinary road 60, damaged 30, open rough 10 km/h; older mph tables removed or converted | Travel and Environment |
| D-P2-04 | Wound infection | Accepted and completed: one check a day until success, then two intervals; no natural end while untreated | Disease section 5 |
| D-P2-05 | Default illness treatment | Accepted: removes one interval once per illness; specific treatments take precedence; no negative count | Disease section 5 |
| D-P2-06 | Skin infestation in crowded quarters | Implemented: automatic infection removed; Standard (0) CON infection check | Disease catalogue and section 5 |
| D-P2-07 | Campaign procedures | Reviewed and retained as Proposed; legal clock (P2-035), wage fallback, splits/mergers and blocked events completed | Investigation; Social Interaction; Factions and Followers; World Simulation |
| D-P2-08 | Optional module fallbacks | Accepted; table reviewed and completed (P2-034) | Optional Rules F28.9 |
| D-P2-09 | Starting skill points | Implemented: primary allocation fixed; 346 profiles reworded | Occupations; Character Creation; Pregenerated Characters; Human Playtest |
| D-P2-10 | Income | Implemented: player proposes, GM approves within the band, amount recorded | Economics and Trade |
| D-P2-11 | Vehicle cargo | Implemented: abstract capacity by category, recorded GM exceptions, inventory accounting | Travel and Environment; Combat |

## Findings

36 findings: 33 original, P2-034 and P2-035 from decision remediation, and P2-036 from independent verification, which also reopened P2-018, P2-028 and P2-032. All are now resolved. The table's wording for those four is updated by the resolution section of the register. Full deficiency and evidence text is in the Migration Register. Where an original correction was interim wording, the decision above now governs.

| ID | WP | Verified resolution |
|---|---|---|
| P2-001 | 1 | Point to the owning files; no pending pointer remains |
| P2-002 | 1 | Cross-reference the cap from R03 |
| P2-003 | 2 | State it in the controlling creation rule |
| P2-004 | 2 | Match the catalogue; totals unchanged |
| P2-005 | 3 | State the completed, checked position; keep classifications |
| P2-006 | 3 | Remove the stale pending statement |
| P2-007 | 4 | 63 lb 6 oz, 94.8 percent |
| P2-008 | 4 | Cite C prime |
| P2-009 | 4 | State how mass is recorded, following the EQ-118 handling; labelled Proposed |
| P2-010 | 5 | Engaged uses the near value (+10), labelled Proposed |
| P2-011 | 6 | GM sheet shows the F18C states; old ranges marked superseded |
| P2-012 | 6 | Point to the in-file sections |
| P2-013 | 7 | Show ladder crews 4, 8 and 12 to 20 |
| P2-014 | 7 | State 35 percent for a residence and about 11 percent for the barn |
| P2-015 | 7 | 22.5 |
| P2-016 | 8 | F19B governs where it gives a speed, as F19D and the later approval state; older table kept for other modes |
| P2-017 | 8 | Add the cell |
| P2-018 | 8 | Catalogue treatment cell conformed; section 5 states that success never stops the illness at once and later checks change nothing |
| P2-019 | 8 | Proposed default: shorten by 1 interval |
| P2-020 | 8 | Superseded by D-P2-06: D-08 uses a Standard (0) infection check |
| P2-021 | 8 | Point to section 17 |
| P2-022 | 9 | Remove the stale references |
| P2-023 | 9 | Proposed clarification: Noticed definition, return to Quiet, one difficulty step |
| P2-024 | 9 | Proposed legal clock procedure |
| P2-025 | 9 | Proposed fallback to a comparable recorded wage |
| P2-026 | 9 | Proposed single-owner procedure |
| P2-027 | 9 | Proposed clamp and once-per-instant rule |
| P2-028 | 10 | F19B states when burden is in use; same-route comparison added; long example labelled burden-in-use; F28.9 row and GM quick line agree |
| P2-029 | 10 | Correct the reference |
| P2-030 | 11 | List all six |
| P2-031 | 11 | Proposed: player proposes, GM agrees, recorded |
| P2-032 | 11 | F07 rule and acceptance test conformed; Occupations overview and variation rule say one listed substitution |
| P2-033 | 4 | Proposed: GM declares and records capacity |
| P2-034 | 10 | Fallbacks completed and four rows added under D-P2-08 |
| P2-035 | 9 | Sizes 4/6/8 as in the step 5 row; judgment rests on recorded evidence and hearing results |
| P2-036 | 11 | All three walkthroughs keep severity, penalty, eligible days and HP; next-check rows and resume cases added |

## Files changed by the decision remediation (`97e26c7`)

- Characters/Pregenerated Characters.md
- Game Master/Human Playtest.md
- Inventory/Core Inventory.md
- Inventory/Signal Lost Inventory.md
- Rules and Mechanics/Character Creation.md
- Rules and Mechanics/Combat.md
- Rules and Mechanics/Disease.md
- Rules and Mechanics/Economics and Trade.md
- Rules and Mechanics/Factions and Followers.md
- Rules and Mechanics/Inventory Rules.md
- Rules and Mechanics/Investigation.md
- Rules and Mechanics/Occupations.md
- Rules and Mechanics/Optional Rules.md
- Rules and Mechanics/Social Interaction.md
- Rules and Mechanics/Travel and Environment.md
- Rules and Mechanics/World Simulation.md

The record files (this handoff, the matrix, scenario record, execution record and register) are in the commit that follows it.

## If the four corrections are retested

- **P2-018:** Untreated; failed; successful; progress on the first later interval; no progress; second treatment.
- **P2-028:** 9 km Steady trail both ways; 26 km example both ways; six presets.
- **P2-032:** O-001 (lists Surveillance, Streetwise), O-009 Signal Lost, O-013 Dead Zone.
- **P2-036:** Full HP first; time first; both; interrupted; calendar against eligible days; session resume; separate condition.

One reading to check: Standard's "declared burden" (F28 preset row) is treated as putting burden in use for that journey.

## Author dispositions on delegated choices

These are settled. Verification should test that the text matches them, not reopen them.

| Item | Author disposition (2026-12-13) |
|---|---|
| Delegated implementation judgment calls | Accepted. Existing approval classifications unchanged |
| Alternative occupational skill | Retain the GM-approved substitution of one listed alternative skill. A controlled exception; it does not authorize redistributing fixed occupational allocations |
| Travel values (highway 90, farm tractor 20 and 10, off-road difficult terrain 5 km/h) | Accepted as provisional values |
| Vehicle cargo and passenger figures | Accepted as provisional values |
| Default illness treatment once per illness | Accepted |
| EQ-146 price $40–$120, reference 8000 cents | Accepted subject to consistency with catalogue conventions. Checked 2026-12-13: reference price is the range midpoint and masses agree, as for all 127 shared items with both rows; Signal Lost row present; price table row present. Dead Zone inventory carries only a subset of shared items, so no row was added; 5.62 BVU stays in Inventory Rules |

## Evidence that can be reused

Everything in the Execution Record not touched by these decisions: resolution bands, pregenerated characters, competency graph, kit totals other than O-080, combat tables, economy, recipes, agriculture, survival and NPC tables. Do not repeat the full validation.

## Known limits, not counted as findings

- No human playtest, print test or balance judgment.
- The check scripts were not committed; recompute from the text. Scenario entries are desk readings by the agent that made the corrections.
- Software and publication gates listed in source files are outside a paper rules check.
- Balance questions RF-69 to RF-74 and farming returns remain for publication review.
- Historical links to documents not migrated remain, mostly in History.
- The supplementary creation worksheet in Character Creation 7.1.16 belongs to Phase 3.

## Remaining blockers and recommendation

No open findings and no author decision required. **Recommend that the owner consider Phase 2 ready for closure authorization.** A retest of the four corrections before closing is the owner's choice.
