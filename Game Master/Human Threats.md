# Human Threat Groups — gangs, raiders, road crews and armed enclaves

**Status: OD-31 owner-approved GM-only working encounter templates; F36 playtest required.** Source: PR #3, head `eee1d2d69b064ea8080fbd8101b35980f5f61051`; historical pending statements below are superseded by OD-31. These are Blackbox setting applications, not Cindrix universal defaults or new canon events. Companion to [NPC archetypes](NPCs.md) (NPC-03, NPC-10, NPC-11), [F12C minor NPCs and NPC Groups](../Rules%20and%20Mechanics/Combat.md#f12c--minor-npcs-npc-groups-and-group-conflict), F12A/F12B (harm, armor, conditions) and F17D (availability). It reuses those pieces and adds **no new die, pool or track**. *(P)* marks a judgment call or number I had to choose; section 7 lists them all for review.

**GM ONLY — BEGIN**

**Scope.** Fictional tabletop reference for GMs, written first for the Signal Lost era (2031–2045) and adapted to Core and Dead Zone through the era notes in section 4. The groups below are generic types built from the approved setting baseline: localized criminal gangs, racketeering and syndicates, escorted-shipment and road disputes (the County Road Conflicts, 2039–2042), patronage networks, corporate enclaves and opportunistic armed regimes. Threats are people: they can be bluffed, bought off, frightened or turned (Social Interaction), and surrender and withdrawal are legitimate outcomes (F12). Named factions and leaders (including those in the GM-classified continuity files) and setting history belong in the setting files, not here; a GM may place a named group on any template.

## 1. Threat record

One row per threat type, the same way the animal table in [Hazards and Animals](../Worldbuilding/Hazards%20and%20Animals.md) records an animal. Each threat is built on an existing archetype, so attributes, derived statistics and the lead-skill target come from that archetype and the tier (Novice 30, Competent 50, Expert 70; supporting skills 15 lower).

| Field | Meaning |
|---|---|
| ID | TH-nn |
| Base | The NPC archetype used (NPC-03, NPC-10 or NPC-11) |
| Tiers offered | Minor, Standard, Hardened, Leader (section 2) |
| Kit | Harm profile and armor by tier (section 4) |
| Aim | What the threat wants; what ends the encounter |
| Break | Morale triggers (section 3) |
| Spoils | What can be taken (section 5) |

## 2. Tiers

Tier describes **role and training, not toughness** (as in NPCs.md). A tier changes how the GM runs the person, not the attributes.

| Tier | Built as | Run as | Lead skill | Notes |
|---|---|---|---|---|
| Minor | Novice archetype | F12C minor NPC; may join an NPC Group of 2 to 8 identical Minors | 30 | One-hit rule: out of the fight on the first harm after armor |
| Standard | Competent archetype | Full NPC with HP; individual | 50 | Takes harm normally; breaks per section 3 |
| Hardened | Expert archetype | Full NPC with HP; individual | 70 | Not part of an NPC Group (F12C groups are identical Minors only) |
| Leader | Expert archetype plus **Leadership at 55** *(P)* | Full named NPC | 70 | Acts separately from groups (F12C mixed groups). Gives **no** numeric bonus to followers; see morale |

## 3. Behaviour and morale

No morale roll is added (F12: no automatic morale roll; F12C: GM's call). The triggers below tell the GM when a threat might break; the GM still decides from the fiction.

| Tier | May flee or surrender when |
|---|---|
| Minor | Half or more of the group is down, **or** the Leader is down or has left *(P: the leader trigger)* |
| Standard | The Leader is down or has left, **or** two-thirds of the band is down *(P)* |
| Hardened | The Leader is down **and** the objective is clearly lost, or when surrender is the only way to live *(P)* |
| Leader | When the objective is lost and the survivors can still be saved; otherwise holds to negotiate or withdraw *(P)* |

**Forcing a break.** A character who threatens credibly may make an ordinary opposed Intimidation or Persuasion check against the threat's WIL (existing social procedure); a win may establish the declared feasible concession or a reason to leave; never guarantees surrender or controls a character. Use raw WIL only when it is the appropriate active opposition; otherwise apply F16's ordinary resolution. No new numbers.

**Mercy and consequences.** A band that surrenders can be bargained with, disarmed, bound (F12 restraint) or released; the GM tracks reputation under Social Interaction. Taking prisoners is routine to propose and never forced.

## 4. Kit and era

Kit is **what the GM supplies from the equipment catalogue**, within what the era and F17D access allow. Harm profile and armor rating come from F12A (classes, armor 0–3, stacking cap 3). Suggested kit ranges *(P)*:

| Tier | Armor | Typical harm profile | Era notes |
|---|---:|---|---|
| Minor | 0 | Improvised or light hand weapon (Low to Moderate) | Signal Lost: improvised tools, a few handguns; Core: as local law and supply allow; Dead Zone: tools, clubs, bows |
| Standard | 0–1 | Light hand weapon, bow or handgun (Moderate to High) | Long guns only if the GM's campaign supply allows |
| Hardened | 1–2 | Heavy hand weapon, handgun or long gun (High to Extreme) | Only where ammunition supply is established |
| Leader | 1–2 | As Hardened | May carry the band's best piece; never exceeds armor cap 3 |

Era wording follows the NPC era adaptation lines (Signal Lost: armed opportunist or gang member, salvage crew member; Dead Zone: raider band member, salvager) and the armed-group era note (private security in Core; militia or raiders later). In Dead Zone, former Signal Lost gangs and crews have usually been reorganized or replaced (criminal organizations do not automatically survive the collapse), so GMs rebuild them from the Dead Zone era line. A Blackbox Protocol-trained threat placed in a later era uses the existing deficit table in NPCs.md.

## 5. Spoils

No random loot table. **Spoils are what the threat actually carries**, equipped by the GM from the catalogue at the time of building. Quantities are limited by carrying capacity and by the era's supply; finite supply (F17D, F20) is never refilled for free.

| Tier | Carried |
|---|---|
| Minor | Own weapon, simple clothing, a small amount of food or coin |
| Standard | Own kit and a share of the band's supplies |
| Hardened | Own kit, ammunition for it, a useful tool or item |
| Leader | Own kit plus the band's stash (location and guards are the GM's), as a scenario reward |

A recovered weapon needs ammunition and condition per F12A and F17; an inventory item recovered is recorded once (F17 transfer rules). Prices and availability stay in the Equipment Catalogue; this file sets none.

## 6. Threat groups (first set)

| ID | Group | Base | Tiers offered | Era focus | Aim | Spoils note |
|---|---|---|---|---|---|---|
| TH-01 | Street gang | NPC-11 Raider (Intimidation, Close Combat) | Minor, Standard, Leader | Signal Lost; Core as a local crew | Control a few blocks: racketeering, protection payments, local fights; will deal when outmatched | Cash, stolen goods, a small stash |
| TH-02 | Road raiders | NPC-11 Raider | Minor, Standard, Hardened, Leader | Signal Lost (road and shipment disputes); Dead Zone raider bands | Take a convoy or shipment; fight through losses until the Leader falls; reprisals follow | The cargo and the band's route knowledge |
| TH-03 | Toll crew | NPC-03 Security guard (Persuasion, Close Combat) | Minor, Standard, Hardened, Leader | Signal Lost (tolls, escorts and road access) | Hold a road or bridge, levy a toll, turn back or tax passers; hostile only if refused | Collected tolls, a post or barricade |
| TH-04 | Salvage crew | NPC-10 Scavenger | Minor, Standard, Hardened, Leader | Signal Lost and Dead Zone | Strip a site; defends a claim but prefers to bargain or withdraw | Salvage and tools |
| TH-05 | Enclave guards | NPC-03 Security guard | Minor, Standard, Hardened, Leader | Signal Lost (corporate and private enclaves); Core security | Hold a boundary for an employer or enclave authority; may be persuaded, bribed or relieved | Official kit; actual authority is the setting's |
| TH-06 | Syndicate enforcers | NPC-11 Raider, with Persuasion at supporting level | Standard, Hardened, Leader | Signal Lost (organized crime that survives the collapse in local form); changed or absent in Dead Zone | Muscle for a criminal syndicate: collect protection payments and debts, intimidate or silence rivals and informants, guard the syndicate's goods and people; prefer a quiet threat to open violence that draws attention | Cash, ledgers, favours and the syndicate's goods; leverage over its bosses |

TH-03 and TH-05 use the NPC-03 skills (Search, Surveillance, Close Combat, Persuasion, Communications). Gangs, raiders and enforcers use NPC-11 (Intimidation, Survival, Search, Close Combat, Stealth). No group is hostile by default: disposition is Variable or Hostile per the base archetype and can be changed by the social rules.

## 7. Historical judgment calls and calibration obligations

1. Leader skill: **Leadership 55** (supporting 15 below the Expert lead) added to NPC-03, NPC-10 and NPC-11, none of which lists Leadership.
2. The four-tier labels (Minor, Standard, Hardened, Leader) as a mapping onto Novice, Competent and Expert, with Leader as a role not a tier.
3. The morale trigger table in section 3 (kept as GM discretion, no roll).
4. The kit and armor ranges in section 4. These follow the F12A classes; no new values.
5. The first set of six threat groups and their aims, taken from the Signal Lost baseline: localized gangs and racketeering, road and shipment disputes, successor authorities, enclaves and patronage networks. They are generic types, not canon events or named factions; Originally awaiting owner disposition; OD-31 approves the scoped fictional types only.
6. Use GM-02A (OD-30) for the preliminary encounter benchmark, not a guarantee of fairness. F36 must calibrate it.
7. TH-06 (syndicate enforcers) adds Persuasion to the NPC-11 skill list at the supporting level (15 below the lead). Canon basis: the criminal organization classification (racketeering, kidnapping and ransom, smuggling and arms trafficking as activities) and the rule that criminal organizations do not automatically survive the collapse. The label "syndicate enforcer" is mine, not canon. TH-03 and TH-05 keep NPC-03's own list.
8. Persuasion or Intimidation against WIL to force a break reuses existing opposed-check rules and adds no numbers.

OD-31 approves these scenario templates as working defaults, with all numbers provisional pending F36. Morale triggers are illustrative, not necessary conditions. No automatic reward, entitlement or access; record only actual carried or established resources. Playtest must test pacing, defensive agency, the Minor group harm rate and whether surrender and withdrawal happen often enough.

**GM ONLY — END**
