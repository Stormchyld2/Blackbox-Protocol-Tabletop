# Blackbox Protocol tabletop instructions

## Authority and scope

- Work only on `main` in `Stormchyld2/Blackbox-Protocol-Tabletop`. The owner approved this source on 2026-12-14. Follow [canon precedence](Canon%20Authority%20Record.md) and the [Development Register](Development/Development%20Register.md). Earlier repositories and branches provide provenance only. Reading, comparing or importing from them or external sources requires explicit owner authorization. Never change original sources or another repository.
- Jay's explicit approval of proposed material authorizes documenting and committing that approved scope to tabletop `main` without a second approval request. Record the decision in the Development Register, update the owning records, and verify main readback; report any missing source rather than inventing it. Approval is not authorization for unrelated changes or later proposals.
- Execute only the authorized assignment. A read-only assignment permits no edits, branches, commits or pull requests. Minimize infrastructure. Do not bypass access limits, invent missing content, infer permission or expand the product. Report contradictions and missing dependencies. Stop at the assigned boundary.
- Preserve the approved lineup and all assets. Manuscripts, Quick Starts, art, layout, website, software, framework work, setting development and extraction require separate authorization. Do not advance automatically.

## Mechanical Rules Freeze — ACTIVE

The five-phase process, universal development and internal and external mechanical audits are closed. [Freeze record](Development/Mechanical%20Rules%20Freeze%20Record.md) controls baseline, exclusions, classifications and exceptions. Preserve Rev5 and the current revision under Character Creation §7.1.16. Never change mechanics, balance, prices, canon, controlling data or scope without explicit owner authorization. Record authorized exceptions under freeze change control, verify affected dependencies and update the revision date for mechanics changes.

Preserve complete procedures, identifiers, tables, numbers, approvals, era differences and provenance. The later explicitly approved specification governs a conflict between approved provisions. Proposed remains Proposed. Keep unresolved conflicts visible. Preserve provisional and playtest classifications. A missing source confers no design authority.

## Tabletop and publication boundaries

- Printed text, tables, sheets, pencils and physical dice must suffice across all three eras. Preserve the D100 system. Dungeons & Dragons and Call of Cthulhu are presentation benchmarks only. Cover purpose, prerequisites, resolution, outcomes, tables, examples and era differences where applicable.
- One authoritative Markdown subject file. Separate lore from rules and cross-link shared material. Keep Corporate, Core, Signal Lost and Dead Zone histories separate. Use one authoritative paper Equipment Catalogue. Shared product identities are recorded once; Signal Lost access and Dead Zone pricing and sourcing remain independent setting-specific records within the catalogue. No duplicate inventory master.
- Exclude implementation details, application references, digital play, interfaces, APIs, architecture, automation, software tests, build systems and dependencies. Preserve fictional technology and occupations. For authorized recovery, preserve original sources, log exclusions, verify all gameplay content and approval status before use and confirm the preceding subject before advancing. No empty placeholders.
- **Audience rule 13.** Maintain player-facing and GM-only content in separate files. Place restricted history and revelations in `History/GM-Classified/` (or their corresponding GM-only subject files), never in player-facing files. Keep existing paired `**GM ONLY — BEGIN**` and `**GM ONLY — END**` labels where useful in restricted files; labels do not replace physical separation. Player publications use only player-facing sources. Review ambiguous passages before inclusion. GM publications may use both. Labels confer neither canon approval nor access protection. Preserve confidentiality, privacy and safety. Never transfer secrets or sensitive operational details.

## Anti-Hamster Protocol — Mandatory Forward Progress

1. Reuse verified checkpoints. No repeated general audits, branch scans or duplicate Codex and Claude reviews. Reopen closed work only with explicit authority and concrete evidence of material change, error or omission. Limit revalidation to the correction and affected dependencies.
2. Preserve one persistent ID per finding, source, required correction, acceptance criteria, disposition and evidence. Report opening, resolved, genuinely new, reopened with cause, ending and net reduction. Rediscovery, transfer, deferral or paperwork cannot resolve a deficiency.
3. Implement authorized corrections and verify substantive outcomes. Counts, green checks, source parity and commits alone cannot demonstrate completeness. Check coverage, depth, paper executability, integration and evidence within scope. Resolve required contradictions and missing procedures before advancement.
4. Continue unaffected authorized work through commits. Group decisions and blockers for the owner. Stop on completion or when no authorized work remains. Closure and advancement require explicit owner approval.
5. Complete provisional mechanics can await F36. Human play, session timings and physical print testing are separate owner responsibilities following tabletop development and Quick Start preparation. Preserve validation limits and never claim unperformed tests.

## Repository Housekeeping Policy

- Maintain one [Development Register](Development/Development%20Register.md). Keep each decision in one controlling location with scope, reviewer, evidence commit, deferred obligations and next authority. Link exact decisions and historical evidence. No competing registers, unnecessary standalone audit reports or execution journals.
- Record every explicit owner approval in the Development Register, which is the decision authority, and reflect it in the approved content's classification with a status line or one scoped declaration that names the covered records, not a line on every item. Mark earlier approval-pending statements that the decision resolves as superseded, without changing the approved substance. A Proposed tag alone does not show that the owner never approved the content. Approve nothing the decision does not name, and do not remove or replace material only because its approval status is incomplete or inconsistent.
- At package closure transfer live obligations first. Consolidate verification evidence and archive it. Retire temporary handoffs after preserving unique content. Keep historical logs in [migration history](Archive/Migration%20History/), outside active instructions. Archived directions cannot restart work.
- Keep administrative material out of gameplay directories unless operationally required. Check authority, dependencies, audience and provenance before retiring or archiving superseded assets. Preserve unique content, unresolved obligations, current aids and structured data. Never change mechanics during administrative cleanup.
- Maintain internal links and anchors after moves. Check affected references, GM boundaries, protected files and the scoped diff. Confirm clean local and remote main after authorized publication.

## Mandatory Development Log

- Every AI agent performing authorized development must append a dated entry to the single root [Development Log](Development%20Log.md). Record the authorized task, actual changes, exact file paths, commit SHA, verification results, and outstanding work or blockers. Distinguish planned, attempted, committed, and verified work. Never claim completion without reading back and checking destination contents.
- Record unsuccessful or incomplete development attempts accurately. Do not invent retrospective evidence. The log records execution, not controlling decisions; retain the Development Register as the decision authority. This owner-authorized root log is an exception to the prohibition on separate execution journals. Log-only maintenance does not require recursive log entries.
