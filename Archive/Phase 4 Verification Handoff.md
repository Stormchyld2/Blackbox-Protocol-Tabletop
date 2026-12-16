# Phase 4 Verification Handoff

**Complete.** Phase 4 closed 2026-12-14 on verified commit `60e592581c077a2d9ec04828acc24a7c65237c82`; all three corrections passed. Kept as history; do not repeat.

For Codex. Verification is read-only unless the owner authorizes otherwise. Baseline: `be37fd31d92c8ba8d45205a37ccc1bccf5eff703`. Verify the head of `main` as reported by Claude. The author decisions were applied after `0231666144f203cc3fea335659f11a57e6241a2e`.

## Read first

[AGENTS](../AGENTS.md), the [Validation Matrix](Phase%204%20Validation%20Matrix.md), the [Execution Record](Phase%204%20Execution%20Record.md) and the Phase 4 section of the [Migration Register](../Migration%20Register.md). Do not reopen Phase 1–3 dispositions without contradictory evidence.

## Checks worth doing, in order

| # | Check | Pass when |
|---|---|---|
| 1 | Game Foundations current-state table (P4-018) | Every row links the tabletop file; nothing present is labelled absent |
| 2 | Removed test and source wording (P4-016, 017, 020, 021): compare against the baseline | No rule, number, status or approval changed |
| 3 | Combat quick reference (P4-015) against Combat, Time and Actions, Injuries and Recovery | Every line matches its owning rule |
| 4 | Hide correction (P4-002) against F11 4.2 | Direction of the opposed result agrees |
| 5 | Creation budgets table (P4-006) | Matches the era distributions and caps |
| 6 | All 352 occupation profiles | Allocations total 100/80/60 or use the status-only weights |
| 7 | Relative links and anchors | None broken |
| 8 | History and setting continuity (weakest area) | Report any specific contradicting pair with file and section |
| 9 | Disclosure, including the P4-024 markers | No GM-only fact stated in player-facing text |
| 10 | GM-02 (D-P4-01) | Proposed; no new number, rating system or real-world tactic |
| 11 | Core resale listings (D-P4-02) | Covers visibility, responders, answer, reservation, counteroffer, completion, cancellation and record; no new price or rate |
| 12 | Household economics (D-P4-03) | RF-22 closed; no wage, price or requirement changed |
| 13 | README roadmap (D-P4-04) | No required rule or dependency listed as future work |
| 14 | P4-023 | No play step needs software |

## Verification result and corrections

Codex verified `dd7ba1c0a43fdf23613427903dec7af5d614000d` and reported P4-IV-001 to P4-IV-003; the owner accepted all three. Only these need confirmation:

| Check | Pass when |
|---|---|
| P4-IV-001: GM-02 "Serious" row | Qualitative wording; no counted threshold; other rows unchanged |
| P4-IV-002: Game Foundations, Campaign Management, Game Master Handbook | Scale provisional, thresholds approved, GM controls transitions, no automatic transition or reversal; World Simulation unchanged |
| P4-IV-003: Game Foundations index row | Links GM-02, marked Proposed |

## Not for verification

Human playtesting, print testing, manuscripts, artwork, software, website. Do not begin Phase 5.
