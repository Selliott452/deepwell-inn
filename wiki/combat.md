# Combat

Fights run by themselves, in real time. This page explains what is happening, and what you can change.

## How a fight goes

A fight starts when somebody sees a monster. Everyone within 14 tiles joins in, along with the monsters close by. There is one fight on a floor at a time, and it ends when one side is gone.

You shape it with who you bring, what they wear, and their [tactics](classes.md#tactics).

If there is no way through to the monster someone wants, they fight one they can reach until a way opens. In a tight corridor, fighters change places with a friend who can fight from further back.

## What to watch for

Dangerous moves take a couple of seconds to wind up, so there is time to answer them.

| Move | From | What it does | The answer |
| --- | --- | --- | --- |
| **Slam** (red ground) | Brutes | 3.6 times its power to everyone on the marked tiles | Step out, brace or interrupt |
| **Crushing blow** (red ground) | Guardians | 3.8 times its power to everyone on the marked tiles | Step out or brace. It can't be interrupted |
| **A heal** (*Mending spores, Knitting frost* and others) | [Healers](monsters.md) | Every monster within 7 tiles gets back 16% of its health, or 5% for a guardian | Interrupt, or kill healers first |
| **A big shot** (*Brine jet, Icicle lance* and others) | [Shooters](monsters.md) | 4.2 times its power, aimed at whoever is worst hurt | Interrupt, or kill shooters first |
| **Dread pulse** | Guardians | Twice its power to everyone in the fight | Interrupt |
| **Grave call** | [Some guardians](guardians.md#signature-moves) | Brings back fallen monsters at half health | Interrupt |
| **Lament** | The [Hollow Matron](guardians.md#signature-moves) | No abilities for anyone for 5 seconds | Interrupt |
| **Wyrmfire** (red ground) | The last two guardians | About twice its power on three spots, which then burn for 6 seconds | Step out or brace |

People move out of red ground by themselves, if they notice in time. The Summary tab calls this **Ground Effect Dodge**:

| Who | Chance to notice |
| --- | --: |
| Rogue | 95% |
| Ranger, Warrior | 85% |
| Mage | 75% |
| Cleric | 70% |
| Guardian | Stays put: they brace, and take 45% of the damage |

## Combinations

| Name | How | What you get |
| --- | --- | --- |
| **Interrupt** | Use an interrupting ability during a wind-up | The move is lost, and the monster reels for 2.5 seconds, taking **40% more damage**. A guardian reels for 1.6 |
| **Freeze** | Chill a monster three times, with no more than 4 seconds between chills | It can't act for 2.8 seconds. A guardian still acts, but can be shattered |
| **Shatter** | Hit a frozen monster with Shield Slam, Whirlwind, Shadowstep, Execute, Aimed Shot, Snare, Smoke Bomb or Judgement | Another 220% of the striker's attack, and 120% to everything beside it |
| **Combust** | Hit a burning monster with Fireball | Another 150% |
| **Mark** | Aimed Shot | The target takes 20% more damage for 5 seconds |

## Damage

> Damage = attack × the ability's power × (a random 92% to 108%) × 100 ÷ (100 + armour)

- Damage is always at least 1.
- **Critical hits** do 1.8 times the damage.
- Poison and burning ignore armour.
- Damage numbers in a fight are on a bigger scale than the health and attack on the character sheet. Everyone's are scaled up, so gear and levels still count as you would expect.

### What defence does

Defence becomes **armour**, which takes a share off every hit. The Equipment tab shows that share beside Defence, for example "14 (24%)". Point at any stat there to see what adds up to it.

Each class has a **defence modifier**, shown on the Summary tab. Armour is that modifier times how your defence compares with ordinary gear for your level, so 55 for a Warrior in ordinary gear. Ordinary gear gets much better with depth, so old armour slowly stops less. In ordinary gear:

| Class | Defence modifier | Stops |
| --- | --: | --: |
| Warrior | 55% | 35% |
| Cleric | 35% | 26% |
| Rogue, Ranger | 18% | 15% |
| Mage | 10% | 9% |

Half the usual defence halves the armour, and double the usual defence doubles it. It goes no further either way. Better defence matters most on a Warrior, and very little on a Mage.

### Critical chance

| Source | Chance |
| --- | --- |
| Rogue | 15%, or 25% as an Assassin |
| Ranger | 11% |
| Mage | 9% |
| Warrior | 8% |
| Cleric | 6% |
| Gear | The crit on each piece added up |
| The Crystal Caverns (B61–B70) | +10%, for heroes and monsters alike |
| Food and drink | Up to +14% |

## Who monsters attack

1. Whoever has **drawn them in**, with Shield Slam or Unbreakable, or by pulling them off the back line.
2. **Stalkers**, such as giant spiders, leap at the person with the least armour.
3. **Shooters** aim at whoever is worst hurt.
4. Everything else goes for the nearest person. Warriors count as nearer than they are, Guardians most of all.

See [Monsters](monsters.md) for the five jobs monsters do.

## The battle report

Press **Battle report**, under the zoom buttons at the bottom right of the dungeon map. It is also in the summary when the party comes home and on the stats board under **Last delve**, and you can click the note that appears when a fight ends. It adds up every fight of the delve: the one under way, and the last one that saw any fighting. The [delve summary](party-and-delving.md#the-summary) sums up a whole trip.

**The party** shows each person's damage, healing, and what hurt them. A Scoundrel's line also counts the skills its Jackpot recharged and the ultimate charge it gave the others, since that help shows up in their damage, not the Scoundrel's. **The enemies** shows how many of each monster were slain, how much they hurt the party and with which attacks, and who they brought down. It is the quickest way to see why a delve went badly.

## Staying alive

| What | When |
| --- | --- |
| Drink a potion in a fight | Below 35% health, at most once every 5 seconds |
| Drink a potion between fights | Below 40% health, or 50% near a guardian |
| A Cleric tends wounds | Between fights, [a limited number of times](classes.md#between-fights) |
| Turn for home | Badly hurt, with no potions or healing left. See [Why a party turns back](party-and-delving.md#why-a-party-turns-back) |

They pick the smallest potion that covers the wound.

## Effects on monsters

| Effect | What it does | From |
| --- | --- | --- |
| Burning | 30% a second for 4 seconds. Half as much in the Flooded Halls | Pyromancer |
| Poisoned | 10% a second for each stack, up to 5, for 5 seconds | Assassin |
| Chilled | Moves slower. Three chills freeze it | Frost Mage |
| Frozen | Can't act | Frost Mage |
| Judged | Heals everyone who hits it | Inquisitor |
| Pinned | Can't move | Beastmaster |
| Blinded | Half its attacks miss | Scoundrel |

Guardians keep acting while frozen, and can't be blinded.

## Effects on heroes

| Effect | Where | What it does | Full protection |
| --- | --- | --- | --- |
| Frozen | The Frozen Deep | Each hit has a 12% chance to freeze you for 1.2 seconds, at most once every 8 seconds | Frostward Cloak |
| Webbed | The Webbed Dark | Walking into a web holds you for a second | Silkspinner Band |
| Ablaze | The Infernal Furnace | A hit sets you burning for 4 seconds | Salamander Charm |
| Drained | The Abyss | A monster that hits you heals 4% of its health. Guardians don't | Voidheart Band |

Your artisans learn the [patterns](patterns.md#zone-patterns) for all four when you [upgrade them](crafting.md#upgrade-costs) to work those zones’ materials. Each one protects only its wearer.

---

[Wiki home](README.md) · Previous: [Levels, traits and hiring](adventurers.md) · Next: [Gear](gear.md)
