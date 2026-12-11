# Advancement and Training

Migration draft. Original approval and proposal statuses are retained. Later approved decisions take precedence over earlier working references. This is a tabletop reference, not software documentation; historical implementation notes are retained for source reconciliation only.

Source: [Rules/Characters/F10-Advancement-and-Career-Evolution.md](https://github.com/Stormchyld2/Blackbox-Protocol/blob/c7802a998b21f92d883dadb69f96e56fb7d1db89/Rules/Characters/F10-Advancement-and-Career-Evolution.md) · blob `0bfa678c9699749e324423d05df35201b1f4e2d5`.

# F10 — Advancement and Career Evolution

Foundation working reference. DESIGN-NOTES.md controls mechanics; F07–F09 and CCDD-12/19/20/22 control creation and competencies. No new character levels or numeric defaults.

## 1. General skill advancement
One mark per skill per meaningful scenario or distinct completed 40 active hours of relevant nonroutine practice. Stakes or feedback required; no roll farming. Partial hours carry forward. Resolve marks chronologically: D100 strictly above current underlying skill grants 1–4 (D20 quarter-band: 1–5→1, 6–10→2, 11–15→3, 16–20→4) capped99; failure consumes mark; at99 no check needed. Advancement roll is not task resolution: 100 qualifies for advancement below99. No competency bonus or contextual modifier on advancement. Training credit assigned once to primary route; distinct incidental activity may qualify separately.

## 2. Attributes
At least30 in-world days of sustained relevant development, documented evidence and GM approval; one eligible attribute per monthly checkpoint. D100 strictly above underlying grants +1 capped100. No automatic monthly award, no automatic healing; recalculate dependent statistics per F06. Optional Advanced/Simulation disuse review after six months without meaningful use: contextual unfamiliarity first, optional -5 contextual penalty, recover through demonstrated practice, no automatic underlying loss.

*F10B: the 20-active-hour monthly evidence floor, skills-before-attribute checkpoint order and consecutive-month nomination are approved (2026-12-01). The failed-check evidence reuse restriction and detailed ledger fields remain proposed; see F10B §7.*

## 3. Competency advancement
Use F09 sequential gates, supporting prerequisites or approved target-specific equivalency, access, resources, assessment, shared slots and hours. Award incremental CDR only on approved completion; no character XP or level. Career retraining is a project classification within shared capacity, not another reward. Preserve earned learning when access lapses.

## 4. Adaptation
Track context-specific deficit magnitude separately from underlying skill. Do not stack era defaults; prior relevant history can reduce or waive deficit. Each distinct accepted milestone removes min(5,outstanding deficit). Familiarization, guided practice, independent application and advanced adaptation are evidence types, not automatic weekly awards. Normally at least8 active hours plus demonstration, or GM-approved equivalent meaningful field experience. No duplicated evidence. Leadership75 with DZ deficit10 resolves at65 before other modifiers; two distinct milestones restore75. Missing facilities remain feasibility constraints. Declare new learning objectives on transition; no fresh creation package or budget.

## 5. Shared development ledger
Project fields: ID, character, type, target/context, prior state, requirements, route, instructor/resources, planned/credited active hours, evidence IDs, assessment, state, timestamps, approval, outcome transaction ID. States planned/locked/ready/active/paused/assessment pending/completed. Only active and assessment pending consume slots; pause preserves progress. Validate time availability, allocate each entry once, deduplicate evidence and outcome transactions. Completion atomically applies one outcome; failed assessment retains eligible hours and requires corrective practice. Failed general advancement consumes mark. Standard summarizes, Advanced itemizes, Simulation schedules; outcomes identical. Transition reevaluates access/capacity without erasing earned progress.

## 6. Career evolution
Retain original occupation and chronological roles. New role requires actual demonstrated capability, training or equivalent qualification, appointment where applicable, and access; no automatic promotion or free package. Record scope, issuer/equivalent, restrictions and expiry separately from competencies. Leadership, relationships, reputation and community achievements are narrative/world outcomes, not automatic skill or CDR awards. Use F16/F23/F24 for social and world mechanics when authored. Retirement/succession: archive character history, transfer only legitimately transferable assets/duties subject to campaign authority; successor uses F07 or documented history, never inherits percentages/CDR. This procedural treatment is a delegated interpretation of F10 goals, not a new reward system.

## 7. Worked examples
160 distinct eligible general practice hours generate four marks; 160 idle hours generate none. At skill75, roll76 then improvement4 gives79; next roll78 fails and consumes mark. At98, successful advancement caps99. Attribute80 with approved monthly evidence and roll81 becomes81; repeated same month rejected. A BP-origin character entering DZ retains CDR and acquired levels; current-era capacity changes, no DZ personal creation budget. A paused project retains hours but releases slot. A completed adaptation milestone cannot also award a competency level using the same activity.

## 8. Analytical balance
Exact enumeration of 400 D100/D20 quarter-band pairs per underlying value, no modifiers:
| Skill | Expected gain per eligible mark |
|---:|---:|
| 15 | 2.125 |
| 30 | 1.750 |
| 50 | 1.250 |
| 75 | 0.625 |
| 85 | 0.375 |
| 95 | 0.125 |
| 98 | 0.020 |
| 99 | 0.000 |

Exact probability propagation from skill50 with independent eligible marks:
| Marks | Expected skill | Probability of cap99 (%) |
|---:|---:|---:|
| 10 | 61.18 | 0.00 |
| 20 | 69.87 | 0.00 |
| 40 | 81.84 | 0.03 |
| 100 | 95.82 | 23.96 |

Diminishing gains near cap are intentional. At40 hours per downtime mark, 100 marks represent4000 active hours if all earned through downtime, not calendar time. Scenario marks have no fixed hour conversion. Attribute expected gain at80 is0.20 per eligible monthly checkpoint; no guaranteed increase. Adaptation10 normally needs two distinct milestones and at least16 active hours, subject to equivalent field evidence. No numerical tuning justified by arithmetic alone; F36 must observe pacing, participation, time competition, career access and incentives. No human sessions performed.

## 9. Acceptance and dependencies
F10 mechanical reference reconciles F07–F09; F11 time economy, F13 recovery, F16 reputation, F23 factions and F24 persistent world supply later integration. No duplicate mechanics or source catalogue edits. Reference regression tests accompany this document. Semantic acceptance held for F08/F09; human and production integration tests remain outstanding.

## 10. Validation addendum
Deficit bands 0/5/10/15/20/25; apply only largest relevant deficit, never stack overlapping contexts. Five distinct milestones can clear25; no four-milestone cap or surplus credit. Reference regression equivalent assertions executed: 57458 passed; committed Node file not run in CI. Successor relationships may carry forward only where independently credible and accepted, not inherited trust automatically. Retirement/status changes require player agreement where applicable. No source rules modified.

## Approved supporting-prerequisite equivalency — 2026-11-26
Before opening a competency advancement project, check each supporting prerequisite by its listed required level or a target-specific GM-approved equivalency record. Record the target and level, prerequisite and level, evidence and qualified assessor, approval and outcome in the shared development ledger. Equivalency is a prerequisite satisfaction flag only, never an awarded competency, bonus, CDR, training-hour credit, or transferable universal waiver. A failed attempt cannot satisfy the requirement; corrective practice or normal prerequisite training remains available. Retain target-level sequencing, resources, professional authorization, time, capacity and final assessment. For Samuel Okafor, a successful Anatomy III-equivalency assessment for Nursing Practice IV removes only that supporting-prerequisite deficit; it does not itself complete Nursing Practice IV. At the time of this equivalency decision, the independent simplified-CDR proposal was not yet approved; the later **Approved CDR revision** below supersedes that historical status.

## Approved CDR revision — 2026-11-26
No individual competency advancement project is blocked by the character's cumulative CDR. Retain CDR as cumulative earned development and the basis for extra concurrent learning slots. Do not require the retired CCDD-19 complexity/level gate. All other gates and training-hour requirements remain. The CDR decision is approved canon, not a candidate; previous scenario reports must be read as historical snapshots.

## Post-play corrections (P)
If a mark or roll was recorded incorrectly, the player and GM compare the session evidence, record the original entry, reason and corrected value under the same event or transaction reference, then reconcile any dependent advancement in chronological order. Remove an ineligible mark and its attributable outcome; retain eligible marks and actual recorded rolls, recalculating their results against the corrected underlying skill. If an actual roll is missing or disputed, do not invent it or silently grant an outcome: leave the affected entry pending until the GM and player agree how to resolve it. Do not reroll merely to improve a valid result. Preserve unrelated earned training and avoid duplicate awards.

**Judgment-call register:** (P) Audit trail and chronological correction procedure, including pending unresolved records. **Acceptance:** `tests/block3-reference.test.mjs` checks the correction boundary. Not playtested; F36 must test whether corrections remain straightforward after later advancement.

**Succession reference (Block 4):** F07A owns the proposed successor and retirement options, including the existing lead-in and standing proposals; GM-16 and F28B record campaign choices. No inherited competencies or CDR. F10 remains the training and advancement authority.

**Everyday-life application:** F10A provides optional downtime, personal objectives, connections, credentials and obligations procedures. F10 remains sole advancement/learning authority; no objective-completion award.


---

Source: [Rules/Characters/F10A-Everyday-Life-and-Personal-Development.md](https://github.com/Stormchyld2/Blackbox-Protocol/blob/c7802a998b21f92d883dadb69f96e56fb7d1db89/Rules/Characters/F10A-Everyday-Life-and-Personal-Development.md) · blob `a5a6176fbfde133e46261daca54d58305e09dfaa`.

# F10A — Everyday life and personal development

Status: scope approved by Jason; working procedures proposed for tabletop playtest. F07A, F10, F11, F16, F17, F18, F21–24 remain the authorities for their mechanics. No additional dice, resource pool, mandatory schedule or advancement reward.

## 1. Structured downtime (Block 5.1)

Downtime is time in the world, not the gap between real sessions. The GM establishes the next meaningful date and any known deadlines; players choose how their characters spend the available interval. Routine living may be summarized. Resolve an uncertain consequential task using the existing check or project procedure, not a separate downtime roll.

1. Establish the calendar window, current obligations, resources and recovery restrictions.
2. Declare ordinary work, rest and desired activities. Resolve schedule conflicts before committing scarce time or resources.
3. Assign exclusive active hours, access, costs and the governing rule to each activity. Do not count the same hour as two independent active training or production tasks.
4. Advance F11 to the next meaningful completion, interruption or deadline; record actual work and existing consequences.
5. Review F10 learning evidence, F18 monthly finances if due, F13/F14 recovery eligibility and F24 world events. Carry unfinished activity forward.

| Activity | Resolution owner |
|---|---|
| Employment, business, household obligations | F18 income/expense and obligation records |
| Study, practice, qualification | F10 learning ledger and F09 gates |
| Medical care, rest | F13/F14; no guaranteed recovery from calendar passage alone |
| Research | F15, R02, F19D |
| Repair, maintenance, production | F17, F21 |
| Community and personal relationships | F07A, F16/F23 |
| Property project | F22A, F21/F22 |

Example: a restaurant employee has a free Saturday afternoon after an ordinary shift. They choose four active hours of qualifying study and reserve the evening for family. Only the four hours enter F10; the family visit may be meaningful but earns no automatic advancement. Routine salary follows F18, not a second daily payment. If an unexpected obligation interrupts after two hours, credit only the two completed hours. The player may decline a proposed complication.

In Signal Lost a disrupted employer or training facility may change access, not erase learning; in Dead Zone ordinary work may be labor exchange rather than salary. No assumed universal eight-hour day, work/rest ratio or new cap.

## 2. Personal and group objectives (Block 5.2)

Add optional current objectives to F07A's Wants prompt. Each has an owner (player or consenting group), desired outcome, evidence of completion, relevant people/resources, and any genuine deadline. A short goal is achievable in a few scenes or an ordinary project; a long goal requires larger commitments or several projects. These descriptions are not numeric thresholds. The group may revise or abandon a goal without penalty. The GM offers opportunities, not a compulsory quest.

A goal can be opening a workshop, finding a relative, earning a qualification, restoring water service or settling a dispute. Completion may produce actual property, access, a fulfilled obligation, compensation or standing only when the owning rule and fiction justify it. No XP, free advancement marks, CDR, Resolve or attribute changes merely for checking a box. Use F26 for shared campaign objectives and F24 for consequences.

Example: two characters agree to restore a community reading room. Their individual goals differ: one wants a safe meeting place, the other wants a space to teach. Completion is documented reopening, not a combat victory. A donation or a change of standing is recorded only if it actually occurs.

## 3. Character connections (Block 5.3)

Build on F07A Bonds and F16. A connection may be a person, community, institution, place or meaningful object. Record what it means, its present condition or relationship, and an optional unresolved commitment; identify who controls the relevant NPC, property or location. The player chooses their emotional response. New connections can arise from events; old ones can change or end. No universal bond rating, loyalty meter, compulsory rescue scene or modifier. Use F16 standing for a relevant audience only, F17 for item ownership and F22A for property. Pressure and recovery remain F14.

Example: a retired technician treasures a notebook from a former mentor. It is an ordinary owned item; its loss is not an automatic trauma or mechanical penalty. A reunion might provide access to a workshop, if the mentor agrees. If the notebook contains evidence, F15 governs that evidence.

## 4. Professional credentials (Block 5.4)

F10 career history and F16 authority are separate from actual skill. Record title/type, issuer or recognized authority, holder, scope, issue date, expiry if applicable, restrictions, evidence and status (valid, expired, suspended, revoked or unverified). These descriptive statuses add no modifier. Check local recognition and actual scope before an activity. An expired credential does not erase learned competence; a valid document does not grant competence or universal authority. Qualification follows existing F09/F10 requirements and assessment; the GM establishes fictional institutional requirements appropriate to era and place. No blanket credential grant from occupation, mandatory real-world license table or automatic background check.

| Fictional example | Distinction |
|---|---|
| Driver authorization | Permission for the specified vehicle category; Vehicle Operation governs uncertain driving |
| Clinical practice credential | Recognized scope and site privileges; Medicine and actual competency govern feasible care |
| Site access badge | Permission for specified areas and times, not a skill bonus |
| Trade certification | Evidence of assessed work scope, not guaranteed success |
| Delegated community office | Authority within one community; does not transfer automatically elsewhere |

In Core, an institution may enforce authorization; in Signal Lost verification may be delayed; in Dead Zone a community may accept a documented demonstration or another settlement's endorsement. Do not present fictional examples as actual law.

## 5. Personal obligations and events (Block 5.5)

Record commitments through F16/F18 with parties, terms, due date, known consequences and status. Use the F11/F24 event queue for a genuine interruption or opportunity. At a downtime boundary the GM may offer a relevant event from existing facts (e.g., a family visit, changed work roster, overdue maintenance, invitation to training, request from a neighbor). The player chooses a response and whether to pursue an opportunity. No mandatory random event every session; the GM may use existing GM-11 inspiration if helpful. A missed commitment changes the world only through justified consequences; no universal punishment, automatic standing loss, or repeated stress rolls for unchanged circumstances.

Example: an owner agrees to meet a supplier on Tuesday. A conflicting training session forces a choice: reschedule with consent or miss one commitment. The GM updates the actual agreement and calendar, not an abstract obligation pool.

## 6. Record and playtest

Standard: calendar window, one-line activity summary and next commitment; detailed ledger only when needed. Advanced/Simulation use existing records, not separate copies. A printable downtime card has dates, obligations, chosen activities, active hours, access/cost, actual outcome, next decision and references. F22A owns property guidance (Block 5.6). F36 tests competing time, interrupted projects, consensual personal hooks, qualification/authority separation and ease of use. No new numerical calibration.


---

Source: [Mechanics/Characters/F10B-Advancement-Checkpoints.md](https://github.com/Stormchyld2/Blackbox-Protocol/blob/c7802a998b21f92d883dadb69f96e56fb7d1db89/Mechanics/Characters/F10B-Advancement-Checkpoints.md) · blob `8b47a5cc8ebb73d9cf869236b53816794fcecc4f`.

# F10B — Advancement Checkpoints (skill checkpoint rolls and attribute advancement)

Fictional tabletop reference. Companion to F09, F10 and F06. **Status: Proposed, playtest required; the three rulings of 2026-12-01 in section 7 are approved.** F10 stays the authority for what earns a mark, how much a roll grants and the caps. F10B adds the one thing F10 left loose: *when* the checks are made, in what order, and what a record must contain, so a table or a program can run them the same way. It adds no die, pool or track.

**Marking.** *(P)* marks an originally proposed number or judgment call. The dated approvals and §7 disposition take precedence over historical *(P)* labels. Everything not marked *(P)* restates approved F10 and DESIGN-NOTES text.

## 1. Three checkpoints

| Checkpoint | When it happens | What it can produce |
|---|---|---|
| **Scenario checkpoint** | At the end of a meaningful scenario. The GM may combine sessions into one scenario. | One mark per general skill that was used with stakes or feedback. |
| **Downtime checkpoint** | At the end of a downtime block, or when a character's downtime is summarized. | One mark per completed 40 active hours of nonroutine practice in a skill (F10 section 1). Partial hours carry forward. |
| **Attribute checkpoint** | At most once per character per in-world month (at least 30 days since that character's last attribute checkpoint). | One check for one nominated attribute. |

A scenario and a downtime checkpoint can fall on the same day. Each mark still needs its own distinct activity; the same hours or the same scene never earn two marks (F10 section 5).

## 2. Skill checkpoint roll (restated from F10)

1. List the marks, oldest first.
2. For each mark, roll D100 against the skill's **current underlying value**. A result **strictly above** it succeeds. A skill at 99 needs no roll. A roll of 100 succeeds below 99 (the advancement roll is not task resolution).
3. On success roll D20 for the increase: 1-5 gives +1, 6-10 gives +2, 11-15 gives +3, 16-20 gives +4. The skill cannot pass 99.
4. On failure the mark is spent. No modifiers apply, and competency bonuses are not part of the roll.
5. The next mark in the list uses the new value.

Expected gain per mark is in F10 section 8. The examples in section 6 below use these exact steps.

## 3. Attribute advancement

**Eligibility.** For the month the player nominates one attribute. The GM approves it when the character did sustained, documented, relevant work with it for at least 30 in-world days. *(P)* *(Approved 2026-12-01)* The record shows **at least 20 active hours** of that work in the period, using the F10 hours ledger without double-counting hours already credited to a skill mark.

**Roll.** D100 strictly above the attribute's current underlying value gives +1, ceiling 100. There is no D20 increase, no modifier and no second check in the month.

**After the roll.**
- A failed check uses up that month's attribute checkpoint. The same evidence cannot be reused next month; a new month needs new work.
- A success changes dependent statistics under F06 (Health, Stamina, Resilience, Initiative, Movement index, Carry, Recovery) and the skill base floor(attribute / 2). Current Health, Stamina and stress are not refilled (F10 section 2).
- Disuse after six months stays as in F10: contextual unfamiliarity first, optional -5 in Advanced and Simulation, no automatic loss of the underlying value.

**Pace.** The chance of success each month is 100 minus the current value, in percent, so low attributes rise quickly and high ones slowly. Expected months for a character who nominates one attribute every month:

| From | To | Expected months |
|---:|---:|---:|
| 15 | 30 | 19.3 |
| 30 | 50 | 33.4 |
| 50 | 70 | 50.4 |
| 60 | 80 | 68.1 |
| 70 | 80 | 39.7 |
| 80 | 90 | 66.9 |

Expected gain at 80 is 0.20 per eligible checkpoint, as F10 section 8 states. These are *(P)* pacing observations, not tuning: F36 must test whether the pace feels too slow for scenario play and too fast for long downtime campaigns.

## 4. Order at a close *(approved 2026-12-01)*

When one close covers several checkpoints, resolve in this order so results never depend on table habit:

1. Skill marks, oldest first, each against the value left by the previous one.
2. The attribute check, if eligible.
3. Recalculate derived statistics and skill bases (F06).
4. Write the ledger entries.

The same attribute may be nominated in consecutive months; there is no cooldown. Because the attribute check comes after the skill checks, an attribute rise at this close never changes the targets of marks being resolved at the same close. It applies from the next close. Jason approved this order; there is no table option to reverse it.

## 5. Records for the shared development ledger

Three entry types extend the F10 ledger. A program should refuse an entry with a missing field, and should compute the result rather than accept it typed in.

| Entry | Fields |
|---|---|
| `skill-mark` | ID, character, skill, source (scenario or downtime), evidence or hours, date, state (open or spent). |
| `skill-check` | ID, mark ID, skill, value before, D100 roll, D20 roll (only if the D100 succeeded), increase, value after, date. The increase and value after are derived from the rolls. |
| `attribute-check` | ID, character, attribute, month (YYYY-MM), evidence note, active hours, GM approval, value before, D100 roll, value after, date. One per character per month. |

Corrections follow F10 "Post-play corrections". A missing roll leaves the entry pending; never invent one.

## 6. Examples

1. **Scenario with two skills.** After a scenario Mara has a mark in Stealth (underlying 62) and Persuasion (48). Stealth: D100 71, above 62; D20 13 gives +3, Stealth 65. Persuasion: D100 40, not above 48, mark spent, no change.
2. **Two marks in one skill.** Eight downtime weeks of 40 practice hours each give Ken two Mechanics marks at 75. First roll 76, D20 18 gives +4, 79. Second roll 78 fails against 79 and is spent.
3. **Attribute.** Priya (PER 52) logged 24 active hours of survey and observation work across 31 days; the GM approves. D100 52 is not above 52, so no change and the month is used. Next month with new work: D100 53 succeeds, PER 53. Her skill base from PER does not change (floor 53/2 = 26, floor 52/2 = 26), but Initiative = floor((DEX+PER)/2) is recalculated.
4. **Same close.** Marks and an attribute check on one close: the marks resolve against the old attribute, the attribute check follows, and any change in skill base applies from the next close.

## 7. Judgment-call register

| ID | Judgment call | Where | Status |
|---|---|---|---|
| A1 | Attribute eligibility needs at least 20 active hours of relevant work in the month | section 3 | **Approved 2026-12-01** |
| A2 | Order at a close: skills, attribute, recalculation | section 4 | **Approved 2026-12-01** |
| A3 | A failed attribute check uses the month and cannot reuse its evidence | section 3 | Proposed |
| A4 | Ledger entry types and required fields | section 5 | Proposed |
| A5 | No bar on nominating the same attribute in consecutive months | section 4 | **Approved 2026-12-01** (Jason declined a cooldown) |

Pace figures in section 3 stay Proposed observations for F36.

**Acceptance.** `tests/f10b-checkpoints-reference.test.mjs` enumerates the skill roll (every D100 and D20 pair), the attribute pace table, the ordering rule and the ledger validation. Not playtested; F36 must test pace and record keeping. No human sessions performed.


---

Source: [Mechanics/Characters/OPEN-LEARNING-TRAINING-RULES-2026-11-26.md](https://github.com/Stormchyld2/Blackbox-Protocol/blob/c7802a998b21f92d883dadb69f96e56fb7d1db89/Mechanics/Characters/OPEN-LEARNING-TRAINING-RULES-2026-11-26.md) · blob `1bbdcb7865e4dd38674d31a0fa2dbb4dc6222e0f`.

# Open learning and competency advancement — approved synchronization

**Approved 2026-11-26.** Open learning is an access route, not a separate hours economy or automatic competency grant. The same level-specific hour targets, including compressed complexity 6–7 levels I–IV, apply regardless of occupation, formal school, or independent learning.

## Qualifying modes
- Independent reading, self-study, research and appropriate guided manuals: **1.00×** effective credit per actual qualifying hour.
- Structured supervised practice: **1.25×**.
- Documented relevant hands-on field application, including independently undertaken practice: **1.50×**. Formal employment or an occupational title is not required.
- Qualified supervised fieldwork with actionable feedback: **1.75×**.
- Exceptional approved intensive structured learning: **2.00×**. Requires appropriate resources, qualified supervision, measurable objectives, evidence and advance GM authorization.

The multipliers describe the actual learning activity, not the learner's status. Independent learners can move between modes when the activity qualifies. They cannot claim mentored/intensive credit without the required mentor/program. No stacking with retired prerequisite-surplus discounts.

## Downtime and field ledger
Credit documented relevant hours during safe travel, base operations, field missions, independent experimentation and dedicated downtime. Record actual duration, mode, competency, evidence and approving GM; do not double-count overlapping activities, apply hours to multiple projects, or grant free milestone hours. Inactive or paused projects retain earned credit. Real availability and survival demands still constrain time.

## Advancement
Open learners must satisfy the same sequential level, supporting prerequisites (or approved scoped equivalency), resources, safety, mandatory actual supervised/credential hours where specified, and competency-specific assessments. Accumulated hours establish eligibility to attempt assessment, not automatic proficiency, CDR, professional licensing, or institutional authorization. Neither career label nor formal school is a blanket prerequisite unless a specific competency's access rules genuinely require it. No global CDR level gates.

## Reference
Canonical hour formula and complexity matrix: `Mechanics/Characters/TRAINING-PROGRESSION-REVISION-2026-11-26.md`. Historical `LEARNING-AUDIT.md` and `LEARNING-REGRESSION.md` numbers are prior snapshots and must not be mistaken for new-system validation.

## Integration status
This file documents approved behavior. The authoritative catalogue is the Markdown file `Mechanics/Characters/SKILL-NOTES.md` on main, containing 550 competency records and 2,750 level rows. All level rows were migrated to the approved effective-hour and cumulative-active-day progression and numerically checked in the supplied repository ZIP; the retired global minimum-character-CDR column is absent. The JSON migration utility remains limited to recognized JSON structures and defaults to dry-run; it is not the source of truth for the Markdown catalogue. The existing 11 reference test suites passed. Exhaustive cross-source occupational/manuscript semantic checks, runtime integration and observed human playtesting are not implied by those passes.


---

Source: [Mechanics/Characters/TRAINING-PROGRESSION-REVISION-2026-11-26.md](https://github.com/Stormchyld2/Blackbox-Protocol/blob/c7802a998b21f92d883dadb69f96e56fb7d1db89/Mechanics/Characters/TRAINING-PROGRESSION-REVISION-2026-11-26.md) · blob `9012a918f545aad312e0f3d25c9a606163fab4af`.

# Approved training progression revision — 2026-11-26

**Status: approved and migrated into the canonical 550-record/2,750-level `Mechanics/Characters/SKILL-NOTES.md` catalogue.** This specification replaces conflicting historical training-time defaults in CCDD-19/20/22 and MC-03. Catalogue-level numerical verification and the 11 existing reference suites passed against the supplied repository ZIP; these checks do not establish exhaustive occupation/manuscript semantic parity, runtime integration or human playtest acceptance.

## Base hours
Incremental training target at level t (I=1…V=5): U(c,t)=H(c) × 2^(t−1) for complexity 1–5. For complexity 6–7, levels I–IV use H(c) × 2^(t−2), while level V uses H(c) × 16, absent an explicit catalogue override. New H(c): complexity 1=4, 2=8, 3=16, 4=40, 5=80, 6=100, 7=180 hours. Level I–V cumulative: c1=124, c2=248, c3=496, c4=1240, c5=2480, c6=2350, c7=4230 hours. C6 levels I–V: 50/100/200/400/1600 hours. C7 levels I–V: 90/180/360/720/2880 hours. Complexity 7 full I–V requires 264.375 active days at eight actual hours/day and 2× credit (265 if rounded up). At complexity 7, level V alone is 2880 raw hours, or 1440 effective real hours with exceptional 200% credit. At 6–8 qualifying hours per active day this is 240–180 active days, not elapsed calendar days.

## Learning-credit modes
Training progress is tracked as **effective hours**, not necessarily elapsed clock hours. Standard structured study: 1.00 effective hour per actual hour; supervised practical training: 1.25; relevant documented field application: 1.50; qualified supervised field application with actionable feedback: 1.75; exceptional structured intensive training: 2.00. Exceptional credit requires advance GM approval, appropriate resources, qualified supervision, measurable objectives and a verified record. Modes are mutually exclusive per actual hour; no stacking, double booking, or applying the same hour to multiple projects. Mode must be justified by the target's competency scope. No credit for trivial repetition or mere presence. These multipliers are **alternatives to**, not cumulative with, the older advanced/simulation surplus discount. The older discount is retired for new projects to prevent double acceleration; existing projects retain their snapshotted target unless voluntarily migrated with no lost earned progress.

## Time ledger and blended downtime
Log actual available time after sleep, work, survival obligations, travel safety and recovery. Dedicated study, safe travel study, base maintenance, operational duties and mission fieldwork may all generate progress only when relevant and feasible. Split an interval among projects, never duplicate actual time; travel or duties cannot grant full training credit without actual qualifying practice. Record source, actual hours, mode, effective hours, competency ID, evidence and approver. Fractional effective hours may accumulate. Interrupted periods retain progress. No fixed uninterrupted block or minimum session duration. Campaign milestones may document qualifying experience but award no free hours without recorded actual qualifying time; assessments can be scheduled at milestones.

## Certification and safeguards
Hours make a character **eligible for assessment**, not automatically proficient. Sequential target levels, supporting prerequisites or approved target-specific equivalency, tools, resources, supervision, demonstrations and assessments still apply. No clinical, engineering, legal or professional authorization is inferred from game training. Mandatory non-discountable supervised or credential durations remain actual elapsed requirements and are not multiplied. Failed assessments retain eligible credited hours and require corrective practice. CDR awards, competency task bonuses, slot thresholds and removal of global CDR eligibility gates are unchanged. Occupational starting grants are unchanged. Project capacity and pause/resume rules remain unchanged.

## Acceptance and tests
The 550 × five catalogue rows, MC-03, design notes and reference tests have been updated for the approved hour matrix. Check any additional implementation consuming old values or surplus discounts. Verify base and multiplier boundaries, no double counting, mission/downtime cases, cap at 2.0, retained hours on pause/failure, supervised-duration exception, occupational grants, CDR parity and six pregens. Simulate 1–3 month, 6–12 month and multi-year calendars with resource availability and compare c6/c7 attainment. Catalogue migration and numerical verification have passed in the supplied ZIP. The remaining cross-source/runtime checks and human playtests are **not** claimed complete.


## Open-learning parity
The same hour targets and credit multipliers apply to independently acquired competencies. Independent study earns 1.00×; documented qualifying independent field application may earn 1.50×. The 1.75× and 2.00× modes require the specified mentorship or intensive structure. See `Mechanics/Characters/OPEN-LEARNING-TRAINING-RULES-2026-11-26.md`.
