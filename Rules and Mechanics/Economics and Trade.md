# Economics and Trade

Migration draft. Original approval and playtest statuses retained. Core, Signal Lost and Dead Zone retain their distinct economic procedures. The later dated rulings control conflicting earlier working defaults. All values are fictional game references. Software interface and synchronization details are retained in the pinned source, not required for paper play. Historical validation notes are provenance, not a claim of completeness. Final cross-subject reconciliation remains pending.

Source: [Rules/World-Systems/F18-Economics-and-Trade.md](https://github.com/Stormchyld2/Blackbox-Protocol/blob/c7802a998b21f92d883dadb69f96e56fb7d1db89/Rules/World-Systems/F18-Economics-and-Trade.md) · blob `604e6a995c40cfc6801ac7ed058aa2a7831abd4f`.

# F18 Economics and Trade

Canonical DESIGN-NOTES F18; existing F04–F14 mechanics remain authoritative. Delegated working foundation, not final publication or human-tested rules.

## Markets and value
Market ID, location, date, accepted currencies/units, stock, demand, price quote, validity, access and counterparties. Blackbox Protocol era uses actual local currency (2026 USD for the US baseline); Signal Lost permits mixed currency and exchange where accepted; Dead Zone defaults to local accounting/barter. There is no universal exchange rate. Prices are local explicit quotes, not inferred from era. Standard GM affordability and agreed exchange; Advanced quantities and regional quotes; Simulation production/labor/transport and trends. Currency ownership persists when acceptance disappears.
## Transactions
Quote quantity×unit price in integer smallest currency units; explicit fees and rounding at quote stage. Validate funds, stock, acceptance, access and consent before atomic exchange; reject insufficient balances without mutation. Barter records both item legs and agreed quantities, no forced equal nominal value. Credit records principal, currency/unit, parties, due date, terms and repayment; no automatic interest absent agreement. Employment records compensation, work interval and obligations; F11 time, F17 stock. No duplicated income or sale of reserved stock.
## Starting funds and standard monthly accounting (simplified; owner-approved 2026-11-26)
The contemporary 2026 US baseline grants **$2,500 total accessible starting funds per character**. The player divides that amount between physical cash and bank deposits; neither portion is an additional grant. Extra savings are not a grant: all starting money is the starting funds. Vehicles, property and debts are starting assets acquired only by the procedure in F07.1 7.1.13 (starting funds, F18B financing where executable, or a campaign configuration entry); occupational equipment is the occupation kit at the campaign's resource tier. Occupation does not increase starting funds.

**Starting funds by era (creator decision D1, 2026-12-06).** Blackbox Protocol: **$2,500** total accessible funds (above). Signal Lost: **$1,500** total accessible funds in the campaign's accepted currency; the player divides it between cash and any usable account the GM's setting allows. Dead Zone: **100 BVU** (one BVU is one standard adult daily food ration; BVU rules are in the Dead Zone economy record, D4/D13). Occupational starting kits are never deducted from starting funds in any era. A character who changes era (transitional character) receives **no** new starting allowance; they keep what they own, converted only by established in-fiction exchange. **Unspent BVU (creator-approved accounting representation, 2026-12-06):** record unspent Dead Zone funds as one number of BVU in quarter-BVU steps on the finances record. It is an accounting representation of the character's tradeable wealth (goods, tokens and accepted local value), not a physical currency: it is never carried as coins, creates no purchasing power beyond the value it represents, has no dollar conversion, and gives no new allowance when a character changes era. There is no cash and bank split. Spending and receiving follow the D4 rounding rule (round once at the final transaction).

**Dead Zone labor valuation (creator-approved baselines, 2026-12-06; level mapping, eight-active-hour accounting unit and rounding approved 2026-12-07).** Dead Zone only; Blackbox Protocol and Signal Lost labor stays in dollars. Labor-only baselines in BVU per labor day by the competency level (I–V) the work actually requires, not the worker's highest qualification: 2, 3, 5, 8 and 12. A labor day is eight labor hours of active work and is a valuation unit, not an entitlement to work (F11); hours are valued as one-eighth of a day and part-hours are allowed. Pay for one engagement is summed at full precision and rounded once under the D4 quarter-BVU rule. Materials, consumables, equipment, facility use and transport are always separate charges, and labor is never added to the price of a finished catalogue item. The baselines are not market-multiplier goods: the GM adjusts them per settlement. Detail, validation and balance concerns: `Development/Audits/D13-LABOR-DAY-MODEL-2026-12-06.md`.

For characters maintaining ordinary financial obligations, resolve finances **once per in-game month**: take-home occupational pay or other established income, minus one lifestyle expense and significant debt payments. Use approximate realistic 2026 US net occupational pay, with sensible adjustments for experience or location. Lifestyle choices are **Poverty, Modest, Comfortable, Affluent and Wealthy**; each has one GM-established monthly reference cost. Routine purchases are covered by that expense; track exceptional purchases separately. Income ends or changes when its source does. Keep character-sheet fields compact: physical cash, bank balance, net monthly income, lifestyle expense, debt payments and remainder. Salary and lifestyle reference figures are approved in F18A; playtest remains required.

GM adjustments for unusually costly locations, other campaign years, shared households, dependents or financial hardship are **guidance, not mandatory calculations**. Advanced/Simulation may optionally track individual bills, interest, taxes and business activity. Do not create a separate hardship mechanic: apply existing survival, health and psychological consequences only when actual circumstances warrant them. In Signal Lost and Dead Zone, use locally accepted currency, market scarcity, barter, labor and surviving assets as infrastructure changes; there is no automatic replacement $2,500 grant. The existing optional Means 0–6 system remains an **alternative** to cash tracking, never simultaneous for the same character.

Reference fixture only: 3 units at 400 cents each cost 1,200 cents; 2,000 cents becomes 800 cents. Existing fictional-product catalogue price tiers are not researched retail prices. Signal Lost scarcity pricing follows the dollar-only market procedure in [F18C](F18C-Signal-Lost-Market-Procedure.md) (Proposed): market states Surplus ×0.75, Normal ×1.00, Limited ×1.25, Shortage ×1.50, Critical ×2.00, Unavailable = no ordinary purchase, set by events and never by the calendar; ×3 and ×10 are exceptional crisis pricing options only. Category purchase and rationing limits and the merchant rate are in F18B. F36 economic calibration remains pending.

## Approved calibration (2026-11-25)
User-approved numbers for this foundation are recorded in Development/DESIGN-NOTES.md, Outstanding work 7.2. That section is authoritative where it fills values this file left to calibration.

## Foundation verification status (2026-11-26)

**Reference-level verification: conditionally passed; production integration and human tabletop play remain open.** Historical verification snapshot: schema v4 contained 945 distinct saleable records across seven retailers; the earlier 575/699 counts and this 945-record count are not current catalogue totals. For handbook authoring and commerce, use the latest released canonical `World/Equipment-and-Commerce/MARKET-PRODUCTS.json` and its R8–R10 reconciliation; count unique product IDs separately from retailer offers, and preserve F17 functional-condition annotations. This does not certify the prices as researched retail data or the catalogue as a finished publication.

Automated reference suites committed: `tests/f18-economy-reference.test.mjs` (7 fixtures), `tests/f18-marketplace-catalogue.test.mjs` (6), `tests/f18-checkout-reference.test.mjs` (8), `tests/f18-checkout-extended.test.mjs` (8), and `tests/f17-f18-f20-integration-reference.test.mjs` (7). The reference fixture logic has been executed separately in JavaScript and passed; a complete repository Node test-runner and production checkout integration run have **not** been certified. The cross-system fixtures verify the intended boundary: checkout reserves F17 warehouse stock; dispatch moves it into transit; delivery grants personal inventory once; F20 consumption reduces owned stock once. Retail packaging does not imply an abstract ration conversion, and neither an occupational kit nor a product catalogue entry grants free stock.

**Outstanding acceptance gates:** implement/verify the shared authoritative ledger, actual wallet and stock persistence, cancellation/refund after state transitions, tax and shipping per seller/order, GM approval and era service enforcement, unit and lot conversions, backup/restore, F36 economic calibration, and human playtesting. Means 0–6 remains an alternative to cash, not an additional wallet. F18 foundation rules can advance to F19 without representing these open software and publication gates as complete.

## Purchase financing (F18B)
Cindrix Financial provides cross-retailer purchase financing as a standard Core cash-economy feature. See [F18B](../../Mechanics/Equipment-and-Economy/F18B-Cindrix-Financial-and-Purchase-Financing.md) for eligibility, proposed working numerical defaults, monthly expense automation and era rules. Existing debt-payment totals include financing exactly once; no separate mandatory character-sheet section. Means remains alternative.

## Basic banking — Cindrix Financial (owner-approved 2026-12-03)
Standard Core cash accounting uses existing physical cash and bank balance only. Cindrix Financial provides a current-account interface for that bank balance; no new money pool or starting grant. Existing monthly income already functions as direct deposit under F18A; never credit it twice. Deposits move physical cash to bank; withdrawals move bank funds to physical cash; character-to-character bank transfers debit sender and credit recipient within the same campaign atomically, with sender authorization and GM oversight. Debit purchases use bank funds where accepted; cash purchases use physical cash. Recurring lifestyle, debt and financing expenses use existing monthly accounting. Record each actual movement once in transaction history. Validate positive amount, funds, currency, access, consent and recipient; reject unauthorized, duplicate, cross-campaign or insufficient-funds transactions. No automatic currency conversion or negative balances. No new dice checks, savings accounts, interest on deposits, overdrafts, credit cards, banking fees or investment subsystem. Core requires functioning local services; GM controls surviving services in Signal Lost; conventional banking offline by default in Dead Zone. Preserve ownership when funds become inaccessible. Means remains alternative.

Software interface requirements remain in the pinned original source; they are not tabletop rules.

## Unified financial procedure — reconciliation (2026-12-03)
The following operational clarifications apply to F18, F18A and F18B; they do not add a new economic subsystem.
1. Keep two owned balances (cash and bank), and distinguish accessible amounts from inaccessible owned funds. Total owned = cash + bank; spendable = accessible cash + accessible bank. Never count an account view as a third balance. Starting split is a single $2,500 grant. An ordinary cash handover is an F18 transaction, not a bank transfer.
2. Use one financial journal. Deposits, withdrawals and same-campaign same-currency transfers conserve combined money; salary and external receipts are explicitly sourced income, purchases/expenses explicitly sourced outflows. Transfers and deposits are not income for financing eligibility. Cash deposits and withdrawals require actual access to an appropriate service. Debit uses bank, cash uses cash; no silent fallback or conversion. A GM may authorize a documented cash payment of a normally bank-funded expense where appropriate; record once.
3. Monthly remainder is a planned figure (income minus lifestyle minus significant scheduled debt including financing once), not an additional transaction. Credit actual income once to bank, then debit actual paid expenses once; do not also post the remainder. Use available bank funds for automatic payments, including existing savings held in the same balance. A negative remainder is not an overdraft. If funds are insufficient, pay only authorized affordable obligations, record unmet expense/arrears and let GM resolve priorities or lifestyle consequences; no automatic negative balance, cash sweep, extra interest or hardship track. Income not actually received during service disruption is not spendable; GM may record an inaccessible credited balance if confirmed, otherwise record unpaid income. No automatic replacement grant.
4. Financing starts on the first regular monthly financial cycle strictly after agreement confirmation (working implementation default); no payment at checkout except down payment and nonfinanced charges. One scheduled installment per due cycle. If collection is suspended or inaccessible, defer that installment without marking it missed; GM determines resumption, preserve contractual balance and shift remaining due cycles rather than charging a surprise lump sum. Actual unpaid due installments remain arrears; cure or waiver reduces outstanding count. Pay arrears oldest first unless GM records a different allocation; no partial automatic installment unless existing system explicitly supports a documented GM settlement. Never pay more than outstanding contractual balance. Keep historical payment and waiver events. Once two outstanding installments exist on any agreement, new financing is suspended for that character until below threshold; three on a specific agreement enable discretionary REPO only for that asset. Completed REPO follows approved F18B settlement and retains history; cash purchases unaffected. An arrears catch-up is a separate actual outflow, not an extra recurring scheduled expense.
5. Financing quotes use established recurring net income, not wallet balances, transfers, one-off windfalls or loan proceeds. Count significant existing scheduled debts plus all new installments; include lifestyle separately. Numerical defaults in F18B remain proposed working defaults, not newly ratified. A larger down payment cannot bypass ordinary affordability or access rules. Early payoff and taxes/shipping treatment remain documented proposed defaults.
6. Campaign financial records belong to the campaign; the GM maintains confirmed balances, agreements, transactions and custody. Restoring the same campaign preserves records; a new campaign does not inherit debt or repossession history or receive duplicate starting funds. See original source for software-specific requirements.
7. Paper play needs only existing cash/bank fields, monthly income/expenses and an occasional loan/REPO note. No mandatory journal of routine purchases already covered by lifestyle. Transaction history records actual tracked exceptions, not simulated itemized bills.

## Resale, barter and compensation (owner-approved D3/D9/D10, 2026-12-03)
Core supports resale marketplaces, Signal Lost restricted markets, Dead Zone local trade/barter boards. Sellers specify owned items, quantities and asking price or desired exchange; buyers may accept, negotiate or counteroffer using currency, goods or combinations where canonical era and local market rules permit. Validate ownership, available stock, accepted currency, funds, access and consent before atomic F17/F18 settlement. No universal barter valuation, auction subsystem or new money pool. GM authorizes campaign settlement. Core item-based counteroffer scope, listing visibility, NPC participation and listing reservation details remain unresolved. Core jobs pay conventional currency (cash/direct deposit); Signal Lost currency, goods, services or combinations; Dead Zone locally accepted currency, goods, services or barter. GM sets compensation from established era/location economy; no new fixed reward amounts. Use F11 time, F17 inventory and F18 money rules once. Paper play uses the same agreed exchange without software. See F26.

## Block 4: buying, selling, scavenging and resupply at the table (author direction 2026-12-09)
Standard procedure; no approved value changes.
- **Buying.** An item at a posted price is bought by paying that price: no roll and no quote bookkeeping. Common (C) items are simply available; Restricted (R) and Rare (Ra) items use the one access step of the availability codes (the licence, credential, contact or seller), recorded once. Routine purchases already covered by a Core lifestyle (F18A section 0) are not tracked; record only exceptional purchases.
- **Availability outcome (summary of the six-step determination in the Availability Codes and Era Access document, which stays authoritative).** Before price, ask once whether this character can obtain this item from this market. There are three outcomes. *Obtainable*: the item's era code allows it, the market has stock, and any access step (R or Ra) is met; go on to price and payment. *Conditional*: the stock exists but the access step is not yet met; record what is needed (the licence, credential, contact or seller) and nothing is bought or spent. *Not obtainable now*: no stock, code U, or access refused; record a non-transaction (no funds deducted, no goods created, no confiscation). No additional roll, procedure, wealth statistic or value is added, and no further roll is made when availability is already established.
- **Signal Lost Code R.** In Signal Lost the controlling organization or seller sets the Restricted condition and the GM decides it through existing GM authority from campaign facts; no roll or permission statistic is used. Access, once recorded, holds for that **seller and that item category**; it is not access to every seller or every category. It lasts until the controlling organization changes or revokes the authorization, or an existing rule imposes a narrower restriction (for example the category guardrails for automatic and support weapons in the Availability Codes and Era Access document).
- **Selling.** The seller states a price or an exchange and the buyer agrees; no auction or appraisal roll. Signal Lost markets buy at 75% of the state price times condition (F18C section 4).
- **Eras stay distinct.** Core: dollars, posted prices, restock normally full. Signal Lost: market prices, limits and the F18C procedure are quoted in dollars, while payment may be any accepted currency, goods, services or an agreed combination where the local market accepts it (no universal barter valuation; compensation and starting funds as above); write one market state word per market and category (Surplus, Normal, Limited, Shortage, Critical, Unavailable) on the GM sheet and use its price factor; the category limits of F18C section 3 apply only when the state is Limited or worse. Dead Zone: local barter or labor, both sides agreed, no universal valuation; BVU is used only where a price is stated.
- **Scavenging.** Searching a place for usable supplies is one Scavenging check (PER) per site when scarcity or danger makes the result uncertain; otherwise the character finds what the place plausibly holds with no roll. The GM decides what the site holds once; no roll per item, and found goods go straight into the inventory.
- **Dead Zone settlement price (author-approved 2026-12-10: Group 4 A1 and RF-106 P1 to P4; the factor values, the percent reading and the points-to-BVU reading stay provisional under DR-04, and the settlement data stays Proposed).** Every priced Dead Zone item has one **pricingClass**: water, food, materials or general. It is the only classification used to choose a settlement factor; the functional `category` field is unchanged and keeps its other uses (nutrition, agricultural reconciliation, retailer inventory, crafting). Test the item as sold, in this order, first match wins: (1) **water**: drinkable water sold by volume; (2) **food**: things people eat or drink, including salt, vinegar and edible oil, plus planting stock, animal feed and hay; (3) **materials**: unworked or bulk wood, metal or fuel stock and bulk mineral filter media, sold by weight, length, board or lot; (4) **general**: everything else, including finished articles, containers, tools, filters, gear, cordage and cloth. A water barrel is a container (general), fishing line is gear (general), seed is food, a small lot of fuel is materials, and a non-edible oil is a separate product. The class is an economic label only: it decides nothing about human consumption, rations, crafting, equipment use or production (seed, feed and hay give no human ration units, and salt has no energy value). **Price.** For an item with a reference price (quote mode conditional reference), the settlement price is the reference BVU price times (the settlement's factor for the item's class divided by 100), applied **once**: 10 BVU at factor 85 is 8.50 BVU and at factor 115 is 11.50 BVU. The reference BVU price is the established BVU price where one exists (food prices and approved anchors are never overwritten); otherwise it is the catalogue base points divided by 4 (K=4). Price each line at full precision, add the lines of a purchase, and **round once at the final transaction** under the D4 quarter-BVU rule (halves up). A merchant-quoted item (exceptional or defined-lot GM quote) carries the merchant's price and takes **no** factor, and an item with no pricing record uses its catalogue price. The factor is a standing local price level: never stack a scarcity, seasonal or event multiplier on it, and Signal Lost market states, crisis multipliers, buyback and merchant limits are not used in the Dead Zone. No profile means the catalogue price stands, and Core and Signal Lost prices are untouched. Detail: `Development/Audits/RF106-DECISION-RECORD-2026-12-10.md` and `Development/Audits/GROUP4-DECISION-RECORD-2026-12-10.md`.
- **Dead Zone seasons and prices (author-approved 2026-12-10, Group 4 B1).** There is no seasonal price modifier. Seasons act on availability through the F20A production and stock quarters, and a GM event may create or end a shortage (next bullet), which affects availability only and automatically adds no price multiplier. No seasonal table or seasonal bookkeeping exists.
- **Resupply.** A seven-day restock is a GM note, not a calculation: Core restocks, Signal Lost and Dead Zone shortages come from events and persist until an event changes them. Group food and water are counted in days (F20), not as itemized purchases.
Paper play needs only the cash and bank fields, the GM market sheet and the inventory list.


---

Source: [Mechanics/Equipment-and-Economy/F18A-Lifestyle-and-Income-Calibration.md](https://github.com/Stormchyld2/Blackbox-Protocol/blob/c7802a998b21f92d883dadb69f96e56fb7d1db89/Mechanics/Equipment-and-Economy/F18A-Lifestyle-and-Income-Calibration.md) · blob `cafefb6cf818a1f078f12760bf6f98b8222bcbec`.

# F18A — Lifestyle and Income Calibration

Fictional tabletop reference. Companion to F18 (economics and trade), DESIGN-NOTES 7.2 and GM-10. **Status: approved by Jason 2026-11-30 (Block 2 ruling 4, as drafted); numbers still need playtest. Originally Proposed.** The approved method (monthly take-home pay minus one lifestyle cost minus significant debt payments) had no dollar figures. This file gives one monthly reference cost for each of the five lifestyle labels and a ladder of approximate 2026 US net monthly pay, so a GM and the sheet's money fields can be filled in. It adds no new mechanic, no tax, household or credit mini-game, and no itemized bills.

**Marking.** *(P)* is a new number. Figures are rounded, illustrative 2026 US single-adult levels after tax, not a statistical survey, and the GM adjusts them for a costly or cheap place or a different campaign year (DESIGN-NOTES 7.2). Section 5 lists the judgment calls.

## 0. Simple monthly model (Block 1 simplification, author direction 2026-12-09)
This section is the default Core procedure and overrides any reading below that asks for itemized or recurring bookkeeping. It adds no number: every figure is in sections 1 and 2.

1. **Income.** The character's monthly income is the net figure for their occupation and experience from the ladder in section 2 (or a documented source, section 2 last paragraph). Existing values only.
2. **One flat expense.** The **player chooses an affordable lifestyle** from section 1 (one whose reference cost does not exceed the character's monthly income), guided by the occupation, the background and the starting location; the GM may veto a choice the background contradicts. Nothing is chosen automatically. The chosen lifestyle's reference cost is the flat monthly expense. It covers housing, utilities, food, insurance, basic transport and routine necessities; none of these is itemized or charged again.
3. **One subtraction.** **Monthly discretionary income = monthly income − flat monthly expense** (− any scheduled debt payment the character carries, counted once, F18B). Work it out **once at creation** and **again only when the occupation, income, lifestyle or a scheduled debt materially changes**. Write the one number on the sheet.
4. **Each month.** Add the discretionary income to available funds. Unspent money accumulates. Nothing else is deducted for routine living; no bills, rent, utility or food tracking.
5. **Starting housing.** Housing is assigned at creation from the starting location, the character's history and their lifestyle, as the comparable accommodation in the "What it looks like" column of section 1. It needs no purchase and no routine accounting. It may be owned, rented, financed or otherwise occupied as the background says, but that arrangement is never accounted for month to month, and **assigned housing is not a freely saleable asset** (it cannot be sold for cash unless a campaign event or the GM makes it one). Buying, financing or selling other property stays an ordinary voluntary purchase (F18B, F22A).
6. **Worked check (typical choices).** Patrol officer at $3,800 choosing Modest ($2,600): discretionary $1,200 (with a $300 car loan, $900). Detective at $5,500 choosing Comfortable ($4,200): $1,300. Gig driver at $2,400 choosing Poverty ($1,400): $1,000. Surgeon at $9,500 choosing Affluent ($7,500): $2,000. A character may choose a cheaper lifestyle than the income allows and keep more each month.

Sections 1 to 3 below are the reference behind this model and the optional detail; a table that wants more detail may use them, but nothing here makes the detail mandatory. Housing rent, utilities and the F22G reference rent are not extra expenses for a Core character.

## 1. Monthly lifestyle reference cost

One lifestyle covers rent or mortgage, utilities, phone, ordinary food, local transport, routine clothing and small purchases. Anything bigger is a separate, exceptional purchase (F18). **Housing (RF-99, author direction 2026-12-09):** ordinary housing, rent and utilities are inside the lifestyle, so an ordinary residential lease is recorded without a second rent charge and F22G reference rent is not an extra lifestyle expense; only an exceptional housing obligation that explicit existing authority records and the lifestyle does not include is charged, once (F22A, F22G 14). No housing percentage is defined.

| Lifestyle | Monthly reference cost *(P)* | What it looks like | Means tier it matches |
|---|---:|---|---|
| **Poverty** | **$1,400** | Shared or substandard housing, little margin, one setback is a crisis | 1–2 |
| **Modest** | **$2,600** | Own small rental, careful budgeting, an old car or transit | 2–3 |
| **Comfortable** | **$4,200** | Decent housing, a reliable car, some savings and leisure | 3 |
| **Affluent** | **$7,500** | Good housing, newer vehicles, travel, regular savings | 4 |
| **Wealthy** | **$15,000** | Large home, staff or services, significant investments | 5 |

The five-step ladder roughly doubles from Poverty to Affluent. A character may live below or above what their pay supports; the difference is the monthly remainder.

## 2. Net monthly income ladder

Use the row that matches the occupation, experience and place, not the occupation title alone. **Net** means take-home pay.

| Band | Net monthly income *(P)* | Typical fit |
|---|---:|---|
| **Entry** | $2,200 – $3,000 | Apprentice, trainee, junior staff, part-time or gig work |
| **Skilled** | $3,000 – $4,500 | Tradesperson, technician, nurse, patrol officer, teacher, early-career professional |
| **Experienced** | $4,500 – $7,000 | Senior technician, detective, engineer, manager, established professional |
| **Senior** | $7,000 – $11,000 | Specialist, physician, senior executive, partner, successful owner-operator |
| **Top** | $11,000 and up | Executive, owner of a significant business, high-earning specialist |

Pensions, benefits, rental income and other documented sources replace wages. Income stops or changes when its source does (F18). A character with no income can still live: they spend savings and the lifestyle falls one step when the money runs short, by the GM's judgment.

## 3. The monthly line

Net monthly income − lifestyle cost − significant debt payments = **monthly remainder.** A positive remainder is saved to the bank balance; a negative one draws it down.

| Example | Income | Lifestyle | Debt | Remainder |
|---|---:|---|---:|---:|
| Patrol officer, Skilled | $3,800 | Modest $2,600 | $300 car loan | **+$900** |
| Junior analyst, Entry | $2,700 | Modest $2,600 | $200 student loan | **−$100** |
| Detective, Experienced | $5,500 | Comfortable $4,200 | $0 | **+$1,300** |
| Gig driver, Entry | $2,400 | Poverty $1,400 | $0 | **+$1,000** |
| Surgeon, Senior | $9,500 | Affluent $7,500 | $1,200 mortgage extra | **+$800** |

*The surgeon's "$1,200 mortgage extra" is an illustrative scheduled debt payment above the lifestyle (counted once as significant debt, below). It is not a rule: F18B has no real-property category and no mortgage origination terms (RF-95), and nothing here adds any.*

**Starting funds.** Every character starts with $2,500 total (F18), which is about one Modest month. A character who spends more than their income for a few months is in trouble by arithmetic, with no hardship track needed (DESIGN-NOTES 7.2).

## 4. Other eras and Means

- **Signal Lost and Dead Zone.** There is no automatic grant and no fixed lifestyle cost. For Signal Lost the daily reference wage table of F22G 9a applies in nominal dollars (the GM's recorded wage overrides it), and prices use the market states and price factors in [F18C](../../Rules/World-Systems/F18C-Signal-Lost-Market-Procedure.md) on a local reference (dollars only); run Dead Zone on barter and local accounting with the days-of-food comparison in DESIGN-NOTES 7.2. Characters begin with assigned housing or shelter and no routine household expense tracking (Block 2, F22G 16).
- **Means.** A table using Means (0 to 6) does not use the dollar ladder. If it must convert, use the matching column in section 1.
- **Other places and years.** Multiply the lifestyle costs and the income ladder by one local factor the GM sets once for the campaign. Do not apply it item by item.

## 5. Judgment-call register

1. Lifestyle costs $1,400, $2,600, $4,200, $7,500 and $15,000 per month.
2. Net income bands: Entry, Skilled, Experienced, Senior and Top, with their dollar ranges.
3. Income below lifestyle drops the lifestyle one step by GM judgment when savings run out.
4. A single campaign-wide local factor for other places and years.

## 6. Acceptance

`tests/block2-calibration-reference.test.mjs` checks the remainder examples, that the lifestyle ladder is strictly increasing, and that $2,500 is one Modest month or less. Not playtested. F36 must test whether a Standard table finds the five costs plausible and whether Poverty to Comfortable gaps feel right to players who know their own budgets.

## Purchase financing integration
See F18B. Scheduled financing is included once in significant debt payments, not in lifestyle cost a second time. For example a $24,000 vehicle at the proposed 10% down/10% flat charge/48-month terms costs $495 monthly; $4,000 net less $2,600 Modest lifestyle and $495 debt leaves $905. Existing income/lifestyle calibration unchanged.

## Reconciled monthly processing
F18 Unified financial procedure supersedes any interpretation of “remainder is saved to the bank” as a separate posting: credit actual income once, debit paid expenses once, and display the planned remainder. **Under the simple model of section 0 the monthly posting is only the one discretionary amount.** A negative remainder draws down available bank funds only to the extent actual obligations are paid; no overdraft. Cash use requires explicit documented payment. Direct deposit, financing and lifestyle share a single cycle.


---

Source: [Mechanics/Equipment-and-Economy/F18B-Cindrix-Financial-and-Purchase-Financing.md](https://github.com/Stormchyld2/Blackbox-Protocol/blob/c7802a998b21f92d883dadb69f96e56fb7d1db89/Mechanics/Equipment-and-Economy/F18B-Cindrix-Financial-and-Purchase-Financing.md) · blob `83207254cd4953bbd9d712f486cc74549c5d23be`.

# F18B — Cindrix Financial and purchase financing

Status: Owner-directed Core financial feature, 2026-12-03. Design direction approved; numerical defaults below are proposed working defaults pending explicit numerical ratification and playtest. No actual banking, payments, or credit scoring. F18 and F18A govern income, lifestyle and money; F17 governs assets and delivery.

## 1. Setting and scope
Cindrix Financial is a global leader in banking and finance in the Blackbox universe, providing banking, lending and insurance. Its purchase financing is available across all retailers, irrespective of ownership, where the seller, product and local service are eligible. This is a normal Core cash-economy feature, not a separate advanced banking simulation. Means 0–6 remains an alternative; use GM adjudication rather than a parallel cash loan ledger. No credit score, new skill, real-world integration, compound interest, fees for late payment, or mandatory character-sheet loan section.

## 2. Eligibility and terms
Working defaults: minimum down payment 10% of eligible purchase price; total scheduled monthly significant debt payments (including existing non-Cindrix debt and proposed financing) no more than 25% of established net monthly income; income must cover lifestyle, existing significant obligations and proposed payment. GM confirms reliable recurring income, accessible funds for down payment and any nonfinanced charges, purchase access, stock, seller quote, local currency/service and consent. No loan-funded down payment or financing of routine groceries, ammunition, fuel and other routine consumables. Eligible durable personal equipment: 6/12/24 months; professional equipment: 12/24/36; vehicles, commercial and agricultural equipment: 24/36/48/60. Product eligibility is explicit, never inferred from retailer ownership. Existing restrictions and GM approval remain in force; financing does not bypass them.

## 3. Calculation
Use integer minor currency units (USD cents for 2026 US baseline). Down payment at least ceil(eligible price × 10%); financed principal = eligible price minus down payment; flat financing charge = principal × 10%, rounded half-up once. Total scheduled repayment = principal + charge. Divide by number of monthly payments: regular installment = floor(total / term), last installment = remaining cents after prior installments. Reject nonpositive financed principal or installment. Check affordability using maximum scheduled installment (including last), and all existing scheduled significant debt payments. Tax/shipping/other noneligible charges are payable upfront, not silently financed (implementation default pending ratification). Full cash purchase remains available. Example $24,000 vehicle, $2,400 down, $21,600 principal, $2,160 charge, $23,760 repayable, 48 × $495. On $4,000 net income and $2,600 lifestyle, no other debt, remainder $905. Starting funds remain $2,500 total, not an extra credit grant.

## 4. Monthly processing
Add scheduled installments to existing flat monthly expenses, once per in-game financial cycle (not device or real-world time). GM Command is authoritative; Blackbox OS displays and submits requests. No separate character-sheet loan section; current financial totals suffice. For paper play, a note beside expenses (asset, installment, remaining payments) suffices. Keep agreement ID, character, lender, retailer/order/asset references, currency, principal, charge, down payment, installment schedule, outstanding balance, due cycle, paid installments, arrears and state in the ledger. Successful payments reduce balance; no payment is counted twice. Full payoff removes the recurring obligation. Early settlement permitted without penalty; proposed simple default: pay remaining contractual balance, no additional fee. Do not deduct the same installment again in the base expenses line. Income/lifestyle/other existing debts continue under F18/F18A. Insufficient funds: no negative balance, record unpaid installment once; no automatic extra interest. One overdue installment: notice; two: suspend new financing; three: default and possible GM-directed repossession (not automatic). Arrears remain due; payment/waiver resolution is recorded, never deleted. GM may adjust, waive, suspend or settle via explicit audited action. No automatic repossession, seizure or inventory changes merely because of default.

## 5. Purchases and era
At confirmation atomically validate and record down payment, lender-funded portion, agreement and stock/order reservation using the existing F18 checkout transaction. Transfer ownership/custody only on delivery or collection per F17; cancellation before dispatch unwinds agreement and applicable payments once; later returns/refunds require GM adjudication against agreement and actual amounts. No free wallet cash or duplicate inventory. Core: services normally available subject to local access; Signal Lost: existing obligations persist, GM controls surviving banking, payment and collection service; Dead Zone: conventional financing and automatic collection disabled by default, surviving obligations remain historical records, local credit/barter at GM discretion. No new era grant, no automatic USD/barter conversion.

## 5a. Financing at character creation (author decision RF-01, 2026-12-09)
A starting asset may be financed under this document only when its category is eligible here and the character has **documented active employment**; occupation selection alone does not establish established income. Down payment comes from the starting funds (never loan-funded). Every limit in sections 2 and 3 applies unchanged. Signal Lost: disabled by default, enabled only by a starting-resource configuration entry (F07.1 7.1.13), and no lender is guaranteed. Dead Zone: disabled by default (section 5). **Real property has no category in this document and cannot be financed** (F22B section 6, RF-95).

## 6. Software and verification
See Development/Software/CINDRIX-FINANCIAL-SOFTWARE-HANDOFF.md for implementation, state, synchronization, tests and acceptance gates. Rules recorded; software, native CI and human playtest not certified by this document.

## 7. Repossession and campaign-scoped financial history (owner direction, 2026-12-03)

Routine automatic payments remain the default. One unpaid installment creates a notice, two suspend new financing, and more than two unpaid monthly installments (three or more currently outstanding) make the specific financed asset eligible for GM-directed repossession. Count actual due installments unpaid after processing, not elapsed real time; a cured or waived installment no longer counts as outstanding. Do not treat a GM-authorized collection suspension or unavailable banking service as an automatic missed payment. Default and repossession are distinct: no automatic seizure, no dice roll, no credit score, and no automatic modifier. The GM decides whether the lender can act and whether repossession is appropriate, including if the asset is inaccessible or already lost.

Software interface requirements remain in the pinned original source; they are not tabletop rules.

Show REPO on the character's financial card once repossession has occurred, independently of current agreement status; a character may later have a current loan while retaining REPO history. Subsequent financing must be reviewed by the GM, who may require a larger down payment, impose other documented lawful in-world agreement terms within existing rules, decline, or approve normally. No automatic lifetime ban, fixed surcharge, mechanical roll or penalty. Cash purchases unaffected; new financing still satisfies ordinary affordability and current arrears rules. Keep history keyed by campaign ID and character ID, never global player identity. New campaign or new character starts without inherited history; restoring the same campaign preserves history. No automatic transfer between campaigns, including character imports; explicit GM adjudication of any narrative continuity is separate. OS shows only the owning character's authoritative status/history and can submit requests; GM-only notes stay private. No new character-sheet section. For paper play, note REPO beside the character's existing financial notes if it occurs.

## Unified banking interface
F18 Basic banking governs cash/bank movements and transfers. Expand existing GM Command character cards/modal and OS Cindrix Financial page to include banking alongside financing; no separate dashboard or new funds pool.

## 8. Reconciled financing boundaries
Apply F18 Unified financial procedure: first installment next regular cycle strictly after confirmation (working implementation default); defer collection during authorized suspension/outage without marking missed; oldest arrears first unless GM records another allocation; no automatic cash sweep or duplicate expense deduction. Two outstanding installments on any agreement suspend new financing for the character; three outstanding on a particular agreement allow discretionary REPO for that asset only. The approved REPO closure in §7 remains unchanged. Transfers, deposits and windfalls do not count as recurring income.


---

Source: [Rules/World-Systems/F18C-Signal-Lost-Market-Procedure.md](https://github.com/Stormchyld2/Blackbox-Protocol/blob/c7802a998b21f92d883dadb69f96e56fb7d1db89/Rules/World-Systems/F18C-Signal-Lost-Market-Procedure.md) · blob `d5346946418d81ff010feca639200b63fad5a713`.

# F18C Signal Lost market procedure and GM worksheet

**Status:** Proposed (P). First written 2026-12-07 (D5); amended the same day under the creator's decisions, which fixed the five-state price progression and the market-state reconciliation, rejected universal weekly purchase limits, and approved the 75% merchant rate as an adjustable baseline. Limits, thresholds and the anti-exploit rules below are proposed defaults for playtesting (F36). Reference arithmetic: `tools/integrity/sl_market.py`.

**Scope.** Signal Lost only. Prices, funds, wages and purchases stay in dollars (cents) as in F18. Signal Lost inherits the Core daily reference wage table in nominal dollars (F22G 9a, 2026-12-09); the GM's recorded wage for a position overrides it, and no market state, scarcity or crisis factor changes a wage automatically. Dead Zone's separate economy (D4/D13), its units and its merchant capacities never apply here. Availability codes and access stay in F17D; seller stock and weekly restock timing stay in F17. This procedure supplies what those documents left open: what a market's supply condition costs, how much a buying group may take, and what a market pays when it buys.

**Separate things.** The access code (C, R, Ra, U), the market state (this document) and actual seller stock (F17) are three different facts. A state never changes a code, and a limit never says an item is on the shelf: a buyer can be within every limit and still find nothing to buy.

## 1. Market state (per market and supply category)

A market is one location's seller. A supply category is one of the groupings in section 3. Answer two questions for the category.

- **Route:** Open (regular deliveries), Strained (deliveries slower or partial but dependable), Disrupted (irregular, mostly failing), Cut (nothing arrives).
- **Local supply:** Abundant (the market holds or makes more than it can sell), Adequate, Partial, or None.

| Route \ Local supply | Abundant | Adequate | Partial | None |
|---|---|---|---|---|
| Open | Surplus | Normal | Normal | Limited |
| Strained | Normal | Normal | Limited | Shortage |
| Disrupted | Normal | Limited | Shortage | Critical |
| Cut | Limited | Shortage | Critical | Unavailable |

The six outcomes are surplus (Surplus), normal supply (Normal), emerging shortage (Limited), shortage (Shortage), severe shortage (Critical) and complete unavailability (Unavailable). The table never improves as the route worsens or as local supply falls.

**What changes a state.** A state changes only when an answer changes because of something that happened: a delivery failure, an infrastructure disruption, a change in local supply or recovery after one. Weekly review (F17) does not change a state, create stock or change a price; it only restocks within F17's own rules. A state belongs to one market and one category and is never an era-wide multiplier, so F17D's rule that Signal Lost has no blanket scarcity multiplier still holds.

## 2. Price

| State | Price factor |
|---|---|
| Surplus | ×0.75 |
| Normal | ×1.00 |
| Limited | ×1.25 |
| Shortage | ×1.50 |
| Critical | ×2.00 |
| Unavailable | no ordinary purchase |

Unit price is the catalogue price in cents times the state's factor, or an explicitly quoted price agreed with the seller (F18), which replaces it. Add up the whole transaction at full precision (a bundle is one transaction), then round once at the end to whole cents, halves up. There is no minimum price.

**Exceptional crisis pricing.** The GM may, for a named crisis event, replace a Critical market's factor with ×3 or ×10 for the affected category. These are exceptional options inside the earlier F18 Signal Lost ranges, not market states: no cell of the table produces them. Record the event and the factor in the worksheet and tell the players when the change is visible to them. It ends when the event ends or when the state improves. Unavailable remains no ordinary purchase; scenario provenance can still introduce an item (F17D).

## 3. Purchase and rationing limits by category

A limit is a ceiling on what one buying group may buy from one market in a rolling seven days of campaign time. It never exceeds actual seller stock and never creates it. Quantities are counted in the seller's sale unit as listed (a case, a box, a tank fill); a sale unit is not split below its listed size unless the seller states a smaller one. A **buying group** is the people who share a household, party or organization and are listed on the sale; buying on behalf of someone outside the group needs that person's documented need and the same limit applies to the whole group.

| Category | Surplus and Normal | Limited | Shortage | Critical |
|---|---|---|---|---|
| Essential household consumption (food, drinking water, hygiene) | no limit beyond stock | 14 days of the group's need | 7 days | 3 days |
| Medical supplies | no limit beyond stock | one course or refill per person with a recorded need | the same, with the seller's allocation priority for urgent need | the minimum course for an urgent recorded need |
| Fuel and power | no limit beyond stock | a fill of the buyer's actual tank, store or generator | half a fill | enough to reach the next known supply |
| Durable equipment | no limit beyond stock | the number the group can document using | the same, one of an item per user | one of an item per documented user, urgent need only |
| Vehicles and major assets | by sale | one per group per sale, documented use | the same | the same, and only through an identified seller |
| Institutional and faction allocations (any R or Ra item sold under an allocation) | the allocating body's own quota | the allocating body's own quota | the allocating body's own quota | the allocating body's own quota |

A day of the group's need for food and water is what F20 sets for the group's members. A "documented use" is a recorded purpose in play (a vehicle to be driven, a tool to be used), not a promise. These are the standard defaults; the GM may override a limit for a specific market as a legitimate override of a standardized default and tells players when the change is visible to them.

## 4. Selling to a market

A market buys at **75%** of the current state price, times the item's condition (New 1.00, Good 0.85, Fair 0.65, Poor 0.40, Damaged but Repairable 0.20), with the single rounding in section 2. The 75% is an adjustable baseline. The offer is also bounded by:

- **Actual demand:** a market buys an item only if it would sell that kind of item. The quantity it takes in a rolling seven days is no more than one buying group could buy there under section 3.
- **Available funds:** the market pays only from the money it actually holds. If it cannot cover the offer it pays what it can, offers goods or credit, or declines. Funds are recorded in play; there is no default fund.
- **No reflux:** goods a market sold to a buyer in the last seven days are not bought back by it.
- **Unavailable:** a market in the Unavailable state buys nothing.
- **Anti-resale:** the buyer's offer from a market is always at most the price the same market would charge, so no sale-and-buy-back at one market gains money. A shipment bought elsewhere and sold into a Shortage or Critical market is limited by the demand and funds bounds above, and by the travel time and risk the journey costs (F19).

## 5. GM worksheet

For each market, list the categories that matter in the campaign and fill one row. The state is read from section 1; the limit is read from section 3.

| Market | Category | Route | Local supply | State | Funds held | Note (event that last changed it) |
|---|---|---|---|---|---|---|
| | | | | | | |

An override of a state, factor or limit is written in the Note column so it persists.

## Validation cases (all in dollars)

1. A 4,999-cent radio pair costs 3,749 cents in Surplus, 4,999 Normal, 6,249 Limited, 7,499 Shortage and 9,998 Critical.
2. A bundle priced at 333 and 334 cents in a Shortage market is 1,001 cents, rounded once.
3. A Cut route with no local supply is Unavailable: no ordinary purchase in either direction.
4. A Fair item with a 4,999-cent base in a Limited market: the market offers 3,046 cents.
5. A group of 4 in a Shortage market that uses 2 units of an essential per person per day may buy up to 56 units in seven days, if the seller actually has them.
6. A crisis event can raise a Critical market's factor to ×3: the same radio pair is 14,997 cents. No table cell produces ×3 or ×10.
7. A merchant that holds no funds pays nothing in cash.

## Decision of 2026-12-09 (DR-20)
**Approved:** the five market states with factors x0.75, x1.00, x1.25, x1.50 and x2.00 plus Unavailable, and the 75% merchant buy rate (adjustable baseline). **Provisional, not mandatory:** the category purchase and rationing limits (section 3), the x3 and x10 crisis factors, state-change thresholds, percentages, restrictions and anti-exploit rules; each stays a proposed default for playtesting and the GM may set another within the approved states. Prices, funds and wages stay in dollars. No threshold or percentage was converted into a mandatory rule.

