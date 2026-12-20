# Thunder Monk (Invoker) – Leveling to Endgame Guide

Path of Exile 2, patch 1.0 (Conquerors of Wraeclast).
You level as a thunder-slammer (Falling Thunder) and switch at level 41 to a Whirling Assault spin with Falling
Thunder as the finisher. Invoker Monk with a quarterstaff.

Sources: gem unlock levels, trees and all numbers from Path of Building PoE2 v0.26.0; skill and item text checked
on poe2db (1.0.0c); campaign notes from poe-vault's "Stormwave Monk Leveling Build" (Dec 16, 2026).

**Path of Building** (PoE2 v0.26.0 or newer: Import/Export Build → Import from code → paste the file's contents):
- [pob-code.txt](pob-code.txt): **level 40**, Falling Thunder. Complete: 4 ascendancy points, every gear slot, flasks and charms.
- [pob-code-endgame.txt](pob-code-endgame.txt): **level 90**, Whirling Assault + Falling Thunder, maps. Complete: all 8 ascendancy
  points, every gear slot, jewel, flasks and charms.

Both pass every check: attributes, Spirit, 75% resistances, and every gem and unique exists in 1.0.

> **Key fact:** Whirling Assault is a tier 11 gem, so you can't use it before **character level 41**.

## Ascendancy: Invoker

| When | Points | Take |
|---|---|---|
| **Act 2**: Trial of the Sekhemas | 1–2 | Shock Effect → **I am the Thunder...** (15% of damage as extra Lightning; Shocking can create Shocked Ground) |
| **Act 3**: Trial of Chaos | 3–4 | Elemental Damage → **...and I Shall Rage** (grants **Unbound Avatar**) |
| Endgame trials | 5–6 | Critical Damage → **Sunder my Enemies...** (Critical Hits ignore enemy elemental resistances). Take it once you crit often. |
| Endgame trials | 7–8 | Evasion and Energy Shield → **Lead me through Grace...** (Spirit from your body armour). Take it once you have a good evasion/ES body armour. |

The level 40 code has points 1–4; the endgame code has all 8.

### The ascendancy skills, and how they fit

Invoker grants three skills. The old version of this guide used none of them.

| Skill (node) | What it does (poe2db) | In this build |
|---|---|---|
| **Unbound Avatar** (...and I Shall Rage) | Inflicting elemental ailments (Shock, Chill, Freeze, Ignite) with hits builds Unbound Fury. At 100 Fury, use the skill to become **Unbound for 8–10 s: 50% more Elemental Damage**, and all hit damage builds every ailment. 12 s cooldown. | **Taken.** Everything here Shocks and Chills, so Fury fills fast, especially in packs. Press it when it lights up. PoB, level 90 while Unbound: spin **+43%**, slam **+47%**. At level 40: +44%. |
| **Elemental Expression** (...and Scatter Them to the Winds) | Melee Critical Hits trigger an explosion, bolt or icy wave (0.25 s cooldown). Which one depends on your Str/Dex/Int. | Good: about 6k DPS on top of the spin in PoB. But it costs 2 more points than Sunder alone, and you'd lose Grace (Spirit) or Rage. |
| **Meditate** (Faith is a Choice) | Channel to recharge Energy Shield, which can overflow. Ends when you're hit. | A standing-still defensive skill. It doesn't fit a build that spins through packs. |

### Why these 8 points

Tested in PoB on the old guide's endgame build (spin and slam DPS, Spirit). The percentages are relative, so they carry over to the new build:

| 8 points | Spin | Slam | Spirit | Verdict |
|---|---|---|---|---|
| Thunder, Blizzard, Sunder, Grace (old guide) | baseline | baseline | passes | Safe, but uses none of the ascendancy skills. |
| **Thunder, Rage, Sunder, Grace** (used) | −11% when not Unbound, **+25% while Unbound**; about +11% overall if you're Unbound 60% of the time | −10% / +32% | passes | **Used.** Better than Blizzard once you're Unbound more than **31%** of the time. The most you can be Unbound is about 80% (10 s out of 12). |
| Thunder, Sunder, Scatter, Grace | −10%, plus Elemental Expression ≈ +11% | −9% | passes | About even with the old setup. Rage is stronger. |
| Thunder, Blizzard, Sunder, Scatter (no Grace) | +2.5% | +2% | **fails by 134 Spirit** | Without Grace, the Spirit skills don't fit. |
| Thunder, Blizzard, Rage, Sunder (no Grace) | +1% | +1% | **fails** | Same problem. |

At level 40, Blizzard instead of Rage would give +1.8%, while Unbound gives +44%. So Rage wins as soon as you're
Unbound even 5% of the time.

The other Monk ascendancies were compared on what they do, not in PoB:
- **Acolyte of Chayula** is built around Chaos damage and Flames of Chayula.
- **Martial Artist** is built around Combo, Hollow techniques and rune tattoos.

Neither has extra elemental damage, a way to ignore resistances on crits, or Spirit from armour. This build needs all three.

## Spirit: what to reserve and when

You get Spirit from three campaign quests:
- Act 1, King in the Mists: +30.
- Act 3, Ignagduk: +30.
- Interlude 3, Lythara (Kriar Village): +40.

Gear can add more: an amulet or body armour can roll +30 to +50 Spirit, and a Solar Amulet has +10–15 Spirit as its implicit.
*(The old guide said "Act 5, The Blighted, +40 Spirit". That's wrong for 1.0: the +40 is Lythara in Interlude 3.)*

Once you take **Lead me through Grace...**, gear can't give you Spirit any more. Instead you get +1 Spirit per 8 energy
shield and per 20 evasion on your body armour. The endgame body armour gives **115 Spirit** this way.

| Stage | Spirit | Reserve | Left |
|---|---|---|---|
| Level 10 (King in the Mists) | 30 | **Herald of Thunder** | 0 |
| Level 26 to Act 3 | 30 + gear | + **Lingering Illusion** once gear Spirit reaches 60 | – |
| Level 40 (PoB code) | 60 quests + 12 amulet + 35 body = **107** | Herald of Thunder, Lingering Illusion, **Wind Dancer** (90), +10 for Clarity I on Wind Dancer | 7 |
| Endgame, with Grace (PoB code) | 100 quests + 115 body = **215** | **Cast on Critical** (100) with Profane Ritual, Herald of Thunder (30), **Elemental Conflux** (54), **Attrition** (30) | 1 |

| Option | Verdict |
|---|---|
| **Herald of Thunder** | Core from level 10. Killing Shocked enemies makes your next attacks release lightning bolts, and Coming Calamity (endgame tree) gives 40% Lightning damage while it's active. |
| **Lingering Illusion** | Dodge rolling leaves a copy; when enemies destroy it you get a Power Charge, which Falling Thunder spends. Use it while leveling. At endgame Cast on Critical (Profane Ritual) gives the charges instead. |
| **Wind Dancer** | Evasion stages that become a knockback when you're hit. Cheap defence for leveling. At endgame it's turned off: the Spirit goes to damage. |
| **Cast on Critical** + Profane Ritual | Endgame, 100 Spirit. Crits fill it, it casts Profane Ritual, and each ritual gives a Power Charge. That feeds Charged Staff and Falling Thunder. |
| **Elemental Conflux** | Endgame: 53–59% more damage of a random element. Worth 13% spin and 16% slam in PoB. Needs 103+ Int, which the endgame has. |
| **Attrition** | Endgame, replaces Herald of Ice. Up to 59% more hit damage against Rares and Uniques the longer they're near you. PoB, boss 30 s into the fight: spin **+14%**, slam **+14%**. Gem level 13 (needs 51 Str); higher levels need more Str than the build has. |
| Herald of Ice | Was in the old guide's endgame. Worth only 0.7% in PoB (the build rarely Shatters), so its 50 Spirit goes to Attrition. The gem stays in the PoB code, turned off. |
| Banners, other heralds | Not picked: the Spirit is already used. |

## Support gems drop by area level

Support gems come from Uncut Support Gems, and their tier depends on the area level they drop in, not your
character level:

| Support tier | First drops at area level |
|---|---|
| 1 | from the start |
| 2 | 16 |
| 3 | 33 |
| 4 | 45 |
| 5 | 55 |

A level 40 character (area level ~44) has tier 1–3 supports. Every support named for a leveling stage here is one
that drops by then.

## Skill gem unlock levels

A skill gem's tier equals the Uncut Skill Gem level it needs, and each gem level needs a character level.

| Character level | Unlocks |
|---|---|
| 1 | **Falling Thunder**, Killing Palm, Frost Bomb, Glacial Cascade |
| 10 | **Herald of Thunder**, Wind Dancer |
| 14 | Tempest Flurry, Ice Strike |
| 22 | **Storm Wave, Siphoning Strike** |
| Act 2 trial | **I am the Thunder...** |
| 26 | **Lingering Illusion** |
| 31 | Charged Staff, Mantra of Destruction |
| Act 3 trial | **...and I Shall Rage**: Unbound Avatar |
| **41** | **Whirling Assault** |
| 52 | Flicker Strike |
| 58 | Cast on Critical, Elemental Conflux |

## Leveling plan

### Stage 1: levels 1–21 (Act 1 to early Act 2)
- **Main skill:** Falling Thunder + Elemental Armament I + Concentrated Area.
- **Bosses:** Glacial Cascade. Hit with the tip of the cascade, where the damage is highest.
- **Packs:** Killing Palm executes low-life enemies and grants Power Charges. Falling Thunder spends them (30% more damage per charge).
- **Level 10:** Herald of Thunder.
- **Weapon:** buy quarterstaffs from vendors (flat Lightning, % Physical, attack speed). Check vendors at every town visit.
  - **Option:** the Hollow Palm Technique keystone lets you fight unarmed, with damage based on skill level, so you don't need to find a staff. Refund it once you find a good staff.

### Stage 2: levels 22–40 (Acts 2–4)
- **Loop:** Storm Wave (applies Shock) → Siphoning Strike on Shocked enemies (Power Charges) → Falling Thunder (spends them).
  On bosses, open with Frost Bomb for Exposure. When Unbound Avatar lights up, press it before Falling Thunder.
- **Falling Thunder supports**, picked by a search over the supports that drop by then (see "Support gems drop by
  area level" below):
  - **Levels 22–32** (tier 1–2): Concentrated Area, Heavy Projectiles I, Rapid Attacks I, Elemental Armament II, Lightning Attunement.
  - **From area level 33** (tier 3): Rapid Attacks I → **Elemental Focus**, Heavy Projectiles I → **Heavy Projectiles II**.
  - Close Combat II (tier 5) and Culmination II (tier 5) only drop from area level 55; they're for the endgame set.
- **Act 3:** the first guaranteed Lesser Jeweller's Orb is in Sandswept Marsh. Use it on Falling Thunder.
- **Level 26:** Lingering Illusion.

### Stage 3: level 41 onward (switch to the spin)
- **Whirling Assault** becomes the main skill. Falling Thunder stays as the finisher.
  Early on: Elemental Armament II, Magnified Area II, Close Combat I. Then move toward the endgame set below as lineage supports drop.
- **Acts 4 and after:** Greater Jeweller's Orbs give a 4th support slot. Put it on Falling Thunder first.

## Level 40 (the PoB code)

### Gems

| Skill | Level | Supports |
|---|---|---|
| Falling Thunder | 10 | Concentrated Area, Heavy Projectiles II, Elemental Focus, Elemental Armament II, Lightning Attunement |
| Storm Wave | 10 | Magnified Area I, Shock, Amplification |
| Siphoning Strike | 10 | Charge Profusion I |
| Killing Palm | 10 | Charge Profusion I, Soul Drain |
| Frost Bomb | 10 | Potent Exposure, Prolonged Duration I |
| Lingering Illusion | 10 | Charge Profusion I |
| Wind Dancer | 10 | Clarity I (+10 Spirit) |
| Herald of Thunder | 10 | – |
| Unbound Avatar | from the ascendancy | – |

**Utility skills get supports for their job, not their damage** (poe2db text; all drop by level 40):
- **Storm Wave** is the Shock applier: **Shock** (100% more Shock chance) and **Amplification** (30% stronger Shocks).
  Shock feeds Siphoning Strike, Unbound Avatar's Fury and every lightning hit.
- **Siphoning Strike, Killing Palm, Lingering Illusion** make Power Charges: **Charge Profusion I** gives each a 30%
  chance of an extra one, and Falling Thunder spends them for 30% more damage each.
- **Killing Palm** also gets **Soul Drain**: 12% of max Mana back over 4 s when it Culls (it's an execute).
- **Frost Bomb** is for Exposure on bosses: **Potent Exposure** (30% stronger) and **Prolonged Duration I** (30% longer).
- **Wind Dancer** gets **Clarity I** (30% more Mana Regeneration) for the 10 Spirit you had spare.
In PoB this is +6% Falling Thunder mapping, +4% on bosses (Shock and Exposure), and the mana gap goes from −6/s to −1/s.
The Power Charge supports don't show in PoB, which assumes full charges.

### Passive tree (51 points: 39 from levels + 12 from quests)

Notables: **Flow Like Water**, **Step Like Mist**, **Mindful Awareness**, **Moment of Truth**, **Essence of the Storm**,
**Flow State**, **Concussive Attack**, **Blinding Strike**, **Dizzying Sweep**, **Conservative Casting**, plus Attack Damage,
Attack Area, Critical Damage, Lightning Damage ×2 and Elemental Damage small nodes. The PoB code has the exact tree. Attribute nodes: enough Dex and Int
to reach 65 each (the level 10 gems need 65 of both).

### Gear (every slot, level 40 rares with mid rolls)

| Slot | Base | Mods |
|---|---|---|
| Weapon | Slicing Quarterstaff | 90% increased Physical Damage, Adds 2 to 55 Lightning, +2 to Level of all Melee Skills, 14% Attack Speed, +14% Critical Damage Bonus |
| Body | Scalper's Jacket | +70 Life, 48% increased Evasion and ES, **+35 Spirit**, Fire/Cold/Lightning 22% |
| Helmet | Tribal Mask | +65 Life, 22% Critical Hit Chance, Fire/Cold 22%, +15 Int |
| Gloves | Spiral Wraps | +60 Life, Adds 1 to 25 Lightning to Attacks, 9% Attack Speed, Lightning 22%, +15 Dex |
| Boots | Hunting Shoes | +60 Life, 20% Movement Speed, Fire/Cold/Lightning 22% |
| Belt | Long Belt (2 charm slots) | +70 Life, +50 Mana, Fire/Cold/Lightning 22% |
| Amulet | **Solar Amulet** (+12 Spirit implicit) | +65 Life, 22% Critical Hit Chance, 32% Mana Regeneration, +15 Dex, +15 Int |
| Ring 1 | Prismatic Ring | +60 Life, Adds 1 to 20 Lightning to Attacks, 25% Mana Regeneration, Cold/Lightning 22% |
| Ring 2 | Prismatic Ring | +60 Life, Adds 1 to 20 Lightning to Attacks, 25% Mana Regeneration, Fire 22%, +15 Dex |

Priority: weapon damage, then Spirit on the body or amulet (it's what pays for the third Spirit skill), then resistances.
There's no jewel socket on the level 40 tree. The first jewels come at endgame.

### Flasks and charms

| Slot | Item |
|---|---|
| Flask 1 | Gargantuan Life Flask: % increased Amount Recovered, % reduced Charges per use |
| Flask 2 | Gargantuan Mana Flask: same mods. You'll drink it a lot: see Mana |
| Charm 1 | Stone Charm (stun immunity): Recover Mana when Used, Gains Charges per Second |
| Charm 2 | Thawing Charm (freeze immunity): same mods |

### Numbers (Path of Building, level 40)

| | Mapping | Boss |
|---|---|---|
| Falling Thunder DPS | 12,399 | 8,229 |
| while Unbound | 18,193 | 11,939 |

- **Life** 1,120, **ES** 210, **EHP** 3,484. **Resistances** 75/75/75, Chaos 0.
- **Attributes:** Str 47/10, Dex 66/65, Int 66/65. **Spirit** 107, 7 left.
- PoB counts only the quest rewards a level 40 character has (no Lythara Spirit, no later Life/Mana rewards).
- **Mana:** Falling Thunder used non-stop costs 40/s against 39/s recovered, so over 4 minutes from full.
  - In the real loop you also use Storm Wave and Siphoning Strike, and drink the mana flask.
  - Conservative Casting and the Mana Cost Efficiency nodes are in the tree for this. They cost 3.5% damage and halved the gap.
  - **Non-stop option:** Heavy Projectiles II → **Mana Leech** (tier 2) gives about +26/s to spare, but −13% damage. You barely need it now.

## Endgame (level 90, maps)

### What changes from level 40
- **Whirling Assault** is the main skill and **Falling Thunder** the finisher (Culmination II builds Combo from your spin hits, so spin, then slam).
- The **last 4 ascendancy points**: Sunder my Enemies and Lead me through Grace.
- **Spirit 215** pays for Cast on Critical, Elemental Conflux and Attrition (see Spirit).
- Lineage supports (endgame drops) go into the main skills. See the fallback below if you don't have them.

### Gems (endgame)

| Skill | Supports |
|---|---|
| Whirling Assault | Mana Leech, Efficiency II, Soul Drain, Garukhan's Resolve, Rakiata's Flow |
| Falling Thunder | Culmination II, Concentrated Area, Elemental Focus, Elemental Armament II, Close Combat II |
| Charged Staff | Prolonged Duration II, Perpetual Charge, Heightened Charges, Innervate, Esh's Radiance |
| Mantra of Destruction | Prolonged Duration II, Tireless, Charge Profusion II, Chaos Mastery, Ailith's Chimes |
| Flicker Strike | Hit and Run, Concentrated Area, Close Combat I, Elemental Armament II, Elemental Focus |
| Cast on Critical + Profane Ritual | Overabundance II, Charge Profusion II, Energy Retention, Boundless Energy II |
| Herald of Thunder (gem level 16) | Magnified Area II, Elemental Armament II, Lightning Mastery, Elemental Focus, Oisin's Oath |
| Attrition (gem level 13) | – |
| Herald of Ice (turned off) | Magnified Area II, Uruk's Smelting, Armour Explosion, Deadly Herald, Uul-Netol's Embrace |
| Elemental Conflux | Fire Mastery, Uhtred's Augury, Dialla's Desire |
| Unbound Avatar | from the ascendancy |

Herald of Thunder stays at gem level 16: at level 20 it needs 157 Dex.

**Charged Staff and Mantra, by role:** Charged Staff spends all your Power Charges for its buff, so it gets
**Perpetual Charge** (25% chance to keep them but still get the buff) and **Heightened Charges** (25% chance the buff
counts double). They replace Blinding Potency and Blazing Critical; PoB shows the swap as +2.6% spin and +2.3% slam, so nothing is lost. Mantra of
Destruction Empowers your next attack, so **Tireless** (25% chance an Empowered attack doesn't use it up, so two
Falling Thunders get it) replaces Mobility, which did nothing for a skill you can already use while moving.

The support search rerun on the new tree changed Falling Thunder: Nova Projectiles → Concentrated Area,
Ricochet II → Elemental Focus, and Close Combat I → Close Combat II. That's **+69%** slam damage.

### Endgame rotation

**What each button does (poe2db):**

| Skill | Role |
|---|---|
| **Whirling Assault** | Main attack. Every spin hit builds Combo for Falling Thunder (Culmination II, up to 10 Combo, 4% more damage each) and for Mantra of Destruction (needs 8). |
| **Falling Thunder** | The big slam. Spends all Combo, and spends Power Charges to fire extra lightning projectiles. |
| **Mantra of Destruction** | At 8 Combo, use it to Empower your **next** quarterstaff attack (58–69% of damage as extra Chaos). Save it for Falling Thunder, not the spin. |
| **Charged Staff** | Spends **all** Power Charges for a buff: added Lightning and a shockwave on every quarterstaff attack, 6 s per charge. Reusing it while active extends it. |
| **Unbound Avatar** | At 100 Unbound Fury (filled by Shock and Chill), 8–10 s of 50% more elemental damage. |
| **Flicker Strike** | Getting around: teleport to an enemy. It also spends Power Charges for extra strikes, so use it with none if you want to keep them. |
| **Cast on Critical** + Profane Ritual | No button. Your crits fill it; it marks a corpse, and each finished ritual gives a **Power Charge**. This is the endgame Power Charge source. |
| Herald of Thunder, Elemental Conflux, Attrition | No button. Always on. |

Three skills spend Power Charges (Charged Staff, Falling Thunder, Flicker Strike). Charged Staff is the one to keep up:
its buff adds damage to every spin and slam.

**Mapping:**
1. Flicker Strike or walk into the pack.
2. Spin with Whirling Assault. Profane Ritual fills your Power Charges from corpses as you kill.
3. When Charged Staff's buff is about to end, recast it at full Power Charges.
4. On rares, or when Falling Thunder's Combo is full: Mantra of Destruction (if ready), then Falling Thunder.
5. Press Unbound Avatar whenever it lights up; mapping fills it fast.

**Bosses:**
1. Open with Charged Staff if you came in with Power Charges.
2. Spin until Falling Thunder has 10 Combo (and Mantra has its 8).
3. When Unbound Avatar is ready: **Unbound Avatar → Mantra of Destruction → Falling Thunder.** Then spin again and fit a
   second Falling Thunder (or two) inside the 8–10 s Unbound window.
4. While Unbound Avatar recharges, keep spinning and recast Charged Staff when it's about to end.
5. Attrition grows the longer the boss is near you, so stay in melee range: at 30 s in, it's +14%.

**Watch out:** Profane Ritual needs corpses. On a boss with no adds, Power Charges come slowly. Keep the ones you have
for Charged Staff, and use Flicker Strike to move, not to attack. PoB's numbers assume full Power Charges, so a bare
boss arena will be lower than the table below.

### Passive tree (113 points)

**The old tree was over budget.** It spent 135 points; even a level 100 character only has 123 (99 from levels
plus 24 from quests). The new tree fits level 90 (113 points). It was cut by removing whole branches, least loss per
point first, so defence stayed the same: three jewel-socket detours (Prospero's Pact/Clever Construction,
Intense Dose, Crypt Keeper/Touch of the Grave) and the Daze nodes.

Notables: Flow Like Water, Mindful Awareness, Moment of Truth, Crashing Wave, Essence of the Storm, Flow State,
Concussive Attack, Martial Artistry, Whirling Assault, Chakra of Impact, Honed Blade, Cooked, Coming Calamity,
Overflowing Power, Maiming Strike, Catalysis, Spectral Ward, Reaching Strike, Rapid Strike, Subterfuge Mask,
Glaciation, Endless Blizzard. Attributes end at Str 54/50, Dex 123/116, Int 158/157.

### Jewel (1 socket)

One rare **Emerald**: 15% Critical Damage Bonus, 10% increased amount of Mana Leeched, 11% Damage with Quarterstaves,
10% Attack Damage. With only one socket left, a jewel with Critical Damage Bonus and Attack Speed is the damage choice.
Keep the mana leech roll if the spin runs dry.

### Gear (endgame, every slot)

Item level 82 rares, mostly **one tier below the top roll** (checked against PoB's 1.0 mod tables). The old guide's
gear used top-tier rolls everywhere, and two of its mods can't exist in 1.0:
- **8.9% mana leech on a ring:** the ring maximum is 6.9%.
- **70% increased maximum Energy Shield on an amulet:** the amulet maximum is 50%.

| Slot | Base | Mods |
|---|---|---|
| Weapon | Bladed Quarterstaff | 160% increased Physical Damage, Adds 13 to 231 Lightning, 110% increased Elemental Damage with Attacks, +4 to Level of all Melee Skills, +21% Critical Damage Bonus. Runes: 2× 40% increased Elemental Damage with Attacks, 1× Gain 5% of Damage as Extra Damage of all Elements |
| Helmet | Ancestral Tiara | +49 Life, +63 ES, 84% increased ES, 31% Critical Hit Chance, Fire 40%, Lightning 45%; runes: +22% Fire Resistance, 18% increased Armour, Evasion and ES |
| Body | Sleek Jacket | +146 Evasion, +46 ES, 105% increased Evasion and ES, Cold 35%, Lightning 35%; runes: 3× 18% increased Armour, Evasion and ES |
| Gloves | Polished Bracers | Adds 13 to 20 Fire and 3 to 59 Lightning to Attacks, Adds 5 to 12 Physical to Attacks, +2 to Level of all Melee Skills, 27% Critical Hit Chance, 8% Attack Speed |
| Boots | Sekhema Sandals | 91% increased ES, 35% Movement Speed, Chaos 27%; rune: +22% Fire Resistance |
| Belt | **Ingenuity** (unique) | 2 charm slots, 20–30% increased bonuses from each ring |
| Amulet | Pearlescent Amulet | anointed **Efficient Casting**; +22 all Attributes, 16% all Elemental Resistances, 45% increased maximum ES, +70 maximum ES |
| Ring 1 | Breach Ring | Adds 22 to 34 Fire and 18 to 28 Cold to Attacks, Adds 1 to 6 Lightning to Attacks, Cold 40%, 14% all Elemental, 6.5% Physical Attack Damage leeched as Mana |
| Ring 2 | Breach Ring | Adds 16 to 26 Fire and 15 to 27 Physical to Attacks, 14% all Elemental, Chaos 23%, 16% Rarity |

### Flasks and charms (endgame)

| Slot | Item | Why |
|---|---|---|
| Flask 1 | Ultimate Life Flask: % increased Amount Recovered, % reduced Charges per use | Emergency Life |
| Flask 2 | **Melting Maelstrom** (unique Ultimate Mana Flask, level 60) | Lasts 200–250% longer and keeps working when your mana is full. Every 3 s it deals the mana you spent as Chaos damage around you. When it ends it hits you for 25% of your current mana. |
| Charm 1 | Thawing Charm: Recover Mana when Used, % increased Charges gained | Freeze immunity |
| Charm 2 | Stone Charm: same | Stun immunity while spinning in melee |
| Charm 3 | Grounding Charm: same | Shock immunity (needs Ingenuity at 3 charm slots, or a 3-slot belt) |

### Numbers (Path of Building, level 90)

| | Mapping | Boss | While Unbound (mapping / boss) |
|---|---|---|---|
| Whirling Assault | 25,969 | 55,810 | 36,614 / 80,020 |
| Falling Thunder | 275,528 | 332,313 | 407,486 / 489,295 |

Boss numbers assume the boss has been near you for 30 seconds (Attrition).

- **Life** 1,337, **ES** 3,384, **Evasion** 4,582, **EHP** 14,483.
- **Resistances** 75/75/75, Chaos 55.
- **Attributes:** Str 54/51, Dex 123/116, Int 158/157. **Spirit** 215, 1 left.
- **Mana:** the spin costs 78/s.
  - **Bosses:** you recover 72/s, which lasts long fights.
  - **Mapping:** you recover 62/s. That's **46 s of non-stop spinning from full mana**, before Melting Maelstrom and the charms.
  - The sustain search's next fix (a Mana Cost Efficiency node instead of an Evasion/ES node) costs 4.6% EHP for +6/s. It isn't taken.

Spin damage is lower than the old guide's (78k boss). That's because the tree is now within the 113-point budget and the gear
uses rolls that exist in 1.0. While Unbound, the spin is 80k, above the old 78k. The slam is higher than before (332k vs 257k on bosses).
EHP is lower than the old guide's (14.5k vs 19.3k) because the old body armour, amulet and gloves had mods above the 1.0 maximum.

## If you can't get the uniques

| Unique | What it gives | Replace with | Loss (PoB, level 90) |
|---|---|---|---|
| **Ingenuity** (belt) | 20–30% stronger rings, charm slots | A rare Utility Belt: +150 Life, +70 Mana, Fire/Cold/Lightning 30%, 3 charm slots | Spin **−4.5%**, slam −4.1%, EHP +1.3%. Resistances stay capped. |
| **Melting Maelstrom** (flask) | Long mana flask that works while you spin, plus Chaos damage | An Ultimate Mana Flask of the Chemist, and a 3rd charm with "Recover Mana when Used" | No damage loss. You'll stop to drink more often while mapping (42 s of spinning per full mana bar). |
| **Lineage supports** (Garukhan's Resolve, Rakiata's Flow, Esh's Radiance, Ailith's Chimes, Oisin's Oath, Uruk's Smelting, Uul-Netol's Embrace, Uhtred's Augury, Dialla's Desire) | Endgame-drop supports | Rerun of the support search without any lineage gem: Whirling Assault gets **Culmination II** in place of Soul Drain; Charged Staff, Mantra and the Heralds just lose their lineage support. Fill the freed slots with any plain support you have. | Spin **−27%** (23.5k vs 32.2k averaged; the freed slots were left empty in this test, so the real loss is a bit smaller), slam −2%, EHP unchanged. Elemental Conflux reserves 6 more Spirit without Dialla's Desire. That still fits, because Herald of Ice is off. |

## Permanent campaign buffs

| Quest | Choose |
|---|---|
| Act 2 altar (Valley of the Titans) | 30% increased Charm Charges gained |
| Act 3 Venom Draught | 25% increased Mana Regeneration |
| Act 4 Eye of Hinekora | All three resistance tattoos |
| Act 4 Tribal Medicine | Rakiata's Lesson (Evasion as Deflection) |
| Act 4 Solitary Confinement | Life Flask recovery |
| Interlude 3, Lythara | **+40 Spirit** |

## Caveats

- PoB does not simulate how often you're Unbound. The "while Unbound" numbers are with the buff up.
  Unbound Fury needs elemental ailments on hits, so you'll have it up more in packs than on a single boss.
- Elemental Expression and Herald bolts/explosions aren't counted in PoB's numbers.
- Act-to-level ranges are approximate. Endgame rares use mid rolls, so your exact rolls will move the numbers. Keep the checks
  (75% resistances, Dex/Int requirements, Spirit) rather than the exact mods.
- These numbers come from Path of Building, not in-game testing.
