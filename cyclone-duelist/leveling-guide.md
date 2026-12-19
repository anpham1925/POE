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
This is a starter snapshot (level 40, no ascendancy, only the two uniques). It is not an endgame build.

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
  - **Electrocute Buildup, Lightning Damage**.
  - **Incendiary** (Flammability Magnitude, Fire Damage).
  - **Attack Speed**.
- The level 40 build is the PoB code.

## Numbers (Path of Building, level 40)

| | Mapping | Boss |
|---|---|---|
| Cyclone DPS | 932 | 698 |
| Arctic Cyclone DPS | 326 | 232 |

- **Life** 756, **EHP** 651, **Armour** 232.
- **Resistances** Fire −25%, Cold −50%, Lightning −50%. These are the penalties from Acts 1–4 with no gear rolls; see "Gear".
- **Attributes:** Str 77/45, Dex 52/48, Int 13/5. **Spirit** 70 left after Combat Frenzy.
- **Mana:** Cyclone costs 21/s and you recover 11/s, so it runs out after about 23 seconds from full mana.
  Arctic Cyclone costs no mana. Use it when you are low, or carry a mana flask.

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
5. Electrocute Buildup, Lightning Damage, All Attributes
6. **Incendiary** (with Flammability Magnitude and Fire Damage) → Electrocute Buildup → Attack Speed

Attribute nodes: 3 on **Dex** and the rest on **Str**. Dex is needed for Combat Frenzy (48 Dex).
The exact tree is in the PoB code.

## Gear

The build only fixes the two uniques. Everything else is open, in this order:
1. **Resistances**, up to 75% before maps. This is the biggest weakness right now.
2. Life and Armour on body armour, helmet and gloves.
3. Mana regeneration or mana on hit, so Cyclone runs longer.
4. Weapon set 2 swords: any one-handed swords. They only need to let you use Gladiator's Prowess.

Shiversting is a level 5 unique and Birth of Fury a level 33 unique; both are low-level and usually cheap to buy.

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
