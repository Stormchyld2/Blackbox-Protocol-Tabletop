# Tabletop vault — standing development instructions

Owner directive, 2026-12-10. These instructions govern all migration and future development.

1. Tabletop first: printed rules, tables, character sheets and dice are sufficient. Software is optional and separate.
2. One subject, one Markdown file, one authoritative location. Three inventory files together in Inventory; Core and Signal Lost share product identities, Dead Zone is independent. History has Corporate, Core, Signal Lost and Dead Zone files.
3. Copy, never destroy. Preserve the original repository and pinned source baseline; do not change it as part of migration.
4. Preserve complete gameplay content, tables, identifiers, numerical values, era applicability, dependencies and source provenance. No abbreviated migration presented as complete.
5. No unauthorized changes to mechanics, prices, canon, scope or balance. Separate migration from redesign.
6. Verify every migrated subject against its source; record omissions and unresolved contradictions explicitly. Source-text parity is not proof of tabletop completeness.
7. Preserve approval and playtest status. Proposed material stays Proposed.
8. Keep software architecture, implementation and build artifacts outside the game vault.
9. Keep infrastructure and branches minimal; use validation tools only when they materially help.
10. Finish the game, not a framework for developing the game. No scope expansion without owner approval.
11. Do not declare completion based on green tests or file counts. Verify playable procedures, tables, cross-subject consistency and disclosure boundaries.
12. The original repository remains authoritative until migration is verified and the owner authorizes transfer.
13. The destination is public: do not publish confidential GM material or unreleased secrets. Preserve references to unresolved disclosure review without exposing their contents.
14. Before starting a new subject, verify the preceding migration and update the single Migration Register. Keep missing content visible; do not create competing registers or empty subject placeholders.

15. No software implementation or interface documentation belongs in this tabletop vault. Exclude application screens, dashboards, UI/UX specifications, APIs, synchronization, networking, notifications, automation requirements, application architecture, build instructions and software test specifications. If a source contains both gameplay rules and software requirements, preserve the complete gameplay rules, values, tables and approval status while leaving implementation details in the original repository. This restriction applies retroactively to all migrated files. Optional digital play may be acknowledged as a game principle, but paper play must never depend on software. Record any exclusions and verify that no gameplay requirement was lost.

Source baseline: Stormchyld2/Blackbox-Protocol at c7802a998b21f92d883dadb69f96e56fb7d1db89. Open source PRs #42, #185 and #186 are outside that baseline and require separate reconciliation.


## Source scan exclusions (owner direction 2026-12-10)

16. Maintain this ignore list as a scan checkpoint. Ignore excluded repositories entirely and ignore verified historical branches as independent migration sources, not their incorporated content on main. Do not delete branches. Reopen an exclusion if its head changes, new owner authority is discovered, or a specific unresolved conflict requires historical evidence. Squash-merged branches may compare as diverged: merged PR metadata and unchanged branch tip are required to establish this exclusion; do not treat divergence alone as unmerged content. Continue scanning remaining Blackbox repositories and branches; no software implementation migrates.

**Excluded repositories:** `Stormchyld2/Catalyst` and `Stormchyld2/Catalyst-Character-Builder` (different software line, owner directive). `Stormchyld2/Blackbox-Character-Creator` and `Stormchyld2/Cindrix-ttrpg-foundation` (zero-size, no branches at time of check; reconsider only if populated).

**Original Blackbox-Protocol branches to ignore as separate sources:** `archive/pre-c5-layout-2026-12-03` (main comparison: zero ahead). The following branch tips were each verified identical to the head of a PR merged into main. Use main for their current material and retain PR history only for authority disputes.

| Branch | Merged PR |
|---|---:|
| `audit/agriculture` | #88 |
| `audit/comprehensive-audit` | #102 |
| `audit/construction-materials` | #100 |
| `audit/construction-materials-families` | #109 |
| `audit/crafting-materials` | #87 |
| `audit/cross-skill` | #86 |
| `audit/d15` | #91 |
| `audit/property-audit` | #95 |
| `audit/dr01-energy-bases` | #114 |
| `audit/dr01-followup-dr02` | #115 |
| `audit/d7-construction-mapping` | #98 |
| `audit/design-notes-84-reconcile` | #104 |
| `audit/dr03-livestock` | #116 |
| `audit/dr04-food-pricing` | #117 |
| `audit/dz-local-candidates` | #111 |
| `audit/o080-vet-archetype` | #110 |
| `audit/f22b-valuation-rental` | #108 |
| `audit/facility-capacities` | #107 |
| `audit/f22d-crew-mechanization` | #106 |
| `audit/f20a-conversions-livestock` | #105 |
| `audit/f22c-f22e-amendments` | #103 |
| `audit/f22b-lease-validation` | #101 |
| `audit/f22e-ownership` | #99 |
| `audit/property-maintenance` | #97 |
| `audit/f20a-assumptions` | #96 |
| `audit/f20a-revision` | #94 |
| `chatgpt/rf07-glass-dollar` | #184 |
| `chatgpt/rf07-pricing-approval` | #183 |
| `claude/rf05-rf07-construction-pricing` | #182 |
| `claude/rf103-close` | #181 |
| `claude/rf104-shared-water-table` | #180 |
| `claude/c2-canned-case` | #179 |
| `claude/c5-food-energy-approval` | #178 |
| `claude/c1-c4-ration-vessel-data` | #177 |
| `claude/rf106-proposal-data-decisions` | #176 |
| `claude/data-completion-c3-rf106` | #175 |
| `claude/group4-dz-market` | #174 |
| `claude/group3-property-upkeep` | #173 |
| `claude/group5-ration-mass-animal-water` | #172 |
| `claude/group2-property-economy` | #171 |
| `claude/f28-f13-row-split` | #170 |
| `claude/preset-penalty-clarification` | #169 |
| `claude/trauma-kit-penalty-cap` | #168 |
| `claude/combat-chain-corrections` | #167 |

**Not excluded:** open PR branches `chatgpt/r11-market-defaults` (#42), `chatgpt/rf07-paper-reference` (#185), `chatgpt/master-inventory-reference` (#186); remaining unreviewed branches and GM Command/Blackbox OS, Publisher, website and Dice Tray sources. No claim of exhaustive branch or file reconciliation yet.
