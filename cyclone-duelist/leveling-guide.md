# Ground-Surfing Cyclone Duelist – Leveling to Endgame Guide

Path of Exile 2, patch 1.0 (Conquerors of Wraeclast).
A cheap Cyclone setup that works from Act 4: two uniques create elemental ground, Cyclone spins through
it to pick up that element, and Gladiator's Prowess puts you in both stances so Cyclone throws out extra
projectiles when you start spinning.

Idea: a community tweet (U4N): "Shiversting + Birth of Fury + Blade Conduit = Cold, Ignited and Shocked
Ground; Frenzy Charges with Gladiator's Prowess to activate both stances; 2 stances + 3 ground effects +
Cyclone." The pieces were checked against poe2db (patch 1.0.0c) and the build was tested in Path of
Building PoE2 v0.26.0. See "What changed from the original idea" below.

**Path of Building** (PoE2 v0.26.0 or newer: Import/Export Build → Import from code → paste the file's contents):
- [pob-code.txt](pob-code.txt): level 40, complete. 4 ascendancy points (Master at Arms), every gear slot, jewel, flasks and charms.
- [pob-code-endgame.txt](pob-code-endgame.txt): level 90 Master at Arms for maps, complete. Every gear slot, 3 jewels, flasks and 3 charms.
  See [Endgame](#endgame-level-90-master-at-arms-maps).

Ascendancy: **Master at Arms, Brinerot branch**. See [Ascendancy](#ascendancy-master-at-arms-brinerot-branch) for when to take each point and why.
No Shiversting or Birth of Fury? See [If you can't get the uniques](#if-you-cant-get-the-uniques).

## How it works

| Piece | What it does in 1.0 |
|---|---|
| **Cyclone** (main skill) | Channel to spin. Overlapping an elemental ground takes on that element and applies its debuff to enemies you hit. Spinning from Blood or Sand Stance sends out blood waves or sand disks for the first few seconds. |
| **Shiversting** (two-handed sword) | Grants **Arctic Cyclone** (level 2), plus added cold damage, 50% increased Freeze buildup and 9% of physical damage leeched as mana. |
| **Birth of Fury** (boots) | Grants **Flamewalker**: you leave Ignited Ground with every step. Ignites from it spread. |
| **Blade Conduit** | A lightning nova that leaves Shocked Ground for 4 seconds (3 m radius). Works with one- or two-handed swords. |
| **Gladiator's Prowess** | Needs dual swords. Consumes a Frenzy Charge to automatically enter **both** Blood and Sand Stance. |
| **Combat Frenzy** (Spirit buff, 30 Spirit) | Gives a Frenzy Charge when you Freeze, Electrocute or Pin an enemy, at most once every 6–7 seconds. Shiversting's Freeze buildup feeds it, and from endgame The Storm Lord's Electrocute does too. |
| **Herald of Thunder** (30 Spirit), **Attrition** (30 Spirit, endgame) | Lightning bolts after killing Shocked enemies; more damage against bosses the longer the fight. See [Spirit](#spirit-what-to-reserve-and-when). |
| **Conduit of the Stormy Seas** (ascendancy skill, Act 2) | Throw a weapon to make an electrified Conduit. Stance projectiles passing through it, and (with Lightning Strikes) Cyclone spinning inside it, trigger Brinerot Arcs. |

**Loop:** walk in with Flamewalker running (Ignited Ground) → Blade Conduit (Shocked Ground) → throw Conduit of
the Stormy Seas onto the pack (set 3) → tap Gladiator's Prowess (set 2: uses the Frenzy Charge, enters both
stances) → channel Cyclone (set 1) through the grounds and the Conduit. Each skill switches to its own weapon
set automatically.

## Weapon sets

PoE2 lets you bind each skill to a weapon set, so the swap is part of the rotation.

| Weapon set | Weapons | Skills bound to it |
|---|---|---|
| 1 | Shiversting (two-handed sword) | Cyclone, Arctic Cyclone, Blade Conduit |
| 2 | Two one-handed swords (any base, e.g. Broadsword) | Gladiator's Prowess |
| 3 (Manifold Master, Act 3) | A spare sword to throw (any base, e.g. Broadsword) | Conduit of the Stormy Seas |
| any | – | Combat Frenzy, Herald of Thunder, Flamewalker (Persistent buffs) |

Before Manifold Master (Act 2 to Act 3), bind Conduit to weapon set 2. You won't have Gladiator's Prowess yet, so
nothing else needs those swords.

## Ascendancy: Master at Arms, Brinerot branch

PoE2 gives 8 ascendancy points, two at a time:

| When | Points | Take |
|---|---|---|
| **Act 2:** Trial of the Sekhemas (this is where you choose Master at Arms) | 1–2 | **Attack Speed → Lessons in War: Brinerot.** This grants **Conduit of the Stormy Seas**. |
| **Act 3:** Trial of Chaos | 3–4 | **Passive Points → Manifold Master.** This adds a third weapon set, and a **free Weapon Mastery: Conviction** (no point needed). |
| Endgame trials (around level 60–65) | 5–6 | **The Storm Lord**, **Lightning Strikes** |
| Endgame trials (around level 75) | 7–8 | **Deadly Current**, **Armour and Evasion** (the small node next to the start, +3.4% EHP) |

The level 40 PoB code has points 1–4. The endgame code has all 8.

### What each piece does for this build

| Node | Text (poe2db, 1.0) | Why it fits the idea |
|---|---|---|
| **Lessons in War → Brinerot** | Grants **Conduit of the Stormy Seas**: hurl your weapon to create an electrified Conduit (lasts 30 s, 6 s cooldown, reuse to recall). Projectiles that pass through it Trigger **Brinerot Arcs**. | Cyclone started from Blood or Sand Stance throws out blood waves and sand disks, and the ones that pass through the Conduit set off Arcs. A lightning Conduit fits the "spin through elemental ground" idea. |
| **Lightning Strikes** | The Conduit also Triggers a Brinerot Arc when you use a **Strike** within its radius. | **Cyclone is a Strike** (poe2db tags: Melee, Strike, Channelling). Spinning inside the Conduit's radius keeps triggering Arcs. |
| **The Storm Lord** | Lightning damage from Hits builds **Electrocution** (instead of Shock chance), and **targets you Electrocute are Shocked**. | Combat Frenzy gives a Frenzy Charge on **Electrocute**, so Cyclone's lightning (Shocked Ground, weapon lightning) now feeds Gladiator's Prowess by itself. Enemies get Shocked even away from Shocked Ground. |
| **Deadly Current** | Brinerot Arc Chains +1 time; the Conduit creates **two** Conduits. | More Arcs per spin. |
| **Manifold Master** | Gain an additional **Weapon Set**; 20% lower attribute requirements on martial weapons; 6 passive points become weapon-set points. | Conduit throws the weapon of the set it's bound to, and you can't attack with it until it's recalled. A third set holds the weapon you throw, so neither Cyclone's sword nor the Gladiator's Prowess pair is ever thrown. |
| **Weapon Mastery: Conviction** (free from Manifold Master) | **Physical Damage with Hits is Lucky.** | The one big damage node PoB can measure (+4.4% Cyclone at level 40). It costs no point: Manifold Master gives one free Weapon Mastery per weapon set. The free masteries for sets 2 and 3 aren't modelled. Pinpoint (20% cooldown recovery) on set 3 should help the Conduit's 6 s cooldown, but that's untested. |
| Attack Speed, Passive Points | 4% Attack Speed; +1 passive point | Path nodes |

### Why this branch and not another

Every Duelist option was checked on poe2db and tested in PoB on the level 90 build. PoB **cannot simulate** most
ascendancy skills: Brinerot Arcs, Lightning Strikes, The Storm Lord's Electrocute-to-Shock, Honourbound waves and
Blood of the Arena's leech all show 0 damage or no effect. So the choice is based on what each one does.
PoB was only used to check that nothing breaks.

| Option (8 points) | Cyclone in PoB | EHP in PoB | Verdict |
|---|---|---|---|
| **Brinerot** (above) | −2.7% | −10.5% | **Used.** Every node works with Cyclone (Strike, stance projectiles, lightning → Frenzy). PoB shows a loss only because it counts none of it. |
| Manifold Master + Conviction + Formative Years + Karui Artefacts (+200 Life) | baseline | baseline | The safe pick if you want numbers PoB can show. It adds nothing to the idea: Formative Years' skills don't fit (Blades of the Blackguard needs Slams; Sand of the Dunes needs Heavy Stuns). |
| Redblade (Forge of the Molten One) | – | – | Its Flares need Strikes near a molten sphere, and its Slam eruptions are unused. It's fire, but it does less for Cyclone than Brinerot. |
| Mutewind (Tempest of the Snowy Peaks) | – | – | Built around projectiles copied through a Tempest and Slams. It fits Cyclone less well. |
| **Knight:** Honourbound + Kalguuran Standard + Lead the Crusade | −7.5% | −4.2% | Honourbound's Waves of Justice also trigger from Strikes, so this is the strongest alternative. But Knight has no third weapon set, so Shiversting and Arctic Cyclone can't stay in the build. Use it if you drop Shiversting (see "If you can't get the uniques"). |

## Spirit: what to reserve and when

Spirit pays for Persistent buffs. In 1.0 a character without Spirit gear gets it only from three campaign quests:

| When | Quest reward | Spirit total |
|---|---|---|
| Act 1, Freythorn: kill the King in the Mists | +30 Spirit | 30 |
| Act 3, Azak Bog: kill Ignagduk | +30 Spirit | 60 |
| Interlude 3, Kriar Village: Lythara | +40 Spirit | 100 |
| Gear (optional): body armour or amulet prefix | +30 to +50 Spirit | |

So a level 40 character has **60 Spirit**, not 100. PoB counts every quest reward as done by default. The level 40
PoB code now turns off the rewards you can't have yet: Lythara's +40 Spirit, and the 5% Life and 5% Mana from later
quests. That lowered level 40 Life from 1,502 to 1,430. Cyclone damage didn't change.

### What to reserve at each stage

| Stage | Spirit | Reserve | Left |
|---|---|---|---|
| Level 10 to 25 (after the King in the Mists) | 30 | **Herald of Thunder** | 0 |
| Level 26 to Azak Bog | 30 | **Combat Frenzy** replaces Herald of Thunder: Gladiator's Prowess needs its Frenzy Charges | 0 |
| After Ignagduk (Act 3) to Interlude 3 | 60 | Combat Frenzy + **Herald of Thunder** (level 40 PoB code) | 0 |
| After Lythara (Interlude 3) and endgame | 100 | Combat Frenzy + Herald of Thunder + **Attrition** (endgame PoB code) | 10 |

Every Spirit skill here needs only "any martial weapon", so each one stays active on all three weapon sets.

### Every Spirit option, and why

All obtainable 1.0 Spirit skills were added one at a time to both PoB builds, and each one's text was read on poe2db.
PoB values almost none of them (heralds, banners, Scavenged Plating all show +0%). So the picks are based on what
each skill does.

| Skill (Spirit) | What it does | Verdict |
|---|---|---|
| **Combat Frenzy** (30) | Gives a Frenzy Charge when you Freeze, Electrocute or Pin. | **Core.** Gladiator's Prowess consumes the charge to enter both stances. |
| **Herald of Thunder** (30) | Killing a Shocked enemy with an attack makes your next 2–3 attack hits release lightning bolts at nearby enemies. | **Taken.** Shocked Ground and The Storm Lord Shock everything, and Cyclone hits many times a second, so the bolts keep firing while clearing. It's also the "thunder" look. Not simulated in PoB. |
| **Attrition** (30) | Up to 59% more hit damage against Rares and Uniques the longer they've been in your Presence (1% per 2 s), and Culling Strike after 31–39 s. | **Taken at endgame, for bosses.** PoB, boss fight 30 s in: boss Cyclone 113,213 → **131,224 (+15.9%)**; mapping unchanged. At level 40 it measured +8% but Herald of Thunder clears faster, so it waits for the third quest. |
| Herald of Ash (30) | Overkilling enemies makes a fire explosion that Ignites nearby enemies. | Good alternative to Herald of Thunder, fitting the fire half. Needs 126 Str at gem level 17 (you have 136). Take it as a fourth Spirit skill if you find Spirit gear. |
| Overwhelming Presence (30) | Enemies in your Presence have less Stun and Elemental Ailment threshold. | Helps Freeze/Electrocute/Shock, but needs up to 157 Str at level 20. A low gem level is an option instead of Attrition for mapping. |
| Scavenged Plating (30) | Armour and Thorns from fully Breaking enemies' Armour. | Nothing in the build breaks Armour. |
| Wind Dancer (30) | Evasion stages, Gale Force when hit. | The build uses Armour, not Evasion. |
| War, Defiance and Dread Banner (30) | Banners you place at full Glory. | They need Glory and another button. Too much in a rotation that already uses 3 weapon sets. |
| Herald of Ice, Blood, Plague (30) | Shatter, Bleed or Poison explosions. | No Shatter outside Arctic Cyclone, and no Bleed or Poison. Herald of Ice also needs Int. |
| Berserk (30) | Stronger Rage. | No Rage source. |
| Elemental Conflux (60) | 53–59% more damage of a random element. | PoB +11.9%, but needs 103+ Int (you have 20). |
| Trinity (100) | Affinity-based elemental damage. | All the Spirit, plus 57+ Int. |
| Magma Barrier, Iron Ward | Shield block / stored-damage nova. | Magma Barrier needs a shield; Iron Ward wants a button press. |

**More Spirit at endgame.** A body armour or amulet can roll +30 to +50 Spirit as a prefix. It costs a Life or
damage prefix, but pays for a fourth skill: Herald of Ash.
Herald of Thunder at gem level 15 needs exactly 113 Dex, which the endgame gear gives. If you lose Dex, drop it a gem level.

## Gems and supports (level 40)

| Skill | Gem level | Supports |
|---|---|---|
| Cyclone | 10 | Elemental Armament II, Immolate, Deliberation |
| Blade Conduit | 9 | Magnified Area I |
| Gladiator's Prowess | 9 | Perpetual Charge, Eroding Sands |
| Combat Frenzy | 8 | Charge Profusion I, Lunar Bombardment |
| Herald of Thunder | 8 | – |
| Arctic Cyclone | 2 (from Shiversting) | Freeze, Elemental Penetration, Embitter |
| Flamewalker | 9 (from Birth of Fury) | – |

Cyclone's supports were picked by a search over every support that **drops by level 40** (tier 1–3; see
"Support gems drop by area level" below). Immolate fits the idea: Flamewalker's ground already ignites enemies.
**Hit and Run** (tier 4) only drops from area level 45. When you have it, it replaces Elemental Armament II:
+20% Cyclone damage in PoB.

**Arctic Cyclone's supports** are there for Freeze, not damage: faster Freeze means Frenzy Charges (Combat Frenzy)
come sooner, so Gladiator's Prowess is ready more often. They were picked by a search ranking every droppable
support on Freeze buildup per second (cold damage per hit × hits per second × Freeze buildup bonus):
- **Freeze** (tier 2): 50% more Freeze buildup.
- **Elemental Penetration** (tier 2): +43% in PoB. PoB counts Freeze buildup after the boss's resistance;
  if the game uses damage before resistance, this one adds nothing and Elemental Armament II (+25%) is the swap.
- **Embitter** (tier 2): +55% while you stand on Shocked or Ignited Ground (the ground's bonus becomes cold).
  Off the ground it adds about nothing, so tap Arctic Cyclone on your grounds.
All three drop from area level 16, so put them in as soon as you find them.

**Combat Frenzy and Gladiator's Prowess** don't deal the damage; they make and spend the Frenzy Charges that put you
in both stances. PoB assumes charges are always there, so it can't value these. They were picked by what they do
for that loop (poe2db text):
- Combat Frenzy, **Charge Profusion I** (tier 1): 30% chance to get an extra Frenzy Charge. Combat Frenzy only fires
  once every 6–7 s, so this is the only way to get more charges per trigger.
- Combat Frenzy, **Lunar Bombardment** (tier 2): each Frenzy Charge you gain makes your next attack call down a Moonbeam.
- Gladiator's Prowess, **Perpetual Charge** (tier 1): 25% chance to keep the Frenzy Charge but still get both stances.
- Gladiator's Prowess, **Eroding Sands** (tier 1): its sand disks Break Armour, so Cyclone's physical hits do more.
- Both cost no extra Spirit. Most other Combat Frenzy supports add 10–40 Spirit, and the build has none spare.
- Not used on Prowess: Hit and Run (needs you to move first), Expanse and Hourglass (add a long cooldown),
  Sandstorm (makes you take physical damage over time).

**Every support adds +5 to one attribute requirement** (poe2db "Support Requirements"). The Int ones here are
Freeze, Elemental Penetration, Embitter, Lunar Bombardment, Perpetual Charge and Magnified Area I, so the build needs
30 Int at level 40. Two attribute nodes are set to Int for that.

## Leveling plan (levels 1–40)

Requirements below are from poe2db (1.0). A **skill** gem's tier sets the character level it needs:
tier 1 → level 1, 3 → 6, 4 → 10, 5 → 14, 7 → 22, 8 → 26, 9 → 31.

**Support gems drop by area level** (the item level of the Uncut Support Gem), not by your character level:

| Support tier | First drops at area level |
|---|---|
| 1 | from the start |
| 2 | 16 |
| 3 | 33 |
| 4 | 45 |
| 5 | 55 |

So a level 40 character (area level ~44) has tier 1–3 supports. Every support named below is one you can have by then.
Damage numbers come from Path of Building with the tree grown point by point, Shiversting as the only
gear, and no resistances. Treat them as a comparison between skills, not as what you will see in game.

### Unlocks at a glance

| Level | Get |
|---|---|
| 1 | **Charged Slash** (tier 1), any sword. Supports: Heavy Projectiles I, Lightning Attunement (tier 1) |
| Act 2 trial | **Master at Arms**: Attack Speed → **Lessons in War: Brinerot** (Conduit of the Stormy Seas, bound to weapon set 2) |
| Act 3 trial | **Passive Points → Manifold Master** (weapon set 3; move Conduit there with a spare sword) + free **Weapon Mastery: Conviction** |
| 5 | **Shiversting**: Arctic Cyclone (costs no mana) |
| 10 | **Herald of Thunder** (tier 4, 30 Spirit from the King in the Mists, needs 21 Dex at gem level 1) |
| Area level 16 | Tier 2 supports: **Elemental Armament II**; for Arctic Cyclone **Freeze**, **Elemental Penetration**, **Embitter** |
| 22 | **Cyclone** (tier 7), which becomes the main skill: Elemental Armament II, Cold Attunement, Rapid Attacks I |
| 26 | **Combat Frenzy** (tier 8, needs 48 Dex, 30 Spirit). It replaces Herald of Thunder until Ignagduk's +30 Spirit (Act 3, Azak Bog). Supports: Charge Profusion I, Lunar Bombardment |
| 31 | **Blade Conduit**, **Gladiator's Prowess** (tier 9) and a pair of one-handed swords for weapon set 2. Prowess supports: Perpetual Charge, Eroding Sands |
| 33 | **Birth of Fury** (needs 45 Str): Flamewalker, and the full loop |
| Area level 33 | Tier 3: **Immolate** replaces Cold Attunement, **Deliberation** replaces Rapid Attacks I |
| Area level 45 | Tier 4: **Hit and Run** replaces Elemental Armament II (+20%) |

### Stage 1 – levels 1–21: Charged Slash + Arctic Cyclone

- **Weapon:** start with any sword. At level 5, switch to **Shiversting** (cheap to buy, level 5, 9 Str, 8 Dex).
- **Skills:**
  - **Charged Slash** is the main attack, with Heavy Projectiles I and Lightning Attunement (both tier 1).
  - **Arctic Cyclone** is for running through packs. It costs no mana and builds Freeze.
- **PoB at level 12** (12 points): Charged Slash 129 DPS, Arctic Cyclone 90 DPS. Arctic Cyclone is free and keeps you moving, so spin through trash and slash the rest.
- **Passives:**
  - Points 1–5: **Attack Damage → Guts and Glory**.
  - Points 6–8: **Attack Speed**.
  - Points 9–12: **Armour and Evasion → Untouchable**.

### Stage 2 – levels 22–30: Cyclone

- At level 22, put **Cyclone** in with **Elemental Armament II, Cold Attunement, Rapid Attacks I** (tier 1–2, the best that
  drop by now). It stays the main skill from here on. At area level 33 swap in Immolate and Deliberation (see the table above).
- **PoB at level 22** (24 points):

  | | Cyclone | Arctic Cyclone |
  |---|---|---|
  | Plain | 252 DPS | 132 DPS |
  | With Shocked and Ignited enemies, Shocked Ground counted as described under "Numbers" | 376 DPS | 232 DPS |
- **Mana:** Cyclone runs dry after about 13 seconds from full (cost 18/s, recovery 7/s). Arctic Cyclone is the free fallback. Keep a mana flask on the belt.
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
- **Bosses at level 31–40:** the Frenzy Charge comes only from Freeze (Combat Frenzy), and bosses Freeze slowly.
  1. Bring a Frenzy Charge from the last pack if you can, and open with Gladiator's Prowess (set 2) to enter both stances.
  2. Throw the Conduit (set 3) where the boss stands, then Blade Conduit (set 1) next to it.
  3. Channel Cyclone through the Shocked Ground and the Conduit; keep moving so Flamewalker lays Ignited Ground under you.
  4. Recast Blade Conduit about every 4 s (Shocked Ground lasts 4 s). Tap Arctic Cyclone for a moment to build Freeze;
     when a Frenzy Charge comes, use Prowess again.
  5. When the Conduit has taken its 10 hits, use it again to recall the sword, then throw it again.
- **Passives** to 51 points (level 40: 39 from levels + 12 from quests):
  - **Attack Damage and Accuracy → Unexpected Finesse**.
  - **Incendiary** (Flammability Magnitude, Fire Damage).
  - **Attack Speed**.
  - **Sand in the Eyes**, **Quick Sand**, more Attack Speed and Physical Damage nodes (the last 6 points).
  - **All Attributes ×2 → Polymathy → Reduced Attribute Requirements → Jewel Socket**: see "Jewel".
- At level 40, refund **Colossal Weapon, Curved Weapon**, both **Electrocute Buildup** nodes and **Lightning Damage** to pay for the jewel socket. Before you have the jewel, keep them.
- The level 40 build is the PoB code.

## Numbers (Path of Building, level 40)

| | Mapping | Boss |
|---|---|---|
| Cyclone DPS | 1,577 | 1,309 |
| Arctic Cyclone DPS | 603 | 631 |

With the 4 ascendancy points (Attack Speed is the only one PoB adds damage for; Conduit, Arcs and Manifold
Master's third set are not simulated).

- **Life** 1,418, **Armour** 1,201, **EHP** 5,005 (only the quest rewards you have by level 40).
- **Resistances** Fire, Cold and Lightning 75% (capped); Chaos 0%.
- **Attributes:** Str 111/57, Dex 46/46, Int 31/30 (supports add to the Int requirement; see Gems). **Spirit** 60: Combat Frenzy + Herald of Thunder, 0 left.
- **Mana:** Cyclone costs 25/s and you recover 32/s (mostly mana regeneration from the rings and amulet), so it
  runs **non-stop**. Without the gear's mana regeneration it ran dry in about 27 seconds.

Without the gear (uniques, jewel and flasks only), Cyclone did 961 mapping / 765 boss with 758 Life and
−25/−50/−50% resistances. The gear accounts for the jump.

**Assumptions behind the Cyclone numbers.** PoB does not model Cyclone taking on a ground's element, so the
numbers above assume:
- enemies are Shocked and Ignited (from the grounds);
- Cyclone gains 50% of its damage as extra Lightning damage while it is on Shocked Ground (entered as a PoB custom modifier).

Without the grounds, expect noticeably less. PoB also ignores the stance waves and disks entirely.

## Passive order (51 points, level 40)

Duelist start. Points were added one at a time, each time taking the best damage or defence gain per point:

1. Attack Damage ×2 → **Guts and Glory**
2. Attack Speed ×3 → **Untouchable**
3. Two-Handed Damage, attributes → **Colossal Weapon** → **Overwhelm**
4. **Curved Weapon**, Attack Damage and Accuracy, Attack Damage with a nearby Ally → **Unexpected Finesse**
5. All Attributes ×2 → **Polymathy** → Reduced Attribute Requirements → **Jewel Socket**
6. **Incendiary** (with Flammability Magnitude and Fire Damage) → Attack Speed
7. **Sand in the Eyes** + Attack Speed ×2, **Quick Sand**, Physical Damage ×2 (points 46–51)

The level 40 tree drops Colossal Weapon, Curved Weapon, Electrocute Buildup ×2 and Lightning Damage for the
socket path, which keeps the point total the same. With the jewel in the socket, Cyclone gains 10% on
bosses and 3% while mapping, and Life goes up slightly.
Attribute nodes: 7 on **Str**, 2 on **Dex**, 2 on **Int**. Dex is needed for Combat Frenzy (48 Dex) and Int for the supports (30).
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

## Endgame (level 90, Master at Arms, maps)

**Path of Building:** [pob-code-endgame.txt](pob-code-endgame.txt). It's a complete level 90 build:
- ascendancy and tree;
- every gear slot;
- 3 jewels;
- flasks and 3 charms.

It passes every check: attributes, Spirit, 75% resistances, and Cyclone's mana paid for while spinning non-stop.

### What changes from level 40

- **The last 4 ascendancy points:** The Storm Lord, Lightning Strikes, Deadly Current and Armour and Evasion (see
  [Ascendancy](#ascendancy-master-at-arms-brinerot-branch)).
- **Shiversting moves to weapon set 3.** It's used for Arctic Cyclone's Freeze, and it's the weapon you throw as
  the Conduit. Weapon set 1 gets a real endgame two-handed sword.
- **A rare Balanced Longsword replaces Shiversting as the main weapon.** Shiversting is a level 5 unique; its damage
  doesn't scale to maps.
- **Gems to level 20 with 20% quality.** Combat Frenzy stays at **gem level 12**. At level 20 it needs 157 Dex;
  level 12 needs 82, which the gear covers. Its effect doesn't scale with level in PoB, so nothing is lost there.
- **Spirit 100** after Lythara (Interlude 3): add **Attrition**. See [Spirit](#spirit-what-to-reserve-and-when).
- **The tree grows to 113 points** (level 90 + campaign quest points). It now has 3 jewel sockets.

### Weapon sets (endgame)

| Weapon set | Weapons | Skills bound to it |
|---|---|---|
| 1 | Rare **Balanced Longsword** (two-handed) | Cyclone, Blade Conduit |
| 2 | Two one-handed swords (any base) | Gladiator's Prowess |
| 3 (from Manifold Master) | **Shiversting** | Arctic Cyclone, then Conduit of the Stormy Seas (throws Shiversting) |
| any | – | Combat Frenzy, Herald of Thunder, Attrition, Flamewalker |

**Loop:**
1. Walk in with Flamewalker running (Ignited Ground).
2. Use Arctic Cyclone (set 3) briefly. Its Freeze gives a Frenzy Charge through Combat Frenzy (The Storm Lord's Electrocute also gives them).
3. Use Blade Conduit (set 1) for Shocked Ground, then throw Conduit of the Stormy Seas (set 3) onto the pack.
4. Use Gladiator's Prowess (set 2) to enter both stances.
5. Channel Cyclone (set 1) through the grounds and inside the Conduit. Lightning Strikes fires Arcs while you spin.
6. Reuse Conduit to recall Shiversting when you need Arctic Cyclone again.

Each skill switches to its own weapon set automatically.

### Boss rotation (endgame)

**What each button does on a boss (poe2db):**

| Skill (set) | Gives | Spends / limits |
|---|---|---|
| **Cyclone** (1) | The damage. Takes on the element of the ground it overlaps. Starting the channel from a stance sends blood waves and sand disks for the first few seconds. | Mana while channelled. |
| **Blade Conduit** (1) | Lightning nova + **Shocked Ground for 4 s** (3 m). | Slows you by half while you use it. |
| **Gladiator's Prowess** (2) | **Both stances** at once (and sand disks on use). Stance enhancements last 6 s. | Spends **1 Frenzy Charge**. Without one, it doesn't enter the stances for you. |
| **Conduit of the Stormy Seas** (3) | A Conduit for 30 s. Striking it (Cyclone counts, with Lightning Strikes) and stance projectiles through it trigger **Brinerot Arcs**. | Breaks after **10 hits**. You can't attack with the thrown sword until you recall it. |
| **Arctic Cyclone** (3) | Freeze buildup → Frenzy Charge. | Only while Shiversting is in your hand, not thrown. |
| Flamewalker | Ignited Ground (6 s) where you **move**. | Stand still and it stops. |
| Combat Frenzy | 1 Frenzy Charge per Freeze or Electrocute, **at most every 6–7 s**. | – |
| Attrition | Up to 59% more hit damage the longer the boss is near you. | Stay in melee range. |
| Herald of Thunder | Nothing on a lone boss: it needs kills of Shocked enemies. Works when the boss has adds. | – |

At endgame **The Storm Lord** turns your lightning hits into Electrocute buildup, and Electrocute feeds Combat Frenzy.
That makes the boss itself the Frenzy Charge source, so you don't need Arctic Cyclone on bosses.

**Opener:**
1. Arrive with a Frenzy Charge from the last pack if you can.
2. Throw the **Conduit** (set 3) under the boss.
3. **Blade Conduit** (set 1) next to it.
4. **Gladiator's Prowess** (set 2): both stances.
5. Channel **Cyclone** through the Shocked Ground and the Conduit. The first seconds send blood waves and sand disks
   through the Conduit for extra Arcs.

**Loop:**
- **Every ~4 s:** Blade Conduit again (Shocked Ground ran out). Do it while the boss is in the old ground, not while
  it's attacking you.
- **Every ~6–7 s** (when Electrocute gives a Frenzy Charge): Prowess again, then restart the Cyclone channel so the
  stance projectiles fly again.
- **Keep moving** in a circle around the boss: Flamewalker only lays Ignited Ground while you move, and Cyclone already
  carries you forward.
- **When the Conduit breaks** (10 hits) or the boss leaves it: use it again to recall Shiversting, then throw it again.

**What PoB's boss number (131k) assumes:** the boss is always Shocked and Ignited, you always stand on Shocked Ground
(+50% as lightning), and the boss has been near you for 30 s (Attrition). Brinerot Arcs and the stance projectiles
aren't counted. So the first seconds of a fight and any time off the grounds will be lower; Arcs add on top.

### Ascendancy (endgame)

All 8 points: see [Ascendancy](#ascendancy-master-at-arms-brinerot-branch) near the top. Endgame adds The Storm Lord,
Lightning Strikes, Deadly Current and Armour and Evasion to the 4 campaign points. Conviction is free from Manifold Master.

### Gems (endgame)

| Skill | Gem level | Supports |
|---|---|---|
| Cyclone | 20 / 20% | Hit and Run, Immolate, Deliberation |
| Blade Conduit | 20 / 20% | Magnified Area I |
| Gladiator's Prowess | 20 / 20% | Perpetual Charge, Eroding Sands |
| Combat Frenzy | 12 | Charge Profusion II, Lunar Bombardment |
| Herald of Thunder | 15 / 20% | – |
| Attrition | 20 / 20% | – |
| Arctic Cyclone | 2 (from Shiversting) | Embitter, Freeze, Hit and Run |
| Flamewalker | 9 (from Birth of Fury) | – |
| Conduit of the Stormy Seas | from the ascendancy | – |

The support search was rerun at level 90 over 231 obtainable supports. Its only suggestion was
Immolate → Lightning Attunement for +1.7%. That was rejected: Immolate is the fire half of the idea.

### Passive tree (113 points)

The level 40 tree is kept: Guts and Glory, Untouchable, Overwhelm, Unexpected Finesse, Polymathy and Incendiary.
Points 46–113 were added one at a time, best gain per point first. In rough order:
1. **Curved Weapon**, **Sand in the Eyes** (+9% Attack Speed) and Attack Speed nodes
2. Lightning Damage clusters → **Lightning Rod** (30% chance for Lightning Hits to be Lucky) → **Flash Storm** (15% Lightning penetration)
3. **Forces of Nature** (15% Elemental penetration) → **Giantslayer** (+30% damage against Rares and Uniques)
4. Electrocute Buildup → **Blurred Motion**
5. **Swift Flight**, **Passthrough Rounds** and **Quick Sand**, each +20% Physical Damage (their projectile parts are mostly unused)
6. Defence: **Backup Plan**, **Brush Off**, **Leather Bound Gauntlets** and Armour and Evasion nodes
7. One extra Jewel Socket (23788), paid for by dropping Curved Weapon, which added nothing once the other nodes were in

The exact tree, including which attribute nodes are Str or Dex, is in the PoB code.

### Jewels (3 rare Emeralds)

The same jewel in all three sockets (2491, 23788 and the level 40 socket 63132). Roll ranges are checked on poe2db.

| Mod | Range |
|---|---|
| 10% increased Attack Damage | 8–12 |
| 3% increased Attack Speed | 2–4 |
| 13% increased Magnitude of Shock you inflict | 10–15 |
| 15% increased Critical Damage Bonus | 12–18 |

The jewels add +13.7% to Cyclone. A fourth socket was tested and rejected: it added only +2% more damage, cost 3% EHP,
and needed 5 points through Two-Handed area nodes.

### Gear (endgame, every slot)

All rares assume item level 82, with each mod at the middle of its range:
- **Ranges** are from the game data.
- **Top tiers** are checked on poe2db for two-handed swords, belts, amulets, gloves, rings, charms, flasks and jewels.
- **Lower tiers.** Most rolls are one or two tiers below the top, so the gear is good but not mirror-tier.

| Slot | Item | Mods |
|---|---|---|
| Weapon set 1 | Rare **Balanced Longsword** (Parry) | 155–169% increased Physical Damage, Adds 34–51 to 58–86 Physical, Adds 1–15 to 219–275 Lightning, 23–25% Attack Speed, +4 to Level of all Melee Skills, Leeches 8–8.9% of Physical Damage as Mana |
| Weapon set 2 | 2× one-handed sword | Only there to enable Gladiator's Prowess; any base |
| Weapon set 3 | **Shiversting** | Arctic Cyclone, Freeze buildup, Cannot be Frozen (only while it's out) |
| Helmet | Rare **Imperial Greathelm** | +140–159 Life, +76–95 Armour / 39–42% increased Armour, Cold, Lightning and Chaos Resistance |
| Body | Rare **Warlord Cuirass** (+15–25% of Armour also applies to Elemental Damage) | +180–199 Life, 39–42% increased Armour / +42–49 Life, Fire, Cold and Chaos Resistance |
| Gloves | Rare **Massive Mitts** | +120–139 Life, Adds 10–15 to 18–26 Physical to Attacks, **Leech 8–8.9% of Physical Attack Damage as Mana**, Cold and Lightning Resistance |
| Boots | **Birth of Fury** | Flamewalker, Life, Fire Resistance |
| Belt | Rare **Heavy Belt** (Has 3 Charm Slots, increased Stun Threshold) | +140–159 Life, Fire, Cold and Lightning Resistance. Get one whose implicit rolled **3 Charm Slots** ("+1 Charm Slot" can't roll as a normal belt mod in 1.0) |
| Amulet | Rare **Pearlescent Amulet** (+7–10% all Elemental Resistances) | +140–159 Life, **+3 to Level of all Melee Skills**, +28–30 Dex, 50–59% Mana Regeneration |
| Ring 1 | Rare **Prismatic Ring** (+7–10% all Elemental Resistances) | +120–139 Life, Adds 10–15 to 18–26 Physical to Attacks, +28–30 Dex, Lightning Resistance, 50–59% Mana Regeneration |
| Ring 2 | Rare **Prismatic Ring** | +120–139 Life, Adds 10–15 to 18–26 Physical to Attacks, Fire and Chaos Resistance, +28–30 Str |

Resistance mods are the +31–35% tier. Chaos Resistance mods are +13–19%.

**Upgrade order from the level 40 gear:**
1. **Weapon.** A rare two-handed sword with % Physical, flat Physical, Attack Speed and +Melee levels is most of the damage jump.
2. **Ascendancy:** The Storm Lord and Lightning Strikes first (they make the idea work), then Deadly Current and Armour and Evasion.
3. **Amulet with +3 Melee levels**, and the Life/resistance rares as they drop.
4. **Gloves with mana leech.** Only needed once the weapon's mana leech isn't enough on its own; see Mana below.
5. Jewels.

**Swap rule while gearing:** keep Fire, Cold and Lightning at 75%. In this set they reach 98/106/106 before
the cap, so you can drop one resistance roll in a slot to take Dex, Str or Chaos Resistance. The set above already does this.

### Flasks and charms (endgame)

| Slot | Item | Mods |
|---|---|---|
| Flask 1 | **Ultimate Life Flask** | **Potent**: 71–75% increased Amount Recovered; **of the Brewer**: 27–29% reduced Charges per use |
| Flask 2 | **Ultimate Mana Flask** | Same two mods |
| Charm 1 | **Thawing Charm** (Freeze immunity) | **Raindancer's**: Recover 230–300 Mana when used; **of the Sylvan**: gains 0.25 charges per second |
| Charm 2 | **Stone Charm** (Stun immunity; a stun breaks the spin) | Same mods |
| Charm 3 | **Grounding Charm** (Shock immunity) | Same mods |

The **Thawing Charm** is new at endgame. Shiversting's "Cannot be Frozen" only applies while weapon set 3 is out, and
Cyclone is on set 1. Birth of Fury still blocks Flammability, so no Ignite charm is needed.

### Numbers (Path of Building, level 90)

| | Mapping | Boss |
|---|---|---|
| Cyclone DPS | 93,203 | 131,224 |

Boss assumes the boss has been in your Presence for 30 seconds (Attrition: 15% more). Without Attrition it's 113,213.

- **Life** 2,607, **Armour** 5,289, **EHP** 16,191.
- **Resistances:** Fire, Cold and Lightning 75%; Chaos 51%.
- **Attributes:** Str 136/116, Dex 108/108, Int 26/25 (one attribute node on Int for the supports). **Spirit:** 100: Combat Frenzy, Herald of Thunder, Attrition; 10 left.
- **Mana:** Cyclone costs 82/s.
  - Recovery is 90/s while mapping and 110/s on bosses, from mana regeneration plus mana leech on the weapon and gloves.
  - So it runs **non-stop**, with +8/s to spare at worst.

Cyclone uses the same ground assumptions as at level 40: enemies Shocked and Ignited, and 50% extra Lightning on Shocked Ground.
None of the Brinerot ascendancy is in these numbers: Brinerot Arcs, Lightning Strikes and The Storm Lord are not
simulated by PoB. The PoB-measurable ascendancy (Karui Artefacts +200 Life route) would show 105,551 Cyclone and
17,495 EHP. See [Ascendancy](#ascendancy-master-at-arms-brinerot-branch) for why the build takes Brinerot anyway.

**How the mana was fixed.** Before the gloves had mana leech, the gap was −17/s. Options that were tested:

| Change | Cyclone damage | Mana | Verdict |
|---|---|---|---|
| A Cyclone support → Efficiency II | −14% to −29% | non-stop | Rejected |
| Mana leech mods on all 3 jewels (8 swaps) | −11% | still −2/s | Rejected |
| **Gloves: Attack Speed → Leech 8.5% of Physical Attack Damage as Mana** | **−8.5%** | **+8/s, non-stop** | **Used** |

If you'd rather keep the gloves' Attack Speed, Cyclone runs about 27 seconds from a full pool at −17/s. The mana
flask and the Raindancer's charms cover the rest in maps.

## If you can't get the uniques

Both uniques are part of the idea, but neither is required for the build to work. Each was swapped out in PoB to
see what you lose. Item names and skills were checked on poe2db.

### No Shiversting

| | What Shiversting gives | Replacement |
|---|---|---|
| Frenzy Charges | Freeze (through Arctic Cyclone and Freeze buildup) triggers Combat Frenzy | Add the **Electrocute** support (tier 2) to **Blade Conduit**. Combat Frenzy also triggers on Electrocute, and Blade Conduit's lightning builds it. |
| Weapon (level 40) | A level 5 unique Bastard Sword | Any rare two-handed sword. Example: **Saw Blade** (level 37) with 85–109% increased Physical Damage, Adds 10–16 to 18–28 Physical, 17–19% Attack Speed, Leeches 6–6.9% of Physical Damage as Mana |
| Weapon (endgame) | Weapon set 3: Arctic Cyclone, and the weapon thrown as the Conduit | Any spare sword in set 3 to throw as the Conduit. The Storm Lord's Electrocute already feeds Combat Frenzy at endgame, so Freeze isn't needed there. |
| Cannot be Frozen | Only while it's equipped | **Thawing Charm** (at level 40, it replaces the Grounding Charm) |

**What changes in PoB (level 40):** Cyclone goes from 1,369 to **3,719** (+172%) with the rare Saw Blade; mana
goes from +11/s to +22/s. All checks still pass. Shiversting's real value is Arctic Cyclone and its Freeze, which
PoB doesn't count. So without it the build hits harder and loses only the cold, freezing part of the idea.
At endgame Shiversting is already off the main weapon, so nothing changes there.

**What you lose:** Arctic Cyclone's cold spin and the Freeze it causes. The build becomes fire and lightning only; cold only
comes from cold damage on your gear.

### No Birth of Fury

| | What Birth of Fury gives | Replacement |
|---|---|---|
| Ignited Ground | **Flamewalker**, the only source in 1.0. poe2db lists no Flamewalker gem; its "Flamewalker" anoint is a different, passive effect. | None. Cyclone still has Shocked Ground from Blade Conduit, and **Immolate** keeps the fire damage and Ignites. |
| Movement speed, Life, Fire Resistance | 20% Movement Speed, +50 Life, +25% Fire Resistance | Rare **Stone Greaves** (or any Str boots). Level 40: +80–99 Life, 20% Movement Speed, Armour, Fire and Cold Resistance. Endgame: +120–139 Life, 30% Movement Speed, Armour, Fire and Chaos Resistance |
| Flammability immunity | Built in | **Dousing Charm** in a charm slot. At level 40 it replaces the Grounding Charm. At endgame it replaces the Grounding Charm, or the belt rolls 3+ slots. |

**What changes in PoB:** Cyclone DPS stays the same. With Immolate on Cyclone, enemies still burn, so PoB's
numbers don't depend on the ground. Rare boots give **+6% EHP** at level 40 and **+9% EHP** at endgame.

**What you lose:** the Ignited Ground itself. That's the fire ground Cyclone absorbs, plus its spreading burn on packs.
It's the "3 ground effects" part of the idea, and PoB can't value it. Without it, the build is "Cyclone + Shocked
Ground + stances".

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
- The level 40 code has 4 ascendancy points (Act 2 and Act 3 trials); the endgame code has all 8.
- PoB does not simulate Conduit of the Stormy Seas, Brinerot Arcs, Lightning Strikes or The Storm Lord. Their value
  is reasoned from the poe2db text, not measured. Check in game that Cyclone (a Strike) inside the Conduit triggers Arcs.
- Throwing a weapon as the Conduit means that weapon set can't attack until you recall it. That's why it goes on set 3.
- Endgame rares use mid rolls one or two tiers below the top. Your exact rolls will move the numbers; keep the
  checks (75% resistances, attribute requirements, mana) rather than the exact mods.
- **Sand in the Eyes** (level 40 and endgame tree) also applies Blind you inflict to you. This build has no Blind source, but if
  you add one, drop that node.
- Swapping between 3 weapon sets in one rotation is clunky. If it bothers you, skip Arctic Cyclone and keep set 3
  only for the Conduit; at endgame The Storm Lord's Electrocute gives the Frenzy Charges.
- **Weapon set points.** 24 of the passive points (from Act quests) are weapon set points: nodes bought with them only
  work while that weapon set is out. Put them on weapon set 1 (Cyclone). PoB counts them as normal points, so its numbers
  assume set 1 is out, which is true while you spin.
