# Skills

Across all eras, use the permanent score for underlying skill bases. The permanent score includes its share of the primary’s five points at native creation. Apply the row before halving. For example, 59 + 1 gives Base 60 and skill base 30. Secondary backgrounds never increase Base. A temporary attribute Modifier never rewrites learned points. For a declared alternative attribute apply floor(effective alternative/2) − floor(default Base/2) once. Keep check penalties separate. See [Attributes](Attributes.md) and [Resolution](Resolution.md).

Migration in progress. Existing general skill names and governing attributes are preserved. Example task descriptions remain in the source for editorial review; no difficulty changes are introduced.

Source: [Mechanics/Characters/F09-Skills-and-Specializations.md](https://github.com/Stormchyld2/Blackbox-Protocol/blob/c7802a998b21f92d883dadb69f96e56fb7d1db89/Mechanics/Characters/F09-Skills-and-Specializations.md) · blob `14579612b6abd69984b903d4643eae455fcf7825`.

## F09 — Skills and specializations: framework and catalogue arithmetic audit

Tabletop authorities: this file, [Competencies](Competencies.md) (catalogue) and [Advancement and Training](Advancement%20and%20Training.md) (learning mechanics, MC-08). Historical sources: DESIGN-NOTES, SKILL-NOTES and MANUAL-CHARTS (not fully compared). F07/F08 creation and occupation rules apply. Earlier fixed specialization counts and flat grants are superseded by competency model. No source mechanics changed.

## Framework

Thirty shared general skills, underlying skill base floor(governing attribute’s Base/2), creation cap85 and advancement cap99. General skills are accessible without class locks; competencies are named, bounded disciplines, with levels I–V and complexity1–7. Professional access requires credible qualification or equivalent route, not exclusive occupation labels. Competency level I has no task bonus; II–V give +5/+10/+15/+20. Apply highest relevant competency once, never stack or permanently raise underlying skill. Possible D100 target clamp1–99; routine/impossible tasks resolved without roll. CDR is training record, not task modifier or spendable currency.

Creation personal competency budgets BP10/SL15/DZ20; cost c[M(L)-M(O)] where M(0)=0 and M(L)=2^(L-1). CDR total100c(2^L-1); incremental100c2^(L-1). Sequential prerequisites, access, resources, evidence, GM approval apply; global CDR thresholds do not; documented historical grants remain subject to evidence, not retroactive gate checks. Duplicate grants merge max. Transitions preserve history and do not grant fresh creation budgets. Advancement and career development governed by F10.



Source: [Rules/Characters/F09B-General-Skill-Examples.md](https://github.com/Stormchyld2/Blackbox-Protocol/blob/c7802a998b21f92d883dadb69f96e56fb7d1db89/Rules/Characters/F09B-General-Skill-Examples.md) · blob `98045f33a69bffe426b1ba12e52e5323939054ee`.

| Skill (attribute) | Scope |
|---|---|
| **Athletics** (STR) | Climbing, jumping, swimming, lifting, throwing for distance, hauling |
| **Endurance** (CON) | Sustained effort, enduring discomfort, holding breath, resisting fatigue |
| **Close Combat** (DEX) | Unarmed and hand-weapon fighting, grappling, close defense |
| **Firearms** (DEX) | Aiming, firing and clearing firearms |
| **Archery** (DEX) | Bows, crossbows and thrown projectile weapons |
| **Stealth** (DEX) | Moving silently, hiding, shadowing, sleight of hand |
| **Vehicle Operation** (DEX) | Driving, riding or piloting under stress |
| **Search** (PER) | Looking for hidden things, checking a space, spotting a concealed person or trap |
| **Surveillance** (PER) | Watching, tailing, recording, noticing patterns over time |
| **Forensics** (INT) | Examining physical evidence, reconstructing events, handling a scene |
| **Research** (INT) | Finding and weighing information in records and sources, structured comparison of accounts |
| **Streetwise** (PER) | Local knowledge, contacts, black markets, reading a neighborhood |
| **Electronics** (INT) | Circuits, radios, sensors, repair and diagnosis of hardware |
| **Mechanics** (INT) | Engines, machines, tools, plumbing, mechanical repair and diagnosis |
| **Computing** (INT) | Software, networks, data, authorized intrusion and recovery |
| **Science** (INT) | Chemistry, biology, physics, earth science: analysis and application |
| **Communications** (INT) | Radio, signals, codes, languages in use, message handling |
| **Medicine** (INT) | Diagnosis, first aid, surgery, care, stabilizing the injured (F13) |
| **Crafting** (DEX) | Skilled making: metalwork, textile, woodwork, food, art |
| **Construction** (INT) | Building, shelter, structural repair, planning a build |
| **Agriculture** (INT) | Crops, soil, harvest, preservation of plants |
| **Animal Husbandry** (INT) | Care, handling and training of animals, riding and driving (F19A) |
| **Survival** (CON) | Shelter, fire, water, foraging, weathering exposure |
| **Navigation** (PER) | Reading maps, terrain, stars, routes, finding the way |
| **Scavenging** (PER) | Finding usable materials, parts and supplies in ruins or leftovers |
| **Resource Management** (INT) | Budgets, stock, logistics, administration, planning supplies |
| **Persuasion** (PRE) | Convincing, negotiating, mediating, giving a talk |
| **Intimidation** (PRE) | Threatening, bluffing strength, coercing |
| **Leadership** (PRE) | Directing others, rallying, giving orders under pressure |
| **Deception** (PRE) | Lying, disguise, misdirection, false identity |

## Resolve by task, not job title

Recovered from [DESIGN-NOTES](https://github.com/Stormchyld2/Blackbox-Protocol/blob/c7802a998b21f92d883dadb69f96e56fb7d1db89/Development/DESIGN-NOTES.md) (commit `c7802a9`, blob `e6530996cc1ce96d8a65fa3802650baa477e73e5`), §3.2 (delegated working default). No new general skills.

| Task | Lead |
|---|---|
| Reading people | PER for immediate cues; Persuasion to clarify through conversation; Research to compare accounts; Medicine for qualified clinical assessment |
| Spotting deception (opposed) | PER for immediate observation, or the learned skill for a specific investigative method, opposed under R01–R03 |
| Law and bureaucracy | Research for interpretation and records; Resource Management for administration; Persuasion for negotiation |
| Finance | Resource Management for budgets and accounts; Research for audit evidence |
| Security | Search for inspection; Mechanics or Electronics for authorized technical evaluation; Computing for authorized digital systems |
| Performance | Crafting for artistic technique; Persuasion for audience communication; Athletics for physical execution |

Use one lead skill and the highest applicable competency bonus. Qualifications, access and evidence stay separate. Success at spotting deception reveals inconsistencies or cues, not certainty. No skill or clinical training is a universal lie detector.

## Approved supporting-prerequisite equivalency — 2026-11-26

A supporting prerequisite may be fulfilled by the recorded required competency level **or** a GM-approved, target-specific equivalency assessment demonstrating the same knowledge and performance. Document prerequisite ID/required level, target competency ID/level, evidence, assessor and outcome. Professional experience or a higher related competency is evidence to examine, not automatic exemption. Passing satisfies only that prerequisite for that target; no level, task bonus, CDR, credited hours, license or institutional access is granted. Failed assessment requires further demonstrated competence or normal training. Target's sequential level, resources, supervision, hours and final assessment remain mandatory. This is the approved rule (historical source: DESIGN-NOTES). The removal of global CDR eligibility gates has since been approved and is now the active rule; prerequisite equivalency remains a separate scoped mechanism.

## Approved CDR revision — 2026-11-26

Supersedes older F09 statements: **there is no global cumulative CDR minimum for any competency level**. CDR awards, complexity, hours, PCP and CDR-based extra learning slots are unchanged. Catalogue tables no longer contain obsolete gate values. All target-level prerequisites (or approved scoped equivalency), access, training, supervision, evidence and assessments remain mandatory. Historical audits of CDR eligibility are not current eligibility tests.
