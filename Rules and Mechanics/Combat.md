# Combat

Migration draft — partial source reconciliation. This file preserves selected fictional tabletop procedures and their source statuses. Detailed equipment, operational examples and related procedures are not reproduced here; remaining abstract game mechanics require review. No new rule values or approval changes. Source remains intact and authoritative pending reconciliation.

Source: [Rules/Combat-and-Health/F12-Combat.md](https://github.com/Stormchyld2/Blackbox-Protocol/blob/c7802a998b21f92d883dadb69f96e56fb7d1db89/Rules/Combat-and-Health/F12-Combat.md) · blob `d083350a4e316d9e64b6fbeda8d585f18229e8a1`.

# F12 — Combat

Fictional tabletop conflict reference. Canonical DESIGN-NOTES Section4.1–4.2, R01–R06, F06 and F11. No real-world weapon performance or tactical instruction. No new numeric rules except the F11 section 4 additions: rolled initiative approved 2026-12-01 (conversion values require playtest); surprise, delay/ready and joiner procedures remain provisional.

## Encounter procedure
Establish fictional stakes, participants, awareness, positions, feasible actions and consequences. Use F11 six-second rounds, the F11 4.1 initiative roll (D20 + Initiative modifier), one main, movement and reaction; main may convert to movement. No banked actions. Surprised participants lose round 1 actions per F11 4.2; there is no extra surprise round and no automatic hit. End when stakes resolve, disengagement occurs or meaningful opposition ends. Player agency remains; surrender and negotiation are legitimate outcomes.

## Resolution
One D100 using existing relevant skill, contextual attribute adjustment, highest applicable competency bonus, difficulty and distinct modifiers. Routine/impossible determined before rolling; possible uncertain target clamp1–99. Natural01 critical success, 100 critical failure. Exceptional <=floor(T/5), strong <=floor(T/2), standard <=T, otherwise failure. Aware eligible defender may declare reaction before dice: DEX evasion or applicable Close Combat defense. Compare category then signed margin; attacker must succeed and strictly win, tie or both fail no hit. No reaction available means ordinary check. No extra attacks from retreat or numeric multiple-opponent bonus. Abstract engaged/near/far/out-of-reach bands; equipment defines feasibility; complete obstruction prevents direct attack. Partial/substantial cover -10/-20 only when not already included in difficulty. No double-counted cover, armor or impairment.

## Harm and protection
On a successful harmful action, roll **one D20** for base harm: 1–5 = 1, 6–10 = 2, 11–15 = 3, 16–20 = 4. Add harm-profile adjustment **Low +0 / Moderate +1 / High +2 / Extreme +3** and degree bonus **standard +0 / strong +1 / exceptional +2 / critical +3**; subtract applicable armor **0–3 once**. **Stacked armor (approved by Jason 2026-11-30, playtest required):** a character wearing several armor pieces adds their armor ratings, capped at **3** total, and subtracts that single total once per hit; pieces count only where each genuinely protects against the harm type. Penetrating harm before the current-HP clamp = max(0, base harm + profile adjustment + degree bonus − armor), where armor is the capped stacked total. No D4/D6/D8/D10 dice, no minimum penetrating damage, extra harm die or armor roll. Environmental harm uses the same D20 conversion and profile adjustment without a degree bonus unless specified. F13 owns HP clamp, injury classification and care. Feasible genuinely noninjurious effects use stamina rather than HP; declaration alone cannot make harmful acts harmless. Zero stamina blocks strenuous activity, no automatic HP conversion. Advanced fictional functional objective may use existing -20 modifier and temporary condition instead of additional harm; no anatomical tables. Simulation tracks equipment state only on explicit wear events. F17 owns equipment assignments.

## Companion numbers and conditions (approved 2026-11-30; playtest required)
Weapon harm profiles by class, range-band modifiers, per-entry firearm statistics (FW-001 to FW-024), ammunition and reload costs, and armor ratings are in **F12A**. Conditions (prone, light and dark, blinded, dazed, burning, unconscious), the single area-effect rule and vehicle combat are in **F12B**. Both are owner-approved (2026-11-30) and playtest-required; they use only D100 checks, the R03 ladder and the D20 harm roll defined here.

## Modes and records
Standard abstract positions and most consequential condition; Advanced distance and conditions; Simulation equipment and resource records, same checks. Encounter sheet: participant ID, initiative, awareness, position, action usage, declared intent, target, modifiers, roll/category, opposition, abstract harm, protection, pool change, condition reference, elapsed time. GM adjudicates incompatible simultaneous actions. No automatic morale roll; F14/F16 govern pressure and social consequences.

## Analytical balance
Exact independent D100 pairs, attacker wins strictly with successful category:
| Attack target | Defense target | Hit probability % |
|---:|---:|---:|
| 30 | 30 | 25.35 |
| 30 | 50 | 20.79 |
| 30 | 70 | 16.69 |
| 50 | 30 | 44.06 |
| 50 | 50 | 37.25 |
| 50 | 70 | 29.08 |
| 70 | 30 | 62.16 |
| 70 | 50 | 55.62 |
| 70 | 70 | 45.15 |

D20 standard-success harm reference (unarmored):
| Profile | D20 base | Adjustment | Mean loss | Range |
|---|---|---:|---:|---|
| Low | 1–4 | +0 | 2.5 | 1–4 |
| Moderate | 1–4 | +1 | 3.5 | 2–5 |
| High | 1–4 | +2 | 4.5 | 3–6 |
| Extreme | 1–4 | +3 | 5.5 | 4–7 |

The four **unarmored means** match the former abstract damage dice; the outcome distribution and armor-adjusted means do not necessarily match. Prior D4/D6/D8/D10 balance fixtures are superseded and require recalculation. This is a mathematical design conversion, **not** completed encounter or human playtesting.

The D20 conversion has now been exhaustively enumerated for HP 3/8/16/20, all four success-degree bonuses, four harm profiles, and armor ratings 0–3 (5,120 outcome/HP combinations). The separate three-attack opposed-check analysis remains a conditional mathematical model, not human tabletop playtesting. See `Development/Audits/D20-COMBAT-BALANCE-AND-DICE-MIGRATION-2026-11-26.md` for exact probabilities and limitations. No equipment recalibration is implied; F36 still requires live tests of encounter pacing, defensive agency, low-HP vulnerability and nonviolent outcomes. F13 handles injury and mortality, F17 equipment, F14 pressure.


Other encounter subsystems remain pending review; this extract does not replace the source.

---

Source: [Mechanics/Combat-and-Health/F12A-Weapons-Ranges-and-Armor.md](https://github.com/Stormchyld2/Blackbox-Protocol/blob/c7802a998b21f92d883dadb69f96e56fb7d1db89/Mechanics/Combat-and-Health/F12A-Weapons-Ranges-and-Armor.md) · blob `6d7e30a9d9f874e7fdfd95070e071d073c689b75`.

# F12A — Weapons, Ranges and Armor (combat numbers pack)

Fictional tabletop reference. Companion to F12 (combat procedure and harm formula) and F17 (equipment records). **Status: Approved by Jason 2026-11-30 (all judgment calls, as drafted); numbers still need playtesting.** Every number here sits on the existing scales: D100 attack checks, the R03 modifier ladder (±10 steps), the D20 harm conversion with Low/Moderate/High/Extreme profiles (+0/+1/+2/+3), degree bonuses and armor 0–3 with the approved stacking cap of 3 (playtest required). Nothing here adds a die, a roll or a pool. Profiles and modifiers are game abstractions, not real-world weapon performance.

**Authority.** F12 owns the harm formula and range-band procedure. This file owns the *numbers* that equipment entries point to: harm profile per weapon class, the range-band modifier table, per-entry firearm statistics for FW-001 to FW-024, ammunition and reload costs, and armor ratings and coverage. `Mechanics/Combat-and-Health/FIREARM-COMBAT-STATS.json` is the machine-readable copy of the firearm table (checked against this file by `tests/f12a-weapons-reference.test.mjs`). The catalogue rows (EQ-xxx, FW-xxx) keep price, mass and availability and point here for combat numbers.

**Marking.** *Canon* means it restates an approved rule (DESIGN-NOTES 4.1, 4.2, 7.1 and the catalogue's generic EQ-098 to EQ-104 entries). *(P)* marks a judgment call that is not restated canon; Jason approved every (P) as drafted on 2026-11-30 (Section 9). The marker stays so playtests know which values were design choices.

The detailed equipment tables remain pending abstraction review. The existing fictional D100 check, D20 harm profiles, degree bonuses and armor cap remain unchanged.

---

Source: [Rules/Combat-and-Health/F12B-Conditions-Area-Effects-and-Vehicles.md](https://github.com/Stormchyld2/Blackbox-Protocol/blob/c7802a998b21f92d883dadb69f96e56fb7d1db89/Rules/Combat-and-Health/F12B-Conditions-Area-Effects-and-Vehicles.md) · blob `b53012a98ff445c5f74c07fd59cbfed689baa605`.

# F12B — Conditions, Area Effects and Vehicle Combat

Fictional tabletop reference. Companion to F12, F12A, F13 and F14. **Status: Approved by Jason 2026-11-30 (all judgment calls, as drafted); numbers still need playtesting.** Uses only D100 checks, the R03 ladder, the single D20 harm roll and the existing F12/F13 outcome ladders. No new dice, pools or tracks except the vehicle **Hull** pool in Section 4. Explosive and incendiary entries are abstract game classes: they carry no composition, construction or deployment detail and imply no real-world performance.

**Marking.** *(P)* marks a judgment call; Jason approved every (P) as drafted on 2026-11-30 (Section 5). The marker stays so playtests know which values were design choices.

Conditions, area effects and vehicle Hull rules require separate review before migration. No numerical replacements are authorized.

---

Source: [Rules/Combat-and-Health/F12C-Minor-NPCs-NPC-Groups-and-Group-Conflict.md](https://github.com/Stormchyld2/Blackbox-Protocol/blob/c7802a998b21f92d883dadb69f96e56fb7d1db89/Rules/Combat-and-Health/F12C-Minor-NPCs-NPC-Groups-and-Group-Conflict.md) · blob `2801843d6f90430959f391f5f7266c59be762c06`.

# F12C — Minor NPCs, NPC Groups and Group Conflict

Fictional tabletop reference. Companion to F12, F12A, F12B and F23. **Status: Optional, owner-approved Block 4 decisions on Minor NPCs and NPC Groups; playtest required.** Stage 1 owner approval retains the existing optional force-clash numerical values without expansion; balance remains subject to playtesting. Detailed strategic and mass-play systems are reserved for the future supplement after the initial twelve planned books. Historical references to the former terms refer to the same mechanics. F12 deliberately has no numeric multiple-opponent bonus, and this file keeps that. It gives the GM two speed tools for human opposition whose individual records are not needed (**minor NPCs** and **NPC Groups**) and one optional abstraction for larger clashes (**forces**). Combat stays one D100 check, one D20 harm roll and one reaction per round. No new die is added.

**Marking.** *(P)* marks a new number or judgment call; section 6 lists them.

## 1. Minor NPCs *(P)*

A **minor NPC** is an NPC the GM designates as a human NPC whose role in the current encounter warrants simplified resolution: an unnamed guard, a hired opponent or a frightened person caught up in the conflict. A minor NPC is built like any NPC (Novice tier, NPC-ARCHETYPES). Only two things differ:

- **One-hit rule.** The first time a minor NPC takes harm after armor (1 or more), it is **out of the fight**. It is not necessarily dead: it falls, flees, surrenders, or is incapacitated. Roll no HP. The GM decides which, from the fiction and the harm profile.
- **No heroics.** Simplified resolution concerns the immediate encounter, not the person's motives or agency: if half or more of their group are down, remaining minor NPCs may flee or surrender (GM's call, not a roll).

Named NPCs, rivals and anyone the story cares about are never minor NPCs. The GM may switch a Minor NPC to a full NPC record whenever their role warrants it.


Group and force-clash mechanics remain pending review. The minor NPC rule is retained.