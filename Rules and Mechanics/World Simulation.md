# World Simulation

Migration draft. Source approval and playtest status retained. Hidden campaign records remain GM-controlled; no actual confidential setting dossiers included. Final tabletop reconciliation remains pending.

Source: [Rules/World-Systems/F24-Persistent-World-Simulation.md](https://github.com/Stormchyld2/Blackbox-Protocol/blob/c7802a998b21f92d883dadb69f96e56fb7d1db89/Rules/World-Systems/F24-Persistent-World-Simulation.md) · blob `156fba08aebee9a31ab755ccdbd997e30a6cb48b`.

# F24 Persistent World Simulation

Canonical DESIGN-NOTES F24; delegated working foundation, not final publication. Existing shared mechanics remain authoritative.

## Authoritative state
F02 owns era/calendar principles; F11 owns clock; F17/F20 stock; F22 settlements; F23 factions. World record references those entities, not copies. Track actual state separately from character knowledge, regional indicators, dependencies, trends, scheduled events and immutable history. No automatic era transition or universal collapse threshold introduced.
## Update cycle
GM authorizes elapsed interval; stop at next meaningful due event; evaluate prerequisites against current state; resolve uncertainty with existing dice; apply approved effects atomically; record event ID, time, before/after, source and visibility; expose observable consequences; continue remaining interval. Same-time events adjudicated together; conflicting effects require GM resolution. Triggered events use unique IDs and causal links; repeated unchanged trigger cannot duplicate outcome. Failed prerequisites mark blocked or reschedule explicitly; no silent completion. Prevent infinite same-instant cycles by requiring GM review of recurring trigger chain.
## Modes and continuity
Standard relevant event list; Advanced regional clocks/indicators; Simulation linked resource flows only where relevant. GM-directed, scheduled and triggered events coexist. No real-world wall-clock advancement or simulation of irrelevant regions. Example transport restoration enables market reopening only when access and stock prerequisites hold. Snapshot and history preserve continuity; corrections audited. Maintain an event list and history. Era thresholds now approved in DESIGN-NOTES 8.1; three independent collapse scenario concepts and the modular overlay framework are approved directions; detailed scenario content remains production work, and no universal collapse cause is mandatory; F36 tests causal consistency and workload.

## Approved calibration (2026-11-25)
User-approved numbers for this foundation are recorded in Development/DESIGN-NOTES.md, Outstanding work 8.1 (era thresholds) and 8.2 (Dead Zone timeframe). That section is authoritative where it fills values this file left to calibration.

## Initial reference verification (2026-11-26)

Event adjudication must respect due-event ordering, prerequisite checks, same-time GM adjudication, distinct event IDs and trigger causes, provenance, visibility, blocked events and deliberate campaign-clock advancement. F11 owns the campaign clock; F17/F20/F22/F23 own their actual records. Human tabletop playtesting remains outstanding.

**Authority and causality:** F11 owns elapsed campaign time; F24 orchestrates events against authoritative entity references rather than shadow copies. A blocked event requires an explicit new decision to reschedule or abandon. Same-time conflicts must be resolved before applying competing effects, with GM approval and a traceable history. Queued hidden events do not grant players GM-only knowledge. Era transitions use approved DESIGN-NOTES 8.1 thresholds and require their specified adjudication; this suite does not implement or validate those thresholds.

**Open acceptance gates:** same-time conflict adjudication and correction, causal cycle termination, cross-rule consistency, regional workload bounds, era threshold verification, F36 scenario calibration and human playtesting.

## Advanced reference verification and F25 handoff (2026-11-26)

**Approved DESIGN-NOTES 8.1 regional eligibility thresholds:** Signal Lost: four of twelve indicators at 3 or lower for fourteen consecutive days, **or** two of the four essentials (electricity, communications, water, government) at 2 or lower for seven consecutive days. Dead Zone: eight indicators at 2 or lower for 365 consecutive days **and** no outside restoration expected. Use the named essential indicators.

**Reference disposition:** conditionally passed for 20 modeled invariants; **not** production- or human-playtest-complete. Era thresholds establish eligibility only; the GM adjudicates transitions, regional differences remain possible, and recovery never automatically reverses an established era. The batch reference rejects conflicting writes before mutation, but does not certify durable transactions, true concurrent processing or rollback after external side effects. Snapshot fixtures preserve a copy but do not establish a full audit-correction mechanism. F25 optional anomaly events must use F24's existing scheduler and provenance, not introduce a competing world clock or automatic public disclosure of GM-only truth.

**Remaining gates:** F11 clock consistency, F02.07 indicator mapping, F17/F20/F22/F23 record updates, same-time event adjudication, trigger-chain cycle termination, recorded corrections, regional workload and F36 human tabletop testing.
