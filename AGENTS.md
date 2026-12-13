# Tabletop vault — standing development instructions

Owner directive, 2026-12-10. These instructions govern all migration and future development.

## Owner directive — repository isolation and scope control (2026-12-13)

Effective immediately, main in Stormchyld2/Blackbox-Protocol-Tabletop is the sole working source for tabletop development and validation. This directive supersedes earlier instructions to continue cross-repository or historical-branch scans. Earlier migration records remain historical evidence; final migration closure and canonical authority cutover remain subject to verification and owner approval.

- Operate exclusively within this repository on the main baseline. Access other repositories, historical branches, or external project sources only with explicit owner authorization.
- Execute only the explicitly authorized task. Do not expand scope, initiate unrelated remediation, or automatically advance to subsequent phases.
- Preserve established canonical authority, approval classifications, paper-only scope, and publication audience boundaries.
- Report missing information, contradictions, and unresolved dependencies as findings. Missing information is not authorization to search elsewhere, import material, invent rules, or make independent design decisions.
- Do not introduce software dependencies or implementation requirements.
- Do not create branches, commits, pull requests, or modify files during read-only assignments. For authorized changes, follow the specific assignment and existing governance.
- Stop upon completion of the assigned task and await owner authorization before proceeding.

Any exception to repository isolation requires explicit owner approval. This directive does not certify migration completeness or resolve outstanding findings.

## Standing instructions

1. Paper tabletop only: printed rules, tables, character sheets and physical dice are sufficient.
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
13. Owner directive, 2026-12-11: public repository visibility is not a blocker to migrating fictional GM-exclusive setting material. Maintain one subject file containing both player-facing and GM-only material, rather than separate duplicate subject files. Mark GM-only passages explicitly with paired Markdown-visible boundaries `**GM ONLY — BEGIN**` and `**GM ONLY — END**` at the appropriate section or passage level; retain existing source audience labels. Player Handbook publication may use only player-facing material outside GM-only boundaries; GM Handbook publication may use both player-facing and GM-only material. Ambiguous audience content must be reviewed before inclusion in the Player Handbook. These labels govern publication audience, not repository visibility or canon approval. Preserve GM-only audience labels and player/GM publication boundaries. This does not authorize publishing credentials, personal data, or non-fictional confidential information. Copy rather than remove original sources.
14. Before starting a new subject, verify the preceding migration and update the single Migration Register. Keep missing content visible; do not create competing registers or empty subject placeholders.

15. No software implementation or interface documentation belongs in this tabletop vault. Exclude application screens, dashboards, UI/UX specifications, APIs, synchronization, networking, notifications, automation requirements, application architecture, build instructions and software test specifications. If a source contains both gameplay rules and software requirements, preserve the complete gameplay rules, values, tables and approval status while leaving implementation details in the original repository. This restriction applies retroactively to all migrated files. Do not mention optional digital play or companion products in gameplay documents. Paper play must be independently complete. Record any exclusions and verify that no gameplay requirement was lost.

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
| `claude/m2-reconciliation` | #166 |
| `claude/session-a1-kit` | #165 |
| `claude/rf105-standard-deprivation` | #164 |
| `claude/playtest-package` | #163 |
| `claude/rf104-animal-water` | #162 |
| `claude/rf103-editorial` | #161 |
| `claude/post-simplification-impl` | #160 |
| `claude/block6-integration` | #159 |
| `claude/block5-survival-equipment` | #158 |
| `claude/block4-crafting-economy` | #157 |
| `claude/rf47-rf50-corrections` | #156 |
| `claude/block3-construction-property-utilities` | #155 |
| `claude/block2-sl-dz-basic-living` | #154 |
| `claude/block1-core-income-housing` | #153 |
| `claude/rf100-damage-events` | #152 |
| `claude/property-economics-implementation` | #151 |
| `claude/rf57-99-100-101-reconciliation` | #150 |
| `claude/n1-n2-reconciliation` | #149 |
| `claude/construction-upkeep-housing-investigation` | #148 |
| `claude/rf08-rf01-implementation` | #147 |
| `claude/rf08-rf01-investigation` | #146 |
| `claude/history-corporate-matrix-registration` | #145 |
| `claude/rf62-rf64-wage-investigation` | #144 |
| `claude/mutation-suite-repair` | #143 |
| `claude/final-audit-decouple` | #142 |
| `claude/rf70-option-a-rf94-clarifications` | #141 |
| `claude/rf94-decisions-rf70-reconciliation` | #140 |
| `claude/rf86-rf94-labor-feasibility` | #139 |
| `claude/dr17-eq146-vet-kit` | #138 |
| `claude/dr25-f17d-rename` | #137 |
| `claude/final-audit-2026-12-09` | #136 |
| `claude/dr14-dr17-dr18-dr20` | #135 |
| `claude/rf87-rf90-partial-labor` | #134 |
| `claude/rf93-dr-matrix` | #133 |
| `claude/rf86-rf70-labor-budget` | #132 |
| `claude/dr26c-household-cycle` | #131 |
| `claude/dr26b-household-production` | #130 |
| `claude/dr26-subsistence-intent` | #129 |
| `claude/dr13-land-value` | #128 |
| `claude/dr12-core-wage-mapping` | #127 |
| `claude/dr11-rent-reference` | #126 |
| `claude/dr10-facility-capacity` | #125 |
| `claude/dr09-size-classes` | #124 |
| `ge06-public-reconciliation` | #123 |
| `ge05-manuscript` | #122 |
| `claude/dr08-infrastructure-rates` | #121 |
| `claude/dr07-era-site-factors` | #120 |
| `claude/dr06-crew-mix` | #119 |
| `claude/dr05-f22c-gaps` | #118 |
| `audit/final-audit-readiness` | #113 |
| `audit/final-register` | #112 |
| `audit/kit-corrections` | #93 |
| `audit/proposed-classes` | #92 |
| `audit/property` | #90 |
| `audit/kit-table` | #89 |
| `audit/d10-d11` | #85 |
| `audit/s4-deps` | #84 |
| `audit/dz-occupations` | #83 |
| `audit/dz-nine` | #82 |
| `audit/f28-resolve` | #81 |

**Not excluded:** open PR branches `chatgpt/r11-market-defaults` (#42), `chatgpt/rf07-paper-reference` (#185), `chatgpt/master-inventory-reference` (#186); remaining unreviewed branches and GM Command/Blackbox OS, Publisher, website and Dice Tray sources. No claim of exhaustive branch or file reconciliation yet.

### Branch scan block — 2026-12-10

Verified zero commits ahead of main (ignore as independent sources; reopen if branch head changes):

- `chatgpt/block-3-rules`
- `chatgpt/block-4-rules`
- `chatgpt/blocks-5-7-gameplay`
- `chatgpt/c5-repository-organization`
- `chatgpt/gm18-campaign-continuity`
- `chatgpt/publication-readiness-stage1`
- `claude/cica-b1-baseline`
- `claude/cica-b2-docs`
- `claude/cica-b3-disclosure`
- `claude/cica-b4-verification`
- `claude/cica-b5-canonical`
- `claude/cica-b5c-history-survey`
- `claude/cica-b7-scenarios`
- `claude/cica-b7b-combat-scenarios`
- `claude/cica-d14-falls`
- `claude/cica-governance`

Compared but not excluded: the following diverged branches require merged-PR and tip verification or content reconciliation:

- `audit/d5-amend`
- `audit/d5-sl-market`
- `audit/d13-verification`
- `audit/dz-history`
- `audit/r11-apply`
- `audit/r11-reconciliation`
- `audit/register-refresh`
- `claude/cica-d1`
- `claude/cica-d4-bvu`
- `claude/cica-d13-kits`
- `claude/cica-d13-labor`
- `claude/cica-d13-rev`
- `claude/cica-d13`
- `claude/cica-n011`

### Branch scan next block — 2026-12-10

Verified zero commits ahead of main; exclude as independent sources, subject to existing reopening rules:

- `claude/cica-quickstart-gap`
- `claude/cica-readiness-baseline`
- `claude/pregens-full-points`
- `claude/pregens-ten`
- `claude/project-thread-00of8o`
- `claude/project-thread-3lt361`
- `claude/project-thread-9232ms`
- `claude/project-thread-ak6lux`
- `claude/project-thread-axneo3`
- `claude/project-thread-f27rz6`
- `claude/project-thread-j8v34g`
- `claude/project-thread-nmafnk`
- `claude/project-thread-nmafnk-audit`
- `claude/project-thread-nmafnk-f10b-rulings`
- `claude/project-thread-nmafnk-mortality`
- `claude/project-thread-nqqwnb`
- `claude/project-thread-qf5pg4`
- `claude/project-thread-qvjp39`
- `claude/project-thread-v7rgpa`
- `claude/project-thread-vx9mwb`
- `core-inventory-catalogue-consolidation`
- `dead-zone-catalogue-consolidation`
- `dice-tray`
- `expanding-history`

Compared but not excluded; require merged-PR and tip verification or content reconciliation:

- `claude/cica-qs-a`
- `claude/cica-qs-d`
- `claude/cica-recon-1`
- `claude/project-thread-klos3r`
- `ge03-manuscript`
- `ge03-manuscript-development`

### Final initial branch comparison block — 2026-12-10

Verified zero commits ahead of main; exclude as independent sources:
- `ge03-public-history-reconciliation`
- `ge04-manuscript`
- `players-handbook`
- `qs01-publication-reconciliation-mainline`
- `retail-expansion`

Diverged; do not exclude pending reconciliation:
- `organizations-factions-development`
- `publication/core-quickstart-foundation`
- `qs01-publication-reconciliation`

### Reconciliation checkpoint — 2026-12-10 (supersedes earlier pending classifications for listed branches)

Each following branch was confirmed identical to the head SHA of its PR merged into main. Exclude as independent sources under rule 16.

| Branch | Merged PR |
|---|---:|
| `claude/cica-d4-bvu` | #59 |
| `claude/cica-qs-a` | #65 |
| `claude/cica-qs-d` | #66 |
| `claude/cica-recon-1` | #67 |
| `claude/cica-d1` | #68 |
| `claude/cica-d13` | #69 |
| `claude/cica-n011` | #70 |
| `claude/cica-d13-rev` | #71 |
| `claude/cica-d13-labor` | #72 |
| `claude/cica-d13-kits` | #73 |
| `audit/register-refresh` | #74 |
| `audit/r11-reconciliation` | #75 |
| `audit/d5-sl-market` | #76 |
| `audit/r11-apply` | #77 |
| `audit/d5-amend` | #78 |
| `audit/d13-verification` | #79 |
| `ge03-manuscript` | #49 |

Remaining diverged branches (not excluded):
- `audit/dz-history`
- `claude/project-thread-klos3r`
- `ge03-manuscript-development`
- `organizations-factions-development`
- `publication/core-quickstart-foundation`
- `qs01-publication-reconciliation`

PRs #42, #185, #186 rechecked and still open/unmerged; retain separately. Branch enumeration returned 177 unique branches including main, with no additional page. Corrected count: 176 non-main branches; 167 excluded, six unresolved diverged, three open PR branches. Earlier conversational cumulative counts were inconsistent and are superseded by this name-based inventory. Other repositories remain unverified.

### Divergence investigation — 2026-12-10

Superseding prior unresolved classifications: `audit/dz-history` (#80) and `claude/project-thread-klos3r` (#40/#41) are verified merged into main; current tips identical to latest merged PR head. Exclude as independent sources under rule 16.

Retain for content reconciliation:
- `organizations-factions-development`: approved organization histories source file exists on branch but not at same path on main; check canonical history locations and disclosure before migration.
- `publication/core-quickstart-foundation`: three publication foundation documents exist on branch but not at same paths on main; compare current Quick Start sources, distinguish research/editorial planning from gameplay.
- `ge03-manuscript-development`: historical manuscript chapter exists on branch but not at same path on main; compare successor history and publication locations.
- `qs01-publication-reconciliation`: PR #47 closed unmerged; branch tip matches that PR. Mainline successor PR #60 merged, but content parity is unverified. Preserve branch pending comparison; do not adopt old rules over newer approved sources.

Updated inventory: 169 exclusions, four unresolved divergent branches, three open PR branches, main separate. No gameplay content migrated in this investigation.

### Supplemental source discovery — 2026-12-10

Open PR metadata and changed-file lists reviewed; no merge or approval transfer: #42 marketplace defaults (Proposed overlay), #185 paper-first construction pricing, #186 master inventory paper snapshot. Retain all three for subject-level authority and data reconciliation. Reported PR counts are not independently verified totals.

Four remaining divergent source branches retained: organization histories (16 historical profiles, possible superseded names), GE03 manuscript (successor history identified, parity pending), Quick Start foundation (research/outlines/planning, check unique tabletop requirements), QS01 closed unmerged #47 (compare newer canonical rules and publication sources). Do not exclude until content disposition is verified.

Additional repositories discovered; main recursive file inventories complete, no truncation. Initial branch enumeration: `Stormchyld2/Blackbox-GM-Command` 622 files/25 branches; `Stormchyld2/Blackbox-Publisher` 22 files/4 branches; `Stormchyld2/blackboxprotocol-ttrpg` 276 files/3 branches; `Stormchyld2/dice-tray-standalone` 126 files/1 branch. Total 1046 files on main and 29 non-main branches. Branch tip comparisons and substantive source review pending. No repository newly excluded. Software-only material remains outside the vault; existing disclosure gate applies.

### Supplemental repository branch comparison — 2026-12-10

Compared all 29 identified non-main branches against their respective main branches. Eight zero-ahead branches are excluded as independent sources under rule 16; their incorporated content on main remains in scope.

Blackbox-GM-Command:
- `chatgpt/inventory-block-2-retailers`
- `f28-versioned-module-manifest`
- `inventory-atomic-trade`
- `inventory-block-4-migration`
- `inventory-block-5-marketplace`
- `inventory-campaign-persistence`
- `inventory-canonical-catalogue`

blackboxprotocol-ttrpg: `wa01-world-archive` (zero ahead).

The following 21 branches remain unexcluded pending merged-PR tip verification or substantive content disposition. Ahead counts are commit graph counts, not evidence of missing tabletop rules.

| Repository | Branch | Ahead |
|---|---|---:|
| Blackbox-GM-Command | `chatgpt/c5-source-compatibility` | 1 |
| Blackbox-GM-Command | `chatgpt/campaign-accessibility` | 6 |
| Blackbox-GM-Command | `chatgpt/campaign-recoverable-deletion` | 8 |
| Blackbox-GM-Command | `chatgpt/campaign-versioned-persistence` | 9 |
| Blackbox-GM-Command | `claude/creator-dashboard` | 5 |
| Blackbox-GM-Command | `claude/creator-save-flow` | 1 |
| Blackbox-GM-Command | `claude/creator-settings-dice` | 1 |
| Blackbox-GM-Command | `claude/initiative-modifier` | 1 |
| Blackbox-GM-Command | `claude/project-thread-4j5hxc` | 5 |
| Blackbox-GM-Command | `claude/project-thread-57mkla` | 8 |
| Blackbox-GM-Command | `claude/project-thread-b87dzf` | 2 |
| Blackbox-GM-Command | `claude/project-thread-lyxbhn` | 1 |
| Blackbox-GM-Command | `claude/project-thread-sfetx8` | 36 |
| Blackbox-GM-Command | `docs/inventory-marketplace-architecture` | 2 |
| Blackbox-GM-Command | `inventory-block-5-completion` | 114 |
| Blackbox-GM-Command | `inventory-marketplace-integration` | 6 |
| Blackbox-GM-Command | `shared-inventory-engine` | 5 |
| Blackbox-Publisher | `docs/publisher-foundation` | 11 |
| Blackbox-Publisher | `feature/publisher-workspace` | 20 |
| Blackbox-Publisher | `prototype/vivliostyle` | 1 |
| blackboxprotocol-ttrpg | `photography/run-46998890055-1` | 1 |

Standalone Dice Tray has only main. No entire repository newly excluded; source content on main remains unverified. No gameplay content changed.

### Supplemental branch reconciliation checkpoint — 2026-12-10

Supersedes earlier pending classifications for these branches. Current branch tips identical to PR heads merged into respective main branches:

| Repository | Branch | PR |
|---|---|---:|
| Blackbox-GM-Command | `chatgpt/campaign-versioned-persistence` | #55 |
| Blackbox-GM-Command | `claude/creator-dashboard` | #64 |
| Blackbox-GM-Command | `claude/creator-save-flow` | #65 |
| Blackbox-GM-Command | `claude/creator-settings-dice` | #66 |
| Blackbox-GM-Command | `claude/initiative-modifier` | #27 |
| Blackbox-GM-Command | `claude/project-thread-57mkla` | #67 |
| Blackbox-GM-Command | `claude/project-thread-b87dzf` | #73 |
| Blackbox-GM-Command | `shared-inventory-engine` | #68 |
| Blackbox-Publisher | `docs/publisher-foundation` | #1 |
| Blackbox-Publisher | `prototype/vivliostyle` | #2 |

Exclude `blackboxprotocol-ttrpg` branch `photography/run-46998890055-1` from tabletop source audit: complete changed-file listing contains only product image assets and image manifest; reopen if branch changes. No asset deletion.

Remaining supplemental branches: nine GM Command branches below and Publisher `feature/publisher-workspace`. Changed-file lists screened, but implementation-only classification and substantive parity remain unverified. In particular GM Command `claude/project-thread-sfetx8` contains approved decisions and supplier data; Publisher workspace includes publication templates; architecture/handoff documents require scope review. Code-only changes are not automatically proof of no unique game rules.

- `chatgpt/c5-source-compatibility`
- `chatgpt/campaign-accessibility`
- `chatgpt/campaign-recoverable-deletion`
- `claude/project-thread-4j5hxc`
- `claude/project-thread-lyxbhn`
- `claude/project-thread-sfetx8`
- `docs/inventory-marketplace-architecture`
- `inventory-block-5-completion`
- `inventory-marketplace-integration`

Cumulative: 188 excluded of 205 non-main branches; 10 supplemental and four original divergent branches remain for content disposition, plus three original open PRs. No gameplay changes or merges.

### Supplemental branch content screening — 2026-12-10

Exclude as independent tabletop migration sources (scope classification, not merged status): GM Command `chatgpt/c5-source-compatibility` (PR #76 source extraction/CI), `chatgpt/campaign-recoverable-deletion` (#51 application undo/storage), `claude/project-thread-lyxbhn` (#75 developer handoff, read in full; reiterates original rules authority), `docs/inventory-marketplace-architecture` (read architecture specification; implementation only). Preserve original branches and reopen if changes or specific authority conflicts arise. Publisher `feature/publisher-workspace` reviewed by changed-file inventory and template contents; older publication list is not canonical, no implementation migration; retain pending package specification comparison. GM `chatgpt/campaign-accessibility` (#49) retain for essential clue flags; `claude/project-thread-4j5hxc` (#85) retain pending code-level screening of encounter changes despite notification-focused PR; `claude/project-thread-sfetx8` (#78) retain for supplier provenance, R14 identifies legacy 5-settlement directory versus canonical 78-settlement data; do not treat legacy data as authority. `inventory-block-5-completion` (#86) and `inventory-marketplace-integration` (#82) retain for economic procedure/authority review; unmerged implementation is not approved rules. Earlier OS D11 widget decision does not override later canonical retirement of Condition Rating. No source content transferred. Cumulative 192 exclusions, six supplemental branches pending, four original divergent branches pending, three original open PR branches. Main content review remains pending.

### Targeted canonical comparison — 2026-12-10

Exclude GM Command `chatgpt/campaign-accessibility` (#49) as independent tabletop migration source: essential conclusion designation implements GM-06; canonical GM-06 and destination Investigation.md both preserve minimum two independent routes, preference for three, and destination preserves independent prerequisite and obvious evidence requirements. UI accessibility changes remain in software. Exclude Publisher `feature/publisher-workspace` (#3) as independent tabletop migration source: package specification, publishing pipeline and templates reviewed; twelve-title preset is superseded by canonical F29 publication revisions. No manuscript or gameplay authority inferred. Reopen either exclusion if branch changes or authority conflict arises.

Remaining supplemental branches: GM `claude/project-thread-4j5hxc` (player-facing encounter disclosure comparison), `claude/project-thread-sfetx8` (legacy supplier provenance), `inventory-block-5-completion` (Proposed playtest stock defaults and economic reconciliation), `inventory-marketplace-integration` (transaction procedure authority). No unmerged software behavior promoted to canonical rules. Cumulative 194 exclusions of 205; four supplemental and four original divergent branches plus three original open PRs remain. No gameplay files changed.

### Supplier and economic authority checkpoint — 2026-12-10

Canonical main supplier-branches.json read and parsed: 15 chains, 78 settlements. supplier-master-inventories.json read and parsed: 15 inventories, 176 local item records. GM Command `claude/project-thread-sfetx8` (#78) remains a legacy provenance reference, not a canonical supplier authority; exclude its interface and legacy directory as independent rules sources, retain provenance until item-level reconciliation. F18 main confirms the general paper exchange procedure; GM Command `inventory-marketplace-integration` (#82) remains supplemental pending order/return detail review. `inventory-block-5-completion` (#86) contains Proposed stock policy; no promotion or copying of unapproved defaults. `claude/project-thread-4j5hxc` (#85) remains pending disclosure comparison; GM-02 read but does not establish parity with the application-specific visibility projection. No new unconditional branch exclusions claimed; count remains 194 of 205. No gameplay files changed.

### Paper tabletop presentation standard — owner direction 2026-12-10

Use traditional Dungeons & Dragons and Call of Cthulhu publication organization as presentation benchmarks only; retain Blackbox Protocol's own mechanics, canon, D100 resolution and approved publication lineup. Organize authoritative subject material for player rules, GM guidance, setting, equipment, adventures and printable references. Each applicable subsystem should explain its purpose, prerequisites, paper-play procedure, dice resolution, outcomes, reference tables, examples and era differences. Preserve existing content and approval status; do not invent missing mechanics during migration. Paper, pencils and dice must suffice. Software source inspection is permitted only to identify unique tabletop decisions; never migrate implementation, interface, engine, API, software tests or publishing infrastructure. Apply this scope retroactively. Keep confidential GM content out of the public destination pending disclosure review. Do not reorganize existing subjects or change publication scope without owner approval.


## Owner clarification — paper-only scope

No companion-product references, digital play modes, technical implementation history or technical testing instructions in gameplay documents. Preserve fictional occupations and in-world technology as game content. Retain source provenance and migration exclusions in governance records only. Do not remove or redesign approved mechanics during editorial cleanup.

## Owner directive — subject-first completeness audit (2026-12-11)

The tabletop vault is the intended sole authoritative source for the complete paper TTRPG after verified migration and owner-authorized cutover. This directive refines the workflow without narrowing scope or invalidating completed work.

- Audit by subject across all relevant repositories, branches, pinned baselines, later approved changes and accessible owner decisions. Preserve existing verified exclusions and reopen them under rule 16; recheck previously empty repositories before final certification.
- Before copying, inventory source passages, tables, identifiers, dependencies and approval status; compare substantive content against the destination. Account for each unique tabletop requirement and record its source revision and disposition in the existing Migration Register. A matching filename, citation, commit or test is not content parity.
- Consolidate into the authoritative subject location without deleting unique material. Separate lore from rules and mechanics; use cross-references instead of competing rules. Preserve provisional and conflicting decisions with explicit status and provenance; do not silently resolve ambiguity or promote proposals.
- Classify publication audience during reconciliation at passage level. Rule 13 supersedes earlier public-repository disclosure wording for fictional GM-only lore. Review mixed or ambiguous passages before Player Handbook use; GM-only tags are not access controls. Preserve non-fictional confidentiality and other applicable safety boundaries.
- Verify destination content against source after migration, including paper-play completeness, cross-subject references and audience boundaries. Record any omissions, exclusions or deferred items explicitly; do not certify a subject with unexplained gaps. Keep original sources unchanged.
- Finish the open corporate reconciliation first, recording owner-approved fictional incident names, years and broad historical outcomes as GM-only canon, and explicitly account for any deferred material. Then apply the subject-first workflow to remaining subjects and revisit earlier migrations for parity and classification.
- Before authority cutover, perform a separate completeness pass from the source inventory rather than relying on prior migration claims. Resolve or explicitly disclose every remaining gap and obtain owner authorization. No software implementation, new mechanics or scope expansion is authorized.


## Owner directive — recovery-first migration (2026-12-11)

Continue from the current checkpoint; do not restart, roll back, or repeat completed audits. This directive supersedes earlier sequencing requirements, including rule 14 and the subject-first directive, where they require editorial reconciliation before advancing.

1. Find outstanding tabletop sources in the existing repository and branch inventory; retain verified exclusions and original sources unchanged.
2. Recover in practical batches into the existing subject folders. Preserve approval status, source references, existing audience labels, and unique tabletop content within scope. Keep unresolved competing versions clearly identified, not silently overwritten. Do not transfer software implementation or sensitive operational details; account for excluded material through source references and appropriate non-operational narrative context.
3. Verify that the intended transfer arrived and update the single Migration Register with source, destination, and any deferred issues. Do not delay the next recovery batch for paragraph-level publication classification, editorial normalization, or conflict resolution that can safely wait.
4. Carry the outstanding Step 2 classification and editorial checks forward as explicit deferred items; do not represent deferred work as complete. Continue collecting remaining tabletop subjects without reopening completed work.
5. After recovery, reconcile conflicts, complete publication-audience review and independently verify paper-play completeness before owner-authorized authority cutover. Existing canon, mechanics, paper-only scope, and source-preservation safeguards remain unchanged.

## Phase Completion and Advancement Governance

Owner directive, 2026-12-13. Applies to all five audit phases. It adds to the restrictions above and removes none of them.

1. Each development and audit phase must be substantively completed before the next phase begins.
2. Identifying, documenting or registering a deficiency does not constitute remediation.
3. Successful commits and passing checks do not establish substantive completeness.
4. Missing specifications, incomplete mechanics, unresolved contradictions and inconsistent canonical records must be resolved within the applicable phase.
5. Mechanically complete provisional rules may retain their playtest-required classification.
6. Continue all independent authorized work while other findings await author decisions.
7. Consolidate related author decisions into coherent decision packages.
8. Do not stop after individual corrections, work packages or successful commits.
9. Never bypass repository access restrictions or invent missing canonical authority.
10. Stop when all assigned work is complete or no further authorized work can proceed.
11. Formal phase closure and advancement require explicit author approval.


## Anti-Hamster Protocol — Mandatory Forward Progress

Owner directive, 2026-12-13. Applies within the authorized assignment and all five audit phases; existing repository isolation and approval restrictions remain in force.

The project prohibits repetitive audit and remediation cycles that repeatedly identify the same deficiencies without resolving them.

### 1. Audit once, remediate, verify

Do not repeat a completed audit unless:

- Canonical material has materially changed.
- A correction requires targeted revalidation.
- Evidence demonstrates the previous audit was incomplete or incorrect.

### 2. Persistent findings

Every identified deficiency must have a persistent unique identifier, source reference, required correction, acceptance criteria and current status in the existing Migration Register or its established finding records.

Rediscovering an existing deficiency does not constitute a new finding or forward progress.

### 3. Mandatory progress accounting

Every remediation report must identify:

- Outstanding findings at the beginning of the assignment.
- Existing findings resolved.
- Newly discovered unique findings.
- Reopened findings and justification.
- Outstanding findings at the end of the assignment.
- Net reduction in outstanding deficiencies.
- Evidence supporting each closure.

### 4. Remediation takes precedence

When a deficiency is already identified and sufficient authority exists to correct it, implement the correction instead of conducting another general audit.

Do not repeatedly survey known deficiencies.

### 5. No administrative closure

A finding is not resolved merely because it has been documented, registered, reclassified, transferred, deferred or assigned to another work package.

Substantive resolution requires implementation and verification against acceptance criteria.

### 6. Preserve completed work

Maintain a persistent record of completed remediation and supporting evidence.

Do not restart completed work without a documented reason.

### 7. Continuous execution

Continue through authorized remediation packages without stopping after individual commits.

Consolidate genuine blockers and author decisions.

### 8. Phase advancement

A phase cannot advance while unresolved deficiencies within its required scope remain.

Mechanically complete rules awaiting scheduled playtesting are not equivalent to incomplete mechanical specifications.

The objective is measurable forward progress toward a complete, executable tabletop roleplaying game, not the production of increasingly detailed audit reports.

## Owner directive — exclusive tabletop completion and handoff (2026-12-13)

The paper tabletop game is the sole active development product. Suspend publication manuscripts, Quick Start production, publication artwork and layout, software, website expansion and parallel framework development. Preserve existing assets and repositories unchanged. Resume each only on explicit owner authorization.

The current agent assignment ends at Phase 5: (1) migration and remediation, (2) mechanical validation, (3) character sheet reconciliation, (4) five-question substantive completeness audit, and (5) final readiness and owner approval of the tabletop baseline. Complete all required tabletop specifications, supporting records, dependencies and executable paper procedures across all three eras. Retain provisional classifications without treating them as missing specifications.

Human playtesting is the owner's separate downstream responsibility, after tabletop development and subsequent Quick Start preparation. Human playtesting, observed session timings and physical print testing are not current agent deliverables, phase gates or outstanding remediation blockers. Preserve historical evidence and playtest-required classifications; distinguish untested but complete mechanics from incomplete mechanics. Do not claim human validation has occurred.

Use Claude and Codex for complementary authorized work, not duplicate broad audits. Continue from verified checkpoints, prioritize known deficiencies, consolidate genuine decisions, and minimize administrative overhead. Existing repository isolation, safety boundaries, canonical approval rules and explicit owner phase-advancement requirements remain in force. No automatic expansion of authority is granted.
