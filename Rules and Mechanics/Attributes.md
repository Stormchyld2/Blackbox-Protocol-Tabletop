# Attributes

## Reading the sheet — owner ruling, 2026-12-12

Record **Base** and **Modifier** for each attribute. Base is the current underlying score after allocation, any legal age trade and permanent advancement. Modifier is the signed total of applicable authorized adjustments. Write 0 when none apply. Keep the sources and durations with the relevant conditions.

**Effective = Base + Modifier.** A Base of 65 with +3 gives 68. With −3 it gives 62. When the adjustment ends, remove it and refresh dependent values. Never add an adjustment already included in Base.

Use the effective score for raw attribute checks and derived statistics, including carry capacity. Apply a check’s difficulty separately and only once. Use Base for creation limits and the underlying general skill base (65 gives floor(65/2) = 32). The alternative-attribute rule still compares half the effective alternative with half the underlying default, rounding each down. No extra modifier is generated from the score.

Migration in progress. Allocation authority is preserved below.

Source: [Mechanics/Characters/F07.2-F07.12-Character-Creation-Requirements.md](https://github.com/Stormchyld2/Blackbox-Protocol/blob/c7802a998b21f92d883dadb69f96e56fb7d1db89/Mechanics/Characters/F07.2-F07.12-Character-Creation-Requirements.md) · blob `468897e7ffd2a70290182a239b0a86c11eff5619`.

## F07.2 — Attribute Allocation

**The numbers.** The seven attributes are STR, CON, DEX, INT, PER, WIL and PRE. Each starts at **30** (base total 210). The player distributes **140** additional points. The player may reclaim up to **15** points from any attribute, down to a minimum of 15, at 1:1; each reclaimed point is added to the pool to spend. The final total is exactly **350** and every attribute is within **15 to 80** at creation. Injuries do not grant points. There is no occupational attribute minimum. After creation the natural ceiling is 100. Example: STR 20, CON 25, DEX 50, INT 80, PER 70, WIL 60, PRE 45 totals 350 (STR reclaimed 10 and CON reclaimed 5, so 155 points were spent on the others).

**Age trade (standard, F07A 2.4).** After allocation and before derived statistics, record the starting age and, if desired, one age trade of up to 5 points: ages 18 to 29 move points from INT/PER/WIL/PRE into STR/CON/DEX; ages 50 and over move them the other way and may take one personal skill to 25; ages 30 to 49 have none. The total stays 350 and every attribute stays 15 to 80. Validation rejects a trade over 5 points, one in the wrong direction for the band, or one that breaks the total or range.

The same numbers apply in every era; only the occupational and competency budgets differ (reconciliation block below). Load the canonical attribute definitions, generation method, starting limits and budget from the applicable ruleset version. Record base values, expenditures and separately authorized adjustments. Reject unknown attributes, invalid values, overspending and unauthorized adjustments. Require any mandatory allocation to be resolved before finalization. An attribute change must revalidate dependent selections and recalculate derived values. Do not infer a refund schedule or substitute a new generation method.

Acceptance: a legal allocation passes; a total other than 350, a value below 15 or above 80, or an expenditure above the canonical budget fails; a changed prerequisite is flagged.
