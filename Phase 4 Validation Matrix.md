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

No Phase 4 finding is open. See the [Migration Register](Migration%20Register.md#phase-4-findings-and-decision-register) for earlier economic observations and the deferred worldbuilding scope.
