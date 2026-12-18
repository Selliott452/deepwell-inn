# Levels, traits and hiring

## What each level gives

- **Health:** a quarter of the class's starting health, rounded up. From level 19, about three quarters of that.
- **Attack:** +1 at even levels, +2 at odd levels. From level 19, about +1.1 a level.
- **Defence:** +1 every third level. From level 19, +1 about every fourth level.

**Level 100 is the top**, reached around B50. Past that, people stop gaining experience and their party card shows their **gear level** instead: the average level of what they wear, with an empty slot counting as 0. Below B50, better [gear](gear.md#item-level) is what takes a party deeper.
- **Abilities:** new ones at levels 1, 3 and 6, then higher ranks. See [Ability ranks](classes.md#ability-ranks).

Health / attack / defence by level, before gear and traits:

| Class | Level 1 | Level 10 | Level 17 | Level 33 | Level 50 | Level 75 | Level 100 |
| --- | --- | --- | --- | --- | --- | --- | --- |
| Warrior | 32 / 5 / 3 | 104 / 18 / 6 | 160 / 29 / 8 | 256 / 46 / 12 | 355 / 65 / 16 | 502 / 93 / 22 | 648 / 120 / 29 |
| Rogue | 22 / 5 / 1 | 76 / 18 / 4 | 118 / 29 / 6 | 190 / 46 / 10 | 264 / 65 / 14 | 374 / 93 / 20 | 484 / 120 / 27 |
| Mage | 16 / 7 / 0 | 52 / 20 / 3 | 80 / 31 / 5 | 128 / 48 / 9 | 178 / 67 / 13 | 251 / 95 / 19 | 324 / 122 / 26 |
| Cleric | 26 / 4 / 2 | 89 / 17 / 5 | 138 / 28 / 7 | 222 / 45 / 11 | 309 / 64 / 15 | 437 / 92 / 21 | 565 / 119 / 28 |
| Ranger | 22 / 5 / 1 | 76 / 18 / 4 | 118 / 29 / 6 | 190 / 46 / 10 | 264 / 65 / 14 | 374 / 93 / 20 | 484 / 120 / 27 |
| Druid | 26 / 5 / 2 | 89 / 18 / 5 | 138 / 29 / 7 | 222 / 46 / 11 | 309 / 65 / 15 | 437 / 93 / 21 | 565 / 120 / 28 |
| Bonecaller | 20 / 5 / 1 | 69 / 18 / 4 | 107 / 29 / 6 | 173 / 46 / 10 | 240 / 65 / 14 | 340 / 93 / 20 | 440 / 120 / 27 |
| Bard | 22 / 4 / 1 | 76 / 17 / 4 | 118 / 28 / 6 | 190 / 45 / 10 | 264 / 64 / 14 | 374 / 92 / 20 | 484 / 119 / 27 |

## Experience

Whoever lands the killing blow gets the full experience. Party members within 10 tiles get 70% of it, so healers keep up.

| Level | 1 | 3 | 6 | 10 | 15 | 20 | 30 | 50 | 75 | 99 |
| --- | --: | --: | --: | --: | --: | --: | --: | --: | --: | --: |
| Experience to the next | 23 | 70 | 156 | 568 | 1,686 | 3,642 | 7,289 | 28,155 | 123,447 | 453,547 |

### Learning fastest at the right depth

Each floor has a level (B1 is 4, B10 is 18, B30 is 59, B50 and below are 100). Every floor down, monsters give **8% more experience for their strength** than the floor above, and the levels that belong to that floor need 8% more too. So a level takes about as long anywhere at the right depth, but going back up doesn't pay: a floor 5 up gives about two thirds as much experience per kill, and a floor 10 up less than half. Easy kills come quicker, but not quick enough to make up for it.

Levels up to 18 (B1 to B10) need a fifth less experience, easing back to the usual amount by level 28.

### When a floor is above you

People more than 3 levels below a floor's level are **outmatched** there. Each level past the first 3 takes 2% off the damage they deal and adds 2% to the damage they take, up to 30%. Their party card shows **Low level** in red; hover over it to see how much.

### More experience

| Source | Bonus |
| --- | --- |
| A Studious party member in the dungeon | +10% |
| Blood Moon (day 7) | +50% |
| Mushroom ale | +8% |
| Ghostlight cider | +15% |
| Furnace whisky | +12% |
| Void stout | +20% |

Monsters drawn by [noise](dungeon.md#noise) give 30% of the normal amount.

## Personality traits

About two in three recruits have one, with a perk and a catch that take effect in the dungeon. The rest have no trait. Your first two recruits always have one.

| &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; | Trait | Perk | Catch | Helps |
| :-: | --- | --- | --- | --- |
| <img src="img/trait-bold.png" width="32" alt=""> | **Bold** | +15% attack | Takes 10% more damage from foes | Themself |
| <img src="img/trait-cautious.png" width="32" alt=""> | **Cautious** | Takes 15% less damage from foes | −10% attack | Themself |
| <img src="img/trait-greedy.png" width="32" alt=""> | **Greedy** | The party finds 15% more gold | This unit's abilities recharge 10% slower | Whole party |
| <img src="img/trait-studious.png" width="32" alt=""> | **Studious** | The party earns 10% more XP | This unit has 10% less health | Whole party |
| <img src="img/trait-lucky.png" width="32" alt=""> | **Lucky** | 15% of the gear the party finds is a rarity higher | 1 in 10 hits on this unit does double damage | Whole party |
| <img src="img/trait-hearty.png" width="32" alt=""> | **Hearty** | 15% more health, and potions heal them 25% more | Attacks 15% slower | Themself |

- The party traits work while that person is in the dungeon, and **two of the same don't stack**.
- Lucky never lifts a find past the best rarity that floor allows. Poison and burning don't set off its catch.
- Greedy slows the quick and main abilities. Hearty slows only ordinary attacks.

## The recruiting board

A new inn starts with a **Warrior** and a **Cleric** on the board, who wait until you have hired both. After that, new faces arrive every dawn: three, or five on Pilgrims' Feast.

- **Their level** depends on your deepest floor. Down to B10, the best is half your deepest floor, rounded up, plus 1. Past that, it is about 65% of that floor's level. The weakest are about 60% of the best.
- **Their price** is about 15 gold plus 22 for every level, and rises faster at high levels. Rarer recruits cost more. Pilgrims' Feast takes 40% off.
- **Their rarity** depends on the board's level. See [Recruit rarity](#recruit-rarity).
- **What they bring** is a few Common pieces that match their level.
- The card tells you if your party has nobody of that class yet.
- If you have nobody left at all, one recruit will settle for whatever is in your purse.

### Recruit rarity

Adventurers come in the same rarities as gear. Someone's rarity only changes if [Ysra the soul forger](the-inn.md#the-soul-forger) reforges them, once they reach level 100.

| Rarity | Health, attack and defence | Learns abilities | Price to hire |
| --- | --: | --- | --: |
| Common | – | At the usual levels | ×1 |
| Uncommon | +6% | 2 levels early | ×1.25 |
| Rare | +12% | 5 levels early | ×1.6 |
| Epic | +20% | 10 levels early | ×2.2 |
| Legendary | +30% | 20 levels early | ×3 |

- The bonus is on their own stats, not on their gear, and it grows with them as they level.
- "Early" counts for new abilities and for every [rank](classes.md#ability-ranks) after that.
- Names of Uncommon and better adventurers show in their rarity's colour. The Inn messages tell you when someone Rare or better is on the board.

### Upgrading the board

Old Brannoc, the innkeeper, improves the board for gold. Click him or the board itself.

| Level | Reach | Gold | Common | Uncommon | Rare | Epic | Legendary |
| --: | :-: | --: | --: | --: | --: | --: | --: |
| 1 | – | – | 100% | – | – | – | – |
| 2 | Any floor | 60 | 75% | 25% | – | – | – |
| 3 | B6 | 200 | 62% | 33% | 5% | – | – |
| 4 | B11 | 600 | 50% | 38% | 12% | – | – |
| 5 | B21 | 1,500 | 40% | 38% | 20% | 2% | – |
| 6 | B31 | 3,000 | 32% | 36% | 26% | 6% | – |
| 7 | B41 | 5,000 | 26% | 33% | 30% | 10% | 1% |
| 8 | B51 | 8,000 | 20% | 30% | 32% | 15% | 3% |
| 9 | B61 | 12,000 | 15% | 26% | 34% | 19% | 6% |
| 10 | B71 | 16,000 | 10% | 22% | 35% | 23% | 10% |

Each upgrade brings **new faces right away**, replacing whoever was on the board. At least one of them is Uncommon or better, so hire anyone you want to keep first.

## Reserves

Garrick, the blacksmith, can build a **training dummy** in the adventurers' room. It keeps extra adventurers at the inn, outside the party of five.

| Reserve spots | Reach | Gold | Materials |
| --: | :-: | --: | --- |
| 1 | B5 | 300 | 9 ore |
| 2 | B12 | 1,500 | 24 sporeiron |
| 3 | B25 | 6,000 | 30 tidesteel |
| 4 | B40 | 20,000 | 36 grave iron |
| 5 | B60 | 70,000 | 42 glacite |

- Reserves spend their time in the adventurers' room. They need no bed, board or meals, and earn no XP.
- They keep their gear, and you can change it and their specialization while they wait.
- Swap people by **dragging** on the **Party** tab, which Oswin and the dummy open. You can drag the cards or the tabs beside them. The party comes first and the reserves after it, so dragging a reserve up into a full party moves its last member who is at the inn to the reserves. Dragging someone down brings the first reserve up.
- To leave a spot in the party open, drag someone onto an **empty spot** in the reserves.
- Only people who are at the inn can move out of the party.
- When the party has no free bed, new hires and anyone Vesk raises join the reserves instead.

## Letting someone go

To let someone go, open their character sheet while they are at the inn and choose **Dismiss**, at the bottom of the Summary tab. It asks you to confirm, and all their gear goes back to the stash.

---

[Wiki home](README.md) · Previous: [Classes and abilities](classes.md) · Next: [Combat](combat.md)
