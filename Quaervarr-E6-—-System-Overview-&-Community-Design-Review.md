**October 2026 · Community discussion draft**

## Purpose

I have completed the core E6 character progression system for **Quaervarr**, my *Neverwinter Nights: Enhanced Edition* persistent world. The enhancement framework and its integrated categories have been built, compiled and tested, including purchasing, prerequisites, refunds and persistence.

I am inviting feedback on the **balance, variety and long-term appeal** of the system, as well as ideas for future enhancements. This is a design discussion, not a promise that every potential new ability will be added.

## 1. The idea behind Quaervarr E6

Quaervarr is a revival of my original persistent world, rebuilt around a low-magic atmosphere and an E6 progression system. Characters gain their first **six class levels normally**, then continue to develop by purchasing enhancements with experience points rather than gaining further levels.

I want lower-level D&D challenges to remain relevant. A group of orcs should still be dangerous; an experienced warrior should be formidable without becoming invulnerable; and magic should feel significant without overwhelming other ways to solve problems.

The intended equipment economy reflects that approach:

- **+1 equipment** is desirable.
- **+2 equipment** is rare.
- **+3 equipment** is exceptional.
- **+4 equipment** is not part of the intended normal economy.

Long-term advancement should come from meaningful character choices, not simply an endless cycle of higher levels and more powerful equipment.

## 2. Core progression rules

| Mechanic | Rule |
|---|---|
| Maximum character level | 6 |
| Standard enhancement cost | 5,000 XP |
| Minimum retained XP | 15,000 XP |
| Enhancement HP | +1 permanent HP per standard enhancement, up to the enhancement HP cap of 20 |
| Purchases | Recorded persistently in the character's Lifestone |
| Duplicate purchases | Blocked unless the enhancement is explicitly repeatable |
| Prerequisites | Enforced before purchase |
| Refunds | Supported through the Lifestone and training-credit system |

### Enhancement ranks

| Rank | Active enhancements required |
|---|---:|
| Veteran | 5 |
| Hero | 10 |
| Legend | 15 |
| Incarnate | 20 |

Ranks are **eligibility gates**, not automatic increases to attack, damage, saves or other statistics. A character can continue purchasing eligible enhancements beyond Incarnate.

An enhancement may require a particular rank alongside class levels, feats or other conditions. This gives me control over the pace at which stronger abilities become available without recreating ordinary high-level progression.

**Feedback wanted:** Are the milestones sensible? Will characters still have interesting options after 10, 15, 20 and 25 purchases?

## 3. How enhancements work

The system runs on **NWN:EE with NWNX**. I have built a modular catalogue and eligibility framework that supports:

- Existing NWN feats, where their mechanics work at level 6.
- Custom scripted abilities and other character benefits.
- Class-level, feat and enhancement-rank prerequisites.
- Repeatable enhancements and limits on related enhancement families.
- XP purchases and training credits.
- Duplicate-purchase prevention.
- Persistent purchase records and refunds.

Enhancements have their own identifiers, distinct from stock NWN feat numbers. This lets the Lifestone record both conventional feats and custom benefits.

I have also tested stock abilities rather than assuming that granting a feat guarantees it works. Some NWN mechanics rely on hardcoded class-level calculations or daily-use counters, so they need particular care.

### Learning through trainers

Characters learn enhancements through appropriate NPC trainers. I prefer this to a single unrestricted shopping menu because it gives advancement a place in the world. Trainers can reflect a character's martial, magical, divine or other interests, and their conversations can enforce the relevant requirements.

## 4. General enhancements

Alongside class-specific options, characters can develop through broader enhancement categories, including:

- Weapon and martial specialisation.
- Skills and skill improvement.
- Ability scores, resilience and other general benefits.
- Spellcasting, metamagic and magical specialisation.

Some enhancements support a wide range of builds; others require prior investment in a particular feat, weapon, skill or type of magic.

My aim is to create **genuine choices**, not a system in which every character eventually purchases the same optimal set of bonuses.

**Feedback wanted:** Which options look indispensable, which are unattractive, and which combinations might become disproportionately powerful?

## 5. Base-class enhancements

I have completed the integration and testing of the class enhancement categories. The intention is to let every base class develop its existing identity beyond level 6, rather than turn every character into a similar all-purpose adventurer.

### Barbarian

Barbarian enhancements emphasise toughness, damage resistance and Rage. Options include **Steel Skin**, **Iron Skin** and **Terrifying Rage**, giving experienced Barbarians more resilience and a distinctive way to unsettle opponents.

### Bard

Bards can improve their music, supporting abilities and magical versatility. The completed Bard options include enhancements such as **Curse Song**, **Extra Music**, **Lingering Song** and **Lasting Inspiration**, alongside **Rallying Cry**, a custom party-support ability.

### Cleric

Clerics can draw on general spellcaster enhancements and the shared **Divine** category. **Divine Might**, **Divine Shield** and **Extra Turning** offer ways to develop divine combat and turning abilities. I am also interested in further work on domains and deity-linked choices.

### Druid

Druid enhancements focus on **Wild Shape, animal companions and summoning**. The aim is to let one Druid specialise in transformations while another invests in companions or summoned creatures. Additional Wild Shape forms and related abilities have been a particular area of development.

### Fighter

Fighters can pursue additional weapon specialisation and martial abilities, building on the feats and weapon choices made during their first six levels. I want a dedicated Fighter to remain a formidable martial specialist without simply granting unrestricted numerical increases.

### Monk

Monk enhancements develop unarmed combat, defences and ki-related abilities. These are designed to preserve the class's distinctive combination of mobility, resilience and martial discipline.

### Paladin

Paladins share access to **Divine Might**, **Divine Shield** and **Extra Turning**. Their additional divine enhancements include **Extra Smiting**, **Divine Wrath**, **Great Smiting** and **Stand of Faith**. Great Smiting requires **Hero** rank, and Stand of Faith requires **Legend** rank.

### Ranger

Ranger progression develops **Favoured Enemy** specialisation, martial effectiveness and limited spellcasting. **Master Hunter** supports further investment in selected Favoured Enemies, allowing Rangers to define the creatures they are especially skilled at hunting.

### Rogue

Rogue enhancements emphasise skills, avoiding danger and exploiting an opponent's vulnerabilities. I want Rogues to retain their importance in exploration and problem-solving, not just gain additional combat damage.

### Sorcerer

Sorcerers can develop their existing spells through general spellcaster enhancements, including options that improve spellcasting flexibility and effectiveness without opening unrestricted higher-level magic.

### Wizard

Wizards likewise gain ways to improve and specialise in their existing spellcasting. I want magical preparation, spell selection and deliberate specialisation to matter, while keeping the level-6 limit meaningful.

**Feedback wanted:** Which classes have the most satisfying progression? Which are missing a distinctive option? What new abilities would strengthen class identity without simply increasing raw power?

## 6. Experience, progression and roleplay

One of my concerns with persistent worlds is the difference between players who can spend many hours grinding XP and those who have much less time available.

E6 prevents endless conventional levelling, but characters who accumulate many enhancements will still become more capable. I want progress to feel worthwhile without making casual players feel that they can never catch up enough to participate.

I also intend to reward **roleplaying, exploration and cooperation**, not only monster kills. On the original Quaervarr, I awarded XP for roleplay and used trusted Player Helpers who could reward good roleplaying when a DM was unavailable. That approach worked well, and I would like to preserve its spirit.

**Feedback wanted:** How quickly should an active character earn an enhancement? How can the system reward sustained play without encouraging repetitive grinding?

## 7. The Lifestone, refunds and character information

The **Lifestone** is the character's persistent record of E6 purchases. It matters because not every enhancement appears as an ordinary feat on the character sheet.

The purchasing and refund systems have been tested. Refunds reverse the relevant enhancement benefits and provide a training credit under the established rules.

A fuller **Character Journal** remains an idea for future development. It could bring together ordinary character information, E6 purchases, ranks and useful planning information in one place, without replacing the authoritative character data and Lifestone records.

**Feedback wanted:** What would players most need to see when planning their next enhancement? Would a comprehensive journal be worthwhile, or would a simpler purchase ledger be enough?

## 8. What's complete — and what comes next

The **core E6 enhancement system is built**. I have integrated the general and class categories and tested the end-to-end purchasing framework, including:

- Eligibility and prerequisite checks.
- Enhancement-rank requirements.
- Feat granting and supported custom effects.
- XP costs and enhancement HP.
- Duplicate-purchase restrictions.
- Refunds and training credits.
- Persistence across sessions and server restarts.

That does **not** mean every possible enhancement is already in the game or that all future design decisions are settled. Individual abilities may still benefit from balancing, refinement or further testing.

My next priority is to improve the **quality and breadth of the choices**, rather than add complexity for its own sake.

Ideas I would particularly welcome include:

- Tactical abilities that create new decisions in combat.
- Defensive and utility choices for martial characters.
- Exploration, survival and non-combat abilities.
- Better ways for party members to cooperate.
- Deity- and domain-linked divine abilities.
- Magical specialisation that rewards preparation rather than raw power.
- Interesting enhancements for character concepts that the current catalogue does not support well.

I am less interested in adding endless +1 bonuses merely to create more things to buy.

## 9. What I'd like reviewers to challenge

Please be critical and specific. I am especially interested in:

1. **Balance:** Are there combinations that trivialise encounters or overshadow other characters?
2. **Choice:** Are some enhancements effectively mandatory? Are others never worth buying?
3. **Coverage:** Which viable level-6 character concepts have no satisfying route forward?
4. **Progression:** Are there enough appealing options at Veteran, Hero, Legend, Incarnate and beyond?
5. **Dead ends:** Are any prerequisites confusing, contradictory or impossible to meet?
6. **Usability:** Are training, purchases, refunds and ranks clear to players?
7. **New ideas:** What additional enhancements would fit the low-magic E6 philosophy?

### Suggested reviewer exercise

Design **two different level-6 characters** using the enhancement catalogue. For each, plan your purchases up to **5, 10 and 20 enhancements**.

Then tell me:

- What would you buy first, and why?
- Which enhancement would you never choose?
- Is there a combination you would feel compelled to take?
- Did any prerequisite block a reasonable build?
- What ability do you wish existed?
- Would you enjoy continuing to develop the character after level 6?

Concrete builds, feat combinations and examples are particularly useful. If you find a potential exploit, please explain how it works so I can reproduce it.

## 10. Closing thoughts

Building the E6 system has been one of the largest parts of reviving Quaervarr. I now have a working foundation for character advancement that preserves the importance of the first six levels while offering meaningful long-term development.

The next challenge is to make the enhancement choices as varied, balanced and enjoyable as possible.

I welcome constructive criticism, unusual character builds, mechanical edge cases and ideas for future enhancements. I will make the final design decisions, but informed feedback will help me make better ones.

**The framework is built. Now I want to make the choices within it as interesting as possible.**
