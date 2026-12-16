# Classes and abilities

There are five classes. Each has **two paths**, and you can switch between them whenever that person is at the inn. They use their abilities by themselves, following the [tactics](#tactics) you set.

| &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; | Class | Role | Health | Attack | Defence | Range | Sight |
| :-: | --- | --- | --: | --: | --: | --: | --: |
| <img src="img/class-warrior.png" width="32" alt=""> | [Warrior](#warrior) | Tank | 32 | 5 | 3 | 1 | 6 |
| <img src="img/class-rogue.png" width="32" alt=""> | [Rogue](#rogue) | Scout | 22 | 5 | 1 | 1 | 7 |
| <img src="img/class-mage.png" width="32" alt=""> | [Mage](#mage) | Damage | 16 | 7 | 0 | 5 | 6 |
| <img src="img/class-cleric.png" width="32" alt=""> | [Cleric](#cleric) | Healer | 26 | 4 | 2 | 4 | 6 |
| <img src="img/class-ranger.png" width="32" alt=""> | [Ranger](#ranger) | Ranged | 22 | 5 | 1 | 6 or 7 | 8 |

Those are level 1 stats, before gear. Range and sight are in tiles. See [Levels, traits and hiring](adventurers.md) for how stats grow.

## Ability ranks

Between ordinary attacks, everyone has three abilities:

- A **quick** one, used every couple of seconds.
- A **main** one, with a longer recharge. These interrupt, shatter, heal or hit a group.
- An **ultimate**, which charges as they fight and can turn a fight around. The charge carries over from one fight to the next.

They learn them at levels 1, 3 and 6. After that the three take turns going up in rank, to rank V. Each rank adds **6%** to the ability's power. Unbreakable, Rampage and Call of the Pack last 6% longer instead.

| Ability | Rank I | Rank II | Rank III | Rank IV | Rank V |
| --- | --- | --- | --- | --- | --- |
| Quick | Level 1 | Level 10 | Level 30 | Level 65 | Level 110 |
| Main | Level 3 | Level 15 | Level 40 | Level 80 | Level 125 |
| Ultimate | Level 6 | Level 20 | Level 50 | Level 95 | Level 140 |

In the tables below, "power" compares an ability at rank I with that person's attack. An ordinary attack is 45% to 70%. [Combat](combat.md) explains interrupting, freezing and the rest.

## Warrior

<img src="img/class-warrior.png" width="48" alt="">

**Tank.** Stands at the front and soaks up the hits.

| One-handed | Off hand | Two-handed | Armor |
| --- | --- | --- | --- |
| Longsword, Battleaxe, Mace, Spear | Shield | Greatsword | Plate |

### Guardian

A wall of steel that keeps the party alive. Monsters turn to a Guardian before anyone else at the same distance, and a Guardian **braces** against slams and crushing blows, taking 45% of the damage. Range 1.

| &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; | Ability | Level | What it does | Power | Ready |
| :-: | --- | --: | --- | --- | --- |
| <img src="img/ability-cleave.png" width="32" alt=""> | **Cleave** | 1 | A wide swing that hits every monster beside the Warrior. | 60% to each | Every 2 seconds |
| <img src="img/ability-bulwark.png" width="32" alt=""> | **Shield Slam** | 3 | A heavy blow that **interrupts**, and makes the target fight the Warrior for 3 seconds. | 260% | Every 6 seconds |
| <img src="img/ability-wall.png" width="32" alt=""> | **Unbreakable** | 6 | Every monster within 5 tiles must attack the Warrior, who takes 60% less damage. | Lasts 6 seconds | Charged by taking hits |

### Berserker

Wades into crowds and feeds on the fight. Hits harder the worse they are hurt, up to 60% harder near death. No interrupt, no bracing, and a weaker hold on monsters than a Guardian. Range 1.

| &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; | Ability | Level | What it does | Power | Ready |
| :-: | --- | --: | --- | --- | --- |
| <img src="img/ability-bloodlust.png" width="32" alt=""> | **Blood Strike** | 1 | A savage cut that heals the Berserker for 45% of the damage it does. | 95% | Every 2 seconds |
| <img src="img/ability-cleave.png" width="32" alt=""> | **Whirlwind** | 3 | Spins through every monster beside them, shattering any that are frozen. | 150% to each | Every 6 seconds |
| <img src="img/ability-rampage.png" width="32" alt=""> | **Rampage** | 6 | Attacks twice as fast, hits 35% harder and cannot fall. | Lasts 8 seconds | Charged by giving and taking hits |

## Rogue

<img src="img/class-rogue.png" width="48" alt="">

**Scout.** Fast melee fighter who keeps the party safe from traps and brings home more gold. Rogues disarm traps they can see within 3 tiles, pick up 50% more gold from the floor, and nearly always step out of red ground.

| One-handed | Off hand | Two-handed | Armor |
| --- | --- | --- | --- |
| Dagger, Longsword | Parrying dagger | Twin blades | Leather |

### Assassin

Strikes hard, from the shadows. Their ordinary attacks are the fastest of anyone. Range 1.

| &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; | Ability | Level | What it does | Power | Ready |
| :-: | --- | --: | --- | --- | --- |
| <img src="img/ability-poison.png" width="32" alt=""> | **Venom Blade** | 1 | A quick cut that poisons, ignoring armour. The poison stacks 5 times and lasts 5 seconds. Each stack does 10% a second. | 30%, plus poison | Every 1.5 seconds |
| <img src="img/ability-shadowstep.png" width="32" alt=""> | **Shadowstep** | 3 | Appears behind a target up to 9 tiles away for a sure critical hit that **interrupts**. | 300% | Every 7 seconds |
| <img src="img/ability-backstab.png" width="32" alt=""> | **Execute** | 6 | A killing strike that always crits. Double damage below 40% health. A kill gives back half the charge. | 500%, or 1,000% | Charged by critical hits and kills |

### Scoundrel

In it for the coin, and luckier than most. Once they learn Jackpot, they find **2 / 2.25 / 2.5 / 2.75 / 3**× gold in piles and chests, by its rank. Range 1.

| &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; | Ability | Level | What it does | Power | Ready |
| :-: | --- | --: | --- | --- | --- |
| <img src="img/ability-lucky.png" width="32" alt=""> | **Loaded Dice** | 1 | Throws a knife up to 4 tiles and rolls a die. A six is a sure critical hit and lifts some gold. | 17% × the roll | Every 1.5 seconds |
| <img src="img/ability-smoke.png" width="32" alt=""> | **Smoke Bomb** | 3 | **Interrupts** a whole group and blinds it for 4 seconds, so half its attacks miss. Guardians see through it. | 80% to each | Every 11 seconds |
| <img src="img/ability-pickpocket.png" width="32" alt=""> | **Jackpot** | 6 | Hits everything within 4 tiles. Everyone else’s abilities are ready at once, and they gain a tenth of an ultimate. | 200% to each | Charged by landing hits |

## Mage

<img src="img/class-mage.png" width="48" alt="">

**Damage.** Hits hardest, from a safe distance. Mages step back from a monster beside them when a Warrior or Rogue is there to hold the line.

| One-handed | Off hand | Two-handed | Armor |
| --- | --- | --- | --- |
| Wand | Tome | Staff | Cloth |

### Pyromancer

Fire, and lots of it. Burning monsters take 30% a second for 4 seconds. Range 5.

| &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; | Ability | Level | What it does | Power | Ready |
| :-: | --- | --: | --- | --- | --- |
| <img src="img/ability-ignite.png" width="32" alt=""> | **Scorch** | 1 | A quick flame that sets a monster alight. | 45%, plus burning | Every 2 seconds |
| <img src="img/ability-fireball.png" width="32" alt=""> | **Fireball** | 3 | Bursts on a group and sets it alight. Monsters already burning **combust** for another 150%. | 120% to each | Every 5 seconds |
| <img src="img/ability-nova.png" width="32" alt=""> | **Meteor** | 6 | A falling star crushes a group a second later and leaves the ground on fire for 4 seconds. | 420% to each | Charged by burning monsters |

### Frost Mage

Slows the fight down until nothing can reach them. Every Frostbolt chills, and three chills **freeze**. Range 5.

| &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; | Ability | Level | What it does | Power | Ready |
| :-: | --- | --: | --- | --- | --- |
| <img src="img/ability-icelance.png" width="32" alt=""> | **Ice Lance** | 1 | A quick shard that hits 1.8 times as hard on chilled monsters and three times as hard on frozen ones, without breaking the ice. | 60% | Every 2 seconds |
| <img src="img/ability-chill.png" width="32" alt=""> | **Frost Burst** | 3 | Bursts on a group and chills it twice. | 150% to each | Every 5 seconds |
| <img src="img/ability-blizzard.png" width="32" alt=""> | **Blizzard** | 6 | A storm for 4 seconds that hurts and chills everything inside, again and again. | 80% every half second | Charged by chilling monsters |

## Cleric

<img src="img/class-cleric.png" width="48" alt="">

**Healer.** Keeps the party on its feet, during a fight and after it.

| One-handed | Off hand | Two-handed | Armor |
| --- | --- | --- | --- |
| Mace | Shield, Tome | Staff | Cloth, Plate |

### Lightbringer

The party healer, devoted to keeping everyone breathing. Also [tends wounds](#between-fights) 12 times a delve. Range 4.

| &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; | Ability | Level | What it does | Power | Ready |
| :-: | --- | --: | --- | --- | --- |
| <img src="img/ability-smite.png" width="32" alt=""> | **Glimmer** | 1 | A flash of light that hurts a monster and heals whoever is worst hurt a little. | 60%, heals 40% | Every 2 seconds |
| <img src="img/ability-mend.png" width="32" alt=""> | **Mend** | 3 | Heals whoever is worst hurt, once they are below 78% health. | Heals 300% | Every 4 seconds |
| <img src="img/ability-divine.png" width="32" alt=""> | **Sanctuary** | 6 | Holy ground for 5 seconds: allies on it heal steadily and take 30% less damage. | Heals 50% every half second | Charged by healing |

### Inquisitor

A battle priest who heals by hurting monsters. Also [tends wounds](#between-fights) 8 times a delve. Range 4.

| &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; | Ability | Level | What it does | Power | Ready |
| :-: | --- | --: | --- | --- | --- |
| <img src="img/ability-smite.png" width="32" alt=""> | **Smite** | 1 | Burns a monster, and heals whoever is worst hurt for 80% of the damage. | 80% | Every 2 seconds |
| <img src="img/ability-turn.png" width="32" alt=""> | **Judgement** | 3 | **Interrupts** and judges a monster for 5 seconds. Everyone who hits it is healed for 10% of their damage. | 220% | Every 7 seconds |
| <img src="img/ability-zeal.png" width="32" alt=""> | **Wrath** | 6 | Holy fire falls on a group, **interrupting** and stunning it, and heals the whole party. | 260%, heals 240% | Charged by hurting monsters |

### Between fights

After a fight, the party waits while its Cleric tends anyone badly hurt.

| Path | Tends anyone below | Reach | Heals each time | Times a delve |
| --- | --: | --: | --- | --: |
| Lightbringer | 70% health | 6 tiles | 8, plus 3 for every level, and 10% more for each rank of Glimmer after the first | 12 |
| Inquisitor | 60% health | 5 tiles | 6, plus 2 for every level | 8 |

Healing during a fight doesn't use these up.

## Ranger

<img src="img/class-ranger.png" width="48" alt="">

**Ranged.** Picks monsters off before they get close, and steps back from one beside them when a Warrior or Rogue is there to hold the line.

| One-handed | Off hand | Two-handed | Armor |
| --- | --- | --- | --- |
| Hand crossbow | Quiver | Shortbow | Leather |

### Marksman

Every arrow counts, from as far away as possible. From level 6 they also see 2 tiles farther. Range 7.

| &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; | Ability | Level | What it does | Power | Ready |
| :-: | --- | --: | --- | --- | --- |
| <img src="img/ability-rapid.png" width="32" alt=""> | **Rapid Shot** | 1 | A fast arrow that hits 25% harder each time in a row it strikes the same monster, up to 2.25 times. | 40% | Every 1.5 seconds |
| <img src="img/ability-aimed.png" width="32" alt=""> | **Aimed Shot** | 3 | A drawn shot that **interrupts**, and marks the target to take 20% more damage for 5 seconds. | 400% | Every 7 seconds |
| <img src="img/ability-multishot.png" width="32" alt=""> | **Arrow Storm** | 6 | Fourteen arrows in two seconds, spread over everything in range. | 120% each | Charged by landing arrows |

### Beastmaster

Never hunts alone: a loyal wolf fights at their side, with its own health and bite. If it falls, it gets back up after the fight. Range 6.

| &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; | Ability | Level | What it does | Power | Ready |
| :-: | --- | --: | --- | --- | --- |
| <img src="img/ability-wolf.png" width="32" alt=""> | **Sic ’Em** | 1 | Looses an arrow and sends the wolf leaping at the same target for an extra bite. | 40%, plus a 110% bite | Every 1.8 seconds |
| <img src="img/ability-snare.png" width="32" alt=""> | **Snare** | 3 | A trap that **interrupts** a monster and pins it in place for 4 seconds. | 160% | Every 7 seconds |
| <img src="img/ability-pack.png" width="32" alt=""> | **Call of the Pack** | 6 | Two more wolves join. A fallen companion gets back up, and a hurt one is healed. | Lasts 10 seconds | Charged by arrows and bites |

## Tactics

Open someone's character sheet and choose **Class & abilities**. It shows what each ability does in numbers, for that person in the gear they have on, as you would see them in a fight before the monster's armour. Each tactic sits under the ability it controls.

You can change tactics at any time, even in the middle of a fight, and each path remembers its own. Click the other path to look it over first. Switching has to wait until they are at the inn.

| Setting | Choices |
| --- | --- |
| **Who to attack** | Whatever is closest · The weakest monster · Healers and shooters first · Whoever threatens the back line · The biggest monster |
| **When to use their ultimate** | As soon as it is ready · When it matters, such as a crowd or a friend in trouble · Save for brutes and guardians |
| **When to use an interrupting ability** | As soon as it is ready · Hold it to interrupt or shatter |

Marksmen and Assassins start on "Healers and shooters first". Everyone else starts on "Whatever is closest".

## Putting a party together

- **Warrior, Cleric, and people who hit hard** is the classic team. Everyone starts with the first two.
- **Bring someone who interrupts.** Guardian, Assassin, Scoundrel, Marksman, Beastmaster and Inquisitor all can.
- **A Frost Mage beside someone with a heavy blow** freezes monsters for the other to [shatter](combat.md#combinations).
- **Guardian and Lightbringer** keep people alive. **Berserker and Inquisitor** deal more damage and heal from it.
- **A Rogue** pays off everywhere: they disarm traps and bring home more gold.

---

[Wiki home](README.md) · Previous: [The party and delving](party-and-delving.md) · Next: [Levels, traits and hiring](adventurers.md)
