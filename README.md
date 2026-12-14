# Blackbox Protocol — Tabletop Vault

**Status: Phase 1 (migration and remediation) closed 2026-12-13. Phase 2 (mechanical validation) closed 2026-12-14. Phase 3 (character sheet reconciliation) closed 2026-12-14; Phase 4 (completeness audit) authorized and in progress since 2026-12-14; this is not yet the approved definitive baseline.** Continuation: [Migration Register](Migration%20Register.md), latest sections.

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

Publications are derived reader-facing presentations, not alternative rules authorities. The structure is an initial working plan; creator approval is required before treating it as frozen. Do not create empty subject placeholders merely to populate folders.

## Migration guardrails

- Copy from Stormchyld2/Blackbox-Protocol, baseline commit c7802a998b21f92d883dadb69f96e56fb7d1db89. Preserve the original.
- Inventory: Core is the modern master, Signal Lost is its copy with existing crisis prices and supply/service rules, Dead Zone is independent. Keep all three Markdown files in Inventory. No fourth master catalogue.
- Preserve source identifiers, approved rules, tables, era applicability, status and disclosure boundaries. Keep unresolved content explicitly unresolved. Do not simplify rules during transcription.
- Never promote proposals silently. Do not import superseded drafts as rules.
- This repository is currently public. Do not import GM-confidential or restricted material until the owner has resolved the visibility boundary.
- Keep application code, machine data, CI, historical audits and publication build systems outside this vault.
- No canonical switch until source-to-destination coverage and tabletop completeness are verified.
- Track the migration in the [Migration Register](Migration Register.md). No source changes or merges to the old repository are implied by this migration.
