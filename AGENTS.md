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

Source baseline: Stormchyld2/Blackbox-Protocol at c7802a998b21f92d883dadb69f96e56fb7d1db89. Open source PRs #185 and #186 are outside that baseline and require separate reconciliation.
