# Blackbox Protocol — Tabletop Vault

**Status: Phase 1 (migration and remediation) closed 2026-12-13. Phase 2 (mechanical validation) closed 2026-12-14. Phase 3 (character sheet reconciliation) closed 2026-12-14; Phase 4 (completeness audit) closed 2026-12-14. Phase 5 (final readiness and rules freeze) prepared, awaiting independent verification and owner confirmation, with the [rules freeze](Mechanical%20Rules%20Freeze%20Record.md) not active; this is not yet the approved definitive baseline.** Continuation: [Migration Register](Migration%20Register.md), latest sections.

A paper tabletop roleplaying game reference. Printed rules, tables, character sheets and physical dice are sufficient for play.

## Permanent organization

The following is the initial destination plan. Each subject has one file; related subjects are linked, not duplicated. Era differences belong in the subject file unless an explicit era split is listed. Inventory and history are deliberately split by era.

| Folder | Subject files |
|---|---|
| History | Corporate History.md; Core History.md; Signal Lost History.md; Dead Zone History.md |
| Inventory | Core Inventory.md; Signal Lost Inventory.md; Dead Zone Inventory.md |
| Rules and Mechanics | Game Foundations.md; Resolution.md; Character Creation.md; Attributes.md; Skills.md; Competencies.md; Occupations.md; Advancement and Training.md; Time and Actions.md; Combat.md; Injuries and Recovery.md; Psychology.md; Investigation.md; Social Interaction.md; Inventory Rules.md; Economics and Trade.md; Travel and Environment.md; Survival.md; Disease.md; Agriculture.md; Crafting.md; Construction.md; Property and Facilities.md; Factions and Followers.md; World Simulation.md; Optional Rules.md |
| Worldbuilding | Corporations.md; Organizations.md; Factions.md; Countries and Regions.md; Settlements.md; Notable People.md; Hazards and Animals.md; Technology and Culture.md |
| Game Master | Game Master Rules.md; NPCs.md; Encounters.md; Campaign Management.md |
| Adventures | Zero Day.md; Fractured Authority.md; Dead Air.md; Solo Adventures.md |
| Characters | Pregenerated Characters.md; Character Sheets.md |
| Publications | Player Handbook.md; Game Master Handbook.md; Player Quick Start.md; Game Master Quick Start.md |

### Roadmap: planned, not yet written (author decision D-P4-04, 2026-12-14)

None of these is needed to run the tabletop rules.

| Planned item | Where its subject is covered now | When |
|---|---|---|
| Adventures: Fractured Authority, Dead Air | Not needed for any rule; Zero Day and Solo Adventures are playable. A proposed Dead Air brief and handouts are kept in Zero Day | Future adventure work |
| Player and Game Master Quick Starts; further manuscripts and publication material | Rules in this vault | Future publication work |
| Game Master: Encounters | Encounter procedure in Combat and Time and Actions; group rules in Combat; NPC archetypes; GM-02 | Future adventure work |
| Worldbuilding: Factions | Faction mechanics in Factions and Followers; setting groups in Organizations and Corporations | Worldbuilding completeness audit, after Phase 5 |
| Worldbuilding: Countries and Regions, Notable People, Technology and Culture | Partly in the History files; equipment by era in the Inventory files | Worldbuilding completeness audit, after Phase 5 |

Publications are derived reader-facing presentations, not alternative rules authorities. The structure is an initial working plan; creator approval is required before treating it as frozen. Do not create empty subject placeholders merely to populate folders.

## Source authority

`main` of this repository is the authoritative source for Blackbox Protocol tabletop mechanics and supporting mechanical records (owner approval, 2026-12-14). Migration from Stormchyld2/Blackbox-Protocol (baseline commit c7802a998b21f92d883dadb69f96e56fb7d1db89) is closed; that repository is preserved as provenance only and does not override this vault.

- Inventory: Core is the modern master, Signal Lost is its copy with existing crisis prices and supply/service rules, Dead Zone is independent. Keep all three Markdown files in Inventory. No fourth master catalogue.
- Preserve source identifiers, approved rules, tables, era applicability, status and disclosure boundaries. Keep unresolved content explicitly unresolved. Do not simplify rules during transcription.
- Never promote proposals silently. Do not import superseded drafts as rules.
- The repository is public. Under AGENTS rule 13, GM-only material may be kept here and must be marked.
- Keep application code, machine data, CI, historical audits and publication build systems outside this vault.
- Record changes and findings in the [Migration Register](Migration%20Register.md). Nothing here changes or merges into the old repository.
