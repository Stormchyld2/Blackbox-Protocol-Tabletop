# Phase 4 Validation Matrix

Five-question completeness audit, 2026-12-14. Desk review by Claude, updated after author decisions D-P4-01 to D-P4-04 and the corrections from Codex's independent verification (P4-IV-001 to 003). **Phase 4 closed 2026-12-14** by the owner on verified commit `60e592581c077a2d9ec04828acc24a7c65237c82`.

**Questions.** E existence, C completeness, Cn consistency, X executability at the table, I integration. **Y** means no open deficiency was found on the stated basis. **Open** names a recorded finding. Covers Core, Signal Lost and Dead Zone. "P2 WPn" reuses the [Phase 2 Validation Matrix](Phase%202%20Validation%20Matrix.md) with its scenario records, without repeating them.

| Subsystem | E | C | Cn | X | I | Basis | Findings |
|---|---|---|---|---|---|---|---|
| Fundamental resolution | Y | Y | Y | Y | Y | P2 WP1; opposed table and derived values rechecked | — |
| Character creation and development | Y | Y | Y | Y | Y | P2 WP2; budgets table added | P4-006, P4-021 |
| Attributes, skills, competencies, occupations | Y | Y | Y | Y | Y | P2 WP1–3; scripted check of 352 profiles | P4-021 |
| Advancement, training, languages, credentials | Y | Y | Y | Y | Y | P2 WP3 | P4-017, P4-021 |
| Combat and condition resolution | Y | Y | Y | Y | Y | P2 WP5; procedure reread | P4-015 |
| Health, disease, recovery, psychology | Y | Y | Y | Y | Y | P2 WP5, WP8; injury and stress procedures reread | P4-011 |
| Equipment, inventory, resource accounting | Y | Y | Y | Y | Y | P2 WP4; pointer checks | P4-016 |
| Economy, purchasing, trade, barter | Y | Y | Y | Y | Y | P2 WP6; listing procedure and household economics checked against F18, F20 and household production | P4-014, RF-22 (resolved) |
| Crafting and construction | Y | Y | Y | Y | Y | P2 WP7; D8 hold is an approved exclusion | P4-016, P4-020 |
| Property, agriculture, settlements | Y | Y | Y | Y | Y | P2 WP7, WP8 | P4-012, P4-016 |
| Travel, environment, survival | Y | Y | Y | Y | Y | P2 WP8 | P4-016 |
| Investigation and social interaction | Y | Y | Y | Y | Y | P2 WP9; procedures reread | — |
| Factions, followers, world simulation | Y | Y | Y | Y | Y | P2 WP9; helper rules and eligibility thresholds reread | P4-017 |
| Optional modules and complexity | Y | Y | Y | Y | Y | P2 WP10 | P4-010, P4-017 |
| Era transitions | Y | Y | Y | Y | Y | P2 WP9, WP11; thresholds agree between World Simulation and GM rules; authority wording aligned after P4-IV-002 | P4-018 |
| Character sheets and records | Y | Y | Y | Y | Y | Phase 3 matrix; not repeated | P4-015 |
| GM procedures and campaign management | Y | Y | Y | Y | Y | P2 WP10; GM-02 (Proposed) added and linked; corrected after P4-IV-001 and 003 | P4-007, P4-008, P4-018 |
| History, worldbuilding, continuity | Y | Y | Y | Y | Y | Mechanically relevant and disclosure items only; full audit deferred | P4-019, P4-022, P4-024 |
| Corporations, organizations, factions (setting) | Y | Y | Y | Y | Y | Targeted checks only (see limits) | P4-001 |
| Player and GM disclosure boundaries | Y | Y | Y | Y | Y | Marker balance; searches for GM-only names, facts and restricted labels in player-facing files | P4-024 |
| Cross-system dependencies and references | Y | Y | Y | Y | Y | P2 WP11; link and anchor sweep, 0 broken; no rule needs an outside link or software | P4-001, P4-003, P4-004, P4-018, P4-020, P4-023 |

## Limits of this evidence

- History and setting prose was not reread end to end. Ratings for it cover items that affect mechanics or disclosure only. The comprehensive worldbuilding audit is approved for after Phase 5 and has not been performed.
- Disclosure was checked by searching for GM-only names, facts and labels, not by a sentence-by-sentence read. A leak worded without them could remain.
- The 244 outside links are provenance, historical citations and product references. No rule needs one to be run; they were not fetched.
- Executability is a paper reading. No human playtest or print test was performed, and neither is a Phase 4 criterion.
- Proposed and provisional rules remain Proposed. GM-02 is Proposed.

## Open items

No Phase 4 finding is open. See the [Migration Register](../Migration%20History/Migration%20Register.md#phase-4-findings-and-decision-register) for earlier economic observations and the deferred worldbuilding scope.

## B05 targeted validation

Post-freeze comparative correction, 2026-12-16. **Internal pass. Independently verified by Claude, 2026-12-15, against the pinned Blackbox and research evidence; verdict close.** See the [verdict](https://github.com/Stormchyld2/ttrpg-mechanical-research/blob/main/10-Verification/Claude.md). The earlier Phase 4 result stands. Governing text is [GM-09 B05](../../Rules%20and%20Mechanics/Survival.md#b05), [preset continuity](../../Rules%20and%20Mechanics/Optional%20Rules.md) L280,300 and [stamina recovery](../../Rules%20and%20Mechanics/Injuries%20and%20Recovery.md) L58,191–192.

Checked the written transitions against exact fractional arithmetic for Advanced and Simulation entering Standard in Core, Signal Lost and Dead Zone. Apply each era's available supply to declared demand once. B05 changes neither access nor stock. Use one F17 consumption record and one GM-09 review per event. No second charge on changing era, preset or tracking method.

Case | Observed desk result
---|---
Water only, then mirrored for food | Miss one day and half the next. Balance 1.5 and protected loss 5 + 3 = 8 persist through the change. No rounding to the water threshold of 2. Six full days yield 1.25, 1, 0.75, 0.5, 0.25, 0. Standard starts clear.
Both counters and threshold | From water 1 and food 3 the switch alone changes neither. A fully missed day adds 10 loss and reaches 2 and 4. Apply the shared deprived effect once. An integer balance under fractional accounting still uses quarter-day recovery.
Different clearing days | With water 0.25 and food 0, full water and half food leave 0 and 0.5, add 3 loss and keep Standard pending. Two fully supplied days clear food. Tested quarter-day pairs from 0 through 2.25 against four times the larger balance in fully supplied days.
Repeated changes and party | Standard → original preset → Standard → Standard leaves balances and review unchanged. Cancel stale pending instructions on return. A clear companion switches immediately. Other mechanics proceed for both.
Whole-day control | After activation, missing a day adds one tick and 5 loss. Half supply adds nothing and earns no full day. Three full days retain the tick. The fourth removes it. No fractional days carried into the streak.
Recovery | With maximum 40 and only 8 protected loss, eligible rest cannot restore that loss while either counter remains. Clearing leaves 32. A subsequent eligible hour grants up to 10, capped at 40. No immediate refund or duplicate sleep credit.

Checked GM procedure L261, F28 reconciliation L165 and Character Sheets L150 against the tracker. No changes to earlier B01–B04 rules. F36 playtesting remains downstream.

## Targeted post-recovery integration verification — 2026-12-18

Scope: owner's Phase 7 remediation authorization, review baseline `d9b5d7a508a715b2459a53b289deaf459b93cf1a`; publication based on `543c81635b19b926c69ddc22b4c40eab2505de0e` (concurrent OD-25 SRD-only edit and administrative records preserved). Reuses Phase 4 closure; neither reopens it nor repeats the general audit. Verification is a desk reading of the affected active tabletop records and earlier pinned evidence already recorded on main, not human or print testing.

| Dependency | Observed result / disposition |
|---|---|
| GM-02 and GM-15 → R01–R06, F11, F12/F12A/B, F13 | Present with paper procedures, examples and governing references. Checked D100 degree and margin examples (60/29 strong, 90/50 standard), extended progress 2+0+3+1=6 in four intervals, two helpers +10 and target clamp; six-second round and action budget, initiative formula, reaction-before-dice, abstract harm 3+1+1−2=3 and corresponding injury band, armor cap 3, Standard encounter-based expenditure, successful Suppress penalty and existing load cost, incapacitation and stabilization owner. Danger labels remain qualitative and Proposed. |
| GM-15 → Human Playtest | Corrected obsolete edition statement and section pointer; the restored aid does not supersede GM-01/owning rules. F36 is deferred; no performed human sessions or timing/print tests. |
| F15A–C → R02/R03 and Stage 1 | OD-21 grades, progress targets 3/6/10, difficulty ladder and combined helper/preparation cap agree with R02/R03; causality limitation remains explicit. EQ-052 is specifically reserved by the Stage 1 task-scope ruling and remains an owner concordance decision; no silent skill change. |
| F17/F18/F20/F21 → catalogue | The current recovered identity, rules/status, supporting cross-reference and retailer-link sets match (215 each); 134 explicit condition rows remain separately recorded. Core and Signal Lost listing tables each contain 2,146 rows; recovered links 215; shared identities 2,275. The 631 inherited Dead Zone identities all resolve to the contemporary master; 2,417 retained plus 549 recovered supplier links; 176 local identities, 265 local supplier links; 173 local price rows. The 146 equipment archetypes, F17C local candidates, water vessels, R-02 package accounting, food references and OD-23/24 exceptional holds/visibility/kit dispositions remain in the owning rules. No source-specific omitted supporting fields declared reviewed or permanently rejected. |
| Organizations → Core histories | Five obsolete links corrected to the matching public Core dossier files; read each destination heading and profile to verify identity. No GM-classified link or prose change. |
| Era eligibility (P4-IV-002/003) | Game Foundations, Campaign Management and World Simulation continue to distinguish provisional 0–6 indicator scale, approved eligibility thresholds, GM-controlled forward progression, no automatic transition or reversal. GM-02 indexes remain Proposed. |

This evidence is bounded to the touched dependencies and previous Phase 4 acceptance criteria above. Phase 4 remains closed. EQ-052 and unresolved source-field/disclosure scope remain visible in the Development Register; the archival matrix does not authorize a new design decision.
