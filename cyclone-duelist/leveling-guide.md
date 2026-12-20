# Ground-Surfing Cyclone Duelist – Starter Guide

Path of Exile 2, patch 1.0 (Conquerors of Wraeclast).
A cheap Cyclone setup that works from Act 4: two uniques create elemental ground, Cyclone spins through
it to pick up that element, and Gladiator's Prowess puts you in both stances so Cyclone throws out extra
projectiles when you start spinning.

Idea: a community tweet (U4N): "Shiversting + Birth of Fury + Blade Conduit = Cold, Ignited and Shocked
Ground; Frenzy Charges with Gladiator's Prowess to activate both stances; 2 stances + 3 ground effects +
Cyclone." The pieces were checked against poe2db (patch 1.0.0c) and the build was tested in Path of
Building PoE2 v0.26.0. See "What changed from the original idea" below.

**Path of Building:** the level 40 build is in [pob-code.txt](pob-code.txt).
In PoB (PoE2 v0.26.0 or newer): Import/Export Build → Import from code → paste the file's contents.
The PoB code is the complete level 40 build: every gear slot, jewel, flasks and charms. No ascendancy points are spent. It is not an endgame build.

## How it works

| Piece | What it does in 1.0 |
|---|---|
| **Cyclone** (main skill) | Channel to spin. Overlapping an elemental ground takes on that element and applies its debuff to enemies you hit. Spinning from Blood or Sand Stance sends out blood waves or sand disks for the first few seconds. |
| **Shiversting** (two-handed sword) | Grants **Arctic Cyclone** (level 2), plus added cold damage, 50% increased Freeze buildup and 9% of physical damage leeched as mana. |
| **Birth of Fury** (boots) | Grants **Flamewalker**: you leave Ignited Ground with every step. Ignites from it spread. |
| **Blade Conduit** | A lightning nova that leaves Shocked Ground for 4 seconds (3 m radius). Works with one- or two-handed swords. |
| **Gladiator's Prowess** | Needs dual swords. Consumes a Frenzy Charge to automatically enter **both** Blood and Sand Stance. |
| **Combat Frenzy** (Spirit buff, 30 Spirit) | Gives a Frenzy Charge when you Freeze, Electrocute or Pin an enemy, at most once every 6–7 seconds. Shiversting's Freeze buildup feeds it. |

**Loop:** walk in with Flamewalker running (Ignited Ground) → Blade Conduit (Shocked Ground) → swap to weapon
set 2 and tap Gladiator's Prowess (uses the Frenzy Charge, enters both stances) → swap back and channel
Cyclone through the grounds.

## Weapon sets

PoE2 lets you bind each skill to a weapon set, so the swap is part of the rotation.

| Weapon set | Weapons | Skills bound to it |
|---|---|---|
| 1 | Shiversting (two-handed sword) | Cyclone, Arctic Cyclone, Blade Conduit |
| 2 | Two one-handed swords (any base, e.g. Broadsword) | Gladiator's Prowess |
| any | – | Combat Frenzy, Flamewalker (both are Persistent buffs) |

## Gems and supports (level 40)

| Skill | Gem level | Supports |
|---|---|---|
| Cyclone | 10 | Hit and Run, Immolate, Deliberation |
| Blade Conduit | 9 | Magnified Area I |
| Gladiator's Prowess | 9 | – |
| Combat Frenzy | 8 | – |
| Arctic Cyclone | 2 (from Shiversting) | – |
| Flamewalker | 9 (from Birth of Fury) | – |

Cyclone's supports were picked by a search over every obtainable compatible support. They replaced the
first guess (Close Combat I, Magnified Area I, Elemental Armament I) and raised Cyclone damage by 61%.
Immolate fits the idea: Flamewalker's ground already ignites enemies.

## Leveling plan (levels 1–40)

Requirements below are from poe2db (1.0). A gem's tier sets the character level it needs:
tier 1 → level 1, 3 → 6, 4 → 10, 5 → 14, 7 → 22, 8 → 26, 9 → 31.
Damage numbers come from Path of Building with the tree grown point by point, Shiversting as the only
gear, and no resistances. Treat them as a comparison between skills, not as what you will see in game.

### Unlocks at a glance

| Level | Get |
|---|---|
| 1 | **Charged Slash** (tier 1), any sword. Supports: Elemental Armament I, Magnified Area I (tier 1) |
| 5 | **Shiversting**: Arctic Cyclone (costs no mana) |
| 6 | **Immolate**, **Deliberation** supports (tier 3) |
| 10 | **Hit and Run** support (tier 4) |
| 22 | **Cyclone** (tier 7), which becomes the main skill |
| 26 | **Combat Frenzy** (tier 8, needs 48 Dex, 30 Spirit) |
| 31 | **Blade Conduit**, **Gladiator's Prowess** (tier 9) and a pair of one-handed swords for weapon set 2 |
| 33 | **Birth of Fury** (needs 45 Str): Flamewalker, and the full loop |

### Stage 1 – levels 1–21: Charged Slash + Arctic Cyclone

- **Weapon:** start with any sword. At level 5, switch to **Shiversting** (cheap to buy, level 5, 9 Str, 8 Dex).
- **Skills:**
  - **Charged Slash** is the main attack, with Immolate and Deliberation from level 6.
  - **Arctic Cyclone** is for running through packs. It costs no mana and builds Freeze.
- **PoB at level 12** (12 points): Charged Slash 115 DPS, Arctic Cyclone 90 DPS. Arctic Cyclone is free and keeps you moving, so spin through trash and slash the rest.
- **Passives:**
  - Points 1–5: **Attack Damage → Guts and Glory**.
  - Points 6–8: **Attack Speed**.
  - Points 9–12: **Armour and Evasion → Untouchable**.

### Stage 2 – levels 22–30: Cyclone

- At level 22, put **Cyclone** in with **Hit and Run, Immolate, Deliberation**. It stays the main skill from here on.
- **PoB at level 22** (24 points):

  | | Cyclone | Arctic Cyclone |
  |---|---|---|
  | Plain | 251 DPS | 132 DPS |
  | With Shocked and Ignited enemies, Shocked Ground counted as described under "Numbers" | 580 DPS | 232 DPS |
- **Mana:** Cyclone runs dry after about 20 seconds from full (cost 15/s, recovery 8/s). Arctic Cyclone is the free fallback. Keep a mana flask on the belt.
- **Passives:**
  - Points 13–20: **Two-Handed Damage**, attribute nodes, **Curved Weapon**.
  - Points 21–24: **Overwhelm → Colossal Weapon**.
- At level 26, add **Combat Frenzy**. It needs **48 Dex**, so put 3 attribute nodes into Dex and the rest into Str.

### Stage 3 – levels 31–40: the full loop

- At level 31:
  - **Blade Conduit** on weapon set 1. It drops Shocked Ground, and Shiversting can use it.
  - Two cheap one-handed swords on **weapon set 2**, with **Gladiator's Prowess** bound to that set.
- At level 33, equip **Birth of Fury** (Flamewalker gives Ignited Ground).
- The rotation is in "How it works" above.
- **Passives** to 45 points (level 40):
  - **Attack Damage and Accuracy → Unexpected Finesse**.
  - **Incendiary** (Flammability Magnitude, Fire Damage).
  - **Attack Speed**.
  - **All Attributes ×2 → Polymathy → Reduced Attribute Requirements → Jewel Socket**: see "Jewel".
- At level 40, refund **Colossal Weapon, Curved Weapon**, both **Electrocute Buildup** nodes and **Lightning Damage** to pay for the jewel socket. Before you have the jewel, keep them.
- The level 40 build is the PoB code.

## Numbers (Path of Building, level 40)

| | Mapping | Boss |
|---|---|---|
| Cyclone DPS | 1,511 | 1,240 |
| Arctic Cyclone DPS | 503 | 383 |

- **Life** 1,502, **Armour** 1,201, **EHP** 5,301.
- **Resistances** Fire, Cold and Lightning 75% (capped); Chaos 0%.
- **Attributes:** Str 117/57, Dex 51/46, Int 20/5. **Spirit** 70 left after Combat Frenzy.
- **Mana:** Cyclone costs 21/s and you recover 32/s (mostly mana regeneration from the rings and amulet), so it
  runs **non-stop**. Without the gear's mana regeneration it ran dry in about 27 seconds.

Without the gear (uniques, jewel and flasks only), Cyclone did 961 mapping / 765 boss with 758 Life and
−25/−50/−50% resistances. The gear accounts for the jump.

**Assumptions behind the Cyclone numbers.** PoB does not model Cyclone taking on a ground's element, so the
numbers above assume:
- enemies are Shocked and Ignited (from the grounds);
- Cyclone gains 50% of its damage as extra Lightning damage while it is on Shocked Ground (entered as a PoB custom modifier).

Without the grounds, expect noticeably less. PoB also ignores the stance waves and disks entirely.

## Passive order (45 points, level 40)

Duelist start. Points were added one at a time, each time taking the best damage or defence gain per point:

1. Attack Damage ×2 → **Guts and Glory**
2. Attack Speed ×3 → **Untouchable**
3. Two-Handed Damage, attributes → **Colossal Weapon** → **Overwhelm**
4. **Curved Weapon**, Attack Damage and Accuracy, Attack Damage with a nearby Ally → **Unexpected Finesse**
5. All Attributes ×2 → **Polymathy** → Reduced Attribute Requirements → **Jewel Socket**
6. **Incendiary** (with Flammability Magnitude and Fire Damage) → Attack Speed

The level 40 tree drops Colossal Weapon, Curved Weapon, Electrocute Buildup ×2 and Lightning Damage for the
socket path, which keeps the point total the same. With the jewel in the socket, Cyclone gains 10% on
bosses and 3% while mapping, and Life goes up slightly.
Attribute nodes: 3 on **Dex** and the rest on **Str**. Dex is needed for Combat Frenzy (48 Dex).
The exact tree is in the PoB code.

## Jewel

One socket, reached through All Attributes → Polymathy → Reduced Attribute Requirements (the attributes help
with Combat Frenzy's Dex requirement).

| Socket | Jewel | Mods (poe2db range; PoB uses the middle) |
|---|---|---|
| Polymathy socket | Rare **Emerald** | Attack Damage (8–12%), Damage with Hits against Rare and Unique Enemies (12–18%), Attack Speed (2–4%), Critical Damage Bonus (12–18%) |

The lab built the best rare Ruby, Emerald and Sapphire from single-mod gains and tested every unique jewel
too. The Emerald won. Any 2–3 of these mods are worth socketing. A Ruby with Sword Damage and Attack Damage
is nearly as good.

A second socket (Press the Advantage, near Overwhelm) is **not** worth it at level 40. Paying for it costs
Unexpected Finesse and attribute nodes, and the build ends up only about 1% better overall.

## Flasks

PoB doesn't count flask recovery in sustain or EHP, so these were chosen by the numbers below, not by PoB.
Both are magic Gargantuan flasks (level 40). The mods are the best tiers available at item level 34–40 on poe2db.

| Slot | Flask | Mods |
|---|---|---|
| Flask 1 | Gargantuan Life Flask (710 Life over 5 s) | **Abundant**: 56–60% increased Amount Recovered; **of the Mixologist**: 21–23% reduced Charges per use |
| Flask 2 | Gargantuan Mana Flask (185 Mana over 2 s) | Same two mods |

- **Mana flask:** about 290 Mana per drink before the belt's bonus, and about 9 drinks from a full flask (10 charges ×0.78 per use, 75 charges).
  With the full gear Cyclone pays for itself, so the flask is for burst (Blade Conduit, Gladiator's Prowess) and
  for gear swaps that drop mana regeneration.
- **Life flask:** about 1,100 Life per drink, about 75% of your Life pool.
- **Avoid "increased Mana Recovered" / "increased Life Recovered".** In 1.0 these mods remove 15% of
  the recovered amount from your other pool (Life for the mana flask, Mana for the life flask).

## Charms

The belt has 2 charm slots (Linen Belts roll 1–3). PoB doesn't value immunities, so these were picked by what
breaks the build:

| Slot | Charm | Why | Mods |
|---|---|---|---|
| Charm 1 | **Stone Charm** (level 8) | Used when you are Stunned and makes you unstunnable for 3 s. A stun cancels Cyclone's channel, so this is the most important immunity for a melee spinner. | **Tidebound**: Recover 80–110 Mana when used; **of the Verdant**: gains 0.2 charges per second |
| Charm 2 | **Grounding Charm** (level 32) | Used when you are Shocked and makes you immune to Shock. Shock makes you take more damage, and Lightning is this build's thinnest resistance margin early on. | Same mods |

- With a 3rd charm slot: a **Silver Charm** (level 10), so slows don't drag your spin.
- No Thawing Charm (Freeze) or Dousing Charm (Ignite) is needed: Shiversting already says "Cannot be Frozen",
  and Birth of Fury blocks Flammability.
- The Tidebound mana makes each charm use refill part of what Cyclone spends. Verdant keeps them charged between packs.

## Gear (level 40, every slot)

Uniques where the idea needs them, rares everywhere else.
Rare mods use tiers available at item level 40 (ranges from the game data, cross-checked on poe2db); PoB uses the
middle of each range. Resistance mods are the item level 36–38 tier: +21–25%.

| Slot | Item | Mods |
|---|---|---|
| Weapon set 1 | **Shiversting** (unique Bastard Sword) | Grants Arctic Cyclone, added cold, Freeze buildup, mana leech, Cannot be Frozen |
| Weapon set 2 | 2× **Broadsword** (white or magic, level 5) | Only there to enable Gladiator's Prowess |
| Helmet | Rare **Warrior Greathelm** | +80–99 Life, +(99–127) Armour, Fire, Cold and Lightning Resistance |
| Body | Rare **Vaal Cuirass** | +80–99 Life, 21–26% increased Armour, Fire, Cold and Lightning Resistance |
| Gloves | Rare **Moulded Mitts** | +80–99 Life, Adds 4–6 to 8–11 Physical to Attacks, 11–13% Attack Speed, Cold and Lightning Resistance |
| Boots | **Birth of Fury** (unique) | Flamewalker (Ignited Ground), Life, Fire Resistance |
| Belt | Rare **Linen Belt** (2 charm slots, 30–40% increased Mana Recovery from Flasks) | +80–99 Life, +65–79 Mana, Fire, Cold and Lightning Resistance |
| Amulet | Rare **Pearlescent Amulet** (+7–10% all Elemental Resistances) | +80–99 Life, +65–79 Mana, 30–39% Mana Regeneration, Fire Resistance, +17–20 Str |
| Ring 1 | Rare **Prismatic Ring** (+7–10% all Elemental Resistances) | +80–99 Life, Adds 4–6 to 8–11 Physical to Attacks, Cold and Lightning Resistance, 18–22% Mana Regeneration |
| Ring 2 | Rare **Prismatic Ring** | +80–99 Life, Adds 4–6 to 8–11 Physical to Attacks, 18–22% Mana Regeneration, 9–13 Life Regeneration/s, +17–20 Str |

**What matters, in order, when your rolls differ:**
1. **Resistances** at 75%. You need about +100% Fire and +125% Cold and Lightning on gear (the boots cover 25 Fire). The two
   Prismatic Rings and the Pearlescent Amulet give 25% to all three from implicits alone.
2. **Life** on every rare.
3. **Mana Regeneration**. It is what makes Cyclone pay for itself (rings, amulet).
4. Attack mods (flat physical on rings and gloves, Attack Speed on gloves).

Shiversting is a level 5 unique and Birth of Fury a level 33 unique; both are low-level and usually cheap to buy.
The helmet and body need 52 and 60 Str; the Str nodes and the amulet/ring Str cover that.

## What changed from the original idea

- **Shiversting creates no Cold Ground in 1.0.** It grants Arctic Cyclone (50% of physical converted to
  cold). The build has two grounds: Ignited from Birth of Fury and Shocked from Blade Conduit. Cold comes
  from Shiversting's damage and Freeze buildup.
- **Birth of Fury changed in 1.0.** It now grants Flamewalker (Ignited Ground). PoB still has the old
  version, so the PoB code uses the 1.0 text from poe2db.
- **A Frenzy Charge source was missing.** Combat Frenzy was added. Shiversting's Freeze buildup triggers it.
- **Cyclone takes one ground's element at a time.** A single cast doesn't get all three at once.

## Caveats (not simulated in PoB)

- Cyclone taking on ground elements, the stance waves and disks, Combat Frenzy's charge timing and
  Flamewalker's ground are modelled only through the assumptions above, or not at all.
- It is not confirmed whether stances persist through a weapon swap. Test this in game. If they don't, the
  build still works as Cyclone + grounds.
- No ascendancy is included. The level 40 snapshot spends no ascendancy points.
