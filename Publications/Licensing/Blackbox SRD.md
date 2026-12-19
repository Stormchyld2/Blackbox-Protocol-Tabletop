# Blackbox Protocol System Reference Document

**Version 1.7 — pre-release review draft.** Reconciliation baseline: tabletop rules revision 2026-12-18 (owner-authorized Phase 6 resumption following Phase 7 closure; OD-17 was the earlier deferral); the original v0.2 reconciliation used [main at 57047ae](https://github.com/Stormchyld2/Blackbox-Protocol-Tabletop/tree/57047ae382fa2758a1546050cf6edfdecb81d8a4). This is a derivative publication reference; the linked owning rules control. Existing delegated, provisional and playtest classifications remain in force. This document is not a license grant or released SRD. Only the material explicitly designated in a separately approved release will be licensed. See [SRD Scope](SRD%20Scope.md) and [F30](F30%20-%20Licensing%20and%20Intellectual%20Property.md).

**Historical 2026-12-17 synchronization boundary:** The owning rules now record OD-21's F15A–F15C approvals (including approved security/system grade tables, conditional alert escalation, optional response times and preparation cap), OD-20's descriptive firearm columns and feed labels, and OD-22's approval of the existing occupation profiles. The eight generic SRD sections remain unchanged: the detailed investigation procedures, per-model firearm data and occupation catalogue are not newly extracted or licensed here. Their classifications, including remaining Proposed and playtest-required provisions, continue to be governed by the linked owning rules. This is an editorial baseline update, not a mechanical change, release authorization or completed rights review.

**Version 1.7 change (owner-directed 2026-12-18):** the owner promoted this document to version 1.7 and directed that the combat procedures and environmental-harm rules that the generic sections omitted be added without altering existing text. Added only as subsections SRD-05.1, SRD-06.1 and SRD-06.2, each a derivative restatement of the linked owning rules; no mechanic, number or classification was changed. No other repository's SRD draft is retained.

**OD-26 expansion and Phase 6 synchronization (2026-12-18):** SRD-09 through SRD-11 provide authorized generic reference tables, equipment classes and record layouts. The current eleven-section draft is reconciled to the frozen owning rules within those approved boundaries; final extraction, rights review and release are separate obligations.

Version 0.1 is superseded, not retained as a second rules reference. Its provenance is the prior tabletop commit linked above and the [original source](https://github.com/Stormchyld2/Blackbox-Protocol/blob/c7802a998b21f92d883dadb69f96e56fb7d1db89/Development/Licensing/BLACKBOX-SRD.md). This revision does not change the frozen game rules.

## SRD-01 Resolution

Sources: [R01–R06](../../Rules%20and%20Mechanics/Resolution.md), [Skills](../../Rules%20and%20Mechanics/Skills.md), [Combat](../../Rules%20and%20Mechanics/Combat.md).

The GM states intent, feasibility and stakes and selects the relevant skill or raw effective attribute. Routine actions succeed without dice; impossible actions cannot be rolled. For uncertain possible actions roll D100 (1–100). Choose one inherent difficulty, apply distinct contextual modifiers once, then clamp the target T to 1–99.

| Difficulty | Modifier |
|---|---:|
| Very easy | +30 |
| Easy | +20 |
| Favorable | +10 |
| Standard | 0 |
| Challenging | −10 |
| Difficult | −20 |
| Severe | −30 |
| Extreme | −40 |

Natural 01 is critical success and 100 critical failure. Otherwise, at or below floor(T/5) is exceptional; at or below floor(T/2) strong; at or below T standard; above T failure. Apply the highest applicable category. Opposed checks compare category then signed margin (target minus roll); exact tie preserves the status quo; if both fail neither achieves the action unless explicitly a relative-only contest. One lead rolls; up to two materially contributing helpers grant +5 each, maximum +10. Resolve independently risky contributions separately, without a duplicate bonus. Helpers share applicable consequences; assistance is unavailable when they cannot materially contribute. For combined skills, use the dominant task's skill when one dominates. Resolve distinct sequential prerequisites separately only when each has meaningful stakes; use assistance for parallel contributors. If two competencies are inseparable and equally essential, roll once against the lower effective target; never average targets to bypass prerequisites. Example: skill 60, difficult −20 and one helper +5 gives 45; roll 20 is strong.

Judge feasibility before capping penalties. If combined raw injury, stress and condition penalties are worse than −40, or the fiction makes the task impossible, no roll. In Quick Start, Casual and Standard cap their combined penalty at −30 (highest relevant injury once, highest stress band once, applicable conditions); Advanced and Simulation do not use that cap. Custom follows its selected modules. Difficulty is separate; bonuses and final clamp follow.

Retries require changed circumstances or meaningful declared cost. Optional push once on a failed noncritical check when feasible; declare extra risk and cost before the reroll, use the same target unless a change is justified, and retain incurred consequences. A second failure incurs the declared consequence. No push for irreversible events or unchanged opposed checks, additional combat action, or free extended interval. Extended tasks declare requirements, lead, interval, deadline, consequences and target progress (defaults 3/6/10). Critical/exceptional/strong/standard add 4/3/2/1; failure 0; critical failure 0 plus the declared setback (normally one lost progress, minimum zero, or equivalent cost). Each interval consumes time/resources once; routine work may grant one progress without rolling. Stop/resume retains progress unless justified deterioration. No overflow benefit unless specified.

Optional independent circumstance D20 (R04): declare before the check when separate uncertainty matters. 1–3 major complication, 4–7 minor, 8–17 neutral, 18–20 opportunity. Respect the primary result. Separately, a GM chance roll addresses probability only when no ability or established procedure applies: declare an integer D20 target, with each face representing 5%; event occurs at or below target (2/5/10/15/18 for 10/25/50/75/90%). No modifiers or automatic critical effects. No Luck attribute or spendable Luck.

## SRD-02 Attributes and skills

Sources: [F07.2 Attributes](../../Rules%20and%20Mechanics/Attributes.md), [Character Creation](../../Rules%20and%20Mechanics/Character%20Creation.md#canonical-reconciliation--controlling-rules-references), [Occupational Attribute Development](../../Rules%20and%20Mechanics/Occupational%20Attribute%20Development.md), [Skills](../../Rules%20and%20Mechanics/Skills.md).

Seven attributes: STR strength, CON constitution, DEX dexterity, INT intelligence, PER perception, WIL willpower, PRE presence. Record permanent Base and net temporary signed Modifier; effective attribute = Base + Modifier. Situational check modifiers do not change Base or Modifier unless their rule explicitly alters an attribute. Natural ceiling after creation 100.

Native creation: choose backgrounds first, then exactly one generation method for a subtotal of 345:
- Point allocation: start at 30 each (210); spend 135 additional points. May reclaim up to 15 per initial score, at 1:1, never below 15; spend reclaimed points elsewhere. Leave room for primary award.
- Standard Array: assign 65, 60, 55, 50, 45, 40, 30 once each.
- Random Generation: roll 2D20 + 30 three times, recording original dice; pair each result with its complement to 100. Add 45 as seventh entry. Assign each entry once including duplicates; no selective rerolls, reclamation or mixing methods.

Add the full approved primary occupation row of five permanent points once (maximum three in one attribute); secondaries add zero attribute points. Custom primary uses a single approved closest occupational reference for this award, not mixed rows; unmatched cases pending. Final total 350, each Base at least 15 plus its protected primary award, at most 80. Optional starting age trade up to five points: ages 18–29 from INT/PER/WIL/PRE into STR/CON/DEX; ages 50+ reverse; ages 30–49 none. Preserve total and protected limits. No re-award at career change or transition.

Derived values use effective attributes, with floors as shown:

| Statistic | Formula |
|---|---|
| Health maximum | max(1, floor((STR+CON)/10)) for living characters |
| Stamina | floor((CON+WIL)/2) |
| Resilience (not spendable) | floor((WIL+CON)/2) |
| Initiative stat | floor((DEX+PER)/2) |
| Movement index | floor((STR+DEX+CON)/3) |
| Carrying reference | STR × 1.10231 lb, rounded down to ounce; before Athletics adjustment |
| Recovery index | floor((2×CON+WIL)/3) |

Recalculate after changes; clamp current pools to changed maxima, never refill by recalculation. Stress starts at zero unless agreed history.

General skills: underlying base floor(governing attribute Base/2). Add learned points. Governing attributes:
- STR: Athletics.
- CON: Endurance, Survival.
- DEX: Close Combat, Firearms, Archery, Stealth, Vehicle Operation, Crafting.
- PER: Search, Surveillance, Streetwise, Navigation, Scavenging.
- INT: Forensics, Research, Electronics, Mechanics, Computing, Science, Communications, Medicine, Construction, Agriculture, Animal Husbandry, Resource Management.
- PRE: Persuasion, Intimidation, Leadership, Deception.

Task target = underlying learned skill + floor(effective applicable attribute/2) − floor(default governing Base/2) + highest applicable competency bonus + difficulty + assistance + distinct modifiers − applicable adaptation deficit. Respect the penalty order in SRD-01 and clamp 1–99. Raw checks use full effective attribute, not learned skill or competency bonus. Choose by task, not higher available number: immediate social cues use PER, clarification Persuasion, comparison of accounts Research, administrative budgeting Resource Management, and evidence of inconsistency never establishes hidden truth. Under OD-27, mechanical bypass uses Mechanics; Streetwise applies only to a genuinely separate task in its ordinary scope.


### SRD-02.1 General skill descriptions

Source: [F09 / F09B skill scope](../../Rules%20and%20Mechanics/Skills.md#framework). The existing shared skill names, scope and governing attributes are retained. The source's example difficulty tables remain Proposed; the examples of scope below do not set new difficulties, professional access or guaranteed outcomes.

| Skill | Attribute | Covers |
|---|---|---|
| Athletics | STR | Climb, jump, swim, lift, haul, throw for distance; not sustained endurance |
| Endurance | CON | Sustained exertion, fatigue and discomfort resistance |
| Close Combat | DEX | Unarmed fighting, hand weapons, holds and close defense |
| Firearms | DEX | Fictional firearm use and ordinary combat handling under SRD-05 |
| Archery | DEX | Bows, crossbows and thrown projectile weapons |
| Stealth | DEX | Move quietly, conceal oneself, discreet movement and sleight of hand |
| Vehicle Operation | DEX | Operate vehicles in uncertain circumstances; not repair or route planning |
| Search | PER | Observe a place or seek concealed people, objects or clues |
| Surveillance | PER | Observe, record and recognize patterns over time |
| Forensics | INT | Interpret physical evidence, reconstruct events and handle a scene |
| Research | INT | Find and compare information, records and accounts |
| Streetwise | PER | Local knowledge, contacts and community or informal markets; not mechanical bypass |
| Electronics | INT | Diagnose, maintain and repair electronic hardware, sensors and radios |
| Mechanics | INT | Machines, mechanical systems, tools, plumbing, diagnosis and repair; mechanical bypass under OD-27 |
| Computing | INT | Software, data, networks and authorized fictional access/recovery |
| Science | INT | Apply and analyze physical, biological and earth sciences |
| Communications | INT | Radio, signals, message handling, codes and language in use |
| Medicine | INT | Fictional diagnosis, first aid, treatment, stabilization and care |
| Crafting | DEX | Skilled making of objects, textiles, artworks, food and other products |
| Construction | INT | Plan and execute building, shelter and structural work |
| Agriculture | INT | Cultivate crops, tend soil, harvest and preserve plant products |
| Animal Husbandry | INT | Care for, handle and train animals; applicable riding or driving under F19A |
| Survival | CON | Shelter, environmental coping and locating viable necessities |
| Navigation | PER | Maps, landmarks, terrain and route finding |
| Scavenging | PER | Locate usable supplies, parts and materials; not repair |
| Resource Management | INT | Stock, budgets, logistics, administration and supply planning |
| Persuasion | PRE | Convince, negotiate, mediate and address an audience |
| Intimidation | PRE | Threats or pressure within fictional social resolution, not compulsory obedience |
| Leadership | PRE | Direct, coordinate and rally people |
| Deception | PRE | False stories, misdirection, disguises and false identity as fictional tasks |

Use actual task, not occupation title or the player's highest skill. Finding evidence is not interpreting it; maintaining a device is not operating it; taking an action does not grant professional credentials. Nothing here introduces standalone bribery, coercion, disguise, forgery or other new subsystems.

## SRD-03 Character creation and advancement

Sources: [F07 and canonical reconciliation](../../Rules%20and%20Mechanics/Character%20Creation.md), [F08](../../Rules%20and%20Mechanics/Occupations.md), [F10 and F10B](../../Rules%20and%20Mechanics/Advancement%20and%20Training.md). Specific occupational packages and catalogue entries excluded.

Classless; no mandatory party role or occupation minimum. Establish campaign configuration, identity and background, primary and permitted secondary backgrounds, attributes, derived statistics and skill bases, occupational and personal skill allocations, competency grants/purchases, specializations/qualifications, resources, and validation. Record approved exceptions. Custom or unemployed characters use documented GM-approved background allocation, not an automatic professional package.

| Native starting environment | Primary skill points (five ordered grants) | Secondaries | Personal skill pool | Competency points |
|---|---|---|---:|---:|
| Contemporary | 100 (30/25/20/15/10) | None | 100 | 10 |
| Crisis | 80 (25/20/15/10/10) | One, 20 (10/5/5) | 100 | 15 |
| Reconstruction | 60 (20/15/10/10/5) | Two, 20 each (10/5/5) | 100 | 20 |

The primary allocation is fixed; at most one listed alternative may replace one ordered primary skill with documented relevance and GM approval, preserving its points. Combined occupational cap 30 per skill; redistribute only excess from secondary grants among relevant skills in increments of five, never move primary points. For a status-only profile, choose five relevant primary skills once with GM approval at the fixed ordered environment weights. Document actual secondary background history; experience tiers, contextual advantages and qualifications require evidence, and secondary backgrounds do not automatically confer full credentials, advantages or kits. Secondaries distribute 10/5/5 among three distinct relevant skills. Personal pool maximum 20 per skill (one skill may receive 25 at age 50+); underlying creation ceiling 85, advancement 99. Reallocate excess; do not convert pools. Descriptive specialization tags have no independent bonus or cost; established competency relationships use ordinary competency rules. Ownership, access, professional credentials and expertise are separate; no duplicate secondary starting kit. Record only authorized funds, equipment and qualifications.

**Primary occupational advantage (F07 §7.1.11).** Choose exactly one grounded primary advantage at creation; secondaries add none. Document the benefit and its limits: a willing professional contact with stated access; specific institutional access while the service exists; practiced workflow (once per in-world day, halve routine setup time for a familiar task, not training or hazardous work); resource familiarity (obvious ordinary supplies of the profession identified without a check); or a mentor with actual availability and cost. GM may approve an equivalent bounded benefit. No guaranteed success, rerolls, combat bonus, free resources or universal access. Earn further advantages in play; access can lapse, and a career change confers none automatically.

General advancement: one mark per skill per meaningful scenario or distinct completed 40 active hours of relevant nonroutine practice with stakes or feedback; partial hours carry forward. Roll D100 strictly above current underlying skill; on success roll D20: 1–5 +1, 6–10 +2, 11–15 +3, 16–20 +4, capped 99. Failure spends mark; 100 succeeds below 99. No modifiers; resolve marks oldest first.

Attribute advancement: one eligible nominated attribute per month, at least 30 in-world days and 20 active hours of relevant documented development with GM approval, without duplicated credit. Roll D100 strictly above Base for +1 capped 100. Consecutive-month nomination allowed. At a shared close resolve skill marks before attribute check, then recalculate derived stats and skill bases and write ledger. Failed checkpoint evidence reuse and detailed ledger provisions retain their proposed status under F10B. No automatic advance or pool refill.

Adaptation deficit 0–25 in five-point bands, only largest relevant deficit applies; no automatic native deficit or stacking era defaults. Distinct accepted milestone removes up to five, normally eight active hours plus demonstration or GM-approved equivalent meaningful field experience. No double credit or fresh creation budgets on transition. Keep earned learning and record actual access and changed capacity.


### SRD-03.1 Languages

Source: [F07B](../../Rules%20and%20Mechanics/Character%20Creation.md#f07b--languages). Language is an approved standard character mechanic, not an optional module. The already written numerical calibration remains explicitly provisional and requires playtest (D4); it is not a new approval.

Record one row per language with independent expressive (speak/sign), receptive (hear/view), reading and writing ratings. Character history and GM approval determine starting capability; native/equivalent history can support rating 5 where evidenced but does not automatically grant literacy. No extra creation budget or era-change proficiency. Signed languages use the same modalities.

| Rating | Capability | Provisional ceiling |
|---:|---|---:|
| 0 | None | Infeasible without adequate aid |
| 1 | Isolated familiar expressions | 20 |
| 2 | Simple routine exchange | 40 |
| 3 | Independent everyday communication | 60 |
| 4 | Complex communication | 80 |
| 5 | Nuanced fluent use | 99 |

Routine exchange within capability is roll-free. If content exceeds ability, use meaningful aid or simplified exchange; no roll creates fluency. For uncertain feasible communication select an appropriate ordinary skill and apply the lowest required modality's ceiling after modifiers, before final target clamp. An interpreter uses their own relevant capability rather than awarding an automatic bonus. Language rating alone confers no professional competency or credential.

One training project advances one modality by one rating sequentially, occupying one shared training slot; provisional incremental active hours to ratings 1/2/3/4/5 are 20/60/120/240/480. One hour counts once in the common ledger; competency training multipliers do not automatically apply, documented GM-approved equivalence may reduce requirement. No CDR or PCP. Evidence-based GM assessment (not player language demonstration or dice) passes and advances one step, records corrective practice while retaining credited hours, or leaves insufficient evidence pending. Record language, four ratings, background/evidence, project and assessment on existing records.

## SRD-04 Generic competencies

Sources: [F09 Skills](../../Rules%20and%20Mechanics/Skills.md), [Competencies — approved progression](../../Rules%20and%20Mechanics/Competencies.md#approved-training-progression-and-active-days-2026-11-26), [F10 learning](../../Rules%20and%20Mechanics/Advancement%20and%20Training.md#open-learning-and-competency-advancement--approved-reconciliation), [Assessment Approval R-01.1–R-01.3](../../Rules%20and%20Mechanics/Competency%20Assessment%20Approval.md). Named competency and occupation catalogues excluded.

Levels 0–5; complexity c=1–7. M(0)=0, M(L)=2^(L−1) for L≥1; personal creation purchase from occupational level O to L costs c×(M(L)−M(O)). Occupational grants require justified history and prerequisite closure; duplicate grants use highest level. Personal IV/V require documented history and GM approval; unspent creation competency points expire. Supporting prerequisite levels for target I/II/III/IV/V are I/I/II/III/IV respectively unless a competency specifies otherwise; sequential prior level still applies. Preserve documented equivalent prior learning; qualification routes are not exclusive occupation locks. Bonus B(L)=5×max(0,L−1): I/II/III/IV/V = 0/+5/+10/+15/+20; use highest relevant bonus once, never stack or permanently increase general skill.

CDR = sum of 100×c×(2^L−1) across unique acquired competencies. Incremental award at level L = 100×c×2^(L−1). Award only once on approved completion. CDR is not spendable, not a task modifier and never an eligibility threshold for an individual competency project. It determines extra concurrent learning slots only.

| CDR (inclusive) | Extra slots |
|---:|---:|
| 0 | 0 |
| 10,000 | 1 |
| 25,000 | 2 |
| 50,000 | 3 |
| 100,000 | 4 |
| 200,000 | 5 |
| 400,000 | 6 |

Use only the highest attained threshold, not the sum. Base active learning slots 2/3/4 in contemporary/crisis/reconstruction; career retraining subset 1/1/2 within total capacity, not extra slots. Only active and assessment-pending projects occupy slots. Pause releases slot and retains eligible hours.

| Complexity | Level I | II | III | IV | V | Total effective hours |
|---:|---:|---:|---:|---:|---:|---:|
| 1 | 4 | 8 | 16 | 32 | 64 | 124 |
| 2 | 8 | 16 | 32 | 64 | 128 | 248 |
| 3 | 16 | 32 | 64 | 128 | 256 | 496 |
| 4 | 40 | 80 | 160 | 320 | 640 | 1240 |
| 5 | 80 | 160 | 320 | 640 | 1280 | 2480 |
| 6 | 50 | 100 | 200 | 400 | 1600 | 2350 |
| 7 | 90 | 180 | 360 | 720 | 2880 | 4230 |

Values are incremental effective hours, not calendar time. Credit one mode per actual qualifying hour: study 1.00×; supervised practical 1.25×; documented relevant field application 1.50×; qualified mentored practical 1.75×; exceptional preapproved intensive supervised learning 2.00×. The latter requires qualified supervision, resources, measurable objectives, evidence and GM approval. Modes never stack; no surplus-prerequisite discounts in any mode. Mandatory actual elapsed supervised or credential durations remain non-discountable. Hours permit assessment, not automatic proficiency.

Workflow: identify next sequential level; verify supporting prerequisites or documented target-specific GM-approved equivalency, access, resources, supervision and slot; credit exclusive qualifying time; check assessment eligibility and required evidence; adjudicate fictional assessment; on approval record new level and incremental CDR, mark complete and release slot. Missing mandatory evidence stays pending or paused; failed assessment retains eligible hours and requires corrective practice. Equivalency satisfies only the recorded prerequisite, not an awarded competency, CDR, hours, bonus or general waiver. Professional authority and credentials remain separate. Use the common rubric: I understanding purpose and limits; II routine application with guidance; III independent representative task; IV complex scenario with justified decisions; V consistent expert performance with alternatives. Preserve individual assessment requirements; no extra universal certification roll.

Example: complexity 4, level III → IV needs 320 effective hours; actual 160 qualifying hours at approved 2.00×, subject to requirements and assessment. CDR rises from 2,800 to 6,000 on approved completion (+3,200). Neither total bars the project. At 25,000 total CDR a contemporary character has 4 slots (2+2), not 5.

## SRD-05 Time and encounters

Sources: [F11](../../Rules%20and%20Mechanics/Time%20and%20Actions.md), [F12](../../Rules%20and%20Mechanics/Combat.md). Equipment and named catalogue statistics excluded.

One shared in-world clock; concurrent activity does not multiply elapsed time, exclusive labor cannot overlap. Declare duration/resources, resolve uncertainty and advance to next meaningful interruption or due event. Resolve due events before continuing. A round is six seconds for all participants, not per participant; a turn is one participant's place in the order. Each participant gets one main action, movement allowance and reaction; main may become a second movement, never extra reaction. Brief feasible speech and dropping an item are incidental; unused actions expire; no banking. An ordinary attack spends the main action. Mobile walking allowance max(1,floor(movement index/5)) metres, immobile zero. At encounter exit count completed rounds once; count a started partial round as six seconds unless the GM records a shorter actual elapsed interval, never both. End when stakes resolve, disengagement occurs or meaningful opposition ceases.

Initiative score = D20 + floor((Initiative−50)/10), once per encounter, descending. If effective attribute changes, recalculate modifier but keep die. No critical initiative results. Quick option use Initiative stat as score. Ties: higher Initiative stat, higher effective PER, then simultaneous adjudication if still tied. Initiative conversion values require playtest. Surprise, delay/ready and joining remain provisional under F11; delay/ready is Advanced-optional. For uncertain initial awareness use the hiding side's Stealth or applicable skill opposed by the observer's Search or applicable perception; the observer who does not win is surprised. A participant unaware of at least one intending opponent and not otherwise alerted loses main, movement and reaction in round one only, even if alerted during that round; if all or none are surprised no surprise effect. Roll initiative normally; no extra round or automatic hit. Joiners roll on entry; act this round only if their place is still ahead in the order, otherwise next round. Joiners are not surprised; unaware actors cannot react until aware. A departing participant drops from the order; a returning participant retains the score if they never left, otherwise rolls as a joiner.

**Delay and ready (Advanced-optional, provisional; F11 §4.3).** Delay at the start of a turn before using actions; act immediately after another participant's turn and take the place just below that score for the remainder of the encounter. If unused that round, lose main and movement, retain the original initiative; reaction is kept. Ready spends a main action to name a perceivable trigger and one main-action task or movement (unspent movement allowance needed). On the trigger before the next turn, interrupt it using the reaction; cannot also defend with that reaction. If no trigger before the next turn, it expires. A readied attack uses ordinary resolution and its target can react. These provisional procedures do not activate Proposed F11A actions.

Abstract range engaged/near/far/out of reach; feasibility from fictional equipment and circumstances. Aware defender with reaction may declare opposed DEX evasion or appropriate Close Combat before dice; attacker must succeed and strictly win. No eligible reaction means ordinary check. Distinct partial/substantial cover −10/−20; complete obstruction prevents direct attack. Harm: single D20 quarter-bands 1–5/6–10/11–15/16–20 = 1/2/3/4; Low/Moderate/High/Extreme profile +0/+1/+2/+3; standard/strong/exceptional/critical success +0/+1/+2/+3. Subtract applicable stacked protection once, capped at 3. Penetrating harm max(0,base+profile+degree−protection); no minimum damage. Environmental harm uses same base and profile without degree bonus unless specified. Genuinely noninjurious exertion affects stamina, not automatic HP damage.

### SRD-05.1 Combat procedures

Sources: [F12](../../Rules%20and%20Mechanics/Combat.md#f12--combat), [F12A](../../Rules%20and%20Mechanics/Combat.md#f12a--weapons-ranges-and-armor-combat-numbers-pack), [F12B](../../Rules%20and%20Mechanics/Combat.md#f12b--conditions-area-effects-and-vehicle-combat). Named equipment, per-model weapon and vehicle statistics excluded; authorized generic class tables are in SRD-10 and SRD-07.10. Playtest-required classifications remain in force.

Advanced fictional functional objectives may use the existing −20 modifier for a temporary functional condition instead of additional harm (F12); no anatomical targeting or extra harm. Grappling: at engaged range a main action Close Combat check against the defender's eligible reaction (Close Combat or DEX evasion; ordinary check if no reaction) establishes a hold on a win. A held character cannot move away from the holder but may act and defend if feasible; the holder keeps contact with an occupied hand, may release at any time, and loses the hold if either side cannot maintain it. Escape: main action, Close Combat or applicable Athletics opposed by the holder's Close Combat; ties leave the hold. A holder's later main action may restrain (another opposed Close Combat); a restrained character cannot move freely or use actions needing free limbs but may try to escape. Restraining a cooperative or incapacitated target is routine; escaping a secured restraint uses ordinary skill and extended-task rules. A hold causes no automatic harm; no automatic escape penalty, free attacks or maintenance rolls.

Chases: use the range bands. Each consequential round quarry and pursuer make one opposed D100 check (Athletics on foot, Vehicle Operation in vehicles, riding skill for mounts). Quarry wins: one band farther; pursuer wins: one band closer; tie or both fail: no change. At out of reach the quarry escapes for now; at engaged the pursuer may grab or attack on a later turn. Breaking line of sight at far allows opposed Stealth against Search or applicable perception. An overwhelmingly faster participant may make pursuit routine or impossible. No speed bonus, stamina cost, obstacle die or progress track; a chase causes no automatic damage (collisions or falls use environmental harm). For contested vehicle pursuit, each driver commits their main action on their own turn. Resolve the single opposed check when the second commits, using the then-current conditions; intervening events resolve normally. If pursuit ends before that commitment, do not roll or refund an action already spent. This grants no extra movement, action or reaction. Apply SRD-10's automatic contact rule where eligible.

Ammunition and reloading: Standard mode uses one abstract ammunition use per firing encounter with no reload bookkeeping. Advanced and Simulation track loads: ordinary attack 1, Press 3 (spent even on a miss), Suppress 6, bow or crossbow attack 1 projectile. A weapon that cannot spend the loads an action needs cannot take that action; a reload never exceeds capacity or loads held. Reload cost by feed: magazine in reach, movement allowance; loose magazine, main action; cylinder, main action (movement with a matching accessory); tubular or internal, main action up to capacity; break-action or single, movement allowance; belt box, main action; single charge, two main actions; crossbow, main action. A relevant critical failure may jam or empty a weapon, costing a main action to clear; it is not automatic breakage.

Press and Suppress (only for weapons tagged for them): Press is declared before a ranged attack, gives +10 to that single check and still allows one defense reaction and, on a hit, one harm roll; no extra attacks or harm dice. Suppress replaces the attack: one Firearms check at ordinary difficulty establishes covering pressure on success over a feasible area until the shooter's next turn; exposed characters there take −10 to attacks; no automatic harm, free attack, lost reaction or separate stress roll. A support-weapon Suppress may cover up to the near band; other weapons cover one engaged band, doorway, corridor or window.

Area effects: record profile (Low–Extreme or none), reach (Contained = origin's engaged band; Wide = engaged and near; Massive = engaged, near and far) and rider. Place the origin (a thrown or launched device needs one Athletics or Firearms check; failure shifts it one band, critical failure to a worse spot). Timed effects trigger at the start of the placer’s next turn; instant effects trigger when placed. Movement may be spent before a timed trigger. Roll one D20 once plus profile for the effect total. Each character in reach makes one DEX evasion D100 as a reaction (partial cover +10, substantial +20 here; complete obstruction means unaffected). Strong or better: no harm; standard: half the effect total rounded down; failure: full total; critical failure: full total and the GM may add a condition. Each band beyond the origin lowers the profile one step (Low becomes none) before halving. Subtract armor once where it protects; no degree bonus. Witnessing a large effect is a distinct pressure event (intensity 10 or 20, GM declared).

### SRD-05.2 Encounter generation and danger budgeting

Source: [GM-02A](../../Game%20Master/Game%20Master%20Rules.md#gm-02a--encounter-generation-and-danger-budgeting-od-30); OD-30 owner-approved working rules, F36 pending.

**Owner-approved working rules, 2026-12-18; F36 calibration required.** GM preparation aid, applicable in every setting. No encounter levels, automatic hostility, rewards per kill, new combat modifiers or guarantee of a fair fight. Existing F11–F14 mechanics govern resolution. Assess party capability and current pools, available supplies/help, surroundings, opposing capability or hazard, uncertain facts and worst plausible consequence before assigning a budget. Warn players of perceivable Serious or Grave risks and plausible alternatives without exposing hidden facts; confirm they understand a Grave choice. This is a repeatable starting budget. An applicable setting table may replace the generic seed; no second roll for the same event.

#### 1. Generate a scene

1. Choose a situation (settlement, journey, wilderness, interior or ongoing campaign event), time segment and purpose. Honor established schedules and hazards first; do not roll away a scheduled or already observed event. For a meaningful unplanned segment with uncertain occurrence, the optional GM chance roll uses one D20: quiet 2 (10%), ordinary 5 (25%), eventful 10 (50%). Choose before the roll from fiction; use one check per agreed travel leg or distinct scene window, not each hour, square or character. For long journeys agree on windows before departure. No event on failure; advance time normally.
2. If an event occurs, choose or roll a D20 below once. Use an existing setting table instead where relevant; do not roll both for one event. Results generate fiction, not automatically danger or loot. If a result cannot occur, select the nearest plausible alternative without another roll.
3. Define an objective, participants or obstacle, motive, approaching clue or sign, meaningful choice, consequence, and what permits resolution or exit. Select relevant records, resources and affected skill. Reveal obvious facts without a check. Resolve negotiation, investigation, travel, hazard, or combat using its owner; only consequential uncertainty requires a check.

| D20 | Encounter seed |
|---:|---|
| 1–3 | Opportunity: information, shelter or lawful trade |
| 4–6 | Social: request for aid, misunderstanding or negotiation |
| 7–9 | Environmental obstacle or delay |
| 10–12 | Discovery: evidence, landmark or resource lead |
| 13–15 | Rival or competing objective; may remain peaceful |
| 16–18 | Hazard, distressed participant or rescue opportunity |
| 19–20 | Potential confrontation; opposing motive and exit required |

#### 2. Combat preparation benchmark
For a scene that could become combat, count **P**, the number of present party-side participants with independent effective main actions and a viable contribution (willing helpers included once; not every follower in a roster). Use current HP, available resources and actual conditions. Count opposition units by independent main actions, including independently acting creatures, not initiatives or body count in an optional group abstraction. For a participant likely to make consequential attacks, determine its effective attack target before rolling, with relevant existing permanent and known situational modifiers; exclude speculative assistance. At an uncertain range use the most likely initial consequential attack. Define weight w=1 at target at most 40, w=2 at 41–65, w=3 at 66+. Count an active non-attacking obstacle that consumes an independent party action per round as weight 1 only if it is not already counted as a participant; hazards not assigned actions are danger flags instead. Sum opposition weights B. Sum equivalent party weights A for viable participants (a purely supportive participant able to contribute a meaningful independent action is weight 1). Use at least A=1 if there is a viable party; with no viable party, do not prepare a fight as balanced.

| Preliminary benchmark | Condition |
|---|---|
| Manageable | B ≤ floor(A/2) and opposition effective main actions ≤ P |
| Serious | B ≤ A and opposition effective main actions ≤ P+1, not Manageable |
| Grave | B > A or opposition effective main actions > P+1 |

For noncombat obstacles use these same qualitative bands: manageable reversible cost, serious meaningful loss, grave credible irreversible loss or no viable exit. The score is a prep classification, not a roll modifier. Never award extra actions because of a rating. Check actual maximum plausible penetrating harm, armor, range, current HP, conditions, recovery, sustained hazard, objective, terrain and exit. Upgrade one band for a material disadvantage not captured in the benchmark (e.g. depleted party, sustained damaging hazard or major defensive asymmetry); set Grave immediately if credible single-hit incapacitation, no practical exit/treatment or other irreversible loss. Do not downgrade a Grave fiction by budget. Opponents with incompatible attack range or no plausible access cannot count as active attacks until conditions change. Reassess if state changes. Optional F12C grouping is excluded from this calculation until separately calibrated; count individual potential attacks conservatively.

Example: four viable party actors at 50/55/60/35 have A=7, P=4. Two opposition actors at 45/50 yield B=4, Serious; one at 50 gives B=2 Manageable if no escalation flag; four at 70 give B=12, Grave. If a single actor can plausibly drop a party member from current HP with one hit, classify Grave even at B=2. An encounter can be unfair intentionally if its danger is telegraphed and alternatives are meaningful.

#### 3. Resolve and record
Use established scene/initiative rules; no duplicate time, resource or reward charge. Morale remains GM judgment: establish motive, willingness, conditions for withdrawal or surrender and reassess when fiction changes. No mandatory morale roll or compelled player action. After resolution record result, actual time, costs, injury, evidence, standing and campaign consequences once under their owners. For F36 log intended vs observed danger, actions per side, actual rounds, HP/stress/resource costs, exit opportunities, and whether players accurately understood stakes.

**Encounter worksheet:** scene ID | time/window | location and context | chance target/roll or chosen event | seed | objective/motive | warning | party P/A | opponent actions/B | danger flags/final band | exit/alternatives | governing resolution | outcome and event IDs.


### SRD-05.3 Generic actor and creature quick builds

Source: [GM-05A](../../Game%20Master/NPCs.md#gm-05a--generic-actor-and-creature-quick-builds-od-30); OD-30 owner-approved working rules, F36 pending.

**Owner-approved working calibration; F36 required.** Use for new generic NPCs and fictional creatures only. Existing 36 named archetype defaults are owner-approved provisional working defaults and remain outside this SRD; no new creature progression or setting canon. Record seven attributes in order STR CON DEX INT PER WIL PRE, all 15–80. A human generalist uses the 350-point baseline; a creature's totals are not a character-creation budget. A template is a fictional profile, not a real animal statistic.

| Template | STR | CON | DEX | INT | PER | WIL | PRE | Lead target | Support target |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| General adult NPC | 50 | 50 | 50 | 50 | 50 | 50 | 50 | 50 | 35 |
| Small elusive creature | 20 | 30 | 70 | 25 | 65 | 40 | 25 | 50 | 35 |
| Medium active creature | 50 | 50 | 60 | 25 | 60 | 50 | 25 | 55 | 40 |
| Large powerful creature | 75 | 70 | 35 | 25 | 50 | 50 | 30 | 60 | 45 |

Choose one lead and up to four support skills by plausible capabilities (e.g. Close Combat, Athletics, Search, Stealth, Survival). The displayed targets are complete baseline skill targets, not bonuses; no stacking with preset competency values. To create a full record, separate Base-derived skill and learned allocation, select eligible competency and apply the normal target formula; never add the quick-build target again. Use normal attributes for raw checks, ordinary governing attribute for an applicable skill, and existing modifiers/clamp. For skills outside the chosen lead/support set, use the ordinary half-governing-Base skill foundation (floor), plus only actual learned bonuses and eligible competency if recorded; no automatic skill allocation. A capability remains impossible if anatomy, knowledge, access or context prevents it. Non-sapient creatures need not possess human competencies, language, equipment or social authority.

Derive HP, stamina, resilience, initiative, movement and recovery by F06/common rules. Examples (HP/stamina/resilience/initiative/movement index/walk metres per round/recovery): adult 10/50/50/50/50/10/50; small 5/35/35/67/40/8/33; medium 10/50/50/60/53/10/50; large 14/60/60/42/60/12/63. Assign no automatic armor. Existing appropriate harm profile is selected from F12 by fictional capability (default Low for small, Moderate for medium or large natural attacks; no weapon or extra harm by size alone). Use existing cover, harm, armor and condition rules, and recorded gear. Larger or supernatural creatures outside these bounds require setting-specific approval, not extrapolation. No automatic hostility or special action count. Record motive, habitat/context, awareness, feasible movement, current HP/stamina, action capability, attack/defense targets, retreat threshold as narrative, and interaction possibilities; check GM-02A before play. Animal travel uses F19A approved animal records, not these encounter templates.

**Worked check:** medium creature with Close Combat target 55, one viable attack, counts 2 budget weight; ordinary D100, damage under F12, no separate creature die.

## SRD-06 Conditions

Sources: [F13](../../Rules%20and%20Mechanics/Injuries%20and%20Recovery.md), [F12B](../../Rules%20and%20Mechanics/Combat.md), [F14](../../Rules%20and%20Mechanics/Psychology.md), [F28B](../../Rules%20and%20Mechanics/Optional%20Rules.md).

HP bounded 0–maximum. Penetrating harm before HP clamp: 0 none, 1 minor, 2–3 moderate, 4–6 severe, 7+ critical. Highest directly relevant injury penalty 0/−10/−20/−30 or infeasible. No duplicate attribute impairment. Apply SRD-01 stacked penalty order.

Zero HP incapacitates; stable characters remain conscious, unstable unconscious. Severe/critical injury or established ongoing life-threatening condition makes a zero-HP character unstable. Three deterioration boxes by default; Forgiving four, Unforgiving two. Mark one at end of each subsequent unresolved unstable round, not initial depletion round. At the configured limit, resolve the single F13 mortality procedure with the campaign-agreed F07A outcome below. Death under Standard comes only through this instability and deterioration process, with the GM recording the reason; no instant-death roll or separate death mechanic. Eligible trained character spends main action and suitable supplies on Medicine check; success stabilizes, ordinary failure uses action/resources, critical failure also adds box. A trauma kit used for an attempt is consumed regardless of outcome; ordinary daily-care first aid kit is not a stabilization supply. Stabilization halts deterioration, does not restore HP, consciousness or readiness; new actual harm can reopen instability; retain marked boxes until definitive care resolves the episode. An unconscious character regains consciousness when stabilized and at least one hour has passed, or when HP rises above zero, whichever comes first; remains incapacitated at zero. Stable incapacitated characters cannot take ordinary actions but can speak a few words and perceive their surroundings. Non-injury unconsciousness follows the source duration, not a separate harm rule. An adjacent character may spend a main action to wake a character put to sleep or stunned by a non-injury cause; use exposure rules if drug or poison is involved; unstable unconscious characters require stabilization first. These consciousness rules are owner-approved 2026-12-15, playtest not yet verified.

**Mortality outcome (F07A §3.1; optional alternatives approved 2026-12-01).** Standard is the default. The group records any alternative before play; the F28B lethality dial independently sets the deterioration limit and Forgiving stabilization +10. No variant creates another death roll, changes harm or activates another optional module.

| Mortality choice | Outcome at the same F13 deterioration limit |
|---|---|
| Standard (default) | Character dies; create a successor (SRD-08.3). |
| Gentle (optional) | GM may offer being taken out instead of death: captured, lost, left for dead or forced to withdraw; return as a contact or in a later scene by agreement. The table may agree a lingering injury instead of death; use F13A only if separately elected. |
| No Death (optional) | Character is taken out rather than dying from harm; death only by the player's choice. |

Stable eligible rest per 24h restores 1 HP if recovery index <60, otherwise 2. One qualified care assessment per 24h adds 1 on strong or better with adequate resources, maximum 3, clamped to maximum HP; no recovery while unstable. Minimum eligible rest for injury severity minor/moderate/severe/critical: 1/3/7/14 days. End injury penalty only when both HP has returned to maximum and its minimum rest elapsed; persistent unresolved conditions require appropriate reassessment. Quiet eligible rest restores max(1,floor(maximum stamina/4)) per hour, capped; adequate eight-hour sleep restores remaining if eligible, no duplicate for same interval. Zero stamina prevents strenuous actions, no automatic HP loss.

Stress 0–100. Distinct pressure event intensity 5/10/20, WIL check: strong or better +0; standard +floor(intensity/2); failure +intensity; critical failure +intensity+5. Thresholds strained max(1,ceil(resilience/2)), pressured max(1,resilience), overwhelmed max(1,min(100,resilience+25)); highest applicable penalty −5/−10/−20 on materially affected tasks only. Player chooses response. Safe eligible quiet hour reduces 5; adequate eight-hour sleep reduces 20 instead, consensual successful support additional 5 once per day. No recovery during acute threat; no duplicate awards. Advanced persistent conditions require player/GM agreement and review. All injuries, care and pressure rules are fictional game abstractions.

### SRD-06.1 Conditions table

Sources: [F12B](../../Rules%20and%20Mechanics/Combat.md#f12b--conditions-area-effects-and-vehicle-combat). Distinct conditions apply as ordinary modifiers; the same condition never stacks with itself; penalty order follows SRD-01.

A condition is a short-lived state with a fixed effect, a cause and an end. Apply each condition that is in play as an ordinary situational modifier to the affected D100 target, together with any injury penalty and stress band, in the order given in SRD-01: judge feasibility on the raw sum first, apply the combined cap where the mode uses one, then add the difficulty. The same condition never stacks with itself, and the table does not replace injury or stress penalties. A condition ends when the table or its source says so; nothing about a condition removes a character's choices, only the targets and actions it names. Example: a character is prone and dazed. Close Combat attacks and evasion take −10 for prone and all checks take −10 for dazed; the two are distinct conditions, so the target for a Close Combat check at skill 60 and standard difficulty is 60 − 10 − 10 = 40, and the dazed character has no reaction until the end of their next turn.

| Condition | Effect | Ends |
|---|---|---|
| Prone | −10 Close Combat attacks and DEX evasion; attackers at engaged +10; ranged attacks from far or beyond −10 against a prone target | Standing costs the movement allowance; dropping prone is free |
| Dim light | −10 on sight tasks | Lighting improves |
| Dark | −20 on sight tasks | Light source, dawn or power restored |
| Blinded | Sight tasks infeasible; attacks need a known position and take −30; ranged attacks beyond near infeasible | Source sets duration; flash effects last until the end of the character's second turn after exposure |
| Deafened | Hearing tasks infeasible; −10 to sound-based PER; spoken orders only if seen | Source sets duration |
| Dazed | −10 to all checks and no reaction | End of the character's next turn |
| Burning | At the start of each of the character's turns one Moderate-profile D20 environmental harm roll, no degree bonus; armor only if it protects against fire and heat | Main action to put out: routine with water, sand or smothering cloth in reach, otherwise one standard Athletics check |
| Held and restrained | As SRD-05.1 | As SRD-05.1 |
| Suppressed | −10 to attacks | Until the shooter's next turn |
| Exhausted | Zero stamina blocks strenuous activity | As recovery rules |
| Helpless | Cannot act or react; attacks at engaged range are routine, count as standard successes (degree bonus +0), then roll harm | The causing condition ends |
| Unconscious | Helpless and unaware | Per SRD-06 consciousness rules |

### SRD-06.2 Falls and poison

Sources: [F13](../../Rules%20and%20Mechanics/Injuries%20and%20Recovery.md#falls-and-environmental-harm-d20-conversion).

Falls normally use one D20 environmental harm roll with no degree bonus; follow the exceptional branches in the table before rolling. Vertical drop in metres, lower bound included:

Use the fall table when a character, creature or object drops a measured vertical distance. Roll the one D20 environmental harm roll, add the profile for the band, and add any situational harm the band names; there is no degree bonus. Compute penetrating harm and injury severity from the harm and injury tables in SRD-09 exactly as for an attack, with armor applied only if it genuinely protects against the harm. Poison, toxins and illness use the interval procedure after the table: one CON resistance check per interval, with the D20 environmental harm resolved by the resistance outcomes below. Example: a character falls 6 m, which is the High band. The D20 shows 7, so base harm is 2; with the High adjustment of +2 the harm is 4, a severe injury (−20). If the character first makes an Athletics check to affect the landing and succeeds, the profile drops to Moderate and the harm is 2 + 1 = 3, a moderate injury (−10).

| Vertical drop | Harm profile | Situational harm |
|---|---|---|
| Under 2 m | None unless a hazardous landing is established | None |
| 2 m to under 4 m | Moderate | None |
| 4 m to under 8 m | High | None |
| 8 m to under 12 m | Extreme | None |
| 12 m to 20 m inclusive | Extreme | +2 |
| Over 20 m | No credible mitigation: zero HP and instability (not automatic death); substantial mitigation: Extreme with situational adjustments | See profile |

An aware character able to affect the landing may make one Athletics check; success lowers the profile one step. Soft surfaces or real fall protection may reduce harm; ordinary combat armor does not mitigate a fall; do not stack the same mitigation twice.

Poison, toxins and illness: define route, onset, potency (Low–Extreme), intervals or duration and treatment. Each consequential interval make one D100 CON resistance check: strong or better, no harm; standard, half of one D20 environmental harm result rounded down; failure, the full result; critical failure, the full result and a possible serious complication, but no extra interval. No degree bonus; armor only if it protects against the exposure. A toxin may instead impose a defined functional condition or stamina effect, not both by default. A qualified Medicine check with supplies may stop or reduce further effects without restoring HP. Extreme or explicitly life-threatening exposure at zero HP causes instability. Persistent illness uses the ordinary condition and recovery framework.

### SRD-06.3 Optional fictional dependence and recovery

Source: [F14B](../../Rules%20and%20Mechanics/Psychology.md#f14b--fictional-dependence-and-recovery-od-30); OD-30 owner-approved working rules, F36 pending.

**Owner-approved optional working module; F36 required; off in every preset unless explicitly elected at Session Zero, even Simulation.** Fictional game conditions, not medical guidance, dosage, timelines, diagnosis or real withdrawal treatment. No mechanic makes consumption desirable or forces player decisions. No real substances or values assigned.

Use one record per fictional dependence condition: intensity D=0–3, recovery progress R=0–3, trigger description, agreed eligible support, next review, event IDs and consent. Default D0/R0; established history by agreement. GM and player elect whether a materially harmful recurring fictional exposure creates a dependence review; no automatic review per dose or item. At most one exposure review per meaningful distinct in-game day with recurring exposure and consent. If uncertainty matters, one raw WIL check at standard 0 (or one R03 difficulty declared for significant fictional strain, no stacking). Strong or better leaves D unchanged, standard success leaves D unchanged, failure increases D by one, critical failure increases D by one and records agreed fictional complication; cap 3. No additional harm roll by default. D0 no condition. D1 mild, D2 persistent, D3 severe. On a distinct agreed trigger when condition is relevant, use one F14 pressure event with intensity 5/10/20 respectively; no repeat rolls for unchanged circumstance. Only existing F14 stress bands create impairment; no separate dependence penalty, no duplication of injury, deprivation or exposure. Any independently established fictional medical complication uses F13 under its own criteria and qualified support, not automatic damage.

Recovery uses one planned eligible in-game review interval chosen once with table agreement (default one game week; abstract pacing, not clinical schedule). Require feasible agreed support and no unresolved acute exposure during interval; one Medicine or suitable support check by eligible lead with R02 assistance, or routine recovery progress when GM judges certain. Standard or better earns +1 R, exceptional/critical still +1; failure retains R, critical failure declared fictional setback but no automatic harm. On R3 decrease D by one and reset R0. A distinct exposure event that actually increases D resets R0 once; no automatic relapse from a failed check. At D0 remove active condition; preserve historical record only by consent. Support and rest still use F14 once per eligible interval, no duplicate benefit, recovery or time. A player may leave the module off or abstract it at any time; no penalty for opting out. Example D2/R2, eligible successful review → D1/R0; distinct mild trigger may use intensity 5 once. F36 tests pacing, consent, non-stacking and sensible integration, not clinical validity.


### SRD-06.4 Optional lingering consequences

F13A, OD-31. Optional working module, off in every preset unless expressly elected by table agreement at Session Zero (Custom); calibration pending F36. At most one lingering injury per episode: critical penetrating harm (7+), zero HP with at least two deterioration boxes before stabilization, or a specific severe event announced in advance. At the end of the episode (stable and above zero HP, or scene ends), the GM selects a fitting functional effect or rolls one D20 on the generic F13A table below; the table may prefer selection only. The affected named tasks take −10; count only the highest injury penalty once. A listed movement or stamina recovery reduction is 1 unit, minimum 1 for the underlying allowance. Record the effect, aids, eligible rest, accumulated progress and target (initially 3). Each 28 days of eligible game rest, one qualified Medicine check at standard difficulty with supplies or CON at challenging (−10) without. Strong or better earns 2 progress, standard 1, failure 0; critical failure raises target by 1 without removing progress. Any positive progress below target halves penalties; one-unit reductions become zero. At or above the target remove the effect. Aids can reduce effects during use, not add progress. A lasting trait instead requires player and GM agreement; cap its effect at −10 on named tasks, with accommodations where feasible. No automatic permanent loss, new illness or forced behavior. Retain F13 ordinary injury/rest and F14 stress rules.

| D20 | Lingering injury | Affected tasks (−10) | Notes |
|---|---|---|---|
| 1–2 | **Weakened arm or hand** | Heavy lifting, Close Combat with that hand, tasks needing a firm grip | Left or right as the fiction chooses |
| 3–4 | **Damaged leg or foot** | Athletics, running, climbing; and the walking allowance is reduced by 1 m (minimum 1) *(P)* | Leg splint or support can reduce to −5 during use |
| 5–6 | **Torso strain** | Endurance and strenuous tasks; stamina recovery per hour is reduced by 1 (minimum 1) *(P)* | |
| 7–8 | **Head injury** | Concentration tasks (INT checks needing sustained effort) and WIL checks against stress | Not a mental illness; a physical injury with agreed support (F14) |
| 9–10 | **Sight impairment** | Sight-based tasks | Corrective equipment can remove the penalty |
| 11–12 | **Hearing impairment** | Hearing-based tasks | Equipment can reduce it |
| 13–14 | **Fine control loss** (tremor, numbness) | DEX tasks needing fine control (Crafting, Firearms, Electronics) | |
| 15–16 | **Chronic pain** | Any check made after strenuous exertion, until the character has rested an hour | Eases with rest and care |
| 17–18 | **Scarring or disfigurement** | PRE checks where appearance matters (GM call; rarely) | Often a story choice, not a roll |
| 19–20 | **Complication** | The GM chooses a setback tied to the event: an infection scare (F20A Disease), a medication dependency, a nerve problem | Resolves as an ordinary condition; neither illness nor dependence starts automatically, and either separate module requires its own eligibility and agreement |

### SRD-06.5 Fictional illness cases

F20A, OD-31. Generic case procedure; no named profile or clinical values included. Establish exposure once in the fiction, declare the case parameters, and make one CON check at the declared contagion difficulty (Routine: no infection). Success avoids infection; failure establishes incubation. No duplicate infection check for an unchanged exposure or while already incubating/ill with that illness. After incubation one CON resistance per recorded interval: strong or better, no harm and +1 progress; standard, half environmental D20 harm rounded down and +1 progress; failure full harm; critical failure full harm and declared complication, not extra interval. No degree bonus on harm. Eligible rest and supplies +10; adverse exertion/exposure/lack of water −10; adverse excludes positive, never both. Apply persistent effects while active: Unwell −10 or Ill −20 on affected physical/concentration tasks (Ill prevents strenuous activity), Weakened reduces hourly stamina recovery by 1 (minimum 1), Sleepless halves otherwise eligible eight-hour stamina gain, floor; ordinary stress recovery unchanged whenever eligible. Highest injury-type penalty once. For a functional-only case apply the specified effect instead of adding harm by default. Decrement remaining intervals once for each resolved interval. Qualified treatment uses one Medicine check per care interval at standard difficulty unless the case specifies otherwise; missing indispensable supplies makes treatment infeasible, otherwise missing supplies increase difficulty one step. Critical failure produces the declared setback, not another illness. Routine treatment counts as success when provided. Declared case exceptions govern; otherwise successful treatment removes one remaining interval once per illness, never restores prior HP or resolved intervals. Remaining intervals cannot fall below zero; treatment has no effect after the case ends. End at ceil(original interval count/2) recovery progress, zero remaining intervals, or stated case end condition, whichever comes first. Record incubation end, next interval, remaining count, progress, effect, supplies and end condition; existing F13 recovery and mortality apply. An ended case cannot restart without a new exposure. The GM may use fictional profile defaults separately; case-specific prevention may make exposure infeasible or lower contagion difficulty by one or two steps when established. No clinical guidance implied.

### SRD-06.6 Assisted movement

OD-32, F11A. Feasible movement of a willing or incapacitated companion requires established support and route, one main action per necessary participant to arrange/lift/transfer when care or effort is needed, then each carrier spends their own movement allowance. No additional passenger action or movement; opposing characters use ordinary restraint. Routine transfer needs no roll; uncertainty uses Athletics for learned hauling or STR for raw capacity, with existing assistance where applicable. In mass-tracking modes allocate actual passenger and gear load once among carriers; apply individual F17A limits and movement penalties, use the slowest effective allowance/pace. Other modes use ordinary feasibility. F13 timed events remain active; no automatic injury or new stamina cost.

## SRD-07 Generic world procedures

Sources: [F15 Investigation](../../Rules%20and%20Mechanics/Investigation.md), [F16 Social Interaction](../../Rules%20and%20Mechanics/Social%20Interaction.md), [F17 Inventory](../../Rules%20and%20Mechanics/Inventory%20Rules.md), [F18 Trade](../../Rules%20and%20Mechanics/Economics%20and%20Trade.md), [F19 Travel](../../Rules%20and%20Mechanics/Travel%20and%20Environment.md), [F20 Survival](../../Rules%20and%20Mechanics/Survival.md), [F21 Crafting](../../Rules%20and%20Mechanics/Crafting.md), [F22 Construction](../../Rules%20and%20Mechanics/Construction.md), [F22F Facilities](../../Rules%20and%20Mechanics/Property%20and%20Facilities.md), [F24 World Simulation](../../Rules%20and%20Mechanics/World%20Simulation.md).

- Evidence: record ID, source, observation/discovery dates, provenance, status, visibility, custody and links. At least two independent discovery routes per essential conclusion (delegated minimum), preferably three. Reveal obvious accessible evidence without roll. Distinguish observation, inference, rumor and verification; failed check may cost detail/time/reliability, not erase obvious clues.
- Social: separate trust, reputation, affiliation, obligations and actual authority. Success achieves feasible declared outcome, never mind control or hidden truth. Scoped standing −10 to +10, starts 0; evidenced events ±1/2/3 for minor/significant/major, GM adjudicated once, not a default modifier.
- Inventory: record ID, owner, custodian, location, quantity/unit, condition, access. Transfer subtracts from source and adds to destination once; reservations reduce available stock, not physical stock. No negative stock; Standard counts items, Advanced/Simulation track mass/load. Count carried containers and contents once. F17A controls Athletics adjustment and load bands.
- Trade: quote quantity × unit price with explicit fees; verify accepted means, funds, stock and consent; transfer once or not at all. No universal exchange rate. Record both barter legs; no generic forced equivalence.
- Travel: route distance, feasible speed, stops, terrain, access and hazards; use actual elapsed time, no mandatory per-mile check. F19 owns speeds/exertion; declare warning, feasible avoidance, profile and consequential exposure interval before resolving hazards. Use routine avoidance without a roll, or a relevant D100 avoidance check or ongoing internal exposure resistance, not both for the same event. Stop when clear and record the next review on the campaign clock.
- Resources: opening + received + produced − consumed − lost − transferred; validate units and nonnegative balances. Record food and water shortages separately from stock and apply the owning deprivation procedure, not an invented automatic injury rate. When switching from Advanced/Simulation to Standard, preserve open fractional shortage counters, next review, protected stamina loss and supply history; continue fractional accounting for both categories until both counters clear. Then activate Standard immediately, with its first counted day at the next eligible review; if both counters were already zero, activate Standard at the switch. Returning to Advanced/Simulation cancels the pending switch. Do not round balances, repeat a review or charge for the switch; outstanding stamina loss recovers normally.
- Projects: declare inputs, tools, capacity, prerequisites, labor and minimum elapsed duration, assessment and failure outcomes. Reserve inputs; consume at declared stages; credit labor once; progress min(1,credited labor/required labor). Completion requires all gates, not hours alone. One consequential D100 when uncertain, routine work without roll; quality/rework follows owning F21 procedure. Named recipe, material and specific construction tables excluded.
- Facilities: installed capacity is not actual service; approved framework capacity=min(installed, staffing-supported, input-supported); delivered=min(demand,capacity). The detailed F22F defaults remain Proposed. Track staffing, inputs and access; shortages may reduce service to zero.
- World events: one clock, distinct event IDs, prerequisites, approved effects, before/after and visibility; resolve due events once before advancing. Block/reschedule unmet prerequisites; no automatic forced transition or collapse.


### SRD-07.1 Survival, resources and exposure

Sources: [F20 / GM-09](../../Rules%20and%20Mechanics/Survival.md#gm-09--survival-and-resource-reference), [F19C](../../Rules%20and%20Mechanics/Travel%20and%20Environment.md#f19c--core-environmental-hazards), [F13](../../Rules%20and%20Mechanics/Injuries%20and%20Recovery.md). Approved deprivation lookup, B05 and unified exposure procedure; balance and pacing require playtest. All units, counters and effects below are fictional game statistics, not human nutrition, survival or medical guidance.

**Daily supply procedure.** At each eligible day boundary, determine the game demand (normally one abstract food unit and one abstract water unit per character); declare any altered demand before the interval. Allocate from usable stock once, taking account of expiry, quality and reservations. Subtract supplied units from the authoritative inventory; never allow negative stock. For a group, days of supply = usable stock / number of people supplied (at the default demand); this is a view of stock, not another ledger. With normal reliable access the GM may abstract stock; track it when disruption, isolation or expedition makes availability uncertain. In scarcity-focused campaigns track days of supply for expeditions. Never deduct the same food or water again as a travel cost. Shelter, sanitation or energy failures can create contextual conditions or feasibility restrictions; they do not automatically inflict HP damage.

**Daily deprivation review** (once per character, per category, per eligible day):
- Standard: a category counts as supplied if at least half its game ration is provided; otherwise add one counted shortage day and charge 5 stamina for that unmet category. Every four consecutive fully supplied days remove one counted shortage day (minimum zero). Keep the two counts and their supplied streaks separately.
- Advanced/Simulation: missing fraction = unmet amount / declared demand. Add that fraction to the relevant shortage counter; a fully supplied day subtracts 0.25, minimum zero. Charge ceil(5 × missing fraction) stamina for each unmet category (maximum 5 for a fully unmet category). Record actual loss within available stamina; keep fractional counters exact.
- The highest applicable deprivation condition applies once with injury-type penalties (not another cumulative injury modifier); stress remains distinct. Apply the first severe-deprivation pressure event of an episode at intensity 10 under SRD-06. Stamina loss protected by shortage cannot be recovered until **both** counters are zero. Then ordinary eligible recovery applies; do not refund it automatically.

| Fictional condition | Water counter | Food counter | Game effect |
|---|---:|---:|---|
| Deprived | 2+ | 4+ | −10 physical tasks; no HP recovery |
| Severely deprived | 3+ | 7+ | −20 physical tasks and sustained concentration; no HP recovery or sleep-based stamina recovery; sleep does not qualify for stress recovery |
| Critical deprivation | 5+ | 21+ | −30 or infeasible; life-threatening only if specifically established and recorded by GM |

Use the higher applicable condition from either category; do not add their penalties. No automatic HP loss or mortality clock. At zero stamina strenuous activity stops (SRD-06). Eligible quiet rest restores max(1, floor(maximum stamina / 4)) per hour; adequate eight-hour sleep restores remaining eligible stamina rather than a duplicate award for the same interval. Observe protected loss and all injury/stress recovery restrictions.

**Changing preset:** retain B05 as set out in SRD-07. While fractional accounting is pending a change to Standard, both categories continue to use the fractional method, each review occurs once, and earlier days do not count toward the new Standard streak. Record character, day, active/pending method, demand/supplied, both counters, streaks, protected stamina loss, condition and next review.

**Exposure.** Before resolving a consequential hazard, establish the warning, character at risk, feasible avoidance, profile and the next exposure interval. Do not shorten the interval after seeing the dice. Routine avoidance requires no roll. Resolve uncertain avoidance with a relevant D100 check, or ongoing internal exposure with SRD-06.2 CON resistance, not both for the same event. Area effects use SRD-05.1. Apply applicable protection once and injury severity to penetrating harm; environmental harm has no degree bonus. Stop further exposure when clear; record the next review and any persistent condition.

| Fictional hazard | Governing game procedure |
|---|---|
| Fire | Declared hazard profile; recurring Burning uses SRD-06.1, not a duplicate hazard roll |
| Drowning or suffocation | Moderate or High declared game profile; feasible avoidance or continuing resistance, never both for the same inability to breathe |
| Electricity | Declared applicable hazard profile; area procedure only if it is an area effect |
| Radiation | Moderate or High declared game profile under exposure/illness; delayed effects require an established exposure record |
| Heat and cold | Moderate for actual harmful exposure; changed demand/exertion under their owning procedures; weather alone causes no automatic HP loss |

Production requires access, capacity, inputs, labor, time and a declared yield under the project procedures. Record actual output only on completion; spoilage or contamination changes usability and removes stock once. No automatic replenishment.

### SRD-07.2 Travel and exploration

Sources: [F19](../../Rules%20and%20Mechanics/Travel%20and%20Environment.md#f19-travel-and-environment), [F19A](../../Rules%20and%20Mechanics/Travel%20and%20Environment.md#f19a--mounts-and-animal-travel), [F19B](../../Rules%20and%20Mechanics/Travel%20and%20Environment.md#f19b--travel-speed-and-exertion-calibration), [F19D](../../Rules%20and%20Mechanics/Travel%20and%20Environment.md#f19d--exploration-and-extended-activities), [GM-08](../../Rules%20and%20Mechanics/Travel%20and%20Environment.md#gm-08--travel-and-exertion-reference). Approved F19B calibration and fractional exertion, playtest required. The figures are game planning averages, not real-world transport specifications.

1. Declare origin, destination, route legs, mode, access, terrain, pace, weather, load, feasible supplies and stops. A blocked route is not a zero-speed journey; establish what changes access.
2. Foot speed begins at 4 km/h on good ground. Multiply by terrain, then by the applicable burden factor if in use, then by pace. Bad weather or darkness, when it materially slows travel, moves the leg down one terrain row once, rather than stacking another speed multiplier.
3. Divide distance in km by positive speed in km/h for moving hours. Exact tracking rounds up once to integer seconds; add actual stops, loading, transfers and delays separately. Standard can use declared approximate blocks and lookup tables. No mandatory roll for routine movement.
4. Charge exertion for actual completed movement only; double if burdened, triple if heavily burdened, and double once for weather that doubles fictional water demand. No burden modifier when encumbrance is off except a declared journey burden under the selected preset. No conversion from excess exertion to HP damage.
5. Roll only for a meaningful uncertainty (e.g. a Navigation task on an uncertain route); establish consequences before rolling. Record known facts and spent time even if interrupted; recalculate the remaining route, not completed movement.
6. Apply daily supplies, eligible rest and exposure under SRD-07.1 once. Keep map knowledge separate from actual geography. Do not confuse strategic movement with encounter movement or collision speed classes.

| Terrain | Foot multiplier | Steady km/h | 8-hour Steady distance |
|---|---:|---:|---:|
| Road / clear pavement | ×1 | 4 | 32 km |
| Trail / rough road | ×0.75 | 3 | 24 km |
| Open rough ground | ×0.5 | 2 | 16 km |
| Difficult | ×0.25 | 1 | 8 km |
| Blocked | 0 | Infeasible | Infeasible |

| Pace | Speed factor | Stamina per movement hour | Limit |
|---|---:|---:|---|
| Easy | ×0.75 | 1 | None |
| Steady | ×1 | 2 | None |
| Hard | ×1.25 | 5 | At most 4 hours in a day without rest |
| Forced | ×1.5 | 10 | At most 2 hours in a day |

A planning travel day is 8 moving hours. Normal steady movement costs 16 stamina in that day, independent of terrain; when burden is in use, burdened speed ×0.75 and rate ×2 (32 stamina/day), heavily burdened speed ×0.5 and rate ×3 (48/day). On a road those yield 24 and 16 km respectively. Quick Start/Casual use feasibility only; Advanced/Simulation and Custom with load classes use the applicable F17A class. Standard/Custom may declare a journey burden in advance. Do not impose an undeclared burden modifier.

**Fractional exertion (integer stamina).** Accumulate exact movement hours × applicable rate, including modifiers, across continuous travel. At each meaningful checkpoint charge ceil(cumulative exact cost) minus total already charged for this activity. Finalize once; segmentation does not reset rounding. Stops are not movement; a genuinely ended activity begins a new accounting interval if travel resumes. Four consecutive 15-minute unburdened Steady segments cost 2 total.

| Cumulative minutes | Steady | Hard | Forced |
|---:|---:|---:|---:|
| 15 | 1 | 2 | 3 |
| 30 | 1 | 3 | 5 |
| 45 | 2 | 4 | 8 |
| 60 | 2 | 5 | 10 |

| Transport class | Fictional average speed | Exertion |
|---|---|---|
| Bicycle / electric bicycle | Road 15, trail 7, open rough 3 km/h; difficult infeasible | 2 stamina/hour at Steady |
| Motor vehicle | Intact highway 90, ordinary road 60, damaged road/trail 30, open rough 10, difficult 5 only if suitable (km/h) | No travel exertion beyond separately established fatigue |
| Rowed boat | 4 km/h calm water | 3/hour |
| Motor boat | 15 km/h calm water | None |
| Farm tractor | Road 20, trail/damaged road/open rough 10 km/h | None |

Current adjusts boat speed as declared; a blocked route remains infeasible. Highway is a maintained trunk or limited-access road; ordinary road includes sound grade/pavement; damaged highways use the damaged-road row. Weather may move highway to ordinary, ordinary to damaged, damaged to open rough once. Fuel, load feasibility, maintenance, crew and access remain distinct; F17 burden does not modify a motor vehicle within capacity.

Other existing approved travel-only planning averages (not vehicle combat or operation mechanics): passenger train 100, high-speed train 240, freight train 55, helicopter 190, small propeller aircraft 210, passenger jet 800, cargo aircraft 640, sailboat 9, cargo ship 33, cruise ship 37, ferry 22, river barge 11 km/h. Use actual feasible access, infrastructure and conditions; include loading, boarding and delays. A coach uses the motor-vehicle row. These values do not introduce aircraft/large-boat operation systems.

**Generic exploration:** when a meaningful location or route presents uncertainty, establish the goal, what is accessible, relevant skill, time, assistance and cost of failure. Navigation/Search addresses route knowledge and observation; Search/Surveillance covers observable conditions, Research/Communications records or conveys discoveries, Survival/Scavenging addresses available supplies as applicable. No roll manufactures resources or truth. Essential information follows SRD-07.4; a prolonged task uses the existing extended-task procedure, and an activity requiring a stop cannot also consume the same time as uninterrupted travel. F19D's existing applications are approved by OD-29 (playtest required), with no additional skill, point pool or check frequency.

**Extended activities (F19D, OD-29).**
- Exploration: each player states what the character does per meaningful leg or visit; no permanent role. Observe, navigate, gather actual available supplies, document, support or maintain using the fitting skill. Change activities at meaningful boundaries; do not double-charge incompatible travel/task time. On arrival describe observable facts.
- Research: record question, access, lead, evidence criterion, interval, deadline and consequence. Use extended progress only for sustained work. Distinct contributors can address separate questions; never duplicate credit or gate essential clues behind a roll.
- Negotiation: record decision authority, terms, interests, objections, deadline and fallback. Resolve separable consequential issues; opposition only for genuine opposition, extended tasks only for sustained non-opposed preparation. Actual consent and accepted obligations necessary; no repeated unchanged refusal or automatic standing reward.
- Team exploration: capable guide resolves shared uncertainty with at most two materially contributing helpers (+5 each, +10); do not substitute shared success for individual injury, competence or hazard checks.
- Optional regional map: distinguish unknown locations from GM truth, choose scale before play, track routes, landmarks, change and actual distance. No mandatory cell roll or guaranteed encounter.
- Competitions: announce rules, eligibility, criteria, prizes, duration, safety and ties. Use existing opposed checks or declared relative-only comparison; failed required thresholds remain failures. No extra universal score or forced combat.
- Gatherings: establish purpose, accessible people and time; routine introduction no roll; uncertain request uses F16. Record contacts, permissions, facts and obligations; one person's permission does not extend to others.

**Vehicles and cargo (approved D-P2-11, playtest required).** If load classes apply, the following fictional class limits cover goods in addition to listed passengers and their personal worn/carried equipment:

| Generic class | People | Cargo (lb) |
|---|---:|---:|
| Bicycle / electric bicycle | 1 | 50 |
| Motorcycle | 2 | 100 |
| All-terrain vehicle | 2 | 200 |
| Passenger car | 5 | 800 |
| Pickup | 3 | 1,500 |
| Cargo van | 3 | 2,500 |
| Farm tractor | 1 | 500 |
| Rowboat / canoe | 2 | 300 |
| Utility trailer | 0 | 1,000 |

Record cargo once at its carrier vehicle or trailer location, not as carried by a person as well. Assign and record a mass before loading unknown goods; excess capacity cannot be carried. A GM may record a justified different figure for an unusual class/vehicle. With encumbrance off, the table guides feasibility only, with no mass-based speed penalty.

**Animals (F19A, OD-29; playtest required).** Horses only as riding animals; cattle draft only, dogs and goats/sheep non-mounted pack/herd roles. v = terrain/weather-adjusted unburdened Steady foot speed; fictional gameplay rates, not real care or riding guidance.

| Animal/team | Walk | Trot | Gallop |
|---|---:|---:|---:|
| Horse | 1.25v | 2v | 4v |
| Dog | v | 1.5v | 3v |
| Draft cattle | 0.75v | — | — |
| Goat/sheep | v | 1.5v | — |
| Wagon team | 0.75v | 1.25v | — |

Broken terrain caps mounted speed at v, gallop infeasible; gallop is a short feasible burst. Animal stamina=floor(CON/2), walk 2/hour, trot 5/hour, gallop 4/10 minutes (24/hour for fractional accounting only). Continuous movement uses cumulative exact cost rounded up less prior charges; rider costs 1/hour at trot. Apply animal burden once: normal ≤100%, burdened >100% through 150% speed ×0.75 cost ×2, heavily burdened >150% speed ×0.5 cost ×3. Rider and kit count as load; no second foot-burden penalty. Carry reference effective STR ×1.10231 lb ×3 for horses/pack animals, ×1 dogs and goat/sheep, draft cattle draw twice ×3 reference on suitable terrain. At zero stamina stop, no automatic HP loss. Rest max(1,floor(maximum/4)) per eligible hour, adequate night with feed/water restores remainder. Resume after at least one hour and ceil(maximum/4) recovered.

Animal Husbandry governs riding/handling; Vehicle Operation wheeled rig. Familiar walk routine; comfortable trot on good terrain standard, rough rideable ground/night −10; feasible gallop firm ground −10, rough rideable terrain/crowd −20. Failure ends burst at walk, critical failure Low fictional fall harm and mount may flee unless bonded/held. Consequential spooking check standard trained, −10 untrained; bolt ends chase turn. Horse mounted combat ordinary F12 plus −10 at gallop, no additional penalty walk/trot; large mount attack +10; mount/dismount movement allowance. No free attacks.

Daily food game units horse/draft 4, dog/goat/sheep 1; actual forage may waive food cost. RF-104 water units horse 36, draft cattle 44, milking cow 100, dog 1.5, goat 8, sheep 6, laying hen 0.3. Keep fractions; double once heat, cold or heavy work. Charge actual supplies once to supplying party/settlement, not carried stock if locally supplied. Without feed no stamina recovery that day; without water no next-day travel until supplied. Routine daily Animal Husbandry care; neglect contextual complication, no automatic penalty. Record animal, role, stamina, load, movements, supply and care; no new animal profiles.

**Example:** a 9 km trail at Steady, no burden, has speed 3 km/h, moving duration 3 hours and stamina cost 6. With a declared burdened class: 2.25 km/h, 4 hours and 16 stamina. Add stops separately. If the trip ends halfway, charge only actual time and resources, not the planned remainder.

### SRD-07.3 Social interaction, standing and fictional law

Sources: [F16](../../Rules%20and%20Mechanics/Social%20Interaction.md#f16-social-interaction-and-reputation), [F16A](../../Rules%20and%20Mechanics/Social%20Interaction.md#f16a--law-and-legal-consequences). F16 is a delegated working foundation; F16A's existing six-step procedure, setting adaptation and granular fictional values are approved under OD-29; playtest required.

1. Record the NPC's motive, boundary, relationship, trust, obligations, affiliations, contextual reputation and actual authority. State the intended outcome, leverage and feasibility.
2. A routine agreement needs no roll; an impossible concession cannot be rolled. For consequential uncertainty select the actual task's Persuasion, Intimidation, Deception, Leadership or justified attribute; use ordinary or opposed D100 resolution as appropriate.
3. Success achieves the feasible declared outcome, never mind control, compelled player belief or automatic hidden truth. Failure changes only justified costs or consequences. Do not repeat unchanged requests for new rolls; meaningful changed circumstances can create a new task.
4. Record what actually changed, source, date, audience, visibility and before/after state. A successful check does not automatically change standing.

| Attitude | Scoped standing | GM cue |
|---|---:|---|
| Hostile | −10 to −6 | May act against audience |
| Wary | −5 to −2 | Guarded |
| Neutral | −1 to +1 | Ordinary terms |
| Receptive | +2 to +5 | Help at modest cost |
| Supportive | +6 to +10 | May accept significant cost or risk |

Standing begins at 0 and is clamped −10 to +10. A minor/significant/major evidenced event changes it ±1/±2/±3 respectively, once, at GM discretion. It is not global fame, morality or a compulsory behavioral script. Every standing entry names a particular audience and scope (place/topic), source, date and verification state. The optional hostile/supportive R03 circumstance step (−10/+10) may be used once if justified, not stacked with another modifier for the same attitude. Authority records issuer, scope, validity and restrictions; expertise does not vanish with appointment. Obligations record parties, terms, due date, fulfillment/dispute; reputation records audience, place/topic, sources and whether rumor or verified. Standard uses qualitative cards, Advanced adds relationship/faction records, Simulation may track evolving networks.

**Fictional legal consequences (F16A, OD-29).** Determine interested enforcer/jurisdiction, evidence and severity. Without enforcer no formal consequence; without evidence suspicion only. Minor/Serious/Grave; GM may adjust by one step for context. Typical highest steps 3/5/6 with solid evidence; no automatic escalation.

| Step | Response | Record |
|---:|---|---|
| 1 | Notice | Evidence; standing −1 |
| 2 | Contact | Warning, question or summons; −1 if uncooperative/evasive |
| 3 | Penalty | Financial obligation or custody change |
| 4 | Detention | Fictional custody, elapsed time |
| 5 | Charge or judgment | 4/6/8-segment clock (Minor/Serious/Grave) |
| 6 | Sanction | Judgment; major standing −3; actual consequences |

Record each actual event/standing change once, not stacked with another F16 award. Advance case clock one per actual recorded milestone; when filled adjudicate once on recorded evidence; settlement/withdrawal closes early, step 6 only as justified. No automatic guilt or universal penalty. Defense: persuasion/deception, research for rules, leadership for authority; contested hearing one opposed advocacy check per consequential session, extended task if suitable. Eligible qualified adviser grants +5 inside +10 helper cap. Settlement uses existing obligations, associated standing increase maximum +1 once. Appeal/clearance uses evidence and existing milestone procedures. Defense, settlement or changed circumstances may end escalation. Functioning authority follows ordinary process; disruption may skip/delay steps; local communities use fictional authority. Preserve safety, agency and off-screen handling. No persistent wanted score or real law.

### SRD-07.4 Investigation and security grades

Sources: [F15](../../Rules%20and%20Mechanics/Investigation.md#f15-investigation-and-evidence), [F15A](../../Rules%20and%20Mechanics/Investigation.md#f15a--physical-security-and-entry), [F15B](../../Rules%20and%20Mechanics/Investigation.md#f15b--technology-intrusion), [F15C](../../Rules%20and%20Mechanics/Investigation.md#f15c--infiltration-and-heist-subsystem). F15 delegated framework; OD-21/D1–D4, OD-27 and the bounded abstract procedures in OD-29 expressly approved, playtest required. Only abstract fictional game procedures; no real security techniques, specific tools or targets, catalogue data, or other Proposed granular rules.

**Case procedure.** Write the objective fictional truth, timeline, actors, motives, locations and essential conclusions separately from player-visible evidence. Give each essential conclusion at least two independent discovery routes, preferably three; routes sharing an inaccessible prerequisite are not independent. Reveal obvious accessible facts without rolls. Players state question and method, GM assesses access and feasibility, and one consequential check resolves uncertain detail: Search for observation, Research for records, Forensics for interpretation, raw PER for immediate cues where appropriate. Apply eligible competencies and assistance once. Failure may cost declared time, detail or reliability, never erase obvious clues. Track evidence ID, source, observed/discovery times, provenance, observation/inference/rumor/verified state, reliability, access/custody and links. A custody transfer records from/to/time and condition; a gap signals uncertainty, not automatic falsity. Verification requires suitable corroboration or method; preserve conflicting accounts. Character knowledge may supply hints; players choose conclusions. Advance the campaign clock and update the case record. Standard uses clue cards, Advanced tracks custody and hypotheses, Simulation adds detailed fictional procedural records. No automatic truth detection or required player expertise to solve a puzzle.

**Abstract security checks.** State the intended objective, fictional access and authorization, feasibility, obstacle grade and cost of uncertainty before rolling. A routine or impossible task needs no check. For uncertain tasks use the existing relevant D100 skill; a sustained grade task uses SRD-01 extended progress (target, interval and earned progress), with existing modifiers and assistance. A GM selects grade from fiction, not by a real system or specification. Mechanics governs mechanical bypass (OD-27); Electronics physical electronic systems; Computing software authorization; Search observation; Surveillance monitoring; Research risk evaluation; Leadership coordination; Resource Management administration. Streetwise is only for a distinct applicable task, not alternate mechanical bypass. Other appropriate existing skills apply by scope. A task without feasible access is impossible.

| Abstract grade | Physical difficulty | Progress | Interval | System difficulty | Progress | Interval |
|---:|---|---:|---|---|---:|---|
| 0 | Routine or favorable +10 | — | — | Routine or favorable +10 | — | — |
| 1 | Standard 0 | 3 | 1 min | Standard 0 | 3 | 10 min |
| 2 | Challenging −10 | 6 | 1 min | Challenging −10 | 6 | 10 min |
| 3 | Difficult −20 | 6 | 5 min | Difficult −20 | 6 | 30 min |
| 4 | Severe −30 | 10 | 10 min | Severe −30 | 10 | 1 hr |

Physical grade table: missing suitable tools gives −20 where the task remains feasible; absent means can make it infeasible. Grade 0 needs suitable means and time for routine resolution. These are fictional D100 difficulty/progress calibrations, not real-world access times. System grade 0 is routine with time in calm conditions; otherwise favorable. Essential clues always retain another route. OD-29 approves abstract barrier/task and defense procedure: declared critical setback may consume one suitable tool use or increase grade one step for that method, capped at grade 4 (if infeasible, stop). Fictional system task: declare applicable access, grade progress, simple objective check or complex objective at half grade target rounded up, optional final evidence assessment. Grade 0 has no target. Defenders use ordinary relevant fictional checks: notice 0 or −10 as warranted, trace progress 3 at grades 1–2 or 6 at grades 3–4, restoration at grade difficulty/target. Results establish only supported evidence, not identity or guilt; reduce alert by addressing cause. Record consequences under their owners. Technique-specific forcing, access, detection-defeat, trace-evasion, detailed source examples remain excluded.

**Alert** (per system or site; resolve one event once, not duplicate escalation):

| State | Game consequence |
|---|---|
| Quiet | No alert modifier |
| Noticed | −10 to the next foothold/objective or applicable operation-beat check |
| Locked down | Planned access closed until fictional circumstances change; use fallback or leave |

Move one step only on an event that a plausible fictional detector or responder can actually notice. An ordinary failure alone does not raise alert; monitored failure may if detectible, as may a critical failure or optional declared R04 major complication (1–3) when detection is plausible. No automatic escalation on success; an unobserved failure may still cost time or other declared fictional resources. Authorized defender checks or actions that resolve the underlying cause may reduce alert one step; record why and when. No universal response timetable: D3 permits optional GM response guidance, not mandatory times, and actual response depends on the fiction. The optional fictional system-response guideline is 30 minutes to a few hours at Noticed and minutes when staffed at Locked down (next shift otherwise); do not treat these as actual schedules or guarantees. For fictional physical scenes the D3 optional GM response ranges are: notification alone, no arriving responder; interested local responder, 10–20 minutes; off-site assigned response, 8–15 minutes; on-site assigned response, 2–5 minutes; organized dispatch, 10–20 minutes where available, much longer or none if the setting warrants it. These are abstract game timing defaults only and establish no real response prediction, detection/evasion technique or site-specific schedule.

**Optional abstract operation procedure (D4).** Before play name the objective, fallback and 3–6 meaningful beats, each with goal, lead, obstacle, consequence and grade if applicable. A specific true preparation entry (information, access, suitable resource or planned contribution) applies to one named beat for +5; preparation, eligible helpers and carried-forward free advantage together cap +10 on a check. No separate difficulty step. Inapplicable or stale entries give nothing. Resolve each beat with its ordinary D100 check or sustained grade task; contributions involving separate uncertainty use their own check. Strong or better completes the beat cleanly and gives +5 on the next beat within the cap; standard succeeds; failure permits the declared cost or fallback; critical failure causes a complication to address, with alert only if detected. If declared, R04 may be used once per beat. Noticed applies −10 to the next beat; Locked down prevents continuation as planned. A named fallback, triggered by failure or lockdown, carries its fictional cost, and gives +5 on the first beat after triggering it (within the ordinary combined cap where applicable). End, change approach or negotiate as fiction permits. Record actual progress, elapsed time, evidence, spent resources and consequences. These are approved abstract game rules, not an operational method.


### SRD-07.5 Crafting, repair and construction

Sources: [F21](../../Rules%20and%20Mechanics/Crafting.md#f21-crafting-and-manufacturing), [approved workmanship](../../Rules%20and%20Mechanics/Crafting.md#approved-roll-under-workmanship-thresholds--2026-11-30), [F22](../../Rules%20and%20Mechanics/Construction.md#f22-construction-and-settlements), [construction procedure](../../Rules%20and%20Mechanics/Construction.md#7-block-3-ordinary-construction-at-the-table-author-direction-2026-12-09). Existing delegated project contract, approved roll-under quality and explicitly approved generic scale defaults; require playtest. No named material or recipe catalogue, real-world fabrication method, property prices or Proposed assumptions.

**Project card.** Record output/unit and specification, eligible competency/lead, prerequisite, access, suitable tools/workspace, capacity, required material types/quantities and substitutions, labor hours/minimum elapsed time, declared stages, difficulty, quality criteria and consequences of failure. One owner and one physical stock ledger. State plan, ready, active, paused/assessment, completed or abandoned. No work starts without prerequisites; work time is exclusive. Multiple workers contribute actual distinct labor within capacity, without skipping an elapsed minimum. Progress = min(1, credited labor / required labor); completion requires all other requirements. Routine qualified work succeeds at guaranteed Standard workmanship without a check (or opt into a single uncertain quality roll if eligible). Important uncertain work uses one canonical D100 lead check with ordinary helpers, not one check per hour. Standard may use a recipe card, stock update and meaningful completion; Advanced adds components, repair and substitutions; Simulation may include scheduling and linked workshop capacity.

**Approved workmanship** (same success roll, no separate quality die). Let T be the final clamped target, r the natural D100 and M = T−r. Resolve success and critical effects first; on success use the first matching tier:

| Tier | Eligibility |
|---|---|
| Exceptional | Level 3+ and r ≤ E: E=6 at level 3, 11 at level 4, 16 at level 5 |
| Superior | Level 2+ and M ≥ ceil(0.35 × T) |
| Standard | M ≥ ceil(0.15 × T) |
| Basic | Remaining successes |

Level 1 caps at Standard; level 2 caps at Superior. Natural 01 remains critical success but does not bypass the tier gate; natural 100 always critical failure. Apply critical effects separately. The exceptional absolute chance is min(T,E)% at eligible tiers, not a new skill modifier. These thresholds require balance testing. Example T60, level 3, r6 yields Exceptional; r30 yields Superior (margin30 ≥21); r50 yields Standard (margin10 ≥9); r58 yields Basic. Failure uses declared recipe consequences, not a quality tier.

**Rework, inputs and repair.** Reserve inputs where tracking requires it, consume them once at declared stages; cancellation releases unused reservations only. Confirm compatible substitutions and revised requirements before work. A failed project requires declared extra time/materials (retaining usable work) or produces declared imperfect output; a critical failure invokes the prior setback, not automatic catastrophe. Record output exactly once. Repair targets the same item, restoring one condition step when successful; use routine qualified tools/parts work without a roll, or single important-work resolution. Decide repair, rebuild or replace; no repair without compatible materials and no automatic replacement or added output.

**Construction.** Add permission/land access, a qualified lead, actual workers, building prerequisites, stage material coverage, elapsed waiting and handover. Use an established project-specific material list; if quantities are absent the GM records the actual project's mandatory needs once before start, not a universal material-rate formula. Identify source, coverage/shortage, delivered condition, reserved/consumed/released. Unverified required materials or absent required lead block work; one level short only under qualified supervision at −10. General labor does not confer or require a new competency. If necessary supervision lapses, pause and retain completed work. Do not charge materials when quoted or ordered; consume delivered eligible stock only.

The approved generic unmapped-structure base labor classes use the low-mechanization baseline; the scenario's approved mechanization factors are 0.41 (high), 0.70 (intermediate), 1.00 (low), corresponding to the three original era defaults. Site factors easy 0.90, ordinary 1.00, difficult 1.25, severe 1.50; final hours = base × era × site rounded once to whole hours. These are adjustable fictional planning defaults with published calibration limitations, not verified real construction rates. For named facilities the owning project row takes precedence; SRD excludes those catalogues.

| Generic class | Low-mechanization base labor hours | High/intermediate/low hours, ordinary site |
|---|---:|---|
| Small | 40 | 16 / 28 / 40 |
| Medium | 400 | 164 / 280 / 400 |
| Large | 2,000 | 820 / 1,400 / 2,000 |
| Major | ≥ 8,000, declared once | 3,280 / 5,600 / 8,000 for the 8,000 example |

Use the existing scale read from final era/site hours, its crew ceiling and qualified lead. Existing ordinary-site generic class lookup gives small scale/crew 3/2, 4/2, 4/2; medium 6/4 at all three; large 7/6, 8/8, 8/8; major example 9/12 at all three. The explicitly documented upper scale thresholds are 7 ceiling 1,200 labor hours, crew 6, level V; 8 ceiling 3,000, crew 8, level V; 9 ceiling 8,000, crew 12, level V plus supervising lead; 10 ceiling 20,000, crew 20, level V plus supervising lead. OD-29 restores the exact approved original scales 1–7 from DESIGN-NOTES §7.4. Use the first ceiling covering actual project hours (not an obligation to round work up); gates apply to the qualifying lead.

| Scale | Labor-hour ceiling | Maximum crew | Required level |
|---:|---:|---:|---|
| 1 | 2 | 1 | None |
| 2 | 6 | 1 | I |
| 3 | 16 | 2 | II |
| 4 | 40 | 2 | III |
| 5 | 120 | 3 | III |
| 6 | 400 | 4 | IV |
| 7 | 1,200 | 6 | V |
| 8 | 3,000 | 8 | V |
| 9 | 8,000 | 12 | V plus supervising lead |
| 10 | 20,000 | 20 | V plus supervising lead |

An open-ended larger project declares its base hours once and divides final hours exceeding 20,000 into independently executable subprojects of at most 20,000 hours, crews ≤20; each has its own checks and stage plan, and all must finish.

Labor days = final labor hours / (8 × actual eligible crew within ceiling); add waiting/curing once, not as labor (the game's approved adjustable defaults: timber 0, masonry 7, earthen 14, concrete 28 calendar days). Small repair scales 1–3 and ordinary construction scales 4–7 use one check, major scale 8+ requires site/foundation, structure, enclosure, services and finish stages. Record actual time, inputs, lead and dependencies for each. One D100 per required stage. On failure apply the declared consequence; otherwise retain spent time/materials, mark Failed / Pending Rework, allow only later independent stages, and redo failed work with applicable time/material cost. No failed stage counts as completed. Unusable or destroyed outcomes require a controlling rule/declared consequence or natural 100 under the critical rule. Stage status is not building condition; complete all mandatory stages and inspect before function. Installed capacity is not delivered service (SRD-07). No property pricing, upkeep or named facility/supplier or infrastructure tables extracted.

### SRD-07.6 Inventory, load and condition

Sources: [F17](../../Rules%20and%20Mechanics/Inventory%20Rules.md#f17-equipment-and-inventory), [F17A](../../Rules%20and%20Mechanics/Inventory%20Rules.md#f17a-carry-capacity-weight-classes-and-encumbrance). Capacity and thresholds approved; PP-009 exact boundaries; playtest required.

Track consequential equipment, consumable uses, ammunition, fuel/power, medical supplies, valuable materials, unique or difficult-to-replace objects and weapon/armor condition. Ordinary everyday gear/kit can be one record until a piece matters. Item ownership, custody, location, quantity, condition and access are independent; transfer once and never treat reservation as physical loss. Standard counts items and feasibility, not mass. Advanced and Simulation use the following derived values (Custom can select compatible approved detail); update only on meaningful load change.

Unrounded base reference = effective STR × 1.10231 lb. Total C′ = unrounded reference × (1+A), rounded **down once to the ounce**. A uses the underlying Athletics rating; do not use a temporary task penalty or competency bonus. Effective STR changes the base, not learned Athletics.

| Athletics rating | Capacity bonus |
|---|---:|
| 0–39 | 0% |
| 40–54 | 5% |
| 55–69 | 10% |
| 70–84 | 15% |
| 85+ | 20% |

Compare load L in ounces to recorded C′ in ounces; use exact ratio, not rounded display percentage. Positive load and zero capacity requires adjudication, not division by zero.

| Band | Exact L/C′ | D100 skill penalty | Encounter movement |
|---|---|---|---|
| Unencumbered | ≤50% | None | Normal |
| Encumbered | >50% to 75% | Stealth −10 | Normal |
| Heavily Encumbered | >75% to 100% | Stealth and Athletics −10 | Walk −1 m (min 1) |
| Overloaded | >100% | Stealth and Athletics −20; Close Combat and Firearms −10 | Half walk (round down, min 1); no sprint/run |

Apply the single listed penalty per affected skill; do not add lower bands. At >150% through 200%, one movement per round and no main action except dropping load. Above 200% no unaided movement. Travel is normal through 100%, burdened >100% through 150%, heavily burdened >150% (SRD-07.2). This is not a second modifier, nor does armor rating/harm change. Drop/stow recalculates immediately. Vehicles/mounts and remote shared stock do not use this character formula.

Add carried mass once, including containers and contents. A packaged food lot keeps its recorded gross mass while partly consumed, until empty; loose lots follow their recorded physical quantity. Game food units or days of supply are never a mass conversion. Carried water uses 2.1 lb per recorded game planning unit (quart) plus empty container mass, once, never beyond stated capacity. No mass for a quantity that is not carried. Do not invent a missing catalogue mass or infer one from ration units. Resolve missing mass under its owning classification.

**Condition:** usable, degraded or unusable, recorded independently of custody. Meaningful wear/damage only through established events; no automatic wear clock or universal breakage chance. Maintenance consumes appropriate time/resources and uses applicable skill; repair restores one step where feasible, preserving identity. Track actual power/charge or access separately from damage; an unpowered item can remain owned but unavailable. Existing distinct projectile condition mechanism is in SRD-10. Do not infer automatic lost function or set numeric price modifiers not specified by the owner.

**Example:** effective STR50 with Athletics85 gives floor(50 × 1.10231 × 16 × 1.20) = 1,058 oz (66 lb 2 oz). At 1,058 oz exactly, the load is Heavily Encumbered; at 1,059 oz it is Overloaded. No rounding of the comparison.

### SRD-07.7 Followers, allies and hirelings

Sources: [F23A](../../Rules%20and%20Mechanics/Factions%20and%20Followers.md#f23a--followers-allies-and-hirelings), [F16](../../Rules%20and%20Mechanics/Social%20Interaction.md#f16-social-interaction-and-reputation), [NPCs](../../Game%20Master/NPCs.md). OD-29 approved existing F23A with bounded clarifications; playtest required. Existing NPC numbers remain provisional, not required fixed templates.

| Helper | Relationship | Initial standing for new relationship |
|---|---|---:|
| Contact | Independent person providing information/help, usually off-screen | 0 |
| Ally | Independent shared goal | +3 |
| Hireling | Contracted job, scope, pay, duration and termination | +1 on fair contract |
| Follower | Voluntary longer-term relationship, apprentice or retainer | +4 |

Existing standing is not reset. GM runs helpers as full NPCs under ordinary initiative, turns, movement, main action, reaction, harm and recovery. Player may give incidental speech instruction; helper chooses action within agreement, may refuse infeasible or outside-scope directions. Active command capacity max(1,floor(effective PRE/25)) per character per encounter; others act independently, no stacking to direct same helper, no free PC action. Ordinary eligible assistance +5 each, maximum two/+10; separate risky contribution is separate check, not also Help. Loss of close helper may be an appropriate distinct stress event. No extra advancement or loyalty pool.

| Tier | Pay relative to recorded comparable earnings for equivalent duration |
|---|---:|
| Novice | 0.5× |
| Competent | 1× |
| Expert | 2× |

Hazard surcharge ×1.5 once when justified. Use hirer's recorded comparable earning or established local job/approved reference wage; if unavailable, parties agree and record quote or there is no hire; no universal salary conversion. Pay in agreed era means or goods. Hirelings' fictional food/water units charged once per day from supplying party's stock. Record terms, source of rate, duration, paid/unpaid obligation, provisions and termination. People are not property. Followers' care is not a purchase. Ordinary employees not automatically adventure hirelings; command limit is not business headcount cap.

Standing uses F16 bands and one evidenced scoped event ±1/2/3; +6 to +10 may take risk, +2 to +5 ordinary risk, −1 to +1 stated job, −5 to −2 may refuse risky tasks or leave at break, −10 to −6 seeks departure or acts independently as fiction warrants. These are cues, not compelled hostility or mind control. Availability and consent determine hiring and allies. +4 permits a willing follower's commitment; at −6 or lower seek departure at next feasible opportunity; also leave on contract end or natural break. Death uses F13; no automatic morale roll. Record full NPC reference, helper kind, agreement, goals, scope, current standing/evidence, assignments, time, pay/provision and departure status.

Example: effective PRE50 permits two directed helpers. A Competent job with an established 10-unit comparable pay has a 10-unit reference; declared hazardous work costs 15 units once, plus agreed provisions. One helper gives +5 on appropriate ordinary assistance, two +10. Neither adds a player turn.

### SRD-07.8 Offers and scoped notoriety

Source: [F16B](../../Rules%20and%20Mechanics/Social%20Interaction.md#f16b--offers-corruption-and-scoped-notoriety-od-30); OD-30 owner-approved working rules, F36 pending.

**Owner-approved working rules; F36 required.** Fictional social scenes only, not real legal or financial advice. No universal price, real-world method, involuntary player action, or automatic conversion of money into authority.

#### Material offers and corruption
Use the ordinary F16 interaction procedure for permitted bargaining; an illicit offer is a fictional event subject to F16A. State the fictional requested concession, actual resource, recipient's authority, willingness, boundaries, possible refusal and consequences. If impossible, prohibited by the NPC's established boundary, or outside authority, refuse without rolling; if freely agreed and feasible, record agreement without rolling. For genuine uncertainty, use one Persuasion check (or Deception for a materially false claim), opposed by the appropriate NPC skill or raw WIL only where there is an actual active contest; otherwise use one R03 difficulty: favorable +10 for a modest aligned concession, standard 0 for a meaningful ordinary exchange, difficult −20 for material risk or conflicting duty, severe −30 for substantial fictional risk. Do not double-count standing, offer value or stakes. The GM declares a game resource amount in the setting's existing currency/barter ledger before the check, based on the fictional value of the concession; no fixed real-world price or payment multiplier. Agreement cannot create missing authority or information.

On success obtain the declared feasible agreement; strong or better may provide a clearer term or longer validity if declared and mutually agreed, never a larger concession automatically. Failure: no agreement; critical failure: the declared fictional setback (e.g. refusal or an evidence event), not automatic guilt. Transfer actual agreed resources once when due; failed attempts do not consume an untransferred offer. A recorded transfer is not proof of legality or performance. Record offer ID, scoped recipient, terms, cost, timing, result, actual delivery, and evidenced consequences once through F18/F15/F16A. No retry without changed circumstances (R02).

#### Notoriety / wanted status
Separate **recognition** from relational standing and factual guilt. One per named jurisdiction/community, subject and topic; state integer N=0–3, initialized 0 unless agreed evidenced history. This is a scoped visibility marker, not global fame or a new punishment.
| N | Recognition state | Fictional effect |
|---:|---|---|
| 0 | Unknown | No recognition effect |
| 1 | Mentioned | Notice possible if relevant witnesses or records exist |
| 2 | Recognized | Relevant local observers may recognize subject in a plausible scene |
| 3 | Widely recognized | Appropriate informed local observers recognize obvious identifiers without a roll |
Only evidence of actual dissemination increases N: minor circulation +1, significant +2, major +3, cap 3, once per unique dissemination event. A rumor remains rumor; no automatic identification where observer lacks access, or where identity is uncertain. At N1/2, if recognition is consequential and uncertain, use one relevant Search/Research/PER check at ordinary declared R03 difficulty; N3 does not reveal hidden identity or guilt. No universal recognition modifier. Record source, audience, reliability, date, and legal status (none, inquiry, active case, resolved), derived exclusively from F16A actual obligations and decisions. No separate wanted score. When an existing notification, inquiry or consequence genuinely ends or information is no longer circulated, GM may reduce N by one at a meaningful review (no more than once per in-game week, only on evidence of changed circulation); correction of a genuinely mistaken record may update it directly with rationale. No automatic decay, duplicate legal clock, standing change or reset of obligations. A resolved case may remain widely known. Example N0 + significant public event → N2; investigation resolved, N2 persists until changed circulation. 


### SRD-07.9 Questioning and fictional representations

Source: [F15D](../../Rules%20and%20Mechanics/Investigation.md#f15d--questioning-disguise-and-fictional-false-records-od-30); OD-30 owner-approved working rules, F36 pending.

**Owner-approved abstract game procedures, F36 required.** These are tabletop checks, not techniques for coercing, impersonating or forgery in reality. Respect agreed boundaries, allow fade-to-black, no compelled player actions or simulation of abuse. Do not model methods, tools, documents, credentials or real verification weaknesses.

**Questioning and coercion.** Declare a specific question, what the NPC might actually know, willing boundaries, time and outcome before a roll. Ordinary willing exchange resolves without dice; Persuasion for uncertain cooperation, Intimidation for abstract fictional pressure only where table consent and NPC feasibility permit, Deception for a false premise. Actively resisted requests use ordinary opposed skill or raw WIL as applicable. Uncertain unopposed requests use one R03 difficulty, no additional pressure bonus. Success yields only the declared possible disclosure or cooperation; strong or better yields one relevant clarification if known. Failure yields no new reliable information; critical failure introduces the declared fictional social setback. NPC claims remain observations, claims or rumors under F15; no check creates truth, forces consent, unlocks inaccessible knowledge, or guarantees accuracy. Player characters decide their response. If fictional pressure is independently meaningful, apply the existing F14 event once, not an automatic second roll or bonus. No repeated questioning without materially new circumstances. Essential clues must retain two independent routes. Record source, claim, confidence, discrepancy and fallout separately.

**Disguise and fictional false records.** Declare a fictional identity or representation, intended scene, feasible means, preparation time and potential consequence; no real technique or actual document details. For genuinely uncertain preparation use one suitable existing skill (Deception for portrayal, Crafting for making a fictional prop, Research for fictional contextual knowledge) chosen by the dominant task, not stacked. Routine feasible preparation succeeds; impossible representation fails without dice. Record intended scope, prepared/unprepared state, time and result. Success establishes a usable fictional representation, not official authority, access or an automatic bonus. Failure gives no usable representation; critical failure adds declared setback. At actual meaningful scrutiny use one opposed Deception against appropriate Search/Research/PER or other applicable trained skill; no check for indisputable evidence; an ordinary uninterested observer need not roll. Resolve each distinct scrutiny once. Success means the representation passes that scene's scrutiny, not future immunity; failure identifies a discrepancy, critical failure may establish evidence of misrepresentation if supported; no automatic discovery of true identity. Apply the ordinary opposed-check tie rule (including the defender rule where applicable); records retain scope, observer, evidence and outcome. F16A handles actual fictional legal consequences, F15 evidence, F16B scoped notoriety. Separate independent tasks only if each has meaningful uncertainty; otherwise one check. 


### SRD-07.10 Expanded vehicle classes and journeys

Source: [F19E](../../Rules%20and%20Mechanics/Travel%20and%20Environment.md#f19e--expanded-vehicle-classes-and-journeys-od-30); OD-30 owner-approved working rules, F36 pending.

**Owner-approved fictional working calibration, F36 required.** Generic classes, not model specifications or real operation advice. Existing other-transport planning averages remain controlling (F19 Core Travel and Transportation); no new speeds. These vehicles remain subject to setting availability, appropriate competencies, crew, route and access. Use F19 journey time = distance / adjusted planning speed plus stops, loading, access and delay. Vehicle Operation for consequential piloting/navigation of the vehicle; Navigation for route finding; Mechanics for qualified repairs; existing specialized competencies apply. Feasibility and crew must be established; skill cannot substitute for missing authorization or equipment. 

The following game-class cargo is additional to listed people and their worn/carried gear, capacity in pounds, not real load ratings. Planning speed in km/h comes from existing table; F12B speed classes are relative fictional encounter bands only, not actual velocity. Commercial large vehicles use representative scene-scale Hull capped at 20 for the abstract record; not structural engineering. GM declares exceptional capacity or availability before play and records reason.

| Class | People incl. crew | Min crew | Cargo lb | Planning km/h | Hull | Armor | Top class | Cover |
|---|---:|---:|---:|---:|---:|---:|---|---|
| Light fixed-wing | 4 | 1 | 300 | 210 | 10 | 0 | Highway | Enclosed |
| Light rotary-wing | 5 | 1 | 500 | 190 | 12 | 0 | Highway | Enclosed |
| Passenger transport aircraft | 100 | 2 | 4,000 | 800 | 20 | 0 | Highway | Enclosed |
| Cargo transport aircraft | 6 | 2 | 20,000 | 640 | 20 | 0 | Highway | Enclosed |
| Sailing vessel | 8 | 2 | 1,500 | 9 | 12 | 0 | Urban | Open |
| River barge | 8 | 2 | 40,000 | 11 | 18 | 1 | Urban | Open |
| Ferry | 60 | 3 | 20,000 | 22 | 20 | 1 | Road | Enclosed |
| Cargo ship | 20 | 4 | 100,000 | 33 | 20 | 2 | Road | Enclosed |
| Passenger ship | 200 | 6 | 20,000 | 37 | 20 | 1 | Road | Enclosed |

**Supply and crew:** before departure record feasible crew, qualifications, route, capacity, usable condition, and a scenario-defined resource allowance for planned moving hours (fuel/power or supplies as appropriate; one game travel-use per moving hour as a generic default, no real volume). Record actual fractional moving time, charge the difference between ceil(cumulative eligible moving hours) and uses already charged, preserving the continuous movement ledger so splitting does not charge twice. A sail-only leg has no propulsion fuel cost; normal provisions apply. No departure without feasible resources; planned hours do not spend resources until used. Check only on a consequential uncertainty: poor fictional conditions, an obstruction, unavailable infrastructure or a fault. Declare feasible outcome, difficulty, time, mitigation and consequence before the single eligible check. On failure apply declared delay, diversion, lost resource or existing damage if fiction supports; critical failure creates declared complication, never an automatic crash. Infeasible route stops travel; no real navigation, piloting or emergency instructions.

**F12B integration:** Hull armor applies only as F12B, at half Hull damaged −10 to Vehicle Operation; at zero Hull disabled. For aircraft underway in the air and vessels underway in water, the ground vehicle 'coasts to a stop within the round' clause is replaced by the fictional situation: no continued powered pursuit or normal journey, GM describes a feasible safe interruption or threatened emergency; resolve one consequential existing Vehicle Operation check only if plausible control remains, otherwise apply declared fictional incident and existing F12 environmental collision or F13 exposure once. No automatic occupant harm merely for Hull loss. Collision uses actual feasible class, not strategic speed; no cross-domain speed comparison (land/water/air routes are not interchangeable). Chase only where both can contest the same fictional route; same-domain F12 rules otherwise. Existing repair, condition and stock procedures apply, actual repair requires access and eligible project. No automatic crash/sinking on a check or real emergency procedure. Note crew, passengers, cargo custody, power use, route, actual clock, condition, Hull, risk and resolved events. Example ferry 44 km at 22 km/h = 2 moving hours + stops; two generic propulsion uses, not a fuel volume.

### SRD-07.11 Hidden hazards and sensory access

OD-32, R01/F19C.1. GM records fictional affected area, observable cues, activation event, consequence, duration or next exposure, and feasible ending/avoidance before resolution. Give obvious information through available senses; impossible sensory access cannot be overcome with a roll, and partial information uses ordinary R03 without duplicate penalties. Immediate noticing uses raw PER, deliberate search uses applicable skill; active concealment uses ordinary opposed rules. A successful uncertain search reveals actionable cues; a failure does not itself activate the hazard. Existing F15 protects essential clues. Routine avoidance needs no check; uncertain avoidance/mitigation uses one appropriate check with declared stakes, time and difficulty. A consequence occurs only when its fictional activation condition is met. Resolve through F19C/F13/F12B and record active/ended and next interval where relevant; never double-charge exposure. No physical trap construction or defeat method is specified.

## SRD-08 Creator templates

Sources: [F27–F28](../../Rules%20and%20Mechanics/Optional%20Rules.md#f27-homebrew-and-extensibility), [F26](../../Game%20Master/Campaign%20Management.md).

Content record: stable namespaced ID, version, name, author, description, rules references, requirements, inputs, procedure, outcomes, example, dependencies, license and attribution. Collection: ID, version, compatible rules range, dependencies, conflicts, content, assets, attribution and campaign configuration. Layers core/settings/supplements/homebrew/campaign overrides; explicit replacement references and GM-approved precedence, preserve official source and campaign history. Adventure template: premise, audience, tone/boundaries, locations, actors, objectives, clues, obstacles, alternative approaches, consequences, handouts and continuation. Keep GM-only truth separate. Optional modules declare dependencies and incompatibilities and do not replace shared core unless explicitly compatible. Presets select detail, not independent mechanics. No compulsory plot or mandatory role. All gameplay abstractions are fictional, not professional instruction.


### SRD-08.1 Complexity presets and campaign agreement

Sources: [F28](../../Rules%20and%20Mechanics/Optional%20Rules.md#f28-complexity-and-optional-rules), [F02.02 Session Zero](../../Rules%20and%20Mechanics/Game%20Foundations.md#f0202-canon-principles-and-session-zero), [F28B](../../Rules%20and%20Mechanics/Optional%20Rules.md#f28b--tone-and-lethality-dials). Existing preset semantics and approved recommended Session Zero. The detailed six-preset expansion register is a draft, not additional approval or automatic enabling of Proposed modules.

| Preset | Play and record emphasis |
|---|---|
| Quick Start | Guided core play using scenario-relevant approved rules, concise teaching aids; no waived core consequence |
| Casual | Reduced bookkeeping/display, unchanged arithmetic and applicable consequences |
| Standard | Complete default approved core, with ordinary streamlined paper records |
| Advanced | More detailed authorized records and approved optional subsystems |
| Simulation | Linked resource, component, labor and persistent accounting where authorized and chosen |
| Custom | Independently select compatible approved detail; mandatory core and dependency/consent rules still apply |

| Illustrative detail | Standard | Advanced | Simulation |
|---|---|---|---|
| Injury | Primary condition | Individual conditions | Care capacity |
| Food | Abstract rations | Quantity/expiry | Resource flows |
| Agriculture | Harvest | Yield/season | Soil/pest records where approved |
| Equipment | Condition | Maintenance | Components |
| Investigation | Clues | Reliability/custody | Procedural records |
| Settlement | Stocks/projects | Labor/capacity | Infrastructure flows where approved |

This is the existing illustrative matrix, not a mandate to switch on every detailed system. F17A encumbrance is optional approved Advanced/Simulation detail, off in Quick Start/Casual/Standard except F19B's permitted declared travel burden in Standard; compatible Custom can select it. Independent optional choices (where authorized) include circumstance die, tone/lethality and contextual standing modifier. F19A/F19D, F16A and F23A approved workings apply when relevant under OD-29; optional regional map exploration is elected. No preset automatically activates Proposed values, Resolve, lingering injuries, disease parameters or optional force-clash rules. Follow the controlling approval of each rule. No automatic change to D100 arithmetic, injury/stress, skill development, time, stock, player agency or information boundaries.

**Change detail** at a meaningful boundary with table agreement. Preview dependencies, incompatibilities, source authority and affected records; snapshot. Preserve HP, stress, skills, CDR, campaign time, ownership, stocks, shortages, history and consequences. Unknown newly tracked facts remain unknown unless a GM establishes a documented baseline. Archive detail rather than deleting it; disabled modules generate no new effects but do not undo history. Apply B05 for pending Standard deprivation conversion.

**Session Zero** is a recommended optional planning conversation, not an adventure or gameplay requirement. The GM retains adjudication; players retain character choices. Revisit agreements with the group. Record era/date and geography, tone, realism/complexity and authorized modules, expected kinds of play, relationships and reason to cooperate, boundaries and safety tools (including off-screen treatment), objectives and continuity/succession, resource tier, and scheduling/materials. Optional horror content requires independent conscious opt-in and boundaries, not a preset effect. Separate playable prequel and opening adventure from this planning step. No mandatory collapse, career or party role.

| Campaign agreement | Record |
|---|---|
| Setting and start date | Era, location, fictional premise |
| Tone and lethality | Grounded/Tense/Harrowing; Forgiving/Standard/Unforgiving |
| Mortality | Standard unless the table expressly chooses Gentle or No Death before play (SRD-06) |
| Complexity and modules | Named preset, independently approved switches |
| Boundaries and safety | Topics to avoid/abstract, consent and safety process |
| Participants and relationships | Character collaboration, expectations and objectives |
| Resources and continuity | Resource tier, succession, transitions and record custody |
| Logistics and house rules | Materials, schedule, authorized overrides, review |

Tone is independent of complexity. Grounded uses pressure events for clear threats (5 more common, 20 rare); Tense default uses approved 5/10/20 as appropriate; Harrowing may use pressure more readily (10/20 more common). Circumstance D20 remains optional and subject to its rule; tone never forces content or behavior. Existing approved lethality boxes are 4/3/2 for Forgiving/Standard/Unforgiving respectively and standard harm/armor/HP remain unchanged; Forgiving stabilization +10 per approved F28B. No activation of lingering injuries or Resolve by lethality. NPC withdrawal/surrender remains fiction/GM judgment without a morale roll. Table boundaries override tone.


### SRD-08.2 Optional Resolve

F28A, OD-31. Off in every preset; only express Custom table agreement at Session Zero activates it, independent of lethality. Individual pool 0–3; at session start raise to at least 2 without reducing 3. Earn 1 at most per scene only when a freely accepted GM-proposed concrete complication actually applies. It cannot be an already-due consequence, harm, stress or injury; refusal costs nothing. A scene is a continuous stretch with one place and purpose. Spend 1 for Edge (+10 on own D100 check before rolling, one per check, clamp final target 1–99; no carry or second spend on Push) or Steady (after own pressure check, halve that event's stress gain, floor, once per event). Cannot change critical results, mortality, deterioration, clues, impossible acts or another character's check. Applies ordinary stacking; no new attribute or advancement. Record pool across sessions; inactive module cannot be spent. Alternative Team Resolve replaces individual pools: reset at session start to number of PCs present, cap that number +1, shared earning limit once per scene, spend by acting PC. Change variants only at Session Zero or campaign boundary. F36 pending.

### SRD-08.3 Character succession and retirement

OD-32, F07A §§3.2–3.4. Create a successor using the same starting budget and canonical creation rules, with no inherited levels or CDR. Introduce within one scene or session when plausible. GM may allow up to 14 eligible active days of documented prior training under F10, no automatic award or free competency levels; assessment required. Shared equipment remains under existing custody; personal property and obligations transfer only by established fictional connection. Relevant standing may carry at half absolute value rounded toward zero, retaining sign (e.g. −7 becomes −3); no automatic relationships. No inherited injury or stress, starting stress 0 unless agreed otherwise. Retirement is freely chosen; preserve recorded state, and return only by agreement. Existing selected mortality rule governs death or removal; Session Zero records succession approach. F36 pending.

## SRD-09 Reference tables

The tables in SRD-09 gather in one place the numbers used by the procedures in SRD-01 to SRD-08. They add no rule: each states, in lookup form, a procedure already given above. Use them at the table during play (harm, injury, stress, range and cover, GM chance roll) or when preparing a scenario (probability, area-effect classes, initiative). Where a table and a procedure appear to differ, the procedure and the owning rules control and the table is corrected.

Sources: [Resolution](../../Rules%20and%20Mechanics/Resolution.md), [F11](../../Rules%20and%20Mechanics/Time%20and%20Actions.md), [F12](../../Rules%20and%20Mechanics/Combat.md), [F13](../../Rules%20and%20Mechanics/Injuries%20and%20Recovery.md), [F14](../../Rules%20and%20Mechanics/Psychology.md). Restates the procedures above as tables; no value is new. Approved values keep their playtest-required classification in the owning rules.

### Harm roll

Use this table whenever a successful harmful action, an environmental hazard or an area effect inflicts harm. Roll one D20 and read the base harm, add the harm profile of the weapon class or hazard, add the degree bonus for the attacker's success category (environmental harm and area effects have none), then subtract armor once, to a minimum of zero. Several worn armor pieces add their ratings up to a total of 3. The result is the penetrating harm that goes to the HP pool and, before the clamp, to the injury severity table. Example: an attacker with a strong success uses a Moderate weapon and rolls 12 on the D20. Base harm is 3, plus 1 for the profile and 1 for the strong success makes 5. The target wears armor rated 1, so penetrating harm is 4.

| D20 result | Base harm |
|---|---:|
| 1–5 | 1 |
| 6–10 | 2 |
| 11–15 | 3 |
| 16–20 | 4 |

| Harm profile | Adjustment | Success degree | Degree bonus |
|---|---:|---|---:|
| Low | +0 | Standard | +0 |
| Moderate | +1 | Strong | +1 |
| High | +2 | Exceptional | +2 |
| Extreme | +3 | Critical | +3 |

Penetrating harm = max(0, base + profile + degree − armor). Armor is 0–3, stacked pieces cap at 3, subtracted once. Environmental harm has no degree bonus. Mean unarmored harm at standard success: Low 2.5, Moderate 3.5, High 4.5, Extreme 5.5.

### Injury severity

Classify the penetrating harm from the harm roll before it is clamped to current HP; a low pool does not make an injury less severe. The severity sets the injury penalty that applies, at its highest relevant size and only once, to the tasks it affects, and the minimum eligible rest that must pass, together with HP returning to maximum, before the penalty can end. Example: penetrating harm of 4 is a severe injury, so directly affected tasks take −20, and the penalty ends only when HP is back at maximum and at least 7 days of eligible rest have passed.

| Penetrating harm | Severity | Injury penalty |
|---:|---|---|
| 0 | None | None |
| 1 | Minor | 0 |
| 2–3 | Moderate | −10 |
| 4–6 | Severe | −20 |
| 7 or more | Critical | −30 or infeasible |

| Severity | Minimum eligible rest before the penalty can end |
|---|---:|
| Minor | 1 day |
| Moderate | 3 days |
| Severe | 7 days |
| Critical | 14 days |

### Probability of success categories

For effective target T (1–99): critical success 1%; exceptional max(0, floor(T/5)−1)%; strong max(0, floor(T/2)−max(1, floor(T/5)))%; standard T−max(1, floor(T/2))%; ordinary failure 99−T%; critical failure 1%.

These tables show how often each success category occurs for an effective target T (after the final 1–99 clamp) and how contested checks resolve. Use them to set difficulty, to judge how risky a plan is, or to check that a procedure behaves as intended; they do not change how a check is made. The first table gives the percentage of each category on a single check; the second gives the result of two opposed checks, where the higher category wins, then the larger margin, ties keep the status quo, and both failing means neither action succeeds. Example: at T = 60 a check is a critical success 1%, exceptional 11%, strong 18%, standard 30%, ordinary failure 39%, and critical failure 1%, so it succeeds 60% of the time. Two characters opposing each other at 50 and 50 each win 37.25% of the time, tie on success 0.5% of the time, and both fail 25% of the time.

| T | Critical success | Exceptional | Strong | Standard | Failure | Critical failure |
|---:|---:|---:|---:|---:|---:|---:|
| 1 | 1 | 0 | 0 | 0 | 98 | 1 |
| 10 | 1 | 1 | 3 | 5 | 89 | 1 |
| 20 | 1 | 3 | 6 | 10 | 79 | 1 |
| 30 | 1 | 5 | 9 | 15 | 69 | 1 |
| 40 | 1 | 7 | 12 | 20 | 59 | 1 |
| 50 | 1 | 9 | 15 | 25 | 49 | 1 |
| 60 | 1 | 11 | 18 | 30 | 39 | 1 |
| 70 | 1 | 13 | 21 | 35 | 29 | 1 |
| 80 | 1 | 15 | 24 | 40 | 19 | 1 |
| 90 | 1 | 17 | 27 | 45 | 9 | 1 |
| 99 | 1 | 18 | 30 | 50 | 0 | 1 |

Opposed checks (all 10,000 independent D100 pairs; category, then signed margin; a tie keeps the status quo):

| A target | B target | A wins % | B wins % | Successful tie % | Both fail % |
|---:|---:|---:|---:|---:|---:|
| 30 | 30 | 25.35 | 25.35 | 0.30 | 49.00 |
| 30 | 60 | 18.74 | 53.11 | 0.15 | 28.00 |
| 50 | 50 | 37.25 | 37.25 | 0.50 | 25.00 |
| 60 | 40 | 50.32 | 25.46 | 0.22 | 24.00 |
| 75 | 75 | 46.50 | 46.50 | 0.75 | 6.25 |
| 90 | 50 | 72.63 | 22.12 | 0.25 | 5.00 |

### Initiative modifier

Initiative stat = floor((DEX + PER) / 2); modifier IM = floor((Initiative − 50) / 10). Initiative score = D20 + IM, rolled once per encounter.

At the start of an encounter every participant, player or non-player, rolls one D20 and adds the modifier shown for their Initiative stat. The stat is floor((DEX + PER) / 2) using effective attributes, and the modifier is floor((Initiative − 50) / 10). Highest score acts first. The die is rolled once and kept; if effective DEX or PER later changes, recompute the modifier and keep the original die. Ties go to the higher Initiative stat, then the higher PER, then simultaneous action. Example: DEX 60 and PER 70 give Initiative 65 and a modifier of +1; a D20 roll of 14 gives a score of 15. A character with DEX 50 and PER 45 has Initiative 47 and a modifier of −1.

| Initiative | 15–19 | 20–29 | 30–39 | 40–49 | 50–59 | 60–69 | 70–79 | 80 |
|---|---:|---:|---:|---:|---:|---:|---:|---:|
| IM | −4 | −3 | −2 | −1 | 0 | +1 | +2 | +3 |

### Stress

Resilience P = floor((WIL + CON) / 2). On a distinct pressure event make one WIL check.

Use the stress tables when the GM declares a distinct pressure event. Choose the intensity (5 low, 10 moderate, 20 high), have the character make one WIL check, and add stress according to the result. Then compare the new stress total with the character's band thresholds, which come from resilience: the highest band reached gives its penalty to the affected tasks only. Recovery follows the stated amounts and is never repeated for the same interval. Example: a character with WIL 55 and CON 49 has resilience 52, so strained begins at 26, pressured at 52 and overwhelmed at 77. A moderate event (intensity 10) with a standard success adds 5 stress. A character at 24 stress who gains 5 reaches 29, which is strained: tasks the stress affects take −5. A strong success would have added nothing.

| WIL check result | Stress added |
|---|---|
| Strong or better | 0 |
| Standard success | floor(intensity / 2) |
| Failure | intensity |
| Critical failure | intensity + 5 |

| Intensity | Stress added on standard success |
|---|---:|
| 5 | 2 |
| 10 | 5 |
| 20 | 10 |

| Band | Starts at | Penalty (affected tasks) |
|---|---|---:|
| Composed | Below strained | 0 |
| Strained | max(1, ceil(P/2)) | −5 |
| Pressured | max(1, P) | −10 |
| Overwhelmed | max(1, min(100, P+25)) | −20 |

Recovery: safe quiet hour −5; eight hours of adequate sleep −20 instead; successful consensual supportive interaction −5 more, once per day (see SRD-06). None during acute threat. Stress is 0–100.

### Range bands and cover

Combat positions are abstract. Place each participant in a range band relative to the others, then apply the modifiers for cover and conditions as distinct modifiers to the attack target; they are added once with the class range modifier from SRD-10 and any difficulty, not duplicated if the difficulty already reflects the circumstance. Complete obstruction prevents a direct attack. Example: a character with a handgun at skill 60 shoots at a target at far range behind partial cover. The handgun takes −20 at far (SRD-10) and the cover takes −10, so the target is 60 − 20 − 10 = 30 at standard difficulty.

| Band | Meaning |
|---|---|
| Engaged | Within reach of each other |
| Near | Close, within the scene's immediate area |
| Far | Distant but still reachable by ranged means |
| Out of reach | Beyond any attack the equipment can make |

| Circumstance | Attack modifier |
|---|---:|
| Partial cover (when not already in the difficulty) | −10 |
| Substantial cover | −20 |
| Complete obstruction | No direct attack |
| Prone target, ranged from far or beyond | −10 |
| Prone target, attacker engaged | +10 |
| Suppressed | −10 |
| Blinded attacker | −30 |

### GM chance roll

Used only when probability alone governs an uncertain event and no ability or procedure applies. The GM fixes the target before rolling one D20; the event occurs on a result at or below the target. No modifiers; a natural 1 or 20 has no special effect.

Use this roll only when a question is settled by probability alone: no ability, skill or existing procedure applies and the GM cannot answer it from the fiction. The GM states the event and picks the likelihood before the die is rolled, rolls one D20 and the event occurs on a result at or below the target. No modifier, Resolve or other effect applies, and the roll never grants a character luck. Do not use it for anything a skill or attribute check already governs, and never resolve the same uncertainty twice. Example: nobody has established whether a neighbor is at the market, so the GM sets the chance at 35% (target 7). A roll of 7 means the neighbor is present; an 8 means absent. Whether the neighbor helps is a separate social question.

| Likelihood | Target | Probability |
|---|---:|---:|
| Very unlikely | 2 | 10% |
| Unlikely | 5 | 25% |
| Even chance | 10 | 50% |
| Likely | 15 | 75% |
| Very likely | 18 | 90% |

Intermediate integer targets are allowed; each face is 5 percentage points.

### Circumstance D20 (optional)

This die is optional and independent of the D100 check. The GM declares it before the check only when a separate uncertainty matters, such as time, an outside interruption or a resource cost, and states the plausible consequences first. It never reverses the primary result. Example: a character successfully repairs a generator and the GM has declared the optional die. A roll of 6 is a minor complication, so the repair works but uses an extra spare part if one is available.

| D20 | Outcome | Share |
|---|---|---:|
| 1–3 | Major complication | 15% |
| 4–7 | Minor complication | 20% |
| 8–17 | Neutral | 50% |
| 18–20 | Opportunity | 15% |

### Area-effect classes

Use this table when an effect harms or affects everyone in a region. Choose the class, set the origin band, roll one D20 for the whole effect and add the profile, then each character in reach makes one DEX evasion check as a reaction. Strong or better takes no harm, standard takes half (rounded down), failure takes the full effect total, and a critical failure takes the full total and may add a condition. Each band beyond the origin lowers the profile by one step before halving. Subtract armor once where it protects, with no degree bonus. Example: a fragmentation device (High profile, Wide reach) goes off in the engaged band. The D20 shows 11, so base 3 and the High adjustment +2 give 5. A character in that band who fails the evasion takes 5, minus 1 for armor rated 1, which is 4. A character in the near band is affected at one profile step lower (Moderate), so the total is 3 + 1 = 4, and a standard success halves it to 2.

| Effect class | Profile | Reach | Rider |
|---|---|---|---|
| Flash and noise device | None | Wide | Strong or better: unaffected. Standard: Dazed. Failure: Dazed, Blinded and Deafened |
| Smoke or obscurant | None | Wide | The area is Dark for ten rounds |
| Fragmentation device | High | Wide | None |
| Incendiary or fuel burst | High | Contained | Failure: Burning; the area becomes a fire hazard until it burns out |
| Demolition charge | Extreme | Wide | Against vehicles and structures the effect total is doubled before armor |
| Hazard explosion | High to Extreme by scale | GM sets | As the hazard describes |
| Gas or toxin release | Per exposure | GM sets | Use the poison and illness procedure for intervals |

Reach: Contained is the origin's engaged band; Wide is engaged and near; Massive is engaged, near and far.

## SRD-10 Generic equipment classes

SRD-10 describes equipment by class so that any table or publisher can describe its own items with the same numbers. Each table gives the default value of a class; an item record may state a different value where the owning rules allow it, and the record then controls. Nothing in this section names a specific product, and nothing sets a price or availability. Use the tables with SRD-09: choose the class of the weapon, armor or vehicle, read its numbers here, and resolve harm, range and cover with the reference tables.

Sources: [F12A](../../Rules%20and%20Mechanics/Combat.md#f12a--weapons-ranges-and-armor-combat-numbers-pack) and [F12B](../../Rules%20and%20Mechanics/Combat.md#f12b--conditions-area-effects-and-vehicle-combat). Class-level restatement under OD-26: no model names, catalogue identifiers, per-model statistics or prices. Numbers are approved and playtest-required in the owning rules; marked judgment calls there remain judgment calls. Equipment stays fictional and implies no real-world performance.

### Harm profile by weapon class

Find the weapon's class and use its profile in the harm roll in SRD-09. Handling tells whether the weapon takes one or two hands; an item record may override the class default only where its entry says so. Example: a handgun (High) hits with a standard success, so the harm roll adds +2 and +0. With a D20 of 8 (base 2) the harm is 4; against armor rated 2 the penetrating harm is 2, a moderate injury.

| Class | Profile | Handling |
|---|---|---|
| Unarmed | Low | None |
| Improvised object | Low; Moderate if solid, heavy and hard | One hand unless the equipment record states otherwise |
| Light hand weapon | Moderate | One hand |
| Heavy hand weapon | High | One hand unless the equipment record states otherwise |
| Thrown object | Low; Moderate for a thrown blade or hatchet | One hand |
| Bow or crossbow | High | Two hands |
| Handgun | High | One hand |
| Submachine gun, personal-defense weapon, light rifle | High | Two hands |
| Rifle, heavy rifle, shotgun, muzzleloader, support weapon | Extreme | Two hands |

A specific entry may override its class default only where the equipment record says so. A Heavy-tagged weapon takes its stated extra modifier unless braced; bracing costs the movement allowance and lasts until the user moves.

### Range-band modifiers by weapon class

Applied as a distinct modifier to the attacker's D100 target. Out of reach is infeasible for every weapon. Do not add it on top of difficulty already chosen for the same circumstance.

Read the modifier for the weapon's class and the range band between the attacker and target and add it to the attacker's D100 target as a distinct modifier. An entry showing Infeasible means the attack cannot be made at that band. Example: a rifle fired at an engaged target takes −10, the same rifle at near range takes +0, and a shotgun fired at a far target takes −30.

| Class | Engaged | Near | Far |
|---|---:|---:|---:|
| Unarmed and hand weapons | +0 | Infeasible | Infeasible |
| Thrown | Infeasible | −10 | Infeasible |
| Bow | −20 | +0 | −20 |
| Crossbow | −10 | +0 | −20 |
| Handgun, submachine gun | +0 | +0 | −20 |
| Personal-defense weapon | +0 | +0 | −10 |
| Rifle | −10 | +0 | +0 |
| Light rifle, muzzleloader | −10 | +0 | −10 |
| Shotgun | +0 | +0 | −30 |
| Heavy rifle, support weapon | −20 | +0 | +0 |

There is no hit-location or aimed-shot table.

### Ammunition and reload cost

Standard mode does not count shots; use one abstract ammunition use per firing encounter. Advanced and Simulation modes track loads where the weapon record defines them. The first table gives the loads spent by each action; the second gives the action cost to reload by feed type. A weapon that cannot spend the loads an action needs cannot take that action. Example: a weapon with 5 loads can make ordinary attacks and one Press (3 loads) but cannot Suppress (6 loads); reloading a loose magazine takes a main action.

| Action | Loads spent (Advanced and Simulation) |
|---|---:|
| Ordinary attack | 1 |
| Press (tagged equipment) | 3 |
| Suppress (tagged equipment) | 6 |
| Bow or crossbow attack | 1 projectile |

| Feed | Reload cost |
|---|---|
| Magazine, in reach | Movement allowance |
| Magazine, loading loose | Main action |
| Cylinder | Main action; movement allowance with a matching reload accessory |
| Tubular or internal | Main action, up to capacity |
| Break-action or single | Movement allowance |
| Belt box | Main action |
| Single charge | Two main actions |
| Crossbow | Main action |

In Advanced and Simulation, record each bow or crossbow projectile’s location and condition (F12A). Serviceable (0) and Worn (1) are usable without penalty; Damaged (2) cannot be used until repaired, and Destroyed (3) is unusable. Mark the fired projectile in field after the ordinary attack. After the encounter, recover it only if accessible; a visible reachable projectile requires no check, uncertain retrieval uses an existing applicable check. Mark unavailable projectiles unrecovered, not automatically destroyed. Soft, hard and extreme fictional impacts worsen condition by 0, 1 or 2 tiers respectively, capped at 3. Only recovered usable projectiles return to available stock; no automatic breakage check or extra attack. Existing F21 repair may restore one tier if feasible; no fixed repair difficulty or cost is introduced and destroyed projectiles are not automatically repairable. Standard remains abstract.

### Armor

Rating 0–3, applied once per hit and only to harm types the piece protects against. Worn pieces add, capped at 3; two pieces on the head count only the higher. Armor does not reduce fall or collision harm unless the entry says so.

Find the protection class and read its rating and the harm types it covers; armor applies only against harm it genuinely protects against. Add the ratings of worn pieces (cap 3), counting only the higher of two head pieces. Armor is subtracted once per hit in the harm roll; it does not reduce falls or collisions unless the entry says so. Example: a character wears a body vest (2) and a hard hat (1); the total is 3. If the character also wore a rigid helmet, only the higher of the two head pieces would count.

| Protection class | Rating | Covers |
|---|---:|---|
| Protective work clothing | 1 | Abrasion, minor impact, cut and pierce from light blades only |
| Hard head protection | 1 | Impact from falling and thrown debris |
| Body protection (vest class) | 2 | Projectile, cut and pierce |
| Rigid helmet | 1 | Impact, projectile |
| Chemical protective suit | 1 | Chemical and toxic; fire only if the entry says so |
| Respirator | 0 | Airborne toxins only, under the poison and illness procedure |

### Vehicle record and classes

A vehicle has a **Hull** pool (an integer, like HP), a **Hull armor** 0–3 (against projectile and impact harm only), a **speed class** (Slow = Low profile, Urban = Moderate, Road = High, Highway = Extreme, used for collision harm) and whether it is **enclosed** or **open**.

A vehicle is described by its Hull, Hull armor, speed class and cover. Use the class table to set those values for a vehicle in play. Damage to a vehicle uses the same harm roll and reduces its Hull; at half Hull it is damaged and at zero it is disabled. Collisions use the speed class as the profile. Example: a passenger car (Hull 12, Hull armor 1) is rammed head-on at Road speed by a motorcycle (Hull 6). The profile is High; because the Hulls differ by 6, the smaller vehicle takes one step more (Extreme) and the larger one step less (Moderate). With a D20 of 12 (base 3) the motorcycle takes 3 + 3 = 6 and the car takes 3 + 1 − 1 = 3 against its Hull.

| Vehicle class | Hull | Hull armor | Top speed class | Cover |
|---|---:|---:|---|---|
| Human-powered cycle | 2 | 0 | Slow | Open |
| Assisted cycle | 3 | 0 | Slow | Open |
| Motorcycle | 6 | 0 | Road | Open |
| Light off-road vehicle | 8 | 0 | Urban | Open |
| Passenger car | 12 | 1 | Highway | Enclosed |
| Pickup truck | 14 | 2 | Highway | Enclosed |
| Cargo van | 14 | 2 | Road | Enclosed |
| Farm tractor | 16 | 2 | Slow | Open |
| Small boat | 4 | 0 | Slow | Open |

Hull states: at half Hull or less the vehicle is damaged (−10 to Vehicle Operation); at zero Hull it is disabled; on the ground it coasts to a stop within the round, ending a chase. Air/water classes use the fiction-defined interruption under SRD-07.10. Hull recovers only through repair. Use the feasible current speed classes declared before contact; a vehicle two or more speed classes faster than another keeps or breaks contact without rolling. Damage does not automatically change speed class, and Hull damage alone does not automatically harm occupants.

Collisions: roll one D20 for the whole collision; each vehicle takes the profile for its current speed class against its Hull, minus Hull armor. A sideswipe or same-direction ram uses one class lower (minimum Low). If one Hull exceeds the other by 6 or more, the smaller takes one profile step more and the larger one step less. Occupants take the same result, one profile step lower in an enclosed vehicle. Worn armor does not mitigate a collision; there is no evasion check and no degree bonus.

Driving: routine course-holding uses movement; consequential maneuvers spend the driver's main action. At engaged range a vehicle collision contest spends the driver's main action and uses opposed Vehicle Operation against an eligible driver's reaction; resolve only a successful strict win, using the collision rule above.

Attacking a vehicle: use the approved large-object difficulty, favorable (+10) at near and standard at far; the separate Proposed engaged-range value is not adopted here. An eligible moving driver's reaction may oppose with Vehicle Operation. On a successful attack roll harm normally, subtract applicable Hull armor against projectile/impact and reduce Hull. This does not harm occupants automatically; attacks against occupants instead use partial cover (−10) if enclosed, none if open. The Advanced functional-objective option (−20) may impose a fictional functional condition instead of Hull harm. No new aiming or location subsystem.

Shooting from a moving vehicle: −20 to the passenger's attack (−10 if the vehicle is Slow, none if stationary). A driver may not make a two-handed ranged attack from a moving vehicle; a permitted one-handed attack takes the same penalty and spends the driver's main action.

## SRD-11 Blank record layouts and sample entries

Each layout lists the fields needed to track a character, encounter, injury or item. Use only the fields the mode needs: Standard keeps a short record, Advanced adds individual injury and condition records, and Simulation adds resource and time ledgers. Each thing is recorded once, in one place. The sample entries show how a record is filled; the class tables in SRD-10 supply every number in them.

Sources: encounter, injury, stress, vehicle and animal records in [F12](../../Rules%20and%20Mechanics/Combat.md), [F13](../../Rules%20and%20Mechanics/Injuries%20and%20Recovery.md), [F14](../../Rules%20and%20Mechanics/Psychology.md) and [F20A](../../Rules%20and%20Mechanics/Disease.md), the NPC archetype format, and the inventory and occupation records. Layouts hold fields only; they add no value, rule or numerical default. Sample entries below are original to this SRD, are not catalogue entries and set no price or availability.

### Character record

Keep one record per character with attributes, derived values, skills, competencies and the current pools. Derived values are recalculated when attributes change; current pools are clamped down to new maxima but never refilled by recalculation. Record carried items by item record ID, not by repeating their details.

| Field | Content |
|---|---|
| Identity | Name, age, background, campaign era and date |
| Attributes | STR, CON, DEX, INT, PER, WIL, PRE: Base, Modifier, effective value |
| Derived | Health, stamina, resilience, initiative, movement index, carrying reference, recovery index |
| Skills | Skill, governing attribute, underlying value, competency bonus |
| Competencies | Name, complexity, level, development value |
| Pools | Current HP, current stamina, stress, adaptation deficit |
| Conditions | Injury penalty, stress band, other conditions |
| Equipment | Item record IDs (see item record) |
| Creation evidence | Generation method, original array or dice/pairs or allocations and reclamation, primary award, age trade, allocated pools, approvals and validation |
| Background and access | Primary/secondary history, one primary advantage and limits, credentials, resources and exceptions |
| Languages | Language ID, expressive/receptive/read/write ratings, evidence and training/assessment reference (SRD-03.1) |
| Advancement | CDR, active slots, adaptation context, earned marks, practice hours and learning ledger references (SRD-03–04) |
| Optional records | Resolve only when elected; dependence and lingering consequences only when elected; link active condition and case records |

### Encounter record

Open one record when an encounter starts. List each participant with the initiative result, awareness and position, then record each action's roll, opposition and harm as it happens. Record elapsed time so the shared clock can advance once at the end.

| Field | Content |
|---|---|
| Participant ID | Name or tag, player or non-player |
| Initiative | D20 result, modifier, score |
| Awareness | Aware, surprised, unaware |
| Position | Range band, cover |
| Actions | Main action, movement, reaction used; optional delay/ready trigger and expiry where elected |
| Intent and target | Declared action and target |
| Roll | Target, modifiers, roll, category |
| Opposition | Defender's declared reaction and result |
| Harm | Base, profile, degree, armor, penetrating harm |
| Pool change | HP, stamina, stress change |
| Conditions | Condition and ending |
| Elapsed time | Rounds elapsed |

### Injury record (Advanced and Simulation)

Open an injury record when penetrating harm is dealt. Record the severity, the penalty and its affected tasks, stability and any deterioration boxes, the care given and the eligible rest accumulated. The record closes when the injury penalty ends under the two conditions in SRD-06.

| Field | Content |
|---|---|
| ID and character | Record ID, character |
| Source event | What caused it |
| Harm | Penetrating harm, actual HP decrement |
| Severity | None, minor, moderate, severe or critical |
| Affected tasks | Tasks the penalty applies to |
| Stability | Stable or unstable; consciousness; episode reference, configured limit, boxes marked, next review and recorded reason/result |
| Care | Care assessment ID, supplies used |
| Eligible rest | Days of eligible rest accumulated |
| Resolution | Date the injury penalty ended |

### Stress record

Record each pressure event with its intensity, the WIL check result and the stress before and after, and the band the character is in. Record recovery once per interval so the same award is never counted twice.

| Field | Content |
|---|---|
| Event ID | Distinct pressure event |
| Intensity | 5, 10 or 20 |
| WIL check | Target, roll, category |
| Stress | Before and after |
| Resilience and band | Current resilience and band |
| Recovery | Recovery interval and support used |

### Minor NPC and NPC group record

Blank record layout only (OD-26); it does not publish or activate the GM-only F12C minor NPC, group or force-clash procedures (OD-31). When using this layout, record the applicable authorized procedure separately. Generic full actors use SRD-05.3 and the normal encounter rules; named NPC archetypes and threat defaults remain excluded.

| Field | Content |
|---|---|
| ID and role | Archetype, role in the encounter |
| Tier | Novice, Competent or Expert; distinguish minor from full record |
| Group size | Current and starting size |
| Attributes and derived | As the character record |
| Lead skill | Skill and target |
| Kit | Harm profile, armor |
| Break triggers | When the GM may let the group flee or surrender |
| Spoils | What the group carries |

### Creature or threat record

Record the attributes and derived values the creature or threat needs, its harm profile, armor, behaviour and any yield. Use the profile in the harm roll in SRD-09; keep behaviour as a description for the GM, not a rule.

| Field | Content |
|---|---|
| ID and name | Record ID, name |
| Attributes | STR, CON, DEX, INT, PER, WIL, PRE for generic quick builds under SRD-05.3; other threat records as applicable |
| Health and initiative | Derived values |
| Harm profile | None, Low, Moderate, High or Extreme |
| Armor | 0–3 |
| Behaviour | Trigger, flight or fight, flock or pack behaviour |
| Yield or use | What it provides, if anything |

### Illness record

Record the generic fictional case under SRD-06.5, including exposure/infection, incubation, resolved and remaining intervals, treatment and recovery progress; use SRD-06.2 for generic resistance. No named GM profile is published here.

| Field | Content |
|---|---|
| Illness | Name and potency (Low to Extreme) |
| Route | How exposure happens |
| Contagion | Check difficulty to avoid infection |
| Incubation | Time before the first interval |
| Interval and count | Original interval count, resolved and remaining intervals, duration, next review |
| Evidence | Exposure/event ID, infection check and incubation end |
| Effect | Harm, stamina loss or functional penalty; active state |
| Treatment | Care interval, Medicine result, supplies, treatment credit already used or case exception |
| Recovery | Progress, original target ceil(original interval count/2), case ending condition and result |
| Prevention | Fictional conditions that avoid exposure or infection |

### Lingering consequence record (only if elected)

| Field | Content |
|---|---|
| Episode and effect | Injury episode, functional effect and affected tasks; listed reduction where applicable |
| Support | Aids, current modifier, eligible rest and next 28-day reassessment |
| Recovery | Current progress, current target, result of last check, ending or agreed lasting trait |


### Item record

Write each item once, in one place, with one owner or custodian. A transfer subtracts from the source and adds to the destination once. Record mass in pounds and ounces and the condition state; do not copy an item into a second record.

| Field | Content |
|---|---|
| Item ID | Stable identifier |
| Owner and custodian | Who owns and who holds it |
| Location | Where it is |
| Quantity and unit | Count and unit |
| Mass | Pounds and ounces |
| Condition | Condition state |
| Access | Who may use it |

### Weapon record

Fill the record from the weapon class in SRD-10: profile, range modifiers, loads and feed, reload cost, tags and handling. An entry may override a class default only where the owning rules allow it.

| Field | Content |
|---|---|
| Name and class | Weapon class (see SRD-10) |
| Profile | Low, Moderate, High or Extreme |
| Range modifiers | Engaged, near, far |
| Loads and feed | Capacity and feed type, where tracked |
| Reload | Cost from the feed type |
| Tags | Press, Suppress, or none |
| Handling | One or two hands, any extra modifier |

### Armor record

Fill the record from the protection class in SRD-10: rating, the harm types covered and the body slot used by the head-piece rule.

| Field | Content |
|---|---|
| Name | Protection class |
| Rating | 0–3 |
| Covers | Harm types it protects against |
| Slot | Body area, for the head rule |

### Vehicle record

Fill the record from the vehicle class in SRD-10: Hull, Hull armor, speed class and cover, plus capacity. Current Hull is tracked as a pool like HP.

| Field | Content |
|---|---|
| Name and class | Vehicle class (see SRD-10) |
| Hull and Hull armor | Pool and rating |
| Speed class | Slow, Urban, Road or Highway |
| Cover | Open or enclosed |
| Capacity | Passengers and cargo |

### Occupation record

An occupation record fixes the primary attribute award, the primary and secondary skill allocations, competency grants, requirements and advantages that creation applies. It does not grant employment, authority or equipment; those remain separate records.

| Field | Content |
|---|---|
| ID and name | Record ID, name |
| Era | Eras where it applies |
| Primary attribute award | Five points, with the three-per-attribute cap |
| Primary skills | Five ordered grants and points |
| Secondary skills | Three grants of 10, 5 and 5 |
| Competency grants | Names and levels, with prerequisites |
| Requirements and restrictions | What the occupation needs or limits |
| Advantages | What it grants, each documented |

### Sample entries (original, illustrative)

These show how the layouts fill in. The values follow the class tables in SRD-10; names are original to this SRD.

These sample entries are illustrative and original to this SRD. Read each against the class tables in SRD-10 to see where every number comes from.

| Weapon record field | Sample hand weapon | Sample sidearm | Sample long gun |
|---|---|---|---|
| Name and class | Sample club (light hand weapon) | Sample sidearm (handgun) | Sample long gun (rifle) |
| Profile | Moderate | High | Extreme |
| Range (engaged / near / far) | +0 / infeasible / infeasible | +0 / +0 / −20 | −10 / +0 / +0 |
| Loads and feed | None | Capacity set by the record; magazine | Capacity set by the record; magazine |
| Reload | None | Movement (ready magazine) or main action (loose) | Movement (ready magazine) or main action (loose) |
| Tags | None | Press | Press, Suppress |
| Handling | One hand | One hand | Two hands |

| Armor record field | Sample vest | Sample hard hat |
|---|---|---|
| Name | Sample protective vest (body protection) | Sample hard hat (head protection) |
| Rating | 2 | 1 |
| Covers | Projectile, cut and pierce | Impact from falling and thrown debris |
| Slot | Torso | Head |

| Vehicle record field | Sample van |
|---|---|
| Name and class | Sample van (cargo van class) |
| Hull and Hull armor | 14 / 2 |
| Speed class | Road |
| Cover | Enclosed |
| Capacity | Set by the record |

## Release boundary

No full occupation or competency catalogue, proprietary setting lore, named factions/characters, official adventures, artwork, maps, logos, trade dress, proprietary expression outside the designated material or software source is included. This pre-release draft includes the existing eleven sections, the combat and condition subsections, generic reference tables, class tables, original sample entries and blank record layouts under OD-25/26, and the owner-directed Package 1 extraction of approved generic survival, travel, social and investigation procedures in SRD-07.1–07.4. Package 1 also extracts approved generic skill descriptions, language framework, project and load procedures, followers and ordinary assistance, complexity and Session Zero in SRD-02.1, 03.1, 07.5–07.7 and 08.1. OD-29 restores the exact construction ladder, approves bounded F23A, F19A/F19D, F16A and abstract F15 applications, and reconciles F08/F09 within approved generic coverage; see Development Register for explicit dispositions and verification. OD-30 supplies the generic encounter/actor, dependence, offer/recognition, questioning/representation and vehicle-journey procedures; OD-31 supplies generic optional lingering consequences, fictional illness cases and optional Resolve; OD-32 supplies assisted movement, hidden hazards/sensory access and succession/retirement. The 2026-12-19 targeted validation corrections complete already approved generic procedures and record layouts without changing owning rules. Named catalogue entries, model statistics, prices, full catalogues, Proposed-only modules and restricted GM-only source procedures remain excluded; explicitly designated generic GM preparation aids and blank record layouts remain within their approved scope. This remains a pre-release working draft. Final exact-release selection and manifest, rights and attribution audit, legal review, F36 human playtest and separate owner release approval remain required. No CC BY 4.0 activation.
