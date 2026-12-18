# Classes and abilities

There are five classes from the start. A sixth, the [Druid](#druid), joins once you [free Sorrel](guardians.md#captives) from the guardian of B20, a seventh, the [Bard](#bard), once you free Ondine from the guardian of B30, and an eighth, the [Bonecaller](#bonecaller), once you free Morrow from the guardian of B40. Each has **two specializations**, also called paths, and you can switch between them whenever that person is at the inn. Switching changes their four abilities and nothing else: health, attack, armour, range, speed and ordinary attacks belong to the class. They use their abilities by themselves, following the [tactics](#tactics) you set.

| &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; | Class | Role | Health | Attack | Defence | Range | Sight |
| :-: | --- | --- | --: | --: | --: | --: | --: |
| <img src="img/class-warrior.png" width="32" alt=""> | [Warrior](#warrior) | Tank | 32 | 5 | 3 | 1 | 6 |
| <img src="img/class-rogue.png" width="32" alt=""> | [Rogue](#rogue) | Scout | 22 | 5 | 1 | 1 | 7 |
| <img src="img/class-mage.png" width="32" alt=""> | [Mage](#mage) | Damage | 16 | 7 | 0 | 5 | 6 |
| <img src="img/class-cleric.png" width="32" alt=""> | [Cleric](#cleric) | Healer | 26 | 4 | 2 | 4 | 6 |
| <img src="img/class-ranger.png" width="32" alt=""> | [Ranger](#ranger) | Ranged | 22 | 5 | 1 | 7 | 8 |
| <img src="img/class-druid.png" width="32" alt=""> | [Druid](#druid) | Healer or tank | 26 | 5 | 2 | 4 | 7 |
| <img src="img/class-bard.png" width="32" alt=""> | [Bard](#bard) | Support or control | 22 | 4 | 1 | 4 | 7 |
| <img src="img/class-bonecaller.png" width="32" alt=""> | [Bonecaller](#bonecaller) | Summoner or drain | 20 | 5 | 1 | 4 | 7 |

Those are level 1 stats, before gear. Range and sight are in tiles. See [Levels, traits and hiring](adventurers.md) for how stats grow.

## Ability ranks

Between ordinary attacks, everyone has three abilities, and a passive that always works:

- A **quick** one, used every couple of seconds.
- A **main** one, with a longer recharge. These interrupt, shatter, heal or hit a group.
- An **ultimate**, which charges as they fight and can turn a fight around. The charge carries over from one fight to the next.
- A **passive**, from level 1. It has no ranks.

They learn the first three at levels 1, 3 and 6. After that those take turns going up in rank, to rank V. Each rank adds **6%** to the ability's power. Unbreakable, Rampage and Call of the Pack last 6% longer instead.

| Ability | Rank I | Rank II | Rank III | Rank IV | Rank V |
| --- | --- | --- | --- | --- | --- |
| Quick | Level 1 | Level 10 | Level 32 | Level 65 | Level 80 |
| Main | Level 3 | Level 15 | Level 45 | Level 75 | Level 90 |
| Ultimate | Level 6 | Level 20 | Level 58 | Level 85 | Level 100 |

In the tables below, "power" compares an ability at rank I with that person's attack. An ordinary attack is 47% to 67%. [Combat](combat.md) explains interrupting, freezing and the rest.

## Warrior

<img src="img/class-warrior.png" width="48" alt="">

**Tank.** Holds the front line in melee, with high health and heavy armour. Monsters attack a Warrior over anyone up to 1.5 tiles closer.

| One-handed | Off hand | Two-handed | Armor |
| --- | --- | --- | --- |
| Longsword, Battleaxe, Mace, Spear | Shield | Greatsword | Plate |

### Guardian

A wall of steel that keeps the party alive.

| &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; | Ability | Level | What it does | Power | Ready |
| :-: | --- | --: | --- | --- | --- |
| <img src="img/ability-cleave.png" width="32" alt=""> | **Cleave** | 1 | A wide swing that hits every monster beside the Warrior. | 60% to each | Every 2 seconds |
| <img src="img/ability-bulwark.png" width="32" alt=""> | **Shield Slam** | 3 | A heavy blow that **interrupts**, and makes the target fight the Warrior for 3 seconds. | 260% | Every 6 seconds |
| <img src="img/ability-wall.png" width="32" alt=""> | **Unbreakable** | 6 | Every monster within 5 tiles must attack the Warrior, who takes 60% less damage. | Lasts 6 seconds | Charged by taking hits |
| <img src="img/ability-bulwk.png" width="32" alt=""> | **Bulwark** | 1 | Braces for slams and crushing blows instead of dodging them, taking 55% less damage. Monsters are drawn to them from a tile farther away. | | Passive |

### Berserker

Wades into crowds and feeds on the fight. Has no interrupt.

| &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; | Ability | Level | What it does | Power | Ready |
| :-: | --- | --: | --- | --- | --- |
| <img src="img/ability-bloodlust.png" width="32" alt=""> | **Blood Strike** | 1 | A savage cut that heals the Berserker for 45% of the damage it does. | 95% | Every 2 seconds |
| <img src="img/ability-cleave.png" width="32" alt=""> | **Whirlwind** | 3 | Spins through every monster beside them, shattering any that are frozen. | 150% to each | Every 6 seconds |
| <img src="img/ability-rampage.png" width="32" alt=""> | **Rampage** | 6 | Attacks twice as fast, hits 35% harder and cannot fall. | Lasts 8 seconds | Charged by giving and taking hits |
| <img src="img/ability-fury.png" width="32" alt=""> | **Fury** | 1 | Hits harder the worse they are hurt, up to 60% more near death. | | Passive |

## Rogue

<img src="img/class-rogue.png" width="48" alt="">

**Scout.** Fights in melee and looks after the loot. Rogues disarm traps they can see within 3 tiles, pick up 50% more gold from the floor, and nearly always step out of red ground.

| One-handed | Off hand | Two-handed | Armor |
| --- | --- | --- | --- |
| Dagger, Longsword | Parrying dagger | Twin blades | Leather |

### Assassin

Strikes hard, from the shadows.

| &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; | Ability | Level | What it does | Power | Ready |
| :-: | --- | --: | --- | --- | --- |
| <img src="img/ability-poison.png" width="32" alt=""> | **Venom Blade** | 1 | A quick cut that poisons, ignoring armour. The poison stacks 5 times and lasts 5 seconds. Each stack does 10% a second. | 30%, plus poison | Every 1.5 seconds |
| <img src="img/ability-shadowstep.png" width="32" alt=""> | **Shadowstep** | 3 | Appears behind a target up to 9 tiles away for a sure critical hit that **interrupts**. | 300% | Every 7 seconds |
| <img src="img/ability-backstab.png" width="32" alt=""> | **Execute** | 6 | A killing strike that always crits. Double damage below 40% health. A kill gives back half the charge. | 500%, or 1,000% | Charged by critical hits and kills |
| <img src="img/ability-deadly.png" width="32" alt=""> | **Deadly** | 1 | +10% critical chance. | | Passive |

### Scoundrel

In it for the coin, and luckier than most.

| &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; | Ability | Level | What it does | Power | Ready |
| :-: | --- | --: | --- | --- | --- |
| <img src="img/ability-lucky.png" width="32" alt=""> | **Loaded Dice** | 1 | Throws a knife up to 4 tiles and rolls a die. A six is a sure critical hit and lifts some gold. | 17% × the roll | Every 1.5 seconds |
| <img src="img/ability-smoke.png" width="32" alt=""> | **Smoke Bomb** | 3 | **Interrupts** a whole group and blinds it for 4 seconds, so half its attacks miss. Guardians see through it. | 80% to each | Every 11 seconds |
| <img src="img/ability-pickpocket.png" width="32" alt=""> | **Jackpot** | 6 | Hits everything within 4 tiles. Everyone else’s abilities are ready at once, and they gain a tenth of an ultimate. | 200% to each | Charged by landing hits |
| <img src="img/ability-luck.png" width="32" alt=""> | **Lucky** | 1 | Finds twice as much gold in piles and chests, rising to 2.25, 2.5, 2.75 and 3 times with the rank of Jackpot. | | Passive |

## Mage

<img src="img/class-mage.png" width="48" alt="">

**Damage.** Damages whole groups from range, but has very low health. Mages step back from a monster beside them when a Warrior or Rogue is there to hold the line.

| One-handed | Off hand | Two-handed | Armor |
| --- | --- | --- | --- |
| Wand | Tome | Staff | Cloth |

### Pyromancer

Fire, and lots of it. Burning monsters take 30% a second for 4 seconds.

| &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; | Ability | Level | What it does | Power | Ready |
| :-: | --- | --: | --- | --- | --- |
| <img src="img/ability-ignite.png" width="32" alt=""> | **Scorch** | 1 | A quick flame that sets a monster alight. | 45%, plus burning | Every 2 seconds |
| <img src="img/ability-fireball.png" width="32" alt=""> | **Fireball** | 3 | Bursts on a group and sets it alight. Monsters already burning **combust** for another 150%. | 120% to each | Every 5 seconds |
| <img src="img/ability-nova.png" width="32" alt=""> | **Meteor** | 6 | A falling star crushes a group a second later and leaves the ground on fire for 4 seconds. | 420% to each | Charged by burning monsters |
| <img src="img/ability-kindle.png" width="32" alt=""> | **Kindling** | 1 | Deals 15% more damage to burning monsters. | | Passive |

### Frost Mage

Slows the fight down until nothing can reach them.

| &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; | Ability | Level | What it does | Power | Ready |
| :-: | --- | --: | --- | --- | --- |
| <img src="img/ability-icelance.png" width="32" alt=""> | **Ice Lance** | 1 | A quick shard that hits 1.8 times as hard on chilled monsters and three times as hard on frozen ones, without breaking the ice. | 60% | Every 2 seconds |
| <img src="img/ability-chill.png" width="32" alt=""> | **Frost Burst** | 3 | Bursts on a group and chills it twice. | 150% to each | Every 5 seconds |
| <img src="img/ability-blizzard.png" width="32" alt=""> | **Blizzard** | 6 | A storm for 4 seconds that hurts and chills everything inside, again and again. | 80% every half second | Charged by chilling monsters |
| <img src="img/ability-frostb.png" width="32" alt=""> | **Frostbite** | 1 | Ordinary attacks chill. Three chills **freeze**. | | Passive |

## Cleric

<img src="img/class-cleric.png" width="48" alt="">

**Healer.** Heals the party, in fights and between them.

| One-handed | Off hand | Two-handed | Armor |
| --- | --- | --- | --- |
| Mace | Shield, Tome | Staff | Cloth, Plate |

### Lightbringer

The party healer, devoted to keeping everyone breathing.

| &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; | Ability | Level | What it does | Power | Ready |
| :-: | --- | --: | --- | --- | --- |
| <img src="img/ability-smite.png" width="32" alt=""> | **Glimmer** | 1 | A flash of light that hurts a monster and heals whoever is worst hurt a little. | 60%, heals 40% | Every 2 seconds |
| <img src="img/ability-mend.png" width="32" alt=""> | **Mend** | 3 | Heals whoever is worst hurt, once they are below 78% health. | Heals 300% | Every 4 seconds |
| <img src="img/ability-divine.png" width="32" alt=""> | **Sanctuary** | 6 | Holy ground for 5 seconds: allies on it heal steadily and take 30% less damage. | Heals 50% every half second | Charged by healing |
| <img src="img/ability-medic.png" width="32" alt=""> | **Field Medic** | 1 | [Tends wounds](#between-fights) 12 times a delve instead of 8, for 75% more. | | Passive |

### Inquisitor

A battle priest who heals by hurting monsters.

| &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; | Ability | Level | What it does | Power | Ready |
| :-: | --- | --: | --- | --- | --- |
| <img src="img/ability-smite.png" width="32" alt=""> | **Smite** | 1 | Burns a monster, and heals whoever is worst hurt for 80% of the damage. | 80% | Every 2 seconds |
| <img src="img/ability-turn.png" width="32" alt=""> | **Judgement** | 3 | **Interrupts** and judges a monster for 5 seconds. Everyone who hits it is healed for 10% of their damage. | 220% | Every 7 seconds |
| <img src="img/ability-zeal.png" width="32" alt=""> | **Wrath** | 6 | Holy fire falls on a group, **interrupting** and stunning it, and heals the whole party. | 260%, heals 240% | Charged by hurting monsters |
| <img src="img/ability-fervour.png" width="32" alt=""> | **Fervour** | 1 | Ordinary attacks heal whoever is worst hurt for 30% of the damage. | | Passive |

### Between fights

After a fight, the party waits while its Cleric tends anyone badly hurt.

They tend anyone below 70% health within 6 tiles.

| Path | Heals each time | Times a delve |
| --- | --- | --: |
| Lightbringer | 10.5, plus 3.5 for every level | 12 |
| Inquisitor | 6, plus 2 for every level | 8 |

Healing during a fight doesn't use these up.

## Ranger

<img src="img/class-ranger.png" width="48" alt="">

**Ranged.** Picks monsters off before they get close, and steps back from one beside them when a Warrior or Rogue is there to hold the line.

| One-handed | Off hand | Two-handed | Armor |
| --- | --- | --- | --- |
| Hand crossbow | Quiver | Shortbow | Leather |

### Marksman

Every arrow counts, from as far away as possible.

| &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; | Ability | Level | What it does | Power | Ready |
| :-: | --- | --: | --- | --- | --- |
| <img src="img/ability-rapid.png" width="32" alt=""> | **Rapid Shot** | 1 | A fast arrow that hits 25% harder each time in a row it strikes the same monster, up to 2.25 times. | 40% | Every 1.5 seconds |
| <img src="img/ability-aimed.png" width="32" alt=""> | **Aimed Shot** | 3 | A drawn shot that **interrupts**, and marks the target to take 20% more damage for 5 seconds. | 400% | Every 7 seconds |
| <img src="img/ability-multishot.png" width="32" alt=""> | **Arrow Storm** | 6 | Fourteen arrows in two seconds, spread over everything in range. | 120% each | Charged by landing arrows |
| <img src="img/ability-eagle.png" width="32" alt=""> | **Eagle Eye** | 1 | Deals 10% more damage from 4 or more tiles away, and sees 2 tiles farther. | | Passive |

### Beastmaster

Never hunts alone: a loyal wolf fights at their side.

| &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; | Ability | Level | What it does | Power | Ready |
| :-: | --- | --: | --- | --- | --- |
| <img src="img/ability-wolf.png" width="32" alt=""> | **Sic ’Em** | 1 | Looses an arrow and sends the wolf leaping at the same target for an extra bite. | 40%, plus a 110% bite | Every 1.8 seconds |
| <img src="img/ability-snare.png" width="32" alt=""> | **Snare** | 3 | A trap that **interrupts** a monster and pins it in place for 4 seconds. | 160% | Every 7 seconds |
| <img src="img/ability-pack.png" width="32" alt=""> | **Call of the Pack** | 6 | Two more wolves join. A fallen companion gets back up, and a hurt one is healed. | Lasts 10 seconds | Charged by arrows and bites |
| <img src="img/ability-loyal.png" width="32" alt=""> | **Loyal Wolf** | 1 | A wolf fights at their side, with its own health and bite. It gets back up after the fight, and heals between fights. | | Passive |

## Druid

<img src="img/class-druid.png" width="48" alt="">

**Healer or tank, by path.** Only on the recruiting board once [Sorrel](the-inn.md#sorrel-the-druid) has sent word. A Grovewarden heals from 4 tiles away. A Shapeshifter fights as a bear, up close, with its own health and armour: the one path that changes more than the abilities.

| One-handed | Off hand | Two-handed | Armor |
| --- | --- | --- | --- |
| Spear | Tome | Staff | Leather |

### Grovewarden

Heals with every strike, and holds monsters in place.

| &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; | Ability | Level | What it does | Power | Ready |
| :-: | --- | --: | --- | --- | --- |
| <img src="img/ability-thorn.png" width="32" alt=""> | **Thorn Lash** | 1 | A quick vine strike. The sap heals whoever is worst hurt. | 50%, heals 135% | Every 2 seconds |
| <img src="img/ability-tangle.png" width="32" alt=""> | **Entangle** | 3 | Vines **interrupt** a group and root it in place for 3 seconds. | 80% to each | Every 7 seconds |
| <img src="img/ability-growth.png" width="32" alt=""> | **Wild Growth** | 6 | For 6 seconds, every ally heals each second. | Heals 95% a second | Charged by healing |
| <img src="img/ability-bloom.png" width="32" alt=""> | **Lifebloom** | 1 | Each heal from the druid heals another 40% of its total over the next 3 seconds. | | Passive |

A Grovewarden doesn't tend wounds [between fights](#between-fights).

### Shapeshifter

A bear at the front, drawing monsters away from everyone else. Health 660 and armour 55 in a fight, against 430 and 25 for a Grovewarden of the same level and gear.

| &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; | Ability | Level | What it does | Power | Ready |
| :-: | --- | --: | --- | --- | --- |
| <img src="img/ability-maul.png" width="32" alt=""> | **Maul** | 1 | A heavy bear swipe. | 85% | Every 2 seconds |
| <img src="img/ability-roar.png" width="32" alt=""> | **Roar** | 3 | Every monster within 3 tiles must attack the druid. Used once one of them is attacking someone else. | Lasts 3 seconds | Every 7 seconds |
| <img src="img/ability-ursine.png" width="32" alt=""> | **Ursine Form** | 6 | A great bear: 50% more health that soaks up hits first, and 40% less damage taken. | Lasts 10 seconds | Charged by taking hits |
| <img src="img/ability-hide.png" width="32" alt=""> | **Thick Hide** | 1 | 35% of each hit taken comes back as health over the next few seconds. | | Passive |

Monsters attack a Shapeshifter over anyone up to 2.5 tiles closer.

## Bard

<img src="img/class-bard.png" width="48" alt="">

**Support or control, by path.** Only on the recruiting board once [Ondine](the-inn.md#ondine-the-bard) has sent word. A Bard fights from 4 tiles away and plays **one song in every fight**, heard within 5 tiles. You pick the song under Specialization, and can change it at any time. Two Bards playing the same song don't add up: only the stronger counts. Different songs do add up.

| One-handed | Off hand | Two-handed | Armor |
| --- | --- | --- | --- |
| Dagger, Wand | Tome | | Leather |

### Warchanter

Makes the party stronger.

| &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; | Ability | Level | What it does | Power | Ready |
| :-: | --- | --: | --- | --- | --- |
| <img src="img/ability-chord.png" width="32" alt=""> | **Ringing Chord** | 1 | A ringing chord that hurts a monster and every monster beside it. | 45% to each | Every 2 seconds |
| <img src="img/ability-reel.png" width="32" alt=""> | **Quickstep Reel** | 3 | Allies within 5 tiles attack 20% faster. Used once 2 allies within 5 tiles are fighting. | Lasts 4 seconds | Every 8 seconds |
| <img src="img/ability-anthem.png" width="32" alt=""> | **Anthem of the Deep** | 6 | Allies within 5 tiles recharge their abilities 50% faster, and the song is twice as strong. | Lasts 8 seconds | Charged by allies landing hits while they hear the song |
| <img src="img/ability-song.png" width="32" alt=""> | **Battle Songs** | 1 | Plays one song to allies within 5 tiles in every fight. | | Passive |

| Song | Allies within 5 tiles |
| --- | --- |
| **Hymn of Steel** | Deal 8% more damage |
| **Marching Song** | Attack 10% faster |
| **Ballad of Stone** | Take 8% less damage |

A Warchanter starts on Hymn of Steel.

### Dirgesinger

Weakens monsters, and silences the dangerous ones.

| &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; | Ability | Level | What it does | Power | Ready |
| :-: | --- | --: | --- | --- | --- |
| <img src="img/ability-sour.png" width="32" alt=""> | **Sour Note** | 1 | A jarring note that hurts a monster and lowers its armour by 20%. | 55%, lasts 4 seconds | Every 2 seconds |
| <img src="img/ability-hush.png" width="32" alt=""> | **Hush** | 3 | **Interrupts** a monster up to 6 tiles away and silences it, so it can't use its moves. A guardian is silenced for half as long. | 80%, lasts 3 seconds | Every 7 seconds |
| <img src="img/ability-lullaby.png" width="32" alt=""> | **Lullaby** | 6 | Every monster in a wide circle falls asleep. The first hit wakes it, for double damage. A guardian attacks 40% slower instead. | Lasts 5 seconds | Charged by hits on monsters that hear the song |
| <img src="img/ability-dirge.png" width="32" alt=""> | **Dirges** | 1 | Plays one song to monsters within 5 tiles in every fight. | | Passive |

| Song | Monsters within 5 tiles |
| --- | --- |
| **Elegy** | Deal 8% less damage |
| **Drone** | Attack 10% slower |
| **Discord** | Take 8% more damage |

A Dirgesinger starts on Elegy. The battle report shows the extra damage from Hymn of Steel and Discord under the Bard, and the damage Ballad of Stone and Elegy took off under each person as "prevented".

## Bonecaller

<img src="img/class-bonecaller.png" width="48" alt="">

**Summoner or drain, by path.** Only on the recruiting board once [Morrow](the-inn.md#morrow-the-bonecaller) has sent word. A Bonecaller fights from 4 tiles away.

| One-handed | Off hand | Two-handed | Armor |
| --- | --- | --- | --- |
| Wand | Tome | Staff | Cloth |

### Gravecaller

Raises skeletons where monsters fell. The more that fall, the more it has to work with. Each spot can only be raised once, by anyone: a skeleton raised from the Barrow King's fallen helpers is one his Grave call can't bring back.

| &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; | Ability | Level | What it does | Power | Ready |
| :-: | --- | --: | --- | --- | --- |
| <img src="img/ability-bonedart.png" width="32" alt=""> | **Bone Dart** | 1 | A shard of bone thrown at a monster. | 55% | Every 2 seconds |
| <img src="img/ability-raise.png" width="32" alt=""> | **Raise** | 3 | Raises 3 skeletons from fallen monsters, nearest the target first. Used once a monster has fallen. | Lasts 10 seconds | Every 7 seconds |
| <img src="img/ability-legion.png" width="32" alt=""> | **Legion** | 6 | Raises a skeleton from every fallen monster in the fight, up to 10. | Lasts 12 seconds | Charged by monsters dying within 5 tiles |
| <img src="img/ability-harvest.png" width="32" alt=""> | **Grave Harvest** | 1 | A monster slain within 5 tiles has a 40% chance to rise as a skeleton for 10 seconds, up to 4 at once. | | Passive |

A skeleton's health and damage grow with the Bonecaller's, like a Beastmaster's wolf. Monsters attack skeletons like anyone else, so they also soak up hits.

### Bloodbinder

Drains life to keep itself and everyone else standing.

| &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; | Ability | Level | What it does | Power | Ready |
| :-: | --- | --: | --- | --- | --- |
| <img src="img/ability-siphon.png" width="32" alt=""> | **Siphon** | 1 | Drains a monster, healing the Bonecaller for half the damage. | 60% | Every 2 seconds |
| <img src="img/ability-pact.png" width="32" alt=""> | **Blood Pact** | 3 | Pays 15% of its own health to heal the worst hurt ally for three times as much. Used on an ally below 70% health, only while the Bonecaller is above 50%. | Heals 45% of the Bonecaller's health | Every 6 seconds |
| <img src="img/ability-tide.png" width="32" alt=""> | **Crimson Tide** | 6 | Each second, drains every monster within 4 tiles, and every ally heals for 30% of the damage. | 90% to each, lasts 6 seconds | Charged by dealing damage |
| <img src="img/ability-thick.png" width="32" alt=""> | **Thick Blood** | 1 | Below 35% health, takes 20% less damage. | | Passive |

## Tactics

Open someone's character sheet and choose **Specialization**. It shows what each ability does in numbers, for that person in the gear they have on, as you would see them in a fight before the monster's armour. The percentage after a damage number is its share of their attack, including the ability's rank. Each tactic sits under the ability it controls.

You can change tactics at any time, even in the middle of a fight, and each path remembers when to use its own abilities. Who to attack stays the same when they switch. Click the other path to look it over first. Switching has to wait until they are at the inn.

| Setting | Choices |
| --- | --- |
| **Who to attack** | Whatever is closest · The weakest monster · Healers and shooters first · Whoever threatens the back line · The biggest monster |
| **When to use their ultimate** | As soon as it is ready · When it matters, such as a crowd or a friend in trouble · Save for brutes and guardians |
| **When to use an interrupting ability** | As soon as it is ready · Hold it to interrupt or shatter |
| **Which song to play** (Bards) | Three songs for each path. See [Bard](#bard) |

Rangers and Rogues start on "Healers and shooters first". Everyone else starts on "Whatever is closest".

## Putting a party together

- **Warrior, Cleric, and people who hit hard** is the classic team. Everyone starts with the first two.
- **Bring someone who interrupts.** Guardian, Assassin, Scoundrel, Marksman, Beastmaster, Inquisitor, Grovewarden and Dirgesinger all can.
- **A Frost Mage beside someone with a heavy blow** freezes monsters for the other to [shatter](combat.md#combinations).
- **Guardian and Lightbringer** keep people alive. **Berserker and Inquisitor** deal more damage and heal from it.
- **A Rogue** pays off everywhere: they disarm traps and bring home more gold.

---

[Wiki home](README.md) · Previous: [The party and delving](party-and-delving.md) · Next: [Levels, traits and hiring](adventurers.md)
