# Attributes

## Reading the sheet — owner ruling, 2026-12-12

In Core, Signal Lost and Dead Zone, record two fields per attribute.

- **Base** is the permanent value, including any legal creation trade and earned advancement. Temporary effects never change Base.
- **Modifier** is the net temporary numerical adjustment explicitly authorized for that attribute. Apply the governing stacking restrictions before totaling it. Count each effect once. Write 0 when none apply. Keep the sources and durations with the relevant conditions.

**Effective Attribute = Base + Modifier.** Calculate it when needed. No third field or ability-score conversion is required. A Base of 65 with +3 gives 68. With −3 it gives 62. When the adjustment ends, remove it and refresh dependent values. Never add an adjustment already included in Base.

Use the effective score for raw attribute checks and derived statistics, including carry capacity. Apply a check’s difficulty separately and only once. At a monthly advancement checkpoint compare the D100 with Base, without the temporary Modifier. A qualifying success increases Base by 1 up to the existing natural ceiling of 100. Recalculate the skill base and affected derived values with any still-active effects. Keep current pools within changed maxima without refilling them. See [Advancement and Training](Advancement%20and%20Training.md).

Use Base for creation limits and the underlying general skill base (65 gives floor(65/2) = 32). The alternative-attribute rule still compares half the effective alternative with half the underlying default, rounding each down. Situational skill penalties, difficulty, assistance, competency bonuses and the initiative modifier stay in their own procedures. Only an explicit rule can change an attribute. For example, a −10 skill penalty leaves Base 65 and Modifier +3 unchanged. Clamp the final D100 target as usual. Recalculating a maximum never refills a pool.

For a worked dependency check, take DEX 65 with +3 and PER 52 with 0. Initiative is floor((68 + 52)/2) = 60, so IM is +1. When +3 expires, Initiative returns to 58 and IM to 0. Keep the same encounter die (F11).

Migration in progress. Allocation authority is preserved below.

Source: [Mechanics/Characters/F07.2-F07.12-Character-Creation-Requirements.md](https://github.com/Stormchyld2/Blackbox-Protocol/blob/c7802a998b21f92d883dadb69f96e56fb7d1db89/Mechanics/Characters/F07.2-F07.12-Character-Creation-Requirements.md) · blob `468897e7ffd2a70290182a239b0a86c11eff5619`.

## F07.2 — Attribute Allocation

**The numbers.** The seven attributes are STR, CON, DEX, INT, PER, WIL and PRE. Each starts at **30** (base total 210). Select the primary and permitted secondaries first. Spend **135 discretionary points** plus reclamation to reach 345. Apply **five permanent Base points** from the primary alone using the [primary allocation chart](Occupational%20Attribute%20Development.md). Leave room for the full row by adjusting discretionary points. Secondaries add zero. The player may reclaim up to **15** points from any attribute, down to a minimum of 15, at 1:1; each reclaimed point is added to the pool to spend. The final total is exactly **350** and every attribute is within **15 to 80** at creation. Injuries do not grant points. There is no attribute prerequisite for choosing an occupation. At creation each score must retain at least 15 plus its primary award. After creation the natural ceiling is 100. Example: For O-001, reclaim 10 STR and 5 CON. Spend 150 discretionary points (135 + 15) as DEX +20, INT +49, PER +38, WIL +29 and PRE +14. The subtotal is 345. Add INT +1, PER +2, WIL +1 and PRE +1 once. STR 20, CON 25, DEX 50, INT 80, PER 70, WIL 60 and PRE 45 total 350.

**Age trade (standard, F07A 2.4).** After allocation and before derived statistics, record the starting age and, if desired, one age trade of up to 5 points: ages 18 to 29 move points from INT/PER/WIL/PRE into STR/CON/DEX; ages 50 and over move them the other way and may take one personal skill to 25; ages 30 to 49 have none. The total stays 350 and every attribute stays between 15 plus its primary award and 80. Validation rejects a trade over 5 points, one in the wrong direction for the band, or one that breaks the total or range.

The same numbers apply in every era; only the occupational and competency budgets differ (reconciliation block below). Load the canonical attribute definitions, generation method, starting limits and budget from the applicable ruleset version. Record base values, expenditures and separately authorized adjustments. Reject unknown attributes, invalid values, overspending and unauthorized adjustments. Require any mandatory allocation to be resolved before finalization. An attribute change must revalidate dependent selections and recalculate derived values. Do not infer a refund schedule or substitute a new generation method.

Acceptance: a legal allocation passes; a missing, altered or repeated primary award, a subtotal other than 345, a total other than 350, a violation of the protected minimum, a value below 15 or above 80, or an expenditure above the canonical budget fails; a changed prerequisite is flagged.
