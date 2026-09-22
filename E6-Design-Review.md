# Quaervarr E6 — Design Review
**Working draft v0.1 · September 2026 · For prospective design reviewers**

> **Purpose:** This is a discussion document, not the Player Handbook or a promise that every listed ability is implemented. We are looking for structural weaknesses, missing character options, unintended combinations and unclear rules *before* committing to the full implementation.

## 1. What we're building

Quaervarr is a revived Neverwinter Nights: Enhanced Edition persistent world with a low-magic atmosphere and an **E6** progression system. Characters stop gaining ordinary class levels at **level 6**, but continue to develop by spending earned XP on enhancements. The intention is to keep lower-level D&D threats, equipment and character identities relevant while allowing long-term progression and specialised builds.

The world is deliberately low magic: a **+1 item is desirable**, **+2 is rare**, and **+3 is exceptional**; +4 equipment is not part of the intended normal economy. E6 therefore needs to offer satisfying advancement without relying on ever-escalating equipment or conventional high-level class progression.

The original Quaervarr existed as a persistent world. This project is both a revival of that world and a substantial redesign of its character progression. World content, lore and server rules beyond E6 are outside the scope of this document.

## 2. The core progression rules

- **Level cap:** Six actual character levels. Characters cannot take level 7, including prestige-class levels.
- **Enhancement cost:** One post-cap enhancement costs **5,000 XP** under the current general model. Individual exceptions, if any, must be documented explicitly.
- **XP floor:** Characters retain a **15,000 XP floor**; purchasing enhancements must not push them below it.
- **Each enhancement also grants +1 HP.** This is a general progression benefit, not a substitute for higher-level hit dice.
- **Purchases are permanent character progression.** The authoritative E6 purchase record is held in the character's persistent Lifestone/BIC data. The purchasing system must check eligibility and record each purchase.
- **No automatic level-equivalent package:** E6 is not intended to quietly recreate levels 7–10 through escalating rank bonuses.

### Global enhancement ranks

| Rank | Enhancements purchased | Role |
|---|---:|---|
| Veteran | 5 | Unlocks eligible choices |
| Hero | 10 | Unlocks eligible choices |
| Legend | 15 | Unlocks eligible choices |
| Incarnate | 20 | Unlocks eligible choices |

Ranks are **eligibility gates**, not automatic increases to attack, saves, damage or other statistics. An enhancement can require a rank *and* class, feat, skill or other prerequisites. A character may continue purchasing enhancements beyond Incarnate where eligible options exist.

**Review question:** Do characters retain meaningful and varied purchase choices at 10, 15, 20 and beyond, or do some builds run out of attractive options?

## 3. Enhancement categories and choices

The catalogue includes general, martial, spellcaster, class-specific and prestige-path enhancements. Existing NWN feats are reused where their mechanics actually work at the E6 level cap. Custom enhancements are reserved for effects that the stock engine cannot provide or that are intentionally different.

Enhancements may be weapon-, skill-, school-, enemy- or domain-specific. These selections must be stored individually, with family limits and repeatability enforced by the purchase system. A character should not be able to buy the same non-repeatable benefit twice simply because it has different internal identifiers.

We are deliberately **not** treating a feat's presence on the character sheet as proof that it works. Some stock abilities depend on actual class or prestige-class levels, daily-use counters or engine calculations.

**Review questions:** Which choices are traps? Are any prerequisites impossible to satisfy at level 6? Can a character inadvertently lock themselves out of an intended build? Are there combinations that dominate all alternatives?

## 4. Prestige paths without prestige-class levels

Prestige paths provide a way to specialise after reaching the level cap **without taking actual prestige-class levels**. A character may choose **one prestige path**. Each path has a gateway defining eligibility and identity; subsequent enhancements represent further mastery.

Prestige maturity is tracked separately from global enhancement rank. The number of enhancements bought **after entering the prestige path** determines its maturity; those purchases need not all be prestige-specific.

| Prestige maturity | Further enhancements after entry |
|---|---:|
| Veteran | 5 |
| Hero | 10 |
| Legend | 15 |
| Incarnate | 20 |

This distinction matters: a character may be a global Legend but only a prestige Veteran if they entered the path later. Some prestige enhancements require both their gateway and a particular prestige maturity.

Prestige paths under design include **Weapon Master, Mystic Archer, Nightblade, Harper, Divine Champion** and **Arcane Scholar**. They do not all use identical prerequisites or offer identical numbers of enhancements. Existing class identity should matter; the prestige path should not erase the character's original six levels.

**Review questions:** Is the one-path limit restrictive in a useful way? Are late prestige entrants disadvantaged beyond the intended delay? Do prestige options overwhelm the base-class and general pools?

## 5. Selected path examples

These examples illustrate design intent. They are **not** a complete or fully verified catalogue.

### Weapon Master

A specialist in a chosen weapon, with critical-hit mechanics at the centre of the path. **Weapon of Choice** binds the weapon and is intended to cost **0 XP**, because the selection alone gives no bonus. Superior Weapon Focus, Increase Multiplier and Ki Critical are among the subsequent enhancements, with prestige maturity gates where appropriate. Improved Critical remains available in the **Martial** pool at global Legend; it is not an early Weapon Master giveaway. A later, distinct Superior Weapon Focus enhancement is intended to provide a **fixed +1 attack bonus with the chosen weapon**, not a bonus that grows with rank.

The exact weapon eligibility needs to be settled in the catalogue: our discussions have considered broader weapon coverage, including ranged weapons, but this remains subject to engine testing and final rules approval.

### Mystic Archer

A bow-focused path, **not crossbows**. Planned abilities include Enchant Arrow, Seeker Arrow, Imbue Arrow, Hail of Arrows and Arrow of Death, with stronger abilities gated by prestige maturity. Several stock abilities still need testing without actual Arcane Archer levels.

### Nightblade

A non-Good stealth/assassination path drawing on Rogue, Assassin, Shadowdancer and Blackguard-style abilities. Characters who already possess Evasion through Rogue or Monk need not buy it again; others have an Evasion-based entry option with a Dexterity requirement. Death Attack, sneak-attack stacking, shadow abilities and prestige spell-like abilities require mechanical validation.

### Other paths

- **Divine Champion:** divine combat and domain-linked enhancements; divine powers require tests for activation and uses at zero actual prestige levels.
- **Harper:** support, skills, protective blessings and limited spell-like abilities; borrowed Harper Scout mechanics require tests.
- **Arcane Scholar:** deep specialisation in one spell family or school, with limited exceptional higher-level casting; no unrestricted progression to ordinary high-level spellcasting.

## 6. Base-class identity

The enhancement system must remain useful to characters who never enter a prestige path. Class-specific options currently under consideration include:

- **Fighter:** weapon specialisation and martial mastery, with some choices deliberately incompatible with the Weapon Master gateway.
- **Ranger:** further Favoured Enemy development and **Master Hunter**, a specialised bonus against selected favoured enemies (up to three distinct picks), plus proposed additional spell slots.
- **Paladin:** proposed additional spell slots through Sacred Calling, distinct from Divine Champion progression.
- **Druid:** Wild Shape progression, improved companions and longer-lasting summons.
- **Monk:** later monk abilities such as defensive, resistance and ki-themed enhancements, subject to testing at Monk 6.
- **Rogue:** advanced defensive, skill and sneak-attack options, subject to testing at Rogue 6.
- **Bard and primary spellcasters:** music, metamagic, spell focus and other specialisation without assuming ordinary post-sixth-level spell progression.

This is illustrative, not an exhaustive list of classes or feats. A full catalogue accompanies the technical design work.

**Review question:** Can every base class make an interesting long-term character *without* choosing a prestige path?

## 7. Implementation and evidence

The E6 system is being built on **NWN:EE with NWNX**. The server currently has a working level-cap mechanism and working NWNX feat-granting tests. Enhancement IDs are distinct from stock feat IDs, so the purchase ledger can represent both stock-backed and bespoke benefits.

We use two **separate** tracking fields:

| Implementation status | Meaning |
|---|---|
| As Is | Existing engine mechanic is expected to meet the design, but may not yet have been tested in our E6 context |
| Test | Feasibility or actual behaviour remains uncertain; this includes proposed modifications until proven possible |
| Create | A bespoke implementation is required by design or because the stock mechanic has failed |

| Test result | Meaning |
|---|---|
| Untested | No completed in-game evidence |
| Pass | Expected effect observed under recorded conditions |
| Fail | Expected effect not achieved |
| Blocked | Cannot complete test until another dependency is resolved |

**Confirmed narrow test results so far:** On a Fighter 6 with **zero actual Weapon Master levels**, Weapon of Choice: Longsword plus Superior Weapon Focus produced the expected +1 attack bonus; Increase Multiplier raised longsword critical multiplier from ×2 to ×3; Ki Critical widened threat range from 19–20 to 17–20; and adding Improved Critical produced 15–20 ×3. Re-equipping the weapon was needed to refresh some displayed mechanics. Stock Epic Superior Weapon Focus instead reduced attack bonus by 3 at WM 0, so the intended fixed +1 version requires a custom solution. Ki Damage appeared on the character sheet but could not be activated in the tested configuration; a custom multi-round version is being considered but its feasibility is **not yet established**.

A **heavy-crossbow Weapon of Choice / Improved Critical / Superior Weapon Focus** test is the next planned experiment. No crossbow result is claimed yet.

## 8. Character records and player interface

A character's stock Feats tab is **not sufficient** as their long-term E6 record. Some purchased enhancements will be genuine NWN feats; others will be scripted bonuses, spell-slot changes or entirely custom abilities. The player needs one readable view of **both**:

1. Ordinary character data from levels 1–6, including existing engine feats and relevant class abilities.
2. E6 purchases and selections from the persistent Lifestone ledger, including enhancement and prestige ranks.

The character data and Lifestone ledger remain authoritative for their respective information. A proposed **Character Journal** would read both and display a unified record rather than maintaining a duplicate list of pre-E6 feats. We should not pretend the engine always knows *why* a feat was granted: the E6 ledger identifies E6 purchases; other possessed feats may come from level-up, class features or other engine sources.

A chat-based journal is the simplest initial interface. A richer NUI window is a possible later improvement, subject to implementation testing. A HAK is **not assumed** to be necessary merely to present the journal.

**Review question:** What does a player need to see to plan their next purchase and verify their entire build without consulting a developer?

## 9. Development and community involvement

**Now — small design review:** Invite approximately three to five reviewers with complementary interests: character optimisation, spellcasting, roleplay/usability and NWN building or scripting. Give them the core rules and catalogue. Ask them to build example characters at level 6 and after 10 and 20 enhancement purchases, identify dead ends, find overpowering combinations and report missing archetypes. The project owner retains final design decisions.

**Next — developer testing:** Establish feasibility for all Test items, particularly abilities tied to actual class levels, activation counters, spellcasting and interacting combat mechanics. Record test character, prerequisites, steps, expected and actual result, module build and tester.

**Closed technical testing:** Once purchasing, persistence and the complete character journal function, invite a larger group to validate purchases, eligibility, logout/restart persistence and class-specific mechanics.

**Alpha:** Open to a wider group when the essential E6 framework is usable. Distribute structured class/path test sheets rather than asking for vague impressions. Regression-test passing mechanics after shared-code changes.

## 10. What reviewers should challenge

Please focus on **structural questions**, not only whether a particular feat should cost more or less:

1. **Coverage:** Which viable level-6 archetypes have no satisfying progression path?
2. **Choice:** At 5, 10, 15, 20 and 25 enhancements, are there meaningful alternatives or an obvious mandatory sequence?
3. **Dead ends:** Are there unreachable prerequisites, incompatible choices that aren't signposted, or purchases that stop working as intended?
4. **Combinations:** Which interactions could break combat, spellcasting, stealth, summons or the low-magic economy?
5. **Prestige balance:** Are prestige paths attractive without making six-level base-class mastery pointless?
6. **Clarity:** Could a new player understand ranks, prestige maturity, XP spending and the one-prestige-path rule?
7. **Engine feasibility:** Which proposed effects should be proven in NWN:EE/NWNX *before* they become published rules?

### Suggested reviewer exercise

Create **two different level-6 characters**. For each, choose enhancements at purchase numbers **5, 10 and 20**, showing prerequisites and your intended playstyle. Identify one purchase you would never take, one you feel compelled to take and one character concept the catalogue does not support. If you discover an exploit or impossible prerequisite, provide the exact feat combination or rule interaction so we can reproduce it.

## 11. Open decisions — not promises

- Final eligibility for Weapon Master's Weapon of Choice, particularly bows, crossbows and thrown weapons.
- Whether a technically feasible, balanced multi-round Ki Damage replacement is possible.
- Exact implementation of additional spell slots, summon duration changes, companions and abilities hardcoded to higher class levels.
- Final enhancement catalogue, individual prerequisites, repeatability and any exceptional costs.
- Final presentation and usability of the complete Character Journal.
- Wider world rules and content outside the E6 system.

**Feedback requested:** Please identify the rule or enhancement concerned, describe the problem, give a concrete example build where possible and distinguish a design objection from a suspected engine limitation. The aim of this review is to find expensive mistakes while we can still change the design.
