# Classes and abilities

There are five classes. Each has **two paths**, and you can switch between them whenever that person is at the inn. Abilities are used automatically.

| &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; | Class | Role | Health | Attack | Defence | Range | Sight |
| :-: | --- | --- | --: | --: | --: | --: | --: |
| <img src="img/class-warrior.png" width="32" alt=""> | [Warrior](#warrior) | Tank | 32 | 5 | 3 | 1 | 6 |
| <img src="img/class-rogue.png" width="32" alt=""> | [Rogue](#rogue) | Scout | 22 | 5 | 1 | 1 | 7 |
| <img src="img/class-mage.png" width="32" alt=""> | [Mage](#mage) | Damage | 16 | 7 | 0 | 5 | 6 |
| <img src="img/class-cleric.png" width="32" alt=""> | [Cleric](#cleric) | Healer | 26 | 4 | 2 | 1 | 6 |
| <img src="img/class-ranger.png" width="32" alt=""> | [Ranger](#ranger) | Ranged | 22 | 5 | 1 | 6 | 8 |

Those are level 1 stats, before gear. Range and sight are in tiles. See [Levels, traits and hiring](adventurers.md) for how stats grow.

## Ability ranks

Each path has three abilities, learned at levels 1, 3 and 6. After that they take turns going up in rank, to rank V.

| Ability | Rank I | Rank II | Rank III | Rank IV | Rank V |
| --- | --- | --- | --- | --- | --- |
| First | Level 1 | Level 10 | Level 30 | Level 65 | Level 110 |
| Second | Level 3 | Level 15 | Level 40 | Level 80 | Level 125 |
| Third | Level 6 | Level 20 | Level 50 | Level 95 | Level 140 |

In the tables below, "recharge" is in turns, and passive abilities are always on. Five numbers in a row are the values at ranks I to V.

## Warrior

<img src="img/class-warrior.png" width="48" alt="">

**Tank.** Stands at the front and soaks up the hits. Guardians attack a Warrior next to them before anyone else. A Warrior braces against the crushing blow and takes 45% of it.

| One-handed | Off hand | Two-handed | Armor |
| --- | --- | --- | --- |
| Longsword, Battleaxe, Mace, Spear | Shield | Greatsword | Plate |

### Guardian

A wall of steel that keeps the party alive.

| &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; | Ability | Level | What it does | Recharge |
| :-: | --- | --: | --- | --- |
| <img src="img/ability-wall.png" width="32" alt=""> | **Shield Wall** | 1 | Below half health with a foe in reach, takes **50 / 54 / 58 / 62 / 66**% less damage for 8 turns. | 30 |
| <img src="img/ability-taunt.png" width="32" alt=""> | **Taunt** | 3 | Bellows a challenge: nearby monsters attack only them for **10 / 12 / 14 / 16 / 18** turns. | 24 |
| <img src="img/ability-bulwark.png" width="32" alt=""> | **Bulwark** | 6 | Blocks **20 / 23 / 26 / 29 / 32**% of attacks outright. | Passive |

### Berserker

Wades into crowds and feeds on the fight.

| &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; | Ability | Level | What it does | Recharge |
| :-: | --- | --: | --- | --- |
| <img src="img/ability-cleave.png" width="32" alt=""> | **Cleave** | 1 | Every swing also hits all other adjacent foes for **65 / 71 / 77 / 83 / 89**% damage. | Passive |
| <img src="img/ability-bloodlust.png" width="32" alt=""> | **Bloodlust** | 3 | Heals for **15 / 17 / 19 / 21 / 23**% of melee damage dealt. | Passive |
| <img src="img/ability-rampage.png" width="32" alt=""> | **Rampage** | 6 | Below half health, flies into a rage: +**60 / 70 / 80 / 90 / 100**% attack for 8 turns. | 28 |

A Guardian uses Taunt when a teammate is nearby or two or more foes are close.

## Rogue

<img src="img/class-rogue.png" width="48" alt="">

**Scout.** Fast melee fighter who keeps the party safe from traps and brings home more gold. Rogues disarm traps they can see within 3 tiles, pick up 50% more gold from the floor, act 20% faster than anyone else and have a 20% base critical chance. Everyone else has 7%. They dodge a guardian’s crushing blow 9 times in 10.

| One-handed | Off hand | Two-handed | Armor |
| --- | --- | --- | --- |
| Dagger, Longsword | Parrying dagger | Twin blades | Leather |

### Assassin

Strikes first, strikes hard, strikes from the shadows.

| &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; | Ability | Level | What it does | Recharge |
| :-: | --- | --: | --- | --- |
| <img src="img/ability-backstab.png" width="32" alt=""> | **Backstab** | 1 | The first hit on an unhurt foe deals **2.5 / 2.75 / 3 / 3.25 / 3.5**× damage. | Passive |
| <img src="img/ability-poison.png" width="32" alt=""> | **Poisoned Blade** | 3 | Melee hits poison the target for 5 turns, dealing **30 / 33 / 36 / 39 / 42**% of attack each turn. Poison stacks up to 3 times. | Passive |
| <img src="img/ability-shadowstep.png" width="32" alt=""> | **Shadowstep** | 6 | Vanishes and reappears beside a foe up to 6 tiles away, landing a sure critical hit at **100 / 120 / 140 / 160 / 180**% strength. | 18 |

### Scoundrel

In it for the coin, and good at getting out alive.

| &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; | Ability | Level | What it does | Recharge |
| :-: | --- | --: | --- | --- |
| <img src="img/ability-pickpocket.png" width="32" alt=""> | **Pickpocket** | 1 | Hits have a **30 / 35 / 40 / 45 / 50**% chance to lift some gold. | Passive |
| <img src="img/ability-smoke.png" width="32" alt=""> | **Smoke Bomb** | 3 | Below 40% health, stuns every foe within 3 tiles for **4 / 5 / 6 / 7 / 8** turns. | 40 |
| <img src="img/ability-lucky.png" width="32" alt=""> | **Lucky Find** | 6 | **2 / 2.25 / 2.5 / 2.75 / 3**× gold from piles and chests. | Passive |

## Mage

<img src="img/class-mage.png" width="48" alt="">

**Damage.** Hits hardest, from a safe distance. Mages step back from a foe beside them when a Warrior or Rogue is close enough to cover.

| One-handed | Off hand | Two-handed | Armor |
| --- | --- | --- | --- |
| Wand | Tome | Staff | Cloth |

### Pyromancer

Fire, and lots of it.

| &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; | Ability | Level | What it does | Recharge |
| :-: | --- | --: | --- | --- |
| <img src="img/ability-fireball.png" width="32" alt=""> | **Fireball** | 1 | A fireball hits the target for **150 / 165 / 180 / 195 / 210**% damage, scorches everything next to it and sets them all alight. | 6 |
| <img src="img/ability-ignite.png" width="32" alt=""> | **Ignite** | 3 | Ordinary bolts set foes burning for 4 turns, dealing **40 / 45 / 50 / 55 / 60**% of attack each turn. | Passive |
| <img src="img/ability-nova.png" width="32" alt=""> | **Flame Nova** | 6 | When two or more foes close in, erupts in flame and scorches everything within 2 tiles for **180 / 200 / 220 / 240 / 260**% damage. | 16 |

### Frost Mage

Slows the fight down until nothing can reach them.

| &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; | Ability | Level | What it does | Recharge |
| :-: | --- | --: | --- | --- |
| <img src="img/ability-chill.png" width="32" alt=""> | **Frostbolt** | 1 | Bolts chill the target for **4 / 5 / 6 / 7 / 8** turns: it acts half as often and takes 25% more damage from everyone. | Passive |
| <img src="img/ability-icearmor.png" width="32" alt=""> | **Ice Armor** | 3 | When a foe gets close, takes **40 / 44 / 48 / 52 / 56**% less damage for 10 turns. | 30 |
| <img src="img/ability-blizzard.png" width="32" alt=""> | **Blizzard** | 6 | Against three or more foes, hits everything around the target for **110 / 130 / 150 / 170 / 190**% damage and freezes it solid for 3 turns, then leaves it chilled. | 20 |

Fireball does 40 percentage points less damage to the foes beside its target. Foes frozen by Blizzard stay chilled for 6 turns.

## Cleric

<img src="img/class-cleric.png" width="48" alt="">

**Healer.** Keeps the party on its feet. Clerics heal anyone nearby who falls below 60% health, up to **8 times a delve**. Each heal restores 6, plus 2 for every level, and takes 18 turns to recharge. A Cleric within 8 tiles also halves a guardian’s dread pulse for the whole party.

| One-handed | Off hand | Two-handed | Armor |
| --- | --- | --- | --- |
| Mace | Shield, Tome | Staff | Cloth, Plate |

### Lightbringer

The party healer, devoted to keeping everyone breathing.

| &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; | Ability | Level | What it does | Recharge |
| :-: | --- | --: | --- | --- |
| <img src="img/ability-mend.png" width="32" alt=""> | **Greater Mend** | 1 | Heals allies sooner, for more (**100 / 110 / 120 / 130 / 140**% strength), and up to 12 times a delve instead of 8. | 11 between heals |
| <img src="img/ability-bless.png" width="32" alt=""> | **Blessing** | 3 | When a fight begins, blesses nearby allies with +**3 / 5 / 7 / 9 / 11** defence for 20 turns. | 45 |
| <img src="img/ability-divine.png" width="32" alt=""> | **Divine Intervention** | 6 | Once per trip, saves a nearby ally from a killing blow and heals them to **50 / 60 / 70 / 80 / 90**% health. | Once a delve |

### Inquisitor

A battle priest who burns the restless dead.

| &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; | Ability | Level | What it does | Recharge |
| :-: | --- | --: | --- | --- |
| <img src="img/ability-smite.png" width="32" alt=""> | **Smite** | 1 | Calls down holy light on a foe within 4 tiles for **140 / 155 / 170 / 185 / 200**% damage. Double damage to undead. | 5 |
| <img src="img/ability-turn.png" width="32" alt=""> | **Turn Undead** | 3 | Undead within 5 tiles are seared for **100 / 120 / 140 / 160 / 180**% damage and flee in terror for 8 turns. | 25 |
| <img src="img/ability-zeal.png" width="32" alt=""> | **Zeal** | 6 | Heals for **20 / 22 / 24 / 26 / 28**% of all damage dealt. | Passive |

A Lightbringer heals anyone below 70% health within 6 tiles. Each heal restores 8, plus 3 for every level, multiplied by the Greater Mend percentage.

## Ranger

<img src="img/class-ranger.png" width="48" alt="">

**Ranged.** Picks foes off before they get close. Rangers step back from a foe beside them when a Warrior or Rogue is close enough to cover.

| One-handed | Off hand | Two-handed | Armor |
| --- | --- | --- | --- |
| Hand crossbow | Quiver | Shortbow | Leather |

### Marksman

Every arrow counts, from as far away as possible.

| &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; | Ability | Level | What it does | Recharge |
| :-: | --- | --: | --- | --- |
| <img src="img/ability-aimed.png" width="32" alt=""> | **Aimed Shot** | 1 | Against a foe 3 or more tiles away, a careful shot for **220 / 240 / 260 / 280 / 300**% damage. | 6 |
| <img src="img/ability-multishot.png" width="32" alt=""> | **Multishot** | 3 | Looses arrows at up to 3 foes in range at once, for **110 / 120 / 130 / 140 / 150**% damage each. | 8 |
| <img src="img/ability-eagle.png" width="32" alt=""> | **Eagle Eye** | 6 | +2 range and sight, +**15 / 17 / 19 / 21 / 23**% critical chance. | Passive |

### Beastmaster

Never hunts alone: a loyal wolf fights at their side.

| &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; | Ability | Level | What it does | Recharge |
| :-: | --- | --: | --- | --- |
| <img src="img/ability-wolf.png" width="32" alt=""> | **Wolf Companion** | 1 | A wolf at **100 / 110 / 120 / 130 / 140**% strength follows them down and fights beside them, sometimes tripping foes. If it falls, it limps home and comes back next trip. | Passive |
| <img src="img/ability-snare.png" width="32" alt=""> | **Snare** | 3 | Pins an approaching foe in place for 4 turns. | 14 / 13 / 12 / 11 / 10 |
| <img src="img/ability-pack.png" width="32" alt=""> | **Pack Leader** | 6 | The wolf deals **2 / 2.25 / 2.5 / 2.75 / 3**× damage, trips foes more often and licks its wounds as it goes. | Passive |

The wolf has 16 health plus 7 for every level, and 4 attack plus 1.6 for every level, multiplied by the Wolf Companion percentage. It trips foes 20% of the time. Pack Leader makes that 30%, and the foe loses 2 turns instead of 1.

## Putting a party together

- **Warrior, Cleric, and people who hit hard** is the classic team. Guardian fights reward having both a Warrior and a Cleric.
- **A Rogue** pays off everywhere: they disarm traps and bring home more gold.
- **Guardian and Lightbringer** keep people alive. **Berserker and Inquisitor** deal more damage and heal from it.
- **Inquisitor** is strongest against the undead, and everything in the Ossuary (B31–B40) is undead. See [Monsters](monsters.md).

---

[Wiki home](README.md) · Previous: [The party and delving](party-and-delving.md) · Next: [Levels, traits and hiring](adventurers.md)
