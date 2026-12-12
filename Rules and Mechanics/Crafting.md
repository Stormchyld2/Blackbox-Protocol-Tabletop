# Crafting

Migration draft. Original approval and playtest statuses retained. All values are fictional tabletop references. Later approved rulings govern earlier working defaults. Historical analysis does not establish gameplay completeness. The 17 discipline definitions, 85 material records, 50 proposed recipes and purchase/package crosswalks remain pending structured-data reconciliation; this file is not a complete crafting reference.

Source: [Mechanics/Crafting-and-Construction/F21-Crafting-and-Manufacturing.md](https://github.com/Stormchyld2/Blackbox-Protocol/blob/c7802a998b21f92d883dadb69f96e56fb7d1db89/Mechanics/Crafting-and-Construction/F21-Crafting-and-Manufacturing.md) · blob `878a88301acb092b7d95ad1e2a8634604f9027ba`.

# F21 Crafting and Manufacturing

Canonical DESIGN-NOTES F21; delegated working foundation, not final publication. Existing shared mechanics remain authoritative.

## Project contract
Use F11 time and F17/F20 stock ledgers, not a separate inventory. Recipe/project ID, version, output/unit, prerequisites, competency, tools, workspace, input quantities, substitutions, labor hours, elapsed minimum, capacity, difficulty, quality criteria, maintenance and waste. Repair targets existing instance; manufacture creates new lot. Declare all requirements and failure consequences before work. No real-world hazardous fabrication instructions.
## Procedure
Planned → ready → active → paused/assessment → completed or abandoned. Reserve inputs and capacity, validate access, allocate exclusive labor once, record actual elapsed time. Inputs consumed at declared stages, reservations released on cancellation; consumed material not magically refunded. Work progress=min(1,credited labor/required labor), subject to elapsed minimum and dependencies. Multiple workers contribute distinct hours only where task allows; no automatic speedup beyond capacity. At meaningful uncertain completion use existing D100, one lead and R02 helpers; no extra check per hour. Routine feasible work succeeds without roll. Impossible missing prerequisite blocks start.
## Quality and failure
Delegated qualitative outcomes: ordinary success meets specification, strong or better may improve a predeclared quality criterion, failure yields incomplete/rework or declared imperfect output, critical failure invokes predeclared fictional setback. No automatic catastrophe or free extra output. Rework requires declared additional time/materials; preserve usable work. Output transaction idempotent; maintenance updates condition not duplicate ownership. Substitution explicitly validated for compatibility and revised requirements.
## Modes and deliverables
Standard recipe card and completion block; Advanced components, substitutions and repair quality; Simulation production chain, workshop capacity and scheduling. Example fictional project requires 12 labor hours and 6 elapsed hours, two eligible workers each contribute6; completion possible after6h, not3h. F22 uses same project schema; F36 calibrates recipe times, quality and costs. Catalogue recipe data remains production work.

## Approved calibration (2026-11-25)
User-approved numbers for this foundation are recorded in Development/DESIGN-NOTES.md, Outstanding work 7.4. That section is authoritative where it fills values this file left to calibration.

## Progressive crafting expansion
User-approved direction 2026-11-25: specialist-oriented small Core crafting system and corporate supplier opportunities, expanded Signal Lost crafting, comprehensive post-collapse Dead Zone crafting. See `Mechanics/Crafting-and-Construction/PROGRESSIVE-CRAFTING-PLAN.md` for discipline mapping, cumulative recipe targets and implementation dependencies. Existing F21 project contract remains authoritative; proposed ratings and recipe allocations are not final mechanics.

## Amendment history (moved)

The superseded roll-high calibration model (2026-11-25) and the canonical D100 reconciliation audit (2026-11-25) were moved verbatim to [F21-CRAFTING-AMENDMENT-HISTORY-2026-11-25.md](../../Development/Archives/F21-CRAFTING-AMENDMENT-HISTORY-2026-11-25.md). They are historical record only; the roll-under sections below govern.

## User decision — canonical roll-under quality resolution (2026-11-25)

The user explicitly selected canonical R01–R03 **D100 roll-under** for crafting, with workmanship determined from the **margin of success on that same roll**. This supersedes the earlier operational roll-high quality table. Natural 01 remains critical success and natural 100 remains critical failure; difficulty and competency modifiers come only from canonical R03 and CCDD-20. Routine qualified work may be accepted at guaranteed Standard quality, or the player may opt into one uncertain roll to seek higher quality with the recipe-declared downside. Nonroutine uncertain projects roll as usual. Tier access: level 1 up to Standard, level 2 up to Superior, level 3+ up to Exceptional; prerequisites still apply. Exceptional frequencies of 6%, 11%, 16% for levels 3, 4, 5 are *design calibration targets*, not automatic fixed probabilities under varying skill targets. The thresholds below were subsequently approved on 2026-11-30; playtest validation remains required. Recipe-specific failure costs and F18 sale/quote constraints remain in effect.

## Approved roll-under workmanship thresholds — 2026-11-30

**Approved by Jason 2026-11-30 (Block 2 ruling 3), playtest required; formerly candidate only.** Let T be the canonical adjusted D100 target (1–99), r the natural die result, and margin M=T-r. Resolve canonical critical success/failure and success first. For a successful rolled project, assign quality in this priority order:

1. Exceptional if competency level 3+ and r <= E, where E=6 at level 3, 11 at level 4, 16 at level 5. This is equivalent to M >= T-E, preserving margin-of-success resolution. The chance is min(T,E)% for ordinary targets, including the natural 01 critical success. No Exceptional below level 3.
2. Superior if level 2+ and M >= ceil(0.35*T), unless already Exceptional.
3. Standard if M >= ceil(0.15*T), unless already higher.
4. Otherwise Basic. A level 1 crafter's best result is Standard; a level 2 crafter's best is Superior. Natural 01 is a critical success but **does not bypass the tier gate**; apply any canonical critical-success effects separately without upgrading the prohibited workmanship tier.

On a failed check, use recipe-declared rework/material consequences. Natural 100 is always critical failure and never Exceptional. For routine qualified projects the player may take guaranteed Standard with no roll or opt into this one-roll procedure. Required materials, tools, labor and elapsed time are unchanged. The original roll-high table is historical, not operational.

**Example T=60 (standard difficulty, illustrative final target):** L1 Basic 9, Standard 51, Superior 0, Exceptional 0, Failure 40; L2 Basic 9, Standard 12, Superior 39, Exceptional 0, Failure 40; L3 Basic 9, Standard 12, Superior 33, Exceptional 6, Failure 40; L4 Basic 9, Standard 12, Superior 28, Exceptional 11, Failure 40; L5 Basic 9, Standard 12, Superior 23, Exceptional 16, Failure 40. Each row sums to 100. These outcomes are for the same *final target*, not typical target by competency; actual targets include CCDD-20 bonuses.

**Known design caveat:** At very low T, natural 01 and the fixed Exceptional low-roll band make a large share of rare successes Exceptional; the absolute chance still cannot exceed min(T,E)%. At high T the absolute Exceptional rates remain 6/11/16%, rather than growing with skill. The 35% and 15% margin boundaries were owner-approved on 2026-11-30 and require playtesting. Canonical R03 difficulty shifts T, not the roll or the Exceptional cutoffs. Do not present this as fully validated.

## Reference review (2026-11-26)

Review prerequisite and stock gates, credited labor and minimum elapsed time, worker capacity, one-time input and output accounting, abandonment and workmanship boundaries. Human playtesting remains outstanding.

**Review limitations:** verify exclusive worker schedules, F11 calendar arithmetic, partial-stage material consumption, repair versus new output, recipe substitutions, canonical D100 modifiers, F17/F20 stock accounting, F22 facility constraints, F18 quality-sensitive valuation and F36 balance. Cancellation returns only unconsumed reserved inputs, not spent materials. Do not elevate proposed difficulty modifiers to approved rules.

## Canonical-resolution correction (2026-11-26)

Use the canonical R01–R03 roll-under method, not the superseded roll-high table. Workmanship thresholds were approved 2026-11-30, subject to playtest. Natural 01 and 100 and tier caps remain governed by current resolution rules. Workmanship does not replace canonical skill-target computation, critical-effect adjudication or unresolved R03/CCDD-20 calibration.

## Advanced reference acceptance (2026-11-26)

Review exclusive worker time, staged consumption, cancellation without restoration of spent materials, retry, repair identity, unique manufacturing output and recipe-approved substitutions. Material stages and repair examples are not universal recipes or free condition upgrades.

**Unresolved acceptance:** integrate actual F11 calendars, F17/F20 authoritative lots and staged transactions, F22 facility capacity, prerequisite competency IDs, recipe-declared repair material/time requirements, critical effects, canonical R03/CCDD-20 adjusted target computation and validation of the approved workmanship thresholds, quality-sensitive F18 quotes, and F36 human playtests. The historical roll-high quality table is superseded; only canonical roll-under resolution may be used. Do not claim full F21 closure until these boundaries have been tested in their actual implementation.

## Proposed crafting data recovered from Stage 1 (2026-12-03)
See `Mechanics/Crafting-and-Construction/CRAFTING-MATERIALS-AND-DISCIPLINES.json`, `Mechanics/Crafting-and-Construction/CRAFTING-MARKETPLACE-CROSSWALK.json`, `Mechanics/Crafting-and-Construction/CRAFTING-PURCHASE-REFERENCES.json`, `Mechanics/Crafting-and-Construction/CRAFTING-RECIPES-CORE.json` and `Development/Audits/CRAFTING-BLOCK-3A-MAPPING-AUDIT.md`. These are proposed content, not new rules or approved SKU additions. Crosswalk was based on the historical 945-product catalogue; current R8–R10 seller/stock and released catalogue data prevail. Revalidate individual package quantities and seller offers before use. F17 owns actual stock; F18 actual quotes; F09 qualification. Do not import or grant stock automatically from these records.

## Block 4: ordinary crafting at the table (author direction 2026-12-09)
This is the standard procedure; it changes no approved value and the sections above are the detail behind it. Competencies, materials, quality, specialized equipment and the consequences of failure are unchanged.

1. **Routine work (no roll).** If the crafter has the competency, the tools and the materials, and nothing uncertain depends on the result, the work succeeds. Spend the listed time and materials and update the inventory once. No roll, reservation, staging or ledger.
2. **Important work (one D100).** If a meaningful risk or a quality choice exists (a rare or specialized item, damaged or poor materials, a deadline, a repair that matters), roll once against the approved roll-under workmanship thresholds with one lead and the usual helpers. Success meets the specification; a strong result may improve one quality criterion named before work; failure means rework (declared extra time and materials, usable work kept) or a declared imperfect output; critical failure triggers the setback the GM named before work. No roll per hour.
3. **Repair decisions.** A repair restores the item one condition step; the player decides whether to repair, rebuild or replace. A routine repair with tools and parts needs no roll; a repair that matters is important work.
4. **Major projects.** **Named facilities.** For a named facility (the 14 mapped in F22D), the hours, crew, scale and stages come from `Mechanics/Crafting-and-Construction/F22D-Construction-Scale-Extension-and-Facility-Mapping.md` (author decision DR-09, 2026-12-09); the generic size classes in DESIGN-NOTES 7.4 apply only where F22D has no mapping. Staged construction and production chains follow F22D section 7 and keep their stages and checks; a failed construction stage without an announced consequence follows the F22D 7 default (spent time and materials stay spent, stage recorded Failed / Pending Rework and not completed, redo allowed). Repairs keep the rework rule of item 2.
5. **Resources.** Valuable materials, specialized equipment and power are spent as listed; ordinary consumables covered by a lifestyle are not tracked.

Component lots, reservations, workshop capacity and scheduling are optional detail for a GM who wants them. Paper play needs only the recipe card, the inventory list and one D100.


---

Source: [Mechanics/Crafting-and-Construction/PROGRESSIVE-CRAFTING-PLAN.md](https://github.com/Stormchyld2/Blackbox-Protocol/blob/c7802a998b21f92d883dadb69f96e56fb7d1db89/Mechanics/Crafting-and-Construction/PROGRESSIVE-CRAFTING-PLAN.md) · blob `2c53c146f9be662e456e68306ab1b24b41b619ed`.

# Progressive Crafting, Repair and Manufacturing — mapping plan

Status: user-approved direction 2026-11-25; detailed numerical mechanics and recipe content are working proposals. Extends F21, not a new engine. F11, F17–F22, CCDD and existing resolution remain authoritative.

## Discipline map
Occupation IDs below verified against STARTING-INVENTORIES.json occupation names and lead skills; these are candidate occupational routes, not competency IDs or automatic qualifications. Generalist and adjacent occupations require specific competency verification. Agriculture and husbandry remain F20 production; construction remains F22; F21 handles applicable processing and projects without duplicating ledgers.

| Discipline ID | Discipline | Candidate governing skills | Occupation references | Product scope | Potential buyer | Cumulative recipe allocation BP / SL / DZ |
|---|---|---|---|---|---|---|
| CRD-01 | Carpentry and woodworking | Construction / Crafting | O-145, O-161, O-167 | Crates, handles, shelving | Ironfield; Cindrix | 5 / 12 / 32 |
| CRD-02 | Blacksmithing | Crafting / Mechanics | O-154, O-166 | Hooks, hinges, hand tools | Ironfield | 4 / 10 / 35 |
| CRD-03 | Metalworking and fabrication | Mechanics / Crafting | O-150, O-164, O-169 | Brackets, frames, hardware | Ironfield | 4 / 12 / 30 |
| CRD-04 | Leatherworking | Crafting | O-157, O-173 | Belts, pouches, straps | Ridgeline; Sentinel | 3 / 8 / 24 |
| CRD-05 | Sewing and textiles | Crafting / Construction | O-156, O-165 | Bags, clothing, patches | Cindrix; Ridgeline; Sentinel | 4 / 12 / 30 |
| CRD-06 | Electronics | Electronics | O-109, O-117, O-120 | Cable organizers, cases, device repair | CircuitPoint | 3 / 10 / 20 |
| CRD-07 | Mechanical repair | Mechanics | O-149, O-159, O-160, O-163, O-176 | Tool servicing, replacement assemblies | Ironfield | 3 / 12 / 28 |
| CRD-08 | Automotive repair | Mechanics | O-148 | Vehicle servicing, component restoration | Ironfield | 2 / 8 / 20 |
| CRD-09 | Cooking and food production | Crafting | O-291, O-292, O-293, O-318, O-319, O-329, O-330, O-331, O-332 | Meals, baked goods, preserved foods | Harvest; Cindrix Fresh | 5 / 14 / 36 |
| CRD-10 | Brewing and fermentation | Crafting / Science | O-291, O-319, O-332 | Fermented foods and beverages | Harvest; Cindrix Fresh | 2 / 5 / 15 |
| CRD-11 | Agriculture and horticulture | Agriculture | O-201, O-205, O-212, O-218, O-219 | Seeds, seedlings, produce | Harvest | 4 / 10 / 30 |
| CRD-12 | Animal husbandry | Animal Husbandry | O-202, O-204, O-213, O-220, O-222 | Animal products, livestock care | Harvest | 2 / 6 / 22 |
| CRD-13 | Pottery and ceramics | Crafting | O-172 | Containers, dishes, tiles | Cindrix; Harvest | 2 / 5 / 18 |
| CRD-14 | Soap and candle making | Crafting | O-344 | Hygiene goods, candles | Cindrix; Harvest | 2 / 6 / 16 |
| CRD-15 | Construction and masonry | Construction | O-152, O-168 | Bricks, building components | Ironfield | 3 / 8 / 24 |
| CRD-16 | Basketry and cordage | Crafting | O-344 | Baskets, woven goods, cordage | Harvest; Ridgeline | 2 / 6 / 12 |
| CRD-17 | General handicrafts | Crafting | O-344 | Household accessories | Cindrix | 0 / 6 / 8 |

Targets: 50 contemporary, 150 Signal Lost, 400 Dead Zone cumulative recipe records; 100 and 250 additional records respectively. Era feasibility is contextual, not automatic inheritance of modern supply chains. Allocations are editorial planning estimates, not quotas for new skills.

## Era progression
- Core: small specialist-oriented chapter; ordinary tools/materials, time, competency and one uncertain completion check. Personal crafting, maintenance, repair, commissions and supplier contracts. Routine feasible work needs no roll. No detailed production chains required.
- Signal Lost: salvage, shortages, substitute materials, refurbishment, local workshops and disrupted corporate contracts; existing F18 local quotes and F20 stock constraints.
- Dead Zone: full post-collapse crafting supplement, traditional and low-power workshops, material processing, apprenticeships, production chains, settlement industries and regional merchant trade. Corporate survival remains undecided per corporate guide.

## Equipment and repair mapping
Candidate durability and repairability ratings 1–5 for applicable durable items; separate current functional condition, commercial condition and performance. Durability only affects explicit significant wear events, not routine skill bonuses. Repairability informs declared project feasibility, tools, labor and parts; no universal repair discount. Quality 1–5 and complexity 1–5 are optional proposed descriptors, not automatic bonuses. Consumables may have null ratings. Existing usable/degraded/unusable rules preserved. Numerical reliability target and modifier proposal require explicit calibration; no automatic wear checks after every use. Repair updates existing instance; salvage consumes or retires source once and credits declared recovered materials once.

## Supplier contracts
Potential buyers are proposals, not guaranteed buyers. Corporate supplier portal is future standalone marketplace feature. Contract ID, buyer, supplier, approved recipe/output, quantity, unit payment, minimum acceptance criteria, delivery location/deadline, materials responsibility, inspection, rejection/rework terms, payment timing and status. Use F18 quotes, consent and integer currency; no guaranteed demand or automatic retail-price resale. F21 project reserves materials and labor; delivery transfers accepted goods once; payment occurs once on agreed terms. Means mode uses GM adjudication instead of cash ledger. Gross margin = accepted revenue minus materials, freight, fees and other declared costs; labor opportunity cost and overhead separately recorded. SL contracts require functioning local buyer; DZ local barter or scrip, no universal USD rate.

## Recipe record and dependencies
Stable recipe ID/version, discipline, era feasibility, output EQ/SKU or material ID and quantity/unit, competency IDs and minimum levels, tools, workspace, input lots/quantities, substitutions, labor hours, minimum elapsed time, capacity, difficulty, quality criteria, failure/rework and waste, repair target if applicable. Use F21 project state machine. No real-world hazardous fabrication instructions. New materials require stable IDs; no free conversion of retail packages into ration units. F17 owns stock and condition; F18 owns quotes/payment; F20 owns resources; F22 owns facility capacity; F24 owns world availability; F36 owns tests. 

## Work sequence
1. Resolve actual competency IDs and prerequisite/qualification gates for all 17 disciplines; audit adjacent occupation routes and missing coverage before adding any competency.
2. Define material/component schema and map existing EQ records; identify missing safe household goods and workshop inputs without duplicating SKUs.
3. Calibrate durability/repairability and repair project requirements; classify all applicable equipment and reconcile product variants.
4. Author 50 Core recipes and supplier acceptance profiles; validate input/output units, costs, labor and non-guaranteed margins.
5. Add 100 SL recipes and 250 DZ recipes; check era feasibility, substitutions, salvage yields and facility constraints.
6. Validate cross-system transactions, project interruptions, repair identity, stock conservation, supplier rejection and settlement capacity; record Claude-assisted tests separately from human playtests.
7. Integrate Core, Signal Lost, Dead Zone and Equipment/Survival compendiums; publication integration remains pending.

Open decisions: exact competency mappings, durability calibration, material catalogue, actual recipes and prices, supplier acceptance thresholds, corporate survival, and publication chapter placement. No recipes or new mechanical bonuses are authorized by this mapping alone.


---

## Crafting disciplines and material lots — Proposed

- **Status** — proposed content; no new mechanics or prices

### Units

- **Oz** — mass ounce; 16 oz = 1 lb
- **Fl oz** — US fluid ounce; never convert to mass without explicit supported conversion
- **Count** — whole item; package conversion must be explicit

### Disciplines

#### CRD-01 · Carpentry and woodworking

- **ID** — CRD-01
- **Name** — Carpentry and woodworking
- **Scope** — Product woodworking distinct from structural assembly.

##### Competencies

| ID | Name |
|---|---|
| G-055 | Woodworking |
| G-041 | Carpentry |
| G-048 | Hand tool use |
| G-058 | Adhesives and fastening |
| DZ-G-091 | Manual sawmilling |

##### Equipment refs

| ID | Name |
|---|---|
| TL-0014 | Hardline Tools 25 ft tape measure |
| TL-0016 | Hardline Tools 12-inch combination square |
| TL-0017 | Hardline Tools 24-inch bar clamp |
| TL-0020 | Hardline Tools 1-inch wood chisel set |
| TL-0022 | Hardline Tools 18-inch hand saw |
| EQ-029 | Claw hammer |
| EQ-030 | Hand saw |

#### CRD-02 · Blacksmithing

- **ID** — CRD-02
- **Name** — Blacksmithing
- **Scope** — Forge and suitable supervised facility required separately; nonweapon scope.

##### Competencies

| ID | Name |
|---|---|
| G-052 | Blacksmithing fundamentals |
| G-051 | Metalworking fundamentals |
| G-060 | Workshop safety |
| DZ-G-029 | Hand tool manufacturing |

##### Equipment refs

| ID | Name |
|---|---|
| TL-0003 | Hardline Tools 16 oz ball-peen hammer |
| TL-0018 | Hardline Tools 6-inch bench vise |
| TL-0019 | Hardline Tools 12-inch flat file |

#### CRD-03 · Metalworking and fabrication

- **ID** — CRD-03
- **Name** — Metalworking and fabrication
- **Scope** — Welding only when appropriate facility and qualification established; no operational instructions.

##### Competencies

| ID | Name |
|---|---|
| G-051 | Metalworking fundamentals |
| G-054 | Sheet metal fabrication |
| G-053 | Welding fundamentals |
| G-060 | Workshop safety |

##### Equipment refs

| ID | Name |
|---|---|
| TL-0018 | Hardline Tools 6-inch bench vise |
| TL-0019 | Hardline Tools 12-inch flat file |
| TL-0023 | Hardline Tools 12-inch hacksaw frame |
| TL-0034 | Forgewell portable welding machine |
| TL-0035 | Forgewell welding helmet |
| TL-0036 | Forgewell steel welding clamp set |

#### CRD-04 · Leatherworking

- **ID** — CRD-04
- **Name** — Leatherworking
- **Scope** — Leather-specific hand tools/patterns not established by field sewing kit alone.

##### Competencies

| ID | Name |
|---|---|
| G-057 | Leatherworking |
| DZ-G-037 | Traditional tanning |
| DZ-G-016 | Working animal harness maintenance |

##### Equipment refs

| ID | Name |
|---|---|
| TL-0074 | Trailforge field sewing repair kit |
| TL-0024 | Hardline Tools 6-inch utility knife |

#### CRD-05 · Sewing and textiles

- **ID** — CRD-05
- **Name** — Sewing and textiles
- **Scope** — Core repair scope; garment manufacture needs appropriate specialty.

##### Competencies

| ID | Name |
|---|---|
| G-056 | Sewing and textile repair |
| DZ-G-034 | Hand spinning |
| DZ-G-035 | Hand weaving |
| DZ-G-038 | Clothing manufacture |

##### Equipment refs

| ID | Name |
|---|---|
| TL-0074 | Trailforge field sewing repair kit |
| TL-0024 | Hardline Tools 6-inch utility knife |

#### CRD-06 · Electronics

- **ID** — CRD-06
- **Name** — Electronics
- **Scope** — Low-risk external accessory or de-energized service only; conceptual knowledge not repair qualification.

##### Competencies

| ID | Name |
|---|---|
| G-071 | Electrical fundamentals |
| G-075 | Electrical troubleshooting fundamentals |
| G-072 | Battery systems |

##### Equipment refs

| ID | Name |
|---|---|
| TL-0079 | Voltaris Technologies 32-bit precision driver kit |
| TL-0080 | Voltaris Technologies plastic spudger set |
| TL-0083 | Voltaris Technologies digital multimeter |
| TL-0088 | Voltaris Technologies 24-inch ESD work mat |
| TL-0092 | Voltaris Technologies precision tweezer set |

#### CRD-07 · Mechanical repair

- **ID** — CRD-07
- **Name** — Mechanical repair
- **Scope** — Select actual fault/task specialty; inventory skill not repair qualification.

##### Competencies

| ID | Name |
|---|---|
| G-064 | Mechanical troubleshooting |
| G-067 | Lubrication and bearings |
| G-059 | Small appliance repair |
| G-062 | Small engine maintenance |
| G-068 | Bicycle maintenance |
| G-070 | Spare parts management |
| G-197 | Consumer product repair |

##### Equipment refs

| ID | Name |
|---|---|
| EQ-053 | Toolbox (full set) |
| TL-0011 | Hardline Tools 14-piece combination wrench set |
| TL-0012 | Hardline Tools 40-piece socket and ratchet set |
| TL-0018 | Hardline Tools 6-inch bench vise |

#### CRD-08 · Automotive repair

- **ID** — CRD-08
- **Name** — Automotive repair
- **Scope** — Routine servicing and non-safety-critical tasks; vehicle-specific parts and authorized facility.

##### Competencies

| ID | Name |
|---|---|
| G-061 | Automotive maintenance |
| G-064 | Mechanical troubleshooting |
| G-067 | Lubrication and bearings |

##### Equipment refs

| ID | Name |
|---|---|
| TL-0012 | Hardline Tools 40-piece socket and ratchet set |
| TL-0013 | Hardline Tools 1/2-inch torque wrench |
| TL-0046 | Axleford OBD-II diagnostic scanner |
| TL-0048 | Axleford oil filter wrench set |

#### CRD-09 · Cooking and food production

- **ID** — CRD-09
- **Name** — Cooking and food production
- **Scope** — Food safety gate where appropriate; fictional resource results not preservation instructions.

##### Competencies

| ID | Name |
|---|---|
| G-001 | Culinary fundamentals |
| G-002 | Baking |
| G-003 | Food safety |
| G-005 | Food preservation |
| G-006 | Butchery and meat preparation |
| G-008 | Bulk meal preparation |
| DZ-G-085 | Food dehydration systems |
| DZ-G-012 | Traditional dairying |

##### Equipment refs

| ID | Name |
|---|---|
| EQ-076 | Cookset |
| EQ-126 | Food dehydrator |
| EQ-127 | Canning and preserving kit |
| TL-0065 | Hearthroot canning jar lifter and funnel kit |

#### CRD-10 · Brewing and fermentation

- **ID** — CRD-10
- **Name** — Brewing and fermentation
- **Scope** — Use food fermentation only; G-005 supports preservation, not automatic fermentation proficiency.

##### Competencies

| ID | Name |
|---|---|
| DZ-G-007 | Traditional fermentation |
| G-003 | Food safety |
| G-005 | Food preservation |

##### Equipment refs

| ID | Name |
|---|---|
| EQ-127 | Canning and preserving kit |

#### CRD-11 · Agriculture and horticulture

- **ID** — CRD-11
- **Name** — Agriculture and horticulture
- **Scope** — F20 crop production, F21 only applicable processing; seeds are inputs, not instant harvest.

##### Competencies

| ID | Name |
|---|---|
| G-011 | Vegetable gardening |
| G-012 | Field crop cultivation |
| G-013 | Soil management |
| G-014 | Plant propagation |
| G-015 | Plant pest management |
| G-016 | Orchard management |
| G-017 | Greenhouse cultivation |
| G-199 | Community gardening |
| DZ-G-001 | Seed saving and seed banking |
| DZ-G-002 | Crop rotation and intercropping |

##### Equipment refs

| ID | Name |
|---|---|
| EQ-089 | Seed packet set |
| EQ-120 | Hand tool set (garden) |
| TL-0051 | Hearthroot round-point shovel |
| TL-0053 | Hearthroot garden hoe |
| TL-0056 | Hearthroot 8-inch pruning shears |
| TL-0062 | Hearthroot soil moisture and pH tester |

#### CRD-12 · Animal husbandry

- **ID** — CRD-12
- **Name** — Animal husbandry
- **Scope** — F20 animal production; species-specific feed, actual animals, time; no universal yield.

##### Competencies

| ID | Name |
|---|---|
| G-018 | Poultry keeping |
| G-019 | Livestock care |
| G-020 | Beekeeping |
| DZ-G-009 | Livestock breeding management |
| DZ-G-010 | Pasture and forage management |
| DZ-G-012 | Traditional dairying |
| DZ-G-013 | Small-scale hatchery management |
| DZ-G-014 | Animal feed production |
| DZ-G-015 | Herd health observation |

##### Equipment refs

| ID | Name |
|---|---|
| EQ-124 | Livestock feed (bag) |
| TL-0066 | Hearthroot 12-inch livestock hoof trimmer |

#### CRD-13 · Pottery and ceramics

- **ID** — CRD-13
- **Name** — Pottery and ceramics
- **Scope** — Workbench insufficient without proper pottery tools and facility.

##### Competencies

| ID | Name |
|---|---|
| DZ-G-027 | Ceramics and pottery |
| DZ-G-093 | Clay resource assessment |
| DZ-G-028 | Brick and tile making |

##### Equipment refs

| ID | Name |
|---|---|
| TL-0037 | Forgewell 48-inch portable workbench |

#### CRD-14 · Soap and candle making

- **ID** — CRD-14
- **Name** — Soap and candle making
- **Scope** — Soap specialty DZ-G-096 also governs prepared-wax candle work (D10, 2026-12-07, proposed); G-003 is not soap/candle qualification; only safe prepared-base project proposals.

##### Competencies

| ID | Name |
|---|---|
| DZ-G-096 | Traditional soap making |
| G-060 | Workshop safety |

##### Equipment refs

| ID | Name |
|---|---|
| TL-0037 | Forgewell 48-inch portable workbench |

#### CRD-15 · Construction and masonry

- **ID** — CRD-15
- **Name** — Construction and masonry
- **Scope** — F22 construction authority; F21 component projects only.

##### Competencies

| ID | Name |
|---|---|
| G-041 | Carpentry |
| G-042 | Masonry |
| G-045 | Painting and finishing |
| G-046 | Insulation and weatherproofing |
| G-050 | Site measurement |
| DZ-G-028 | Brick and tile making |
| DZ-G-050 | Earthen construction |
| DZ-G-051 | Dry stone construction |

##### Equipment refs

| ID | Name |
|---|---|
| TL-0002 | Hardline Tools 24 oz framing hammer |
| TL-0014 | Hardline Tools 25 ft tape measure |
| TL-0015 | Hardline Tools 48-inch box level |
| TL-0016 | Hardline Tools 12-inch combination square |

#### CRD-16 · Basketry and cordage

- **ID** — CRD-16
- **Name** — Basketry and cordage
- **Scope** — Rope repair and assembly distinct from manufacture; no safety rating inferred.

##### Competencies

| ID | Name |
|---|---|
| DZ-G-031 | Basketry |
| DZ-G-030 | Traditional rope making |
| DZ-G-094 | Natural fiber cordage production |
| SL-G-003 | Ropework and knotcraft |

##### Equipment refs

| ID | Name |
|---|---|
| EQ-045 | Rope 15 m |
| TL-0075 | Trailforge camp cordage repair kit |

#### CRD-17 · General handicrafts

- **ID** — CRD-17
- **Name** — General handicrafts
- **Scope** — Task-specific competency, no blanket craft permission.

##### Competencies

| ID | Name |
|---|---|
| G-048 | Hand tool use |
| G-055 | Woodworking |
| G-057 | Leatherworking |
| G-056 | Sewing and textile repair |
| G-058 | Adhesives and fastening |
| DZ-G-039 | Paper making |

##### Equipment refs

| ID | Name |
|---|---|
| TL-0017 | Hardline Tools 24-inch bar clamp |
| TL-0024 | Hardline Tools 6-inch utility knife |
| TL-0074 | Trailforge field sewing repair kit |

### Materials

| ID | Name | Family | Unit | Status | Availability | Lot required | Availability category | Availability basis |
|---|---|---|---|---|---|---|---|---|
| MAT-001 | Untreated softwood stock | Wood | oz | proposed | C/C | Yes | durable_general | R11 category rule (proposed); replaces the placeholder 'contextual GM-established; no fixed era stock' |
| MAT-002 | Untreated hardwood stock | Wood | oz | proposed | C/C | Yes | durable_general | R11 category rule (proposed); replaces the placeholder 'contextual GM-established; no fixed era stock' |
| MAT-003 | Plywood stock | Wood | oz | proposed | C/C | Yes | durable_general | R11 category rule (proposed); replaces the placeholder 'contextual GM-established; no fixed era stock' |
| MAT-004 | Wood offcuts | Wood | oz | proposed | C/C | Yes | durable_general | R11 category rule (proposed); replaces the placeholder 'contextual GM-established; no fixed era stock' |
| MAT-005 | Wood dowel stock | Wood | oz | proposed | C/C | Yes | durable_general | R11 category rule (proposed); replaces the placeholder 'contextual GM-established; no fixed era stock' |
| MAT-006 | Mild steel stock | Metal | oz | proposed | C/C | Yes | durable_general | R11 category rule (proposed); replaces the placeholder 'contextual GM-established; no fixed era stock' |
| MAT-007 | Steel sheet stock | Metal | oz | proposed | C/C | Yes | durable_general | R11 category rule (proposed); replaces the placeholder 'contextual GM-established; no fixed era stock' |
| MAT-008 | Aluminum stock | Metal | oz | proposed | C/C | Yes | durable_general | R11 category rule (proposed); replaces the placeholder 'contextual GM-established; no fixed era stock' |
| MAT-009 | Aluminum sheet stock | Metal | oz | proposed | C/C | Yes | durable_general | R11 category rule (proposed); replaces the placeholder 'contextual GM-established; no fixed era stock' |
| MAT-010 | Copper stock | Metal | oz | proposed | C/C | Yes | durable_general | R11 category rule (proposed); replaces the placeholder 'contextual GM-established; no fixed era stock' |
| MAT-011 | Compatible sorted metal scrap | Metal | oz | proposed | C/C | Yes | durable_general | R11 category rule (proposed); replaces the placeholder 'contextual GM-established; no fixed era stock' |
| MAT-012 | Wood screw | Hardware | count | proposed | C/C | Yes | durable_general | R11 category rule (proposed); replaces the placeholder 'contextual GM-established; no fixed era stock' |
| MAT-013 | Machine screw | Hardware | count | proposed | C/C | Yes | durable_general | R11 category rule (proposed); replaces the placeholder 'contextual GM-established; no fixed era stock' |
| MAT-014 | Nut | Hardware | count | proposed | C/C | Yes | durable_general | R11 category rule (proposed); replaces the placeholder 'contextual GM-established; no fixed era stock' |
| MAT-015 | Washer | Hardware | count | proposed | C/C | Yes | durable_general | R11 category rule (proposed); replaces the placeholder 'contextual GM-established; no fixed era stock' |
| MAT-016 | Nail | Hardware | count | proposed | C/C | Yes | durable_general | R11 category rule (proposed); replaces the placeholder 'contextual GM-established; no fixed era stock' |
| MAT-017 | Rivet | Hardware | count | proposed | C/C | Yes | durable_general | R11 category rule (proposed); replaces the placeholder 'contextual GM-established; no fixed era stock' |
| MAT-018 | Hinge | Hardware | count | proposed | C/C | Yes | durable_general | R11 category rule (proposed); replaces the placeholder 'contextual GM-established; no fixed era stock' |
| MAT-019 | Bracket | Hardware | count | proposed | C/C | Yes | durable_general | R11 category rule (proposed); replaces the placeholder 'contextual GM-established; no fixed era stock' |
| MAT-020 | Compatible bearing | Hardware | count | proposed | C/C | Yes | durable_general | R11 category rule (proposed); replaces the placeholder 'contextual GM-established; no fixed era stock' |
| MAT-021 | Compatible replacement fastener | Hardware | count | proposed | C/C | Yes | durable_general | R11 category rule (proposed); replaces the placeholder 'contextual GM-established; no fixed era stock' |
| MAT-022 | Woven cotton cloth | Textile and leather | oz | proposed | C/C | Yes | durable_general | R11 category rule (proposed); replaces the placeholder 'contextual GM-established; no fixed era stock' |
| MAT-023 | Heavy canvas cloth | Textile and leather | oz | proposed | C/C | Yes | durable_general | R11 category rule (proposed); replaces the placeholder 'contextual GM-established; no fixed era stock' |
| MAT-024 | Wool fabric | Textile and leather | oz | proposed | C/C | Yes | durable_general | R11 category rule (proposed); replaces the placeholder 'contextual GM-established; no fixed era stock' |
| MAT-025 | Synthetic fabric | Textile and leather | oz | proposed | C/C | Yes | durable_general | R11 category rule (proposed); replaces the placeholder 'contextual GM-established; no fixed era stock' |
| MAT-026 | Prepared leather stock | Textile and leather | oz | proposed | C/C | Yes | durable_general | R11 category rule (proposed); replaces the placeholder 'contextual GM-established; no fixed era stock' |
| MAT-027 | Textile offcuts | Textile and leather | oz | proposed | C/C | Yes | durable_general | R11 category rule (proposed); replaces the placeholder 'contextual GM-established; no fixed era stock' |
| MAT-028 | Sewing thread | Textile and leather | oz | proposed | C/C | Yes | durable_general | R11 category rule (proposed); replaces the placeholder 'contextual GM-established; no fixed era stock' |
| MAT-029 | Prepared natural fiber | Textile and leather | oz | proposed | C/C | Yes | durable_general | R11 category rule (proposed); replaces the placeholder 'contextual GM-established; no fixed era stock' |
| MAT-030 | Yarn | Textile and leather | oz | proposed | C/C | Yes | durable_general | R11 category rule (proposed); replaces the placeholder 'contextual GM-established; no fixed era stock' |
| MAT-031 | Prepared basketry reed | Textile and leather | oz | proposed | C/C | Yes | durable_general | R11 category rule (proposed); replaces the placeholder 'contextual GM-established; no fixed era stock' |
| MAT-032 | Compatible prepared wood adhesive | Adhesives and finish | oz | proposed | C/C | Yes | durable_general | R11 category rule (proposed); replaces the placeholder 'contextual GM-established; no fixed era stock' |
| MAT-033 | Compatible prepared general adhesive | Adhesives and finish | oz | proposed | C/C | Yes | durable_general | R11 category rule (proposed); replaces the placeholder 'contextual GM-established; no fixed era stock' |
| MAT-034 | Prepared surface finish | Adhesives and finish | oz | proposed | C/C | Yes | durable_general | R11 category rule (proposed); replaces the placeholder 'contextual GM-established; no fixed era stock' |
| MAT-035 | Prepared paint | Adhesives and finish | oz | proposed | C/C | Yes | durable_general | R11 category rule (proposed); replaces the placeholder 'contextual GM-established; no fixed era stock' |
| MAT-036 | Prepared soap base | Adhesives and finish | oz | proposed | C/C | Yes | durable_general | R11 category rule (proposed); replaces the placeholder 'contextual GM-established; no fixed era stock' |
| MAT-037 | Prepared candle wax | Adhesives and finish | oz | proposed | C/C | Yes | durable_general | R11 category rule (proposed); replaces the placeholder 'contextual GM-established; no fixed era stock' |
| MAT-038 | Compatible external enclosure | Electronics and service parts | count | proposed | C/Ra | Yes | specialist_power | R11 category rule (proposed); replaces the placeholder 'contextual GM-established; no fixed era stock' |
| MAT-039 | Compatible replacement connector | Electronics and service parts | count | proposed | C/Ra | Yes | specialist_power | R11 category rule (proposed); replaces the placeholder 'contextual GM-established; no fixed era stock' |
| MAT-040 | Compatible detachable cable | Electronics and service parts | count | proposed | C/Ra | Yes | specialist_power | R11 category rule (proposed); replaces the placeholder 'contextual GM-established; no fixed era stock' |
| MAT-041 | Compatible service replacement module | Electronics and service parts | count | proposed | C/Ra | Yes | specialist_power | R11 category rule (proposed); replaces the placeholder 'contextual GM-established; no fixed era stock' |
| MAT-042 | Compatible filter element | Electronics and service parts | count | proposed | C/Ra | Yes | specialist_power | R11 category rule (proposed); replaces the placeholder 'contextual GM-established; no fixed era stock' |
| MAT-043 | Compatible gasket | Electronics and service parts | count | proposed | C/Ra | Yes | specialist_power | R11 category rule (proposed); replaces the placeholder 'contextual GM-established; no fixed era stock' |
| MAT-044 | Compatible drive belt | Electronics and service parts | count | proposed | C/Ra | Yes | specialist_power | R11 category rule (proposed); replaces the placeholder 'contextual GM-established; no fixed era stock' |
| MAT-045 | Compatible noncritical replacement part | Electronics and service parts | count | proposed | C/Ra | Yes | specialist_power | R11 category rule (proposed); replaces the placeholder 'contextual GM-established; no fixed era stock' |
| MAT-046 | Prepared clay stock | Masonry and ceramics | oz | proposed | C/C | Yes | durable_general | R11 category rule (proposed); replaces the placeholder 'contextual GM-established; no fixed era stock' |
| MAT-047 | Sand stock | Masonry and ceramics | oz | proposed | C/C | Yes | durable_general | R11 category rule (proposed); replaces the placeholder 'contextual GM-established; no fixed era stock' |
| MAT-048 | Gravel stock | Masonry and ceramics | oz | proposed | C/C | Yes | durable_general | R11 category rule (proposed); replaces the placeholder 'contextual GM-established; no fixed era stock' |
| MAT-049 | Prepared mortar material | Masonry and ceramics | oz | proposed | C/C | Yes | durable_general | R11 category rule (proposed); replaces the placeholder 'contextual GM-established; no fixed era stock' |
| MAT-050 | Stone stock | Masonry and ceramics | oz | proposed | C/C | Yes | durable_general | R11 category rule (proposed); replaces the placeholder 'contextual GM-established; no fixed era stock' |
| MAT-051 | Prepared ceramic glaze | Masonry and ceramics | oz | proposed | C/C | Yes | durable_general | R11 category rule (proposed); replaces the placeholder 'contextual GM-established; no fixed era stock' |
| MAT-052 | Grain | Food and processing | oz | proposed | C/C | Yes | durable_general | R11 category rule (proposed); replaces the placeholder 'contextual GM-established; no fixed era stock' |
| MAT-053 | Flour | Food and processing | oz | proposed | C/C | Yes | durable_general | R11 category rule (proposed); replaces the placeholder 'contextual GM-established; no fixed era stock' |
| MAT-054 | Dried beans | Food and processing | oz | proposed | C/C | Yes | durable_general | R11 category rule (proposed); replaces the placeholder 'contextual GM-established; no fixed era stock' |
| MAT-055 | Fresh produce | Food and processing | oz | proposed | C/Ra | Yes | cold_chain | R11 category rule (proposed); replaces the placeholder 'contextual GM-established; no fixed era stock' |
| MAT-056 | Prepared food ingredient | Food and processing | oz | proposed | C/C | Yes | durable_general | R11 category rule (proposed); replaces the placeholder 'contextual GM-established; no fixed era stock' |
| MAT-057 | Food-grade salt | Food and processing | oz | proposed | C/C | Yes | durable_general | R11 category rule (proposed); replaces the placeholder 'contextual GM-established; no fixed era stock' |
| MAT-058 | Food-grade sugar | Food and processing | oz | proposed | C/C | Yes | durable_general | R11 category rule (proposed); replaces the placeholder 'contextual GM-established; no fixed era stock' |
| MAT-059 | Cooking oil | Food and processing | oz | proposed | C/C | Yes | durable_general | R11 category rule (proposed); replaces the placeholder 'contextual GM-established; no fixed era stock' |
| MAT-060 | Milk | Food and processing | oz | proposed | C/Ra | Yes | cold_chain | R11 category rule (proposed); replaces the placeholder 'contextual GM-established; no fixed era stock' |
| MAT-061 | Egg contents | Food and processing | oz | proposed | C/Ra | Yes | cold_chain | R11 category rule (proposed); replaces the placeholder 'contextual GM-established; no fixed era stock' |
| MAT-062 | Prepared food fermentation starter | Food and processing | oz | proposed | C/Ra | Yes | cold_chain | R11 category rule (proposed); replaces the placeholder 'contextual GM-established; no fixed era stock' |
| MAT-063 | Food-grade empty container | Food and garden containers | count | proposed | C/C | Yes | durable_general | R11 category rule (proposed); replaces the placeholder 'contextual GM-established; no fixed era stock' |
| MAT-064 | Compatible container lid | Food and garden containers | count | proposed | C/C | Yes | durable_general | R11 category rule (proposed); replaces the placeholder 'contextual GM-established; no fixed era stock' |
| MAT-065 | Planting pot | Food and garden containers | count | proposed | C/C | Yes | durable_general | R11 category rule (proposed); replaces the placeholder 'contextual GM-established; no fixed era stock' |
| MAT-066 | Seedling tray cell | Food and garden containers | count | proposed | C/C | Yes | durable_general | R11 category rule (proposed); replaces the placeholder 'contextual GM-established; no fixed era stock' |
| MAT-067 | Seed packet | Food and garden containers | count | proposed | C/C | Yes | durable_general | R11 category rule (proposed); replaces the placeholder 'contextual GM-established; no fixed era stock' |
| MAT-068 | Viable seed | Food and garden containers | count | proposed | C/C | Yes | durable_general | R11 category rule (proposed); replaces the placeholder 'contextual GM-established; no fixed era stock' |
| MAT-069 | Seedling | Food and garden containers | count | proposed | C/Ra | Yes | cold_chain | R11 category rule (proposed); replaces the placeholder 'contextual GM-established; no fixed era stock' |
| MAT-070 | Growing medium | Agriculture and husbandry | oz | proposed | C/C | Yes | durable_general | R11 category rule (proposed); replaces the placeholder 'contextual GM-established; no fixed era stock' |
| MAT-071 | Mature compost | Agriculture and husbandry | oz | proposed | C/C | Yes | durable_general | R11 category rule (proposed); replaces the placeholder 'contextual GM-established; no fixed era stock' |
| MAT-072 | Mulch | Agriculture and husbandry | oz | proposed | C/C | Yes | durable_general | R11 category rule (proposed); replaces the placeholder 'contextual GM-established; no fixed era stock' |
| MAT-073 | Suitable animal feed | Agriculture and husbandry | oz | proposed | C/C | Yes | durable_general | R11 category rule (proposed); replaces the placeholder 'contextual GM-established; no fixed era stock' |
| MAT-074 | Suitable animal bedding | Agriculture and husbandry | oz | proposed | C/C | Yes | durable_general | R11 category rule (proposed); replaces the placeholder 'contextual GM-established; no fixed era stock' |
| MAT-075 | Harvested forage | Agriculture and husbandry | oz | proposed | C/Ra | Yes | cold_chain | R11 category rule (proposed); replaces the placeholder 'contextual GM-established; no fixed era stock' |
| MAT-076 | Potable water | Water and liquid service inputs | fl_oz | proposed | C/C | Yes | durable_general | R11 category rule (proposed); replaces the placeholder 'contextual GM-established; no fixed era stock' |
| MAT-077 | Nonpotable process water | Water and liquid service inputs | fl_oz | proposed | C/C | Yes | durable_general | R11 category rule (proposed); replaces the placeholder 'contextual GM-established; no fixed era stock' |
| MAT-078 | Compatible service lubricant | Water and liquid service inputs | fl_oz | proposed | C/C | Yes | durable_general | R11 category rule (proposed); replaces the placeholder 'contextual GM-established; no fixed era stock' |
| MAT-079 | Compatible cleaning solution | Water and liquid service inputs | fl_oz | proposed | C/C | Yes | durable_general | R11 category rule (proposed); replaces the placeholder 'contextual GM-established; no fixed era stock' |
| MAT-080 | Compatible abrasive sheet | Miscellaneous workshop | count | proposed | C/C | Yes | durable_general | R11 category rule (proposed); replaces the placeholder 'contextual GM-established; no fixed era stock' |
| MAT-081 | Compatible sanding pad | Miscellaneous workshop | count | proposed | C/C | Yes | durable_general | R11 category rule (proposed); replaces the placeholder 'contextual GM-established; no fixed era stock' |
| MAT-082 | Compatible cleaning cloth | Miscellaneous workshop | count | proposed | C/C | Yes | durable_general | R11 category rule (proposed); replaces the placeholder 'contextual GM-established; no fixed era stock' |
| MAT-083 | Compatible replacement tool handle | Miscellaneous workshop | count | proposed | C/C | Yes | durable_general | R11 category rule (proposed); replaces the placeholder 'contextual GM-established; no fixed era stock' |
| MAT-084 | Prepared wick | Miscellaneous workshop | count | proposed | C/C | Yes | durable_general | R11 category rule (proposed); replaces the placeholder 'contextual GM-established; no fixed era stock' |
| MAT-085 | Paper sheet | Miscellaneous workshop | count | proposed | C/C | Yes | durable_general | R11 category rule (proposed); replaces the placeholder 'contextual GM-established; no fixed era stock' |


---

## Container and package crosswalk — Proposed

- **Status** — proposed crosswalk; no inventory or price changes
- **Source count** — 945
- **Unmapped policy** — All other listings remain existing equipment/products; no automatic material conversion. A verified quantity, unit, condition, actual lot and compatibility are required before transfer or consumption. No duplicate stock, no gross package mass as net ingredient mass.
- **Unconditional consumable conversions** — None

### Conditional container references

| Sku | Archetype | Material | Quantity | Unit | Status | Condition | Price cents | Price scope |
|---|---|---|---|---|---|---|---|---|
| SKU-0285 | EQ-072 | MAT-063 | 1 | count | conditional | verify actual food-contact suitability, clean condition and compatible intended use; reusable equipment remains the same F17 instance; no extra lot created | 1299 | existing whole container quote, not a new generic material price |
| SKU-0286 | EQ-072 | MAT-063 | 1 | count | conditional | verify actual food-contact suitability, clean condition and compatible intended use; reusable equipment remains the same F17 instance; no extra lot created | 1899 | existing whole container quote, not a new generic material price |
| SKU-0287 | EQ-072 | MAT-063 | 1 | count | conditional | verify actual food-contact suitability, clean condition and compatible intended use; reusable equipment remains the same F17 instance; no extra lot created | 2599 | existing whole container quote, not a new generic material price |
| SKU-0288 | EQ-072 | MAT-063 | 1 | count | conditional | verify actual food-contact suitability, clean condition and compatible intended use; reusable equipment remains the same F17 instance; no extra lot created | 3199 | existing whole container quote, not a new generic material price |
| SKU-0289 | EQ-073 | MAT-063 | 1 | count | conditional | verify actual food-contact suitability, clean condition and compatible intended use; reusable equipment remains the same F17 instance; no extra lot created | 1699 | existing whole container quote, not a new generic material price |
| SKU-0290 | EQ-073 | MAT-063 | 1 | count | conditional | verify actual food-contact suitability, clean condition and compatible intended use; reusable equipment remains the same F17 instance; no extra lot created | 2199 | existing whole container quote, not a new generic material price |
| SKU-0291 | EQ-073 | MAT-063 | 1 | count | conditional | verify actual food-contact suitability, clean condition and compatible intended use; reusable equipment remains the same F17 instance; no extra lot created | 2799 | existing whole container quote, not a new generic material price |
| SKU-0292 | EQ-073 | MAT-063 | 1 | count | conditional | verify actual food-contact suitability, clean condition and compatible intended use; reusable equipment remains the same F17 instance; no extra lot created | 3299 | existing whole container quote, not a new generic material price |
| SKU-EQ-072 | EQ-072 | MAT-063 | 1 | count | conditional | verify actual food-contact suitability, clean condition and compatible intended use; reusable equipment remains the same F17 instance; no extra lot created | 2250 | existing whole container quote, not a new generic material price |
| SKU-EQ-073 | EQ-073 | MAT-063 | 1 | count | conditional | verify actual food-contact suitability, clean condition and compatible intended use; reusable equipment remains the same F17 instance; no extra lot created | 2500 | existing whole container quote, not a new generic material price |

### Unresolved package references

| Sku | Archetype | Candidate materials | Status | Reason |
|---|---|---|---|---|
| SKU-0353 | EQ-089 | MAT-067 · MAT-068 | unresolved | Assorted seed packets: packet count and viable seed count unspecified; no mass-to-seed conversion. |
| SKU-0354 | EQ-089 | MAT-067 · MAT-068 | unresolved | Assorted seed packets: packet count and viable seed count unspecified; no mass-to-seed conversion. |
| SKU-0355 | EQ-089 | MAT-067 · MAT-068 | unresolved | Assorted seed packets: packet count and viable seed count unspecified; no mass-to-seed conversion. |
| SKU-0356 | EQ-089 | MAT-067 · MAT-068 | unresolved | Assorted seed packets: packet count and viable seed count unspecified; no mass-to-seed conversion. |
| SKU-EQ-089 | EQ-089 | MAT-067 · MAT-068 | unresolved | Assorted seed packets: packet count and viable seed count unspecified; no mass-to-seed conversion. |
| SKU-0491 | EQ-124 | MAT-073 | unresolved | One bag of livestock feed; listed package weight 800 oz does not establish net edible feed quantity or species suitability. |
| SKU-0492 | EQ-124 | MAT-073 | unresolved | One bag of livestock feed; listed package weight 800 oz does not establish net edible feed quantity or species suitability. |
| SKU-0493 | EQ-124 | MAT-073 | unresolved | One bag of livestock feed; listed package weight 800 oz does not establish net edible feed quantity or species suitability. |
| SKU-0494 | EQ-124 | MAT-073 | unresolved | One bag of livestock feed; listed package weight 800 oz does not establish net edible feed quantity or species suitability. |
| SKU-EQ-124 | EQ-124 | MAT-073 | unresolved | One bag of livestock feed; listed package weight 800 oz does not establish net edible feed quantity or species suitability. |
| SKU-0511 | EQ-129 | MAT-071 | unresolved | Bag of soil amendment; fertilizer is not interchangeable with mature compost; verify composition and net contents. |
| SKU-0512 | EQ-129 | MAT-071 | unresolved | Bag of soil amendment; fertilizer is not interchangeable with mature compost; verify composition and net contents. |
| SKU-0513 | EQ-129 | MAT-071 | unresolved | Bag of soil amendment; fertilizer is not interchangeable with mature compost; verify composition and net contents. |
| SKU-0514 | EQ-129 | MAT-071 | unresolved | Bag of soil amendment; fertilizer is not interchangeable with mature compost; verify composition and net contents. |
| SKU-EQ-129 | EQ-129 | MAT-071 | unresolved | Bag of soil amendment; fertilizer is not interchangeable with mature compost; verify composition and net contents. |
| SKU-0566 | EQ-143 | MAT-045 · MAT-021 | unresolved | Assorted repair supplies: verify contents, compatibility and quantity before allocation. |
| SKU-0567 | EQ-143 | MAT-045 · MAT-021 | unresolved | Assorted repair supplies: verify contents, compatibility and quantity before allocation. |
| SKU-0568 | EQ-143 | MAT-045 · MAT-021 | unresolved | Assorted repair supplies: verify contents, compatibility and quantity before allocation. |
| SKU-0569 | EQ-143 | MAT-045 · MAT-021 | unresolved | Assorted repair supplies: verify contents, compatibility and quantity before allocation. |
| SKU-EQ-143 | EQ-143 | MAT-045 · MAT-021 | unresolved | Assorted repair supplies: verify contents, compatibility and quantity before allocation. |
| SKU-0181 | EQ-046 | MAT-021 | unresolved | Tape roll and assorted ties; ties are not interchangeable with arbitrary fasteners; count and type unspecified. |
| SKU-0182 | EQ-046 | MAT-021 | unresolved | Tape roll and assorted ties; ties are not interchangeable with arbitrary fasteners; count and type unspecified. |
| SKU-0183 | EQ-046 | MAT-021 | unresolved | Tape roll and assorted ties; ties are not interchangeable with arbitrary fasteners; count and type unspecified. |
| SKU-0184 | EQ-046 | MAT-021 | unresolved | Tape roll and assorted ties; ties are not interchangeable with arbitrary fasteners; count and type unspecified. |
| SKU-EQ-046 | EQ-046 | MAT-021 | unresolved | Tape roll and assorted ties; ties are not interchangeable with arbitrary fasteners; count and type unspecified. |
| SKU-0309 | EQ-078 | MAT-056 | unresolved | Twelve cans explicitly listed; contents, net mass and ingredient compatibility unspecified; sealed cans not empty containers. |
| SKU-0310 | EQ-078 | MAT-056 | unresolved | Twelve cans explicitly listed; contents, net mass and ingredient compatibility unspecified; sealed cans not empty containers. |
| SKU-0311 | EQ-078 | MAT-056 | unresolved | Twelve cans explicitly listed; contents, net mass and ingredient compatibility unspecified; sealed cans not empty containers. |
| SKU-0312 | EQ-078 | MAT-056 | unresolved | Twelve cans explicitly listed; contents, net mass and ingredient compatibility unspecified; sealed cans not empty containers. |
| SKU-EQ-078 | EQ-078 | MAT-056 | unresolved | Twelve cans explicitly listed; contents, net mass and ingredient compatibility unspecified; sealed cans not empty containers. |
| SKU-0305 | EQ-077 | MAT-056 | unresolved | Ration assortment not a generic recipe ingredient or automatically convertible into ration units. |
| SKU-0306 | EQ-077 | MAT-056 | unresolved | Ration assortment not a generic recipe ingredient or automatically convertible into ration units. |
| SKU-0307 | EQ-077 | MAT-056 | unresolved | Ration assortment not a generic recipe ingredient or automatically convertible into ration units. |
| SKU-0308 | EQ-077 | MAT-056 | unresolved | Ration assortment not a generic recipe ingredient or automatically convertible into ration units. |
| SKU-EQ-077 | EQ-077 | MAT-056 | unresolved | Ration assortment not a generic recipe ingredient or automatically convertible into ration units. |
| SKU-0029 | EQ-008 | MAT-040 | unresolved | Antenna and cable kit; detachable cable type/count and suitability require verification; do not duplicate kit. |
| SKU-0030 | EQ-008 | MAT-040 | unresolved | Antenna and cable kit; detachable cable type/count and suitability require verification; do not duplicate kit. |
| SKU-0031 | EQ-008 | MAT-040 | unresolved | Antenna and cable kit; detachable cable type/count and suitability require verification; do not duplicate kit. |
| SKU-0032 | EQ-008 | MAT-040 | unresolved | Antenna and cable kit; detachable cable type/count and suitability require verification; do not duplicate kit. |
| SKU-EQ-008 | EQ-008 | MAT-040 | unresolved | Antenna and cable kit; detachable cable type/count and suitability require verification; do not duplicate kit. |
| SKU-0281 | EQ-071 | MAT-042 | unresolved | Filter device is not a replacement filter element; compatibility and removable contents require verification. |
| SKU-0282 | EQ-071 | MAT-042 | unresolved | Filter device is not a replacement filter element; compatibility and removable contents require verification. |
| SKU-0283 | EQ-071 | MAT-042 | unresolved | Filter device is not a replacement filter element; compatibility and removable contents require verification. |
| SKU-0284 | EQ-071 | MAT-042 | unresolved | Filter device is not a replacement filter element; compatibility and removable contents require verification. |
| SKU-EQ-071 | EQ-071 | MAT-042 | unresolved | Filter device is not a replacement filter element; compatibility and removable contents require verification. |
