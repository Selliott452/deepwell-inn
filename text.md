# Deepwell Inn: the game's text

> Every sentence a player reads, by where it is used in the code. Edit the text after "key: ".
> {name} is a number or word the game fills in: keep it, but you can move it within the sentence.
> <b>…</b> is bold. \n is a line break. Lines starting with # or > are notes for you, not shown in the game.
> Each "## heading" is the part of the code that uses the lines under it (a function or a table in index.html).
> Some lines are pieces of a longer sentence that the game joins together, like ", and one of the dead answers": keep their spacing and punctuation at the ends.
> Short labels and names (classes, abilities, monsters, items, buttons of one or two words) stay in index.html, because the game also uses many of them to look things up.
> Only change the part after the first ": ". The key before it is how the game finds the line.

## CL

Warrior.own: Draws monsters, who attack them over anyone up to 1.5 tiles closer
Rogue.own: Disarms traps within 3 tiles
Rogue.own.picks-up-more-gold: Picks up 50% more gold from piles
Mage.own: Deals high damage, often to whole groups at once
Cleric.own: Between fights, heals anyone below 70% health, {base} times a delve
Ranger.own: Attacks from long range and spots monsters early
Druid.role: Healer or tank
Druid.own: Heals from range, or turns into a bear to hold the front, by path
Bonecaller.role: Summoner or drain
Bonecaller.own: Raises skeletons from fallen monsters, or drains life to heal, by path
Bard.role: Support or control
Bard.own: Plays one song in every fight that strengthens allies or weakens monsters within 5 tiles, by path

## SONG

hymn.n: Hymn of Steel
hymn.d: Allies within 5 tiles deal 8% more damage.
march.d: Allies within 5 tiles attack 10% faster.
stone.n: Ballad of Stone
stone.d: Allies within 5 tiles take 8% less damage.
elegy.d: Monsters within 5 tiles deal 8% less damage.
drone.d: Monsters within 5 tiles attack 10% slower.
discord.d: Monsters within 5 tiles take 8% more damage.

## HERO

Warrior.quick.d: A wide swing that hits every monster beside the Warrior.
Warrior.skill.d: A heavy blow that interrupts, and makes the target fight the Warrior.
Warrior.ult.d: For 6 seconds every monster nearby must attack the Warrior, who takes 60% less damage.
Warrior.pas.d: Braces for slams instead of dodging them, taking 55% less damage. Draws monsters from a tile farther.
Cleric.quick.d: A flash of light that hurts a monster and heals whoever is worst hurt a little.
Cleric.skill.d: Heals whoever is worst hurt.
Cleric.ult.d: Holy ground for 5 seconds: allies on it heal steadily and take 30% less damage.
Cleric.pas.d: Heals 12 times between fights instead of 8, for 75% more.
Mage.quick.d: A quick shard that hits nearly twice as hard on chilled monsters and three times as hard on frozen ones, without breaking the ice.
Mage.skill.d: Bursts on a group and chills it. Three chills freeze a monster solid.
Mage.ult.d: A storm for 4 seconds that hurts and freezes everything inside.
Mage.pas.d: Basic attacks chill. Three chills freeze.
Ranger.quick.d: A fast arrow that hits 25% harder each time in a row it strikes the same monster, up to double and a quarter.
Ranger.skill.d: A drawn shot that interrupts, and marks the target to take 20% more damage for 5 seconds.
Ranger.ult.d: Fourteen arrows in two seconds, spread over everything in range.
Ranger.pas.d: Deals 10% more damage from 4 or more tiles away. Sees 2 tiles farther.
Rogue.quick.d: A quick cut that poisons, ignoring armour. The poison stacks up to 5 times and lasts 5 seconds.
Rogue.skill.d: Appears behind a target across the room for a sure critical hit that interrupts.
Rogue.ult.d: A killing strike: double damage below 40% health. A kill gives back half the charge.
Rogue.ult.by: critical hits and kills
Rogue.pas.d: +10% critical chance.
Druid.quick.d: A quick vine strike. The sap heals whoever is worst hurt.
Druid.skill.d: Vines root a group in place for 3 seconds and interrupt them.
Druid.ult.d: For 6 seconds, every ally heals a little each second.
Druid.pas.d: Each heal from the druid heals another 40% of its total over the next 3 seconds.
Bonecaller.quick.d: A shard of bone thrown at a monster.
Bonecaller.skill.d: Raises 3 skeletons from fallen monsters for 10 seconds.
Bonecaller.ult.d: Raises a skeleton from every fallen monster in the fight, up to 10, for 12 seconds.
Bonecaller.ult.by: monsters dying nearby
Bonecaller.pas.d: A monster slain within 5 tiles has a 40% chance to rise as a skeleton for 10 seconds, up to 4 at once.
Bard.quick.d: A ringing chord that hurts a monster and every monster beside it.
Bard.skill.d: For 4 seconds, allies within 5 tiles attack 20% faster.
Bard.ult.n: Anthem of the Deep
Bard.ult.d: For 8 seconds, allies within 5 tiles recharge their abilities 50% faster, and the song is twice as strong.
Bard.ult.by: allies landing hits while they hear the song
Bard.pas.d: Plays one song to allies within 5 tiles in every fight. Choose it under Specialization.

## ALT

Bonecaller.quick.d: Drains a monster, healing the Bonecaller for half the damage.
Bonecaller.skill.d: Pays 15% of its own health to heal the worst hurt ally for three times as much. Only above half health.
Bonecaller.ult.d: For 6 seconds, drains every monster within 4 tiles each second, and every ally heals for 30% of the damage.
Bonecaller.pas.d: Below 35% health, takes 20% less damage.
Bard.quick.d: A jarring note that hurts a monster and lowers its armour by 20% for 4 seconds.
Bard.skill.d: Interrupts a monster and silences it for 3 seconds, so it cannot use its moves. A guardian is silenced for half as long.
Bard.ult.d: Every monster in a wide circle falls asleep for 5 seconds. The first hit wakes it, for double damage. A guardian attacks 40% slower instead.
Bard.ult.by: hits on monsters that hear the song
Bard.pas.d: Plays one song to monsters within 5 tiles in every fight. Choose it under Specialization.
Warrior.quick.d: A savage cut that heals the Berserker for 45% of the damage it does.
Warrior.skill.d: Spins through every monster beside them, shattering any that are frozen.
Warrior.ult.d: For 8 seconds attacks twice as fast, hits 35% harder and cannot fall.
Warrior.ult.by: giving and taking hits
Warrior.pas.d: Hits harder the worse they are hurt, up to 60% more.
Cleric.quick.d: Burns a monster, and heals whoever is worst hurt for 80% of the damage.
Cleric.skill.d: Interrupts and judges a monster for 5 seconds. Everyone who hits it is healed for 10% of their damage.
Cleric.ult.d: Holy fire falls on a group, stunning it, and heals the whole party.
Cleric.pas.d: Basic attacks heal the worst hurt for 30% of the damage.
Mage.quick.d: A quick flame that sets a monster alight for 4 seconds.
Mage.skill.d: Bursts on a group and sets it alight. Monsters already burning combust for heavy extra damage.
Mage.ult.d: A falling star crushes a group a second later and leaves the ground on fire for 4 seconds.
Mage.pas.d: Deals 15% more damage to burning monsters.
Ranger.quick.d: Looses an arrow and sends the wolf leaping at the same target for an extra bite.
Ranger.skill.d: A trap that interrupts a monster and pins it in place for 4 seconds.
Ranger.ult.n: Call of the Pack
Ranger.ult.d: Two more wolves join for 10 seconds. A fallen companion gets back up; a hurt one is healed.
Ranger.ult.by: arrows and bites
Ranger.pas.d: A wolf fights beside them. It gets back up and heals between fights.
Rogue.quick.d: Throws a knife and rolls a die: the higher the roll, the harder it hits. A six is a sure critical hit and lifts some gold.
Rogue.skill.d: Interrupts a whole group and blinds it for 4 seconds, so half its attacks miss. Guardians see through it.
Rogue.ult.d: Showers everything nearby with knives, and everyone else’s skills are ready at once, with a tenth of an ultimate.
Rogue.pas.d: Finds at least twice as much gold in piles and chests. Grows with Jackpot’s rank.
Druid.quick.d: A heavy bear swipe.
Druid.skill.d: Every monster within 3 tiles must attack the druid for 3 seconds.
Druid.ult.d: For 10 seconds a great bear, with 50% more health that soaks up hits first, taking 40% less damage.
Druid.pas.d: 35% of each hit taken comes back as health over the next few seconds.

## TARGETS

near: Whatever is closest
weak: The weakest monster
cast: Healers and shooters first
back: Whoever threatens the back line
big: The biggest monster

## ULTS

now: As soon as it is ready
need: When it matters most
save: Save for brutes and guardians

## SKILLS

now: Use it as soon as it is ready
hold: Hold it to interrupt or shatter

## thaw

name-breaks-the-ice: {name} breaks the ice armour

## castUlt

half-charge-back: Half charge back

## endCast

dread-pulse-hits-everyone: Dread pulse hits everyone
name-raises-of-the: {name} raises {n} of the fallen
name-plants-spore-pods: {name} plants {n} spore pods
and-one-of-the: , and one of the dead answers
name-silences-the-party: {name} silences the party
name-grows-ice-armour: {name} grows ice armour
and-calls-the-brood: and calls the brood
and-calls-her-brood: and calls her brood
name-webs-of-the: {name} webs {k} of the party

## gore

gorehorns-echo-breaks-on: Gorehorn’s echo breaks on the wall, and the Heart reels
name-charges-into-the: {name} charges into the wall and reels

## flood

and-leaves-monsters-behind: and leaves {n} monsters behind
name-the-wave-hits: {name}: the wave hits {count}

## foeTurn

the-name-calls-for: The {name} calls for aid
the-name-is-enraged: The {name} is enraged

## verdicts

nobody-in-this-party: Nobody in this party can interrupt. Guardians, Inquisitors, Grovewardens, Dirgesingers, Rangers and Rogues can.
try-setting-skill-to: Try setting a skill to “Hold it to interrupt or shatter”.
try-healers-and-shooters: Try “Healers and shooters first” so their healers die sooner.
monsters-healed-foeheal-health: <b>Monsters healed {foeHeal} health back.</b> {x} of {chant} heals were interrupted.
of-chant-monster-heals: <b>{x} of {chant} monster heals interrupted.</b> They got back only {foeHeal}.
try-interrupting-more-of: Try interrupting more of them, or using Unbreakable sooner.
guardian-braces-and-takes: A Guardian braces and takes less than half.
slams-did-of-all: <b>Slams did {p}% of all damage taken.</b>
slams-handled-well-andl: <b>Slams handled well:</b> {andL}.
of-pulse-dread-pulses: <b>{x} of {pulse} dread pulses interrupted.</b>
the-holders-were-busy: The holders were busy or down when it came: a second one may help.
dread-pulse-went-off: <b>Dread pulse went off {part} of {pulse} times</b> for {part2} damage.
grave-call-interrupted-part: <b>Grave call interrupted{part}.</b> The dead stayed down.
interrupt-it-keep-someone: Interrupt it: keep someone on “Hold it to interrupt or shatter”.
grave-call-brought-back: <b>Grave call brought back {raised} fallen monsters.</b>
hatch-of-pods-spore: <b>{hatch} of {pods} spore pods hatched.</b> They are weak but quick to open: set someone to “The weakest monster”, or bring damage to groups.
of-pods-spore-pods: <b>{k} of {pods} spore pods stopped</b> before they hatched.
the-tidal-wave-caught: <b>The tidal wave caught people {swept} times</b> in {waves} waves. Rogues and Rangers nearly always reach the calm water. A Cleric or potions ready for the wave help the others.
nobody-was-caught: Nobody was caught.
the-party-rode-out: <b>The party rode out {waves} tidal wave{s}</b> in the calm water.
the-lament-silenced-the: <b>The Lament silenced the party {y} of {hush} times.</b> No abilities for 5 seconds.
every-lament-interrupted-nobody: <b>Every Lament interrupted.</b> Nobody was silenced.
crash-of-bull-bull: <b>{crash} of {bull} bull charges missed everyone</b> and left it reeling.
bull-charges-hit-people: <b>Bull charges hit people {gored} times.</b> It runs at whoever is furthest away. Rogues and Rangers step clear best, and a Guardian braces.
shards-monsters-broke-off: <b>{shards} monsters broke off the ice armour.</b> One comes every 2 seconds until it breaks. Fire and heavy blows crack it twice as fast.
ice-armour-broken-broke: <b>Ice armour broken {broke} time{s}</b> before many monsters came of it.
imgx-of-img-mirror: <b>{imgX} of {img} mirror images broken.</b>
only-imgx-of-img: <b>Only {imgX} of {img} mirror images were broken.</b> Each one standing takes 20% off every hit on the guardian: set someone to “The weakest monster”.
freed-of-webs-cocoons: <b>{freed} of {webs} cocoons cut open.</b>
only-freed-of-webs: <b>Only {freed} of {webs} cocoons were cut open.</b> The rest held someone for {WEBBED} seconds. “The weakest monster” and “Whoever threatens the back line” go for them.
wyrmfire-did-of-the: <b>Wyrmfire did {p}% of the damage taken.</b> Rogues and Rangers nearly always step clear, and a Guardian braces.
interrupting-the-wind-up: Interrupting the wind-up stops them: try “Hold it to interrupt or shatter”.
rogue-or-ranger-on: A Rogue or Ranger on “Healers and shooters first” reaches them sooner.
big-shots-from-afar: <b>Big shots from afar did {pc}% of the damage taken.</b>
your-guard-needs-help: Your guard needs help: try a second one, or a Warrior.
try-setting-someone-to: Try setting someone to “Whoever threatens the back line”.
monsters-that-leap-at: <b>Monsters that leap at the back line did {pc}% of the damage taken.</b>
sh-shatter-combo-for: <b>{sh} shatter combo{s}</b> for {add} damage.
skills-set-to-hold: Skills set to “Hold it” look for ice, and shatter only if they are ready in time.
any-interrupting-skill-breaks: Any interrupting skill breaks the ice, and so does Whirlwind.
froze-monsters-froze-but: <b>{froze} monsters froze but {part} shattered.</b>
miss-attacks-missed-in: <b>{miss} attacks missed</b> in the smoke.
name-held-for-ready: <b>{name} held {name2} for {ready} seconds and never used it.</b> Try another setting for that ultimate.
ov-of-name-healing: <b>{ov}% of {name}'s healing was wasted</b> on people who were nearly full.
name-fell-at-down: <b>{name} fell at {down}s.</b> Their last 4 seconds: {join}.
nobody-fell: <b>Nobody fell.</b>

## TACT

near: The nearest monster, until it dies.
weak: The one with the least health left.
cast: Healers, then shooters, then the nearest.
back: Whatever is on the healer, mage or ranger. Each hit pulls it away for 3s.
back.whatever-is-on-the: Whatever is on the healer, mage or ranger.
big: The guardian, or whatever has the most health.

## general

only-if-brute-or: Only if a brute or guardian is in the fight
word-of-what-lies: ⚖ Word of what lies on B3 has reached the road. Sabira the trader pulls up her wagon and opens a stall outside. She sells gear to suit your party, and crafting materials.
traveller-on-the-road: A traveller on the road
an-empty-workshop: An empty workshop
room-for-another-bed: Room for another bed
an-empty-bed: An empty bed
training-dummy-count-of: Training dummy · {count} of {placesN} taken
room-for-training-dummy: Room for a training dummy
stats-board-day-day: Stats board · day {day}, deepest B{deepest}
an-empty-trophy-plaque: An empty trophy plaque
pell-goes-back-to: Pell goes back to playing. Click the bard any time to pick the tutorial up again.
name-takes-up-the: {name} takes up the path of the {path}.
nothing-in-the-stash: Nothing in the stash beats what {name} already wears.
sold-count-item-nobody: Sold {count} item{s} nobody needed for {gold}g.
name-equips-the-part: {name} equips the {name2}{part}.
recalled-by-the-innkeeper: recalled by the innkeeper
name-packs-up-and: {name} packs up and leaves the inn. {gearBack}
bought-itemstr-from-sabira: Bought {itemStr} from Sabira. It's in the stash.
hilde-serves-name-mealstr: Hilde serves {name}: {mealStr}.
joins-the-reserves: joins the reserves
rejoins-the-party: rejoins the party
vesk-the-necromancer-part: ☥ Vesk the necromancer {part}calls {name} back from the crypt. {name} {part2}.
their-gear-count-piece: ; their gear ({count} piece{s}) goes to the stash
name-is-laid-to: {name} is laid to rest{part}.
name-the-part-cls: {name} the {part}{cls} joins the reserves at the inn.
name-the-part-cls-2: {name} the {part}{cls} takes a room at the inn and joins {part2}.
who-the-name-is: {who} the {name} is now level {stnOf}, and can make {learnStr}.
ozric-cuts-homeward-stone: Ozric cuts a homeward stone for everyone. When the party turns back, the stones carry them home as soon as no monsters are near. They take {daysN} to recharge.
ozric-recuts-the-homeward: Ozric recuts the homeward stones. They now recharge in {daysN}.
ozric-finishes-the-homeward: Ozric finishes the homeward stones. They never need to recharge again.
linnet-sews-potion-belts: Linnet sews potion belts for everyone: room for {potsN} each.
garrick-builds-training-dummy: Garrick builds a training dummy in the adventurers' room. One adventurer can now stay there in reserve: open the Party tab to move someone.
garrick-improves-the-training: Garrick improves the training dummy. Up to {resN} adventurers can now stay in reserve.
tove-stitches-bigger-packs: Tove stitches bigger packs for everyone: room for {packN} pieces of gear each.
old-brannoc-improves-the: Old Brannoc improves the recruiting board to level {board}, and new faces turn up at once.
new-bed-is-built: A new bed is built upstairs.
fights-in-the-deepwell: Fights in the Deepwell work in a whole new way now, so everyone starts again with a new inn. Pell the bard can show you what has changed.

## TACU

wall: When someone is in trouble
wall.once-monster-is-within: Once a monster is within 3 tiles.
wall.below-health-or-friend: Below 55% health, or a friend below 50% is under attack.
rage: When hurt or outnumbered
rage.once-monster-is-within: Once a monster is within 2 tiles.
rage.below-health-monsters-or: Below 60% health, 4+ monsters, or a brute or guardian.
sanct: When the party is badly hurt
sanct.once-anyone-is-below: Once anyone is below 90% health.
sanct.two-people-below-health: Two people below 60% health, or one below 35%.
sanct.once-anyone-is-below-2: , once anyone is below 90% health.
wrath: On a crowd, or to save someone
wrath.on-the-biggest-group: On the biggest group in reach.
wrath.monsters-together-two-people: 3+ monsters together, two people below 60% health, or one below 35%. Brutes and guardians count as 2.
wrath.on-the-biggest-group-2: , on the biggest group.
bliz: 3+ monsters together. Brutes and guardians count as 2, or are enough once 2 or fewer monsters are left.
storm: Against 4 or more, or a big one
storm.once-monster-is-in: Once a monster is in reach.
storm.monsters-or-brute-or: 4+ monsters, or a brute or guardian.
pack: Against 3 or more, or a big one
pack.in-any-fight: In any fight.
pack.monsters-or-brute-or: 3+ monsters, or a brute or guardian.
exec: To finish a wounded monster
exec.on-the-current-target: On the current target, at any health.
exec.on-monster-below-health: On a monster below 40% health, unless it is nearly dead.
exec.and-once-it-is: , and once it is below 40% health.
jackpot: When others need their skills
jackpot.once-monster-is-within: Once a monster is within 4 tiles.
jackpot.two-friends-are-recharging: Two friends are recharging, and there are 3+ monsters, or a brute or guardian.
anthem: When the party is in a big fight
anthem.once-allies-are-within: Once 2 allies are within 5 tiles.
anthem.allies-within-tiles-and: 2 allies within 5 tiles, and 4+ monsters or a brute or guardian.
lull: 3+ monsters together. Brutes and guardians count as 2.
legion: When there are fallen to raise
legion.once-anything-has-fallen: Once anything has fallen.
legion.fallen-monsters-and-monsters: 3+ fallen monsters, and 3+ monsters left or a brute or guardian.
tide: When monsters are close or people are hurt
tide.monsters-within-tiles-brute: 3+ monsters within 4 tiles, a brute or guardian within 4, or anyone below 50% health.

## TACF

mend: Used once anyone is below 78% health.
whirl: Used once a monster is adjacent.
fireball: Aims for the most monsters, burning ones first.
burst: Aims for the most monsters not yet frozen.
roar: Used once a monster within 3 tiles is attacking someone else.
reel: Used once 2 allies within 5 tiles are fighting.
raise: Used once a monster has fallen, on the fallen nearest the target.
pact: Used on an ally below 70% health, while the Bonecaller is above 50%.

## tacInfo

who-to-attack: Who to attack
when-to-use-name: When to use {name}
when-to-use: When to use {n}
on-their-target-or: On their target, or on a monster it can interrupt.
only-to-interrupt-slams: Only to interrupt slams, heals, big shots and guardian moves, or to shatter ice.
when-is-used: When {n} is used
which-song-to-play: Which song to play

## TRAITS

Bold.dn: Takes 10% more damage from foes
Bold.so: {v} extra damage dealt
Cautious.up: Takes 15% less damage from foes
Greedy.up: The party finds 15% more gold
Greedy.dn: This unit's abilities recharge 10% slower
Greedy.so: {v} extra gold found
Studious.up: The party earns 10% more XP
Studious.dn: This unit has 10% less health
Studious.so: {v} extra XP earned
Lucky.up: 15% of the gear the party finds is a rarity higher
Lucky.dn: 1 in 10 hits on this unit does double damage
Hearty.up: 15% more health, and potions heal them 25% more
Hearty.so: {v} extra health from potions

## rarTxt

health-attack-and-defence: +{x}% health, attack and defence. Learns abilities {x2} levels early

## POTS

6.n: Crystal moss elixir

## ZONES

0.q: Old stone, rats and restless bones.
1.n: The Fungal Warrens
1.q: Glowcaps light the caves: everyone sees farther.
2.n: The Flooded Halls
2.q: Fire sputters out: burning does half damage.
3.q: The dead do not stay down: 1 in 5 of them rise again.
4.n: The Sunless Forge
4.q: Forge-plated foes: tougher armour, less health. Big hits shine.
5.n: The Frozen Deep
5.q: Bitter cold: a blow can freeze a hero solid for a moment.
6.n: The Crystal Caverns
6.q: Crystal light sharpens every strike: more critical hits, for everyone.
7.n: The Webbed Dark
7.q: Sight is short, and webs catch heroes who walk into them.
8.n: The Infernal Furnace
8.q: Burning ground: monster blows set heroes alight.
9.q: The void hungers: monsters heal from the wounds they deal.

## AFFIX

of-the-mountain: of the Mountain

## SPOTS

Q: The trader's stall
Z: The trader's wagon
x: Cellar stairs to the dungeon
s: The Deepwell Inn
o: The path to the inn

## TRADES

smith.makes: metal weapons, plate and shields
smith.good: The forge sings!
leather.makes: bows, crossbows, quivers, leather armor and fur cloaks
leather.good: Not a stitch out of place!
tailor.makes: cloth armor, capes, staves, wands and tomes
tailor.good: The cloth shimmers!
jewel.makes: rings and amulets
jewel.good: The stone blazes!

## MENU

food.trout.n: Trout in kelp
food.boar.n: Ember-roast boar
food.loaf.n: Crystal-sugar loaf
food.feast.n: Feast of the Abyss

## KSTAT

tough: {v}% less damage taken
mats: {v}% chance to double materials found
pot: potions heal {v}% more

## dawnMeals

there-isnt-enough-gold: There isn't enough gold for {name} today, so Hilde goes back to plain {part}.

## levelUp

new-ability-name: New ability: {name}.
name-is-now-rank: {name} is now rank {x}.
name-reaches-level-lvl: {name} reaches level {lvl}!

## EVENTS

market.d: Traders flood the inn: the stash sells for half again its worth, potions cost 6g, and Sabira the trader brings extra stock, gear at a fifth off and a crafting pattern.
moon.d: The dungeon churns: more monsters, 30% tougher, but every kill gives 50% more XP.
feast.d: Travellers fill the board: 5 recruits instead of 3, each 40% cheaper to hire, and the kitchen serves at half price.
tide.d: Old hoards wash up: every floor gets a fresh scatter of loot at dawn.
stars.n: Night of Stars
stars.d: Fortune smiles below: every coin found in the dungeon counts double.
rent.d: The landlord calls: board costs three times as much today (food and drink stay the same).

## rollRecruits

talent-on-the-recruiting: {x} talent on the recruiting board: {name} the {cls}.

## newGame

day-you-hold-the: Day 1. You hold the keys to the Deepwell Inn: bare rooms, empty workshops, and a cellar door to the dungeon below.
new-to-this-click: New to this? Click Pell the bard in the common room, who will show you around. Or talk to Wick, the steward, to build your first beds.

## renumber

except-part-past-the: , except {part} past the new top, now level {MAXLV}
levels-now-go-up: Levels now go up to {MAXLV}, reached around B50; below that, better gear is what takes a party deeper. Everyone's level is renumbered with the same strength{part}.

## usePortal

name-steps-through-the: {name} steps through the waystone from B{from} to B{to}.

## ACTS

cinder-fiend.shaman.n: Stoke the flames

## BOSSES

0.hall: The Barrow Throne
0.tip: It is said it can call its fallen back to their feet, unless someone stops it in time.
1.hall: The Rotting Garden
1.tip: She plants spore pods that hatch within seconds. Kill them while they are closed.
2.hall: The Sunken Chapel
2.tip: The water in the hall rises and falls. When the wave comes, only a few rows of it stay calm.
3.hall: The Weeping Hall
3.tip: When she laments, every spell and skill falls silent, and the dead come to listen.
4.hall: The Slag Arena
4.tip: It charges whoever stands furthest away. Step aside, and it meets the wall.
5.hall: The Glacier Vault
5.tip: Its ice armour sheds monsters until it breaks. Fire and heavy blows crack it best.
6.hall: The Prism Hall
6.tip: It splits into images of itself, and is hard to hurt while any of them stand.
7.hall: The Silk Cathedral
7.tip: She wraps people in silk. Cut the cocoon beside them to set them free.
8.hall: The Ash Furnace
8.tip: It sets the floor alight, and the floor stays alight.
9.hall: The Bottom of the Deepwell
9.tip: It remembers every guardian that fell above it, and uses all their tricks, one after another.

## hallOf

the-guardians-hall: the guardian's hall

## CAPT

10.join: ♨ Hilde the cook is home with the party. She takes over the kitchen, and can serve the party food and drink that strengthen them for the day.
20.join: ❦ Sorrel the druid is home with the party. She takes a table in the common room, and she knows druids who would gladly join you.
30.join: ♪ Ondine the bard is home with the party. She takes the stool beside Pell, and she knows bards who would gladly join an inn like this.
40.join: ☠ Morrow the bonecaller is home with the party. Vesk looks up from the crypt: an old apprentice, back at last. He knows others of his craft who would join an inn like this.
50.n: Ysra, a soul forger
50.join: ✦ Ysra the soul forger is home with the party. She takes a place by the far wall of the adventurers' room, and can remake a level 100 adventurer into a rarer one, though they start again at level 1.
60.n: Nix, a goblin with a pocketful of dice
60.join: ⚄ Nix the goblin is home with the party. She takes the end stool at the bar, and she likes to gamble.

## freeCap

with-the-dead-the: ⛓ With the {n} dead, the party breaks the chains of {name}. They follow the party, and join the inn once everyone is home.

## capTick

with-nobody-left-to: ⛓ With nobody left to bring them home, {x} is dragged back to the chains on B{d}. Beat the guardian of B{d} again to free them.

## bossArrive

is-back-on-its: is back on its throne
waits-on-its-throne: waits on its throne before the stairs down
chained-in-corner-of: Chained in a corner of the hall: {name}.
name-steps-into-hallof: {name} steps into {hallOf} on B{floor}. The {name2} {part}.{x}{x2}

## bossDown

the-deepwell-heart-is: ★ The Deepwell Heart is still. On day {day} your adventurers have conquered the Deepwell, all {MAXD} floors of it!
the-deepwell-is-conquered: The Deepwell is conquered!
name-struck-the-final: · {name} struck the final blow
name-landing-the-final: , {name} landing the final blow
the-stairs-down-are: The stairs down are open, and its
the-name-falls-part: The {name} falls{part} on B{floor}{part2}!{part3} hoard lies scattered on the floor.
the-waystone-on-floor: ◈ The waystone on B{floor} flares to life: it now links to B{floor2} and back.

## bench

name-moves-to-the: {name} moves to the reserves.

## swapRes

name-joins-the-party: {name} joins the party in place of {name2}, who moves to the reserves.

## crewMove

name-leaves-the-reserves: {name} leaves the reserves and joins the party.
the-party-is-away: The party is away. Reserves can swap in once they are back.
name-is-away-and: {name} is away, and can move to the reserves once they are back.

## recharge

daysn-to-recharge-after: {daysN} to recharge after each use
no-recharge-needed: no recharge needed

## stoneHome

the-stone-glows: the stone glows
the-homeward-stones-flare: The homeward stones flare on B{floor}, and {andList} {part} carried home.

## stow

lucky-find: Lucky find!

## goHome

part-with-them: {part} with them.
name-heads-home-why: {name} heads home: {why}.

## holdHere

waiting-here-for: waiting here for

## partyAct

through-the-waystone: through the waystone
looking-for-the-way: looking for the way {part} to {name}

## joinFight

going-back-to-help: going back to help
running-to-the-fight: running to the fight

## actAdv

stuck-in-web: stuck in a web
badly-wounded-by-the: badly wounded by the
out-of-heals: out of heals
name-has-no-heals: {name} has no heals left for this delve.
everyones-pack-is-full: everyone's pack is full
pack-is-full: pack is full
heading-for-the-waystone: heading for the waystone home
climbing-back-up: climbing back up
searching-for-the-way: searching for the way up
heading-for-the-waystone-2: heading for the waystone to B
heading-for-the-stairs: heading for the stairs
the-name-bars-the: the {name} bars the way down

## needTxt

level-floorlvl-or-higher: level {floorLvl} or higher
gear-level-gearneed-or: gear level {gearNeed} or higher

## progTo

level-floorlvl-or-higher: Level {floorLvl} or higher and good gear are wise.
gear-level-gearneed-or: Gear level {gearNeed} or higher is wise.
auto-progress-stops-there: Auto progress stops there: the guardian of B{d} is next. {part} Set the floor to B{d} when you want to fight it.

## progTry

floor-is-clear-so: B{floor} is clear, so next the party takes the waystone to B{d}.
to-take-the-waystone: to take the waystone to B{d}
leading-the-way-deeper: leading the way deeper
floor-is-clear-so-2: B{floor} is clear, so {name} presses on to B{d}.

## progHome

target-filled-every-pack: B{target} filled every pack, so next the party aims for B{d}.

## progNote

beat-the-target-guardian: Beat the B{target} guardian to go on
this-is-the-deepest: This is the deepest floor
holding-here-the-guardian: Holding here: the B{d} guardian is best fought at {needTxt}
at-average-name-now: at average {k} {name} (now {v})

## stirFloor

the-sounds-of-battle: The sounds of battle carry through B{floor}. Bigger and bigger packs are on their way.

## huntDone

finished-hunting-on-floor: finished hunting on B{floor}

## huntAct

patrolling-for-monsters: patrolling for monsters
waiting-for-monsters: waiting for monsters

## nixThrow

mine-now: mine now!

## reforge

for-gold-ysra-reforges: ✦ For {gold}g, Ysra reforges {name}'s soul: once {was}, now {x}, and back at level 1.

## sendForDruids

sorrel-sends-word-into: ❦ Sorrel sends word into the woods. {name}, a druid, has already pinned a note to the recruiting board, and more will follow.

## pathCard

plays-one-song-to: Plays one song to
name-always-on: <b>{name}</b>, always on.

## druidHTML

druids-now-answer-the: Druids now answer the recruiting board, alongside everyone else.
once-she-sends-word: Once she sends word, druids can turn up on the recruiting board. One answers straight away.
send-word-to-the: Send word to the druids
sorrel-was-held-by: Sorrel was held by the guardian of B20 until your party freed her. Druids heal from range, or take the shape of a bear to hold the front. They wear leather and fight with staves and spears.
the-two-paths: The two paths

## sendForBards

ondine-writes-to-the: ♪ Ondine writes to the old troupe. {name}, a bard, has already pinned a note to the recruiting board, and more will follow.

## ondineHTML

bards-now-answer-the: Bards now answer the recruiting board, alongside everyone else.
once-she-sends-word: Once she sends word, bards can turn up on the recruiting board. One answers straight away.
send-word-to-the: Send word to the bards
ondine-sang-beside-pell: Ondine sang beside Pell for years, until the guardian of B30 kept her in its chapel. Your party freed her. Bards fight from range and play one song in every fight, heard within 5 tiles. They wear leather, carry a lute, and fight with daggers and wands.
pick-each-bards-song: Pick each Bard's song under Specialization.

## sendForBones

morrow-sends-word-through: ☠ Morrow sends word through the dark. {name}, a bonecaller, has already pinned a note to the recruiting board, and more will follow.

## morrowHTML

bonecallers-now-answer-the: Bonecallers now answer the recruiting board, alongside everyone else.
once-he-sends-word: Once he sends word, bonecallers can turn up on the recruiting board. One answers straight away.
send-word-to-the: Send word to the bonecallers
morrow-learned-his-craft: Morrow learned his craft from Vesk, then went down into the Deepwell to learn more, until the guardian of B40 kept him in its hall. Your party freed him. Bonecallers fight from range, and either raise the monsters the party has slain or drain life to keep everyone standing. They wear cloth and fight with staves and wands.

## soulHTML

ysra-remakes-level-adventurer: Ysra remakes a level 100 adventurer one rarity higher. They go back to level 1 and learn everything again, faster, and keep their gear, their trait and their path. Her price rises with the rarity.
what-each-rarity-gives: What each rarity gives, and her price
already-legendary-the-rarest: Already Legendary, the rarest there is
away-in-the-dungeon: Away in the dungeon
you-have-of-gold: You have {x}g of {gold}g
for-soulcost-name-goes: For {soulCost}g, {name} goes back to level 1 and loses every ability rank. Their gear is kept. This can't be undone.

## diceHTML

two-dice-call-it: "Two dice. Call it right and I pay. Call it wrong and I keep your bet."
you-called-name: {a} + {b} = {a2}. You called {name}.
bet-bet-that-the: Bet {bet}g that the dice add up to
you-only-have-gold: You only have {gold}g.
you-are-even: you are even

## killMon

rises-again: rises again!
name-slays-an-elite: {name} slays an elite {name2} on B{floor}!
name-slays-on-floor: {name} slays {name2} on B{floor}!

## HAZARD

harm: Out of luck

## startFight

the-party-meets-andlist: The party meets {andList} on B{floor}.

## syncFight

name-goes-down-whimpering: {name} goes down, whimpering.

## endFight

the-fight-on-floor: The fight on B{floor} breaks off.
the-fight-on-floor-2: The fight on B{floor} is won in {t} seconds{part}.
the-party-loses-the: The party loses the fight on B{floor}.
too-badly-hurt-for: too badly hurt for another fight

## resting

catching-their-breath: catching their breath

## pickup

name-recovers-who-belongings: {name} recovers {who}'s belongings on B{floor}.

## alarm

an-alarm-rings-out: An alarm rings out on B{floor}. A pack of {count} is on its way.

## TRAPN

bone-spike-trap: bone-spike trap
ice-spike-trap: ice-spike trap
crystal-shard-trap: crystal-shard trap
poison-dart-trap: poison dart trap

## reachDepth

hilde-can-now-serve: Hilde can now serve {join}.
name-breaks-through-into: {name} breaks through into {name2} ({zoneSpan}). {q} Its own {join} unlock new gear, forge work and the {name3}.
name-is-the-first: {name} is the first to reach B{floor}.

## die

carried-to-the-necromancer: carried to the necromancer
name-the-cls-was: {name} the {cls} was killed by {by} on B{floor}. Their pack lies where they fell; their body is {part}.
hooded-stranger-has-followed: ☥ A hooded stranger has followed the body home. Vesk, a necromancer, settles into the crypt beside the cellar stairs. For a price, he can bring back the dead.
sister-maren-healer-hears: ✚ Sister Maren, a healer, hears of the disaster below and hurries to the inn. She can also brew healing potions from herbs.
sister-maren-will-not: ✚ Sister Maren will not let the party end like this: she brings {name} back from the dead. {name} wakes in the inn, weak but alive.

## arrive

appears-at-the-cellar: appears at the cellar stairs
climbs-out-of-the: climbs out of the cellar
word-of-your-first: ✚ Word of your first delve has spread. Sister Maren, a healer, moves into the inn. She brews healing potions from the herbs your party brings home.
everyone-wants-to-hear: Everyone wants to hear about the first delve. The common room fills up, and the drinks bring in {gold}g.

## enterDungeon

name-descends-into-the: {name} descends into the Deepwell{part}, ordered to delve to B{target}.

## proHire

who-the-name-joins: {who} the {name} joins the inn and moves into the crafting hall.

## proNote

reach-prodeep-to-hire: Reach B{proDeep} to hire your next member of staff.</b> Word of your delves draws skilled people to the inn.
choose-whoever-suits-your: Choose whoever suits your party: you can hire in any order.
the-hire-after-this: The hire after this costs {x}g and needs B{x2}.

## STAFF

steward.name: Wick, the steward · builds beds, hires artisans and upgrades them
keeper.name: Old Brannoc, the innkeeper · hire people and improve the recruiting board
cook.name: Hilde, the cook · food and drink that strengthen the party. Freed from the B10 guardian
bard.name: Pell the bard · explains how everything works
manager.name: Oswin, the party manager · everyone's summary and equipment
healer.name: Sister Maren, the healer · potions, and revives the leader if everyone falls
necro.name: Vesk the necromancer · pays the dead a visit, for a price
trader.name: Sabira, the trader · gear for your party and crafting materials
nix.name: Nix, the goblin · roll dice for gold. Freed from the B60 guardian
soul.name: Ysra, the soul forger · makes a level 100 adventurer rarer, back at level 1. Freed from the B50 guardian
druid.name: Sorrel, the druid · can bring druids to the recruiting board. Freed from the B20 guardian
morrow.name: Morrow, the bonecaller · can bring bonecallers to the recruiting board. Freed from the B40 guardian
ondine.name: Ondine, the bard · can bring bards to the recruiting board. Freed from the B30 guardian
cat.name: Ember, the inn cat

## CHAT

another-round: another round!
did-you-hear: did you hear?
to-the-deepwell: to the Deepwell!

## ADVCHAT

one-more-trip: one more trip…
that-troll-though: that troll though

## advDo

new-faces: new faces…

## DOING

warm: Warming up by the hearth
train: Training at the dummy
board: Reading the recruiting board
trophy: Admiring the trophies
stats: Reading the stats board
stash: Rummaging in the stash
browse: Watching the artisans at work
shop: Browsing the trader's stall
wander: Wandering the inn

## newDay

and-meals-for-food: and {meals}g for food and drink
the-dungeon-stirs: The dungeon stirs.
new-faces-on-the: New faces on the recruiting board; the dungeon stirs.
day-day-paid-up: Day {day}. Paid {up}g for board{part}.
sabira-the-trader-has: Sabira the trader has fresh stock on her stall.
count-in-the-crypt: ({count} in the crypt)
day-of-returning-the: ☥ Day of Returning! The necromancer raises the fallen for free today{part}.
tomorrow-is-the-day: Tomorrow is the Day of Returning: raisings will be free.
another-pair-of-skilled: another pair of skilled hands
you-can-afford-to: You can afford to hire {part}. Talk to Wick, the steward.
tomorrow-is-name: Tomorrow is {name}.
new-month-begins-monthof: A new month begins: {monthOf}.

## tick

the-homeward-stones-glow: The homeward stones glow again, ready to bring the party home.

## ABT

cleave: {damage} damage to everything adjacent
slam: {damage} damage. Interrupts, and taunts for 3s
wall: Taunts everything within 5 tiles and takes 60% less damage for {time}
blood: {damage} damage. Heals self for 45% of it
whirl: {damage} damage to everything adjacent. Shatters frozen monsters
rage: For {time}: attacks twice as fast, +35% damage, can't fall
glim: {damage} damage, and heals the worst hurt for {heal}
mend: Heals the worst hurt for {heal}
sanct: A 5s zone: heals {heal} a second, 30% less damage taken
smite: {damage} damage. Heals the worst hurt for 80% of it
judge: {damage} damage. Interrupts. For 5s, hitting the target heals for 10% of the damage
wrath: {damage} damage to a group, stunned for 2s. Heals everyone for {heal}
lance: {damage} damage, or {damage2} if chilled, {damage3} if frozen
bliz: {damage} damage and 2 chills a second to a group, for 4s
scorch: {damage} damage, then burns for {damage2} a second for 4s
fireball: {damage} damage to a group, and sets it alight. Already burning: +{damage2}
meteor: {damage} damage to a group, then burning ground for {damage2} a second for 4s
rapid: {damage} damage, +25% per hit in a row on one target, up to {damage2}
aimed: {damage} damage. Interrupts. Target takes +20% damage for 5s
storm: 14 arrows at {damage} damage each, spread over everything in range
sic: {damage} damage, and the wolf bites for {damage2}
snare: {damage} damage. Interrupts, and roots for 4s
pack: 2 more wolves for {time}. Revives your wolf, or heals half its health
venom: {damage} damage, plus poison: {damage2} a second for 5s. Stacks 5 times
step: Teleports up to 9 tiles for {damage} damage, a sure crit. Interrupts
exec: {damage} damage, a sure crit. Doubled below 40% health. A kill refunds half the charge
dice: Rolls a die: {damage} damage × the roll. A 6 crits and steals gold
smoke: {damage} damage to a group. Interrupts. For 4s, half their attacks miss
jackpot: {damage} damage to everything within 4 tiles. Everyone else's abilities are ready, +10% ultimate
tangle: {damage} damage to a group. Interrupts, and roots for 3s
grow: For 6s, heals everyone for {heal} a second
roar: Taunts everything within 3 tiles for {time}
raise: Raises {n2} skeletons from fallen monsters for {time}
legion: Raises a skeleton from every fallen monster in the fight, up to 10, for {time}
siphon: {damage} damage. Heals self for half of it
pact: Pays <b>{max}</b> health to heal the worst hurt ally for <b>{max2}</b>
tide: For {time}, {damage} damage a second to everything within 4 tiles. Every ally heals for 30% of it
chord: {damage} damage to a monster and every monster beside it
reel: Allies within 5 tiles attack {v}% faster for {time}
anthem: For {time}, allies within 5 tiles recharge abilities {cdr}% faster, and the song is twice as strong
sour: {damage} damage. Lowers armour by 20% for 4s
hushs: {damage} damage. Interrupts, and silences for {time}, a guardian for half as long
lull: Monsters in a wide circle sleep for {time}. The first hit wakes them for double damage. A guardian attacks 40% slower instead
bear: For {T}s: <b>{max}</b> extra health that soaks up hits first, and {cut}% less damage taken

## statStrip

time-between-ordinary-attacks: Time between ordinary attacks
ground-effect-dodge: Ground Effect Dodge
chance-to-step-out: Chance to step out of red ground in time: slams, crushing blows, charges, waves and fire
how-much-this-class: How much this class gets out of its Defence. The Equipment tab shows what they block

## PAST

grave: A monster slain within 5 tiles has a 40% chance to rise as a skeleton for 10s, up to 4 at once. Each has <b>{hp}</b> health and claws for <b>{pow}</b>.
warchant: Plays one song to allies within 5 tiles in every fight.
dirge: Plays one song to monsters within 5 tiles in every fight.
beast: A wolf with <b>{hp}</b> health that bites for <b>{pow}</b>{pcA}. Gets up and heals between fights.
scoundrel: <b>{luckOf}×</b> gold from piles and chests, instead of 1.5× from piles. Grows with Jackpot's rank.

## abWhen

ultimate-charged-by-by: Ultimate, charged by {by}

## abNext

unlocks-at-lv-early: Unlocks at Lv {early}

## pathHTML

paths-change-at-the: Paths change at the inn

## openCrew

nobody-to-manage-yet: nobody to manage yet
oswin-has-no-party: Oswin has no party to manage yet. Hire someone from the recruiting board first.

## drawBossFloor

floor-the-name-waits: B{floor} · the {name} waits at the very bottom
floor-the-name-guards: B{floor} · the {name} guards the way down
winding-up: · winding up!

## necroHTML

vesk-keeps-the-bodies: Vesk keeps the bodies of the fallen in the crypt below the stairs, with the gear they died in. For a price, he will send one back to the inn to rejoin the party.
day-of-returning-the: ☥ <b>Day of Returning.</b> The veil is thin: every raising is free today.
the-next-day-of: ☥ The next Day of Returning, when raisings are free, is {part} (day {day}).
the-crypt-is-empty: The crypt is empty. Long may it stay that way.
the-party-has-no: The party has no free bed, so anyone raised now joins the reserves.
and-the-reserves-are: and the reserves are full
build-another-or-dismiss: Build another or dismiss someone
every-bed-is-taken: Every bed is taken{part}. {part2} before raising anyone.
killed-by-part-on: killed by {part} on B{part2}, day {part3} · {count} piece{s} of gear
lay-to-rest: Lay to rest

## calHTML

an-ordinary-day: <b>An ordinary day</b>
day-of-returning: <b>Day of Returning</b>
the-veil-thins-the: The veil thins: the necromancer raises the fallen for free.
sabira-lays-out-new: Sabira lays out new gear to suit your party's level, and fresh bundles of materials.

## repHTML

cut-more-was-prevented: {cut} more was prevented
dealt-damage-join-part: <b>{dealt} damage{dealt2}</b>{join} {part} <b>{sum} damage taken</b>
made-by-the-guardian: Made by the guardian
damage-to-the-party: <b>{d} damage to the party{d2}</b>
nm-part-of-name: {nm}{part} · {part2} · {w} of {name} fight{s} won · {secStr} of fighting

## openFloors

not-explored-yet: , not explored yet

## sumHTML

the-party-fell-below: The party fell below
home-but-without: Home, but without
everyone-made-it-home: Everyone made it home
name-made-it-home: {name} made it home
defeated-the-guardian-of: Defeated the {n}, a guardian of the Deepwell
new-deepest-floor-deep: New deepest floor: B{deep}
learned-the-pattern: Learned the {n} pattern
piece-of-gear: piece of gear
pieces-of-gear: pieces of gear
their-pack-still-lies: . Their pack still lies there
killed-by-by-on: Killed by {by} on B{floor}
slain-dd-damage-dealt: {k} slain · {dd} damage dealt · {dt} taken
ups-upgrade-in-the: ▲ {ups} upgrade{s} in the stash
an-upgrade-for-someone: · an upgrade for someone
only-gold-this-time: Only gold this time.
nothing-this-time: Nothing this time.

## statsHTML

in-the-crypt: · in the crypt
sum-monsters-slain-of: {sum} monsters slain, of {count} kinds.
left-not-yet-slain: {left} not yet slain
most-counts-began-on: Most counts began on day {since}, when the board went up.
gear-brought-home: Gear brought home
materials-brought-home: Materials brought home
in-the-purse: In the purse
found-in-the-dungeon: Found in the dungeon
won-from-nix: Won from Nix
lost-to-nix: Lost to Nix

## POPT

bard: Pell the bard
necro: Vesk the Necromancer
recruit: Brannoc's recruiting board
steward: Wick, the steward
dice: Nix the goblin
soul: Ysra, the soul forger
druid: Sorrel, the druid
ondine: Ondine, the bard
morrow: Morrow, the bonecaller
delve: Back from the Deepwell

## hpLine

title-deep-wound-wound: title="Deep wound: {wound} health can't be healed until they drink a potion or get home"

## statusText

resting-in-bed: Resting in bed
relaxing-in-the-common: Relaxing in the common room
waiting-at-the-cellar: Waiting at the cellar stairs for the party
heading-down-to-the: Heading down to the cellar

## runCard

with-the-rest-of: with the rest of the party
cutting-free-of-web: Cutting free of a web
picking-up-loot: Picking up loot
heading-down-to-target: Heading down to B{target}
making-for-the-stairs: Making for the stairs
looking-for-the-stairs: Looking for the stairs
searching-for-the-name: Searching for the {name}

## delveCtl

send-party-down: Send party down
stop-before-guardians: Stop before guardians
ignore-level-and-gear: Ignore level and gear
ignore-tip: On: the party goes deeper as soon as a floor is clear, whatever their level or gear level. Off: they wait until they are strong enough for the next floor

## rosterHTML

hire-more-adventurers-to: hire more adventurers to grow the party
drag-someone-here-to: ＋ Drag someone here to split them off into a new party
revived-by-the-healer: revived by the healer
raised-by-the-necromancer: raised by the necromancer
killed-by-by-on: killed by {by} on B{floor}, day {day}

## upsHTML

the-highest-there-is: , the highest there is

## stewardHTML

you-have-beds-of: You have {beds} of {MAXADV} beds{part}.

## boardHTML

the-best-there-is: , the best there is
rarer-adventurers-are-stronger: Rarer adventurers are stronger and learn their abilities sooner.
improve-the-board: Improve the board
board-level-level-part: <b>Board level {level}{part}.</b> Each new face: {join}.
looking-for-room: Looking for a room

## fullMsg

you-need-bed-before: You need a bed before anyone can stay
and-reserve-spots: and reserve spots
build-another-part-or: build another{part} or dismiss someone
or-have-garrick-part: or have Garrick {part} training dummy
all-beds-part-are: All beds {part}are taken:

## recruitHTML

part-will-wait-for: {part} will wait for you. New faces come the morning after both are hired.
new-faces-pin-their: New faces pin their notes to the board each morning.
your-party-has-no: Your party has no {cls} yet
hire-as-reserve: Hire as a reserve

## MATUSE

ore: Forged into metal weapons and armor by the blacksmith.
hide: Worked into bows, leather and furs by the leatherworker.
herb: Brewed into potions by the healer, and spun and dyed by the tailor.
gem: Cut into amulets and rings by the jeweler, and used to upgrade the crafting stations.

## stashHTML

includes-junkr-rare-or: Includes {junkR} rare or better. Sell all {count}?

## invDetail

select-something-to-inspect: Select something to inspect it. Items marked
are-an-upgrade-for: are an upgrade for one of your adventurers.
herb-brewed-into-the: herb, brewed into the
and-used-for-its: and used for its cloth gear
ore-for-its-metal: ore, for its metal gear and blacksmith upgrades
hide-for-its-leatherwork: hide, for its leatherwork and capes
gem-for-its-jewellery: gem, for its jewellery and station upgrades
found-only-in-name: Found only in {name} ({zoneSpan}). That zone's {part}. The crafting stations also use it once they work {replace} materials.
found-in-matwhere: Found in {matWhere}. {x}
buy-another-for-potcost: Buy another for {potCost}g
heals-hp-each-adventurer: Heals {h} HP. Each adventurer takes up to {potsN} when they go down, strongest first, and drinks the smallest one that covers their wounds.

## PATS

grimoire.n: Grimoire of Embers
cinders.n: Tome of Cinders

## learnStr

versions-of-the-basic: {x} versions of the basic patterns{part}

## RESN

freeze: can't be frozen
web: never caught in webs
burn: can't be set alight
drain: monsters can't heal from their wounds

## learnPat

part-the-name-pattern: {part} the {name} pattern! The {name2} can now make it.

## craftNote

open-the-stash: Open the stash
click-to-open-the: Click to open the stash

## craftReveal

legendary-craft: LEGENDARY CRAFT!
epic-craft: Epic craft!
rare-craft: Rare craft!

## RECIPES

upgrade-the-recruiting-board: Upgrade the recruiting board to level {level}
reach-floor-first-so: Reach B{floor} first, so word of the inn spreads further
new-faces-come-right: . New faces come right away, at least one of them Uncommon or better
garrick-needs-better-ore: Garrick needs better ore for this: reach B{floor}
room-for-resn-in: Room for {resN} in reserve now
keeps-an-extra-adventurer: Keeps an extra adventurer at the inn, outside the party. Swap them in between delves
stitch-bigger-packs-name: Stitch bigger packs: {name} pieces of gear each
for-the-whole-party: For the whole party. They carry {packN} each now. Gold, potions and materials don't take up space
tove-needs-better-hide: Tove needs better hide for this: reach B{floor}
no-recharge-at-all: no recharge at all
recut-the-homeward-stones: Recut the homeward stones:
cut-homeward-stones: Cut homeward stones
ozric-needs-better-gems: Ozric needs better gems for this: reach B{floor}
they-take-daysn-to: They take {daysN} to recharge now
for-the-whole-party-2: For the whole party. Once they turn back from a delve, the stones teleport them home as soon as no monsters are near. {recharge}
sew-potion-belts-potsn: Sew potion belts: {potsN} each
for-the-whole-party-3: For the whole party. They carry {potsN} each now
linnet-needs-better-cloth: Linnet needs better cloth for this: reach B{floor}
upgrade-the-name-to: Upgrade the {name} to level {level}
needs-materials-from-replace: Needs materials from {replace}: beat the B{z} boss to get there
new-learnstr-gear-level: <b>New:</b> {learnStr}.<br>Gear level {stnLvs} → {stnLvs2} · {x} or better {odds}% → {odds2}% · Unique bonuses ×{level} → ×{level2}
build-another-bed: Build another bed
fill-the-beds-you: Fill the beds you have first
room-for-beds-adventurer: Room for {beds} adventurer{s}

## tradeHTML

this-stock-matches-floor: (this stock matches B{floor})
sabira-picks-out-gear: Sabira</b> picks out gear to suit your party{part}. Fresh stock {part2}.{part3}
market-day-pattern: <b>Market Day pattern</b>
more-tomorrow: More tomorrow.
more-in-days: More in {n} days.
sold-out: Sold out.
sold-in-bundles-of: Sold in bundles of {SUPN} while they last.

## kitchenHTML

serve-paid-today: Serve · paid today
count-more-to-discover: {count} more to discover deeper down.
included-in-board-no: Included in board · no bonus
hilde-serves-one-food: Hilde</b> serves one food and one drink to the whole party, wherever they are. You pay for today when you choose, then again each dawn. If you can't afford it, she goes back to plain fare.{part}
food-and-drink-meals: Food and drink <b>{meals}g</b>

## autoBrew

sister-maren-brews-andlist: Sister Maren brews {andList} for the next trip.

## brewBox

ondine-can-brew-on: Ondine can brew on her own whenever you have the herbs, so nobody goes down without potions.
she-starts-once-you: She starts once you have someone to brew for.
the-stash-is-stocked: The stash is stocked.
waiting-for-more-gold: Waiting for more gold.
waiting-for-more-join: Waiting for more {join}.
that-is-beltn-for: That is {beltN} for each person, strongest first.

## healHTML

sister-maren-brews-healing: Sister Maren brews healing potions from herbs. If the whole party falls, she also brings back its leader, free of charge.

## craftHTML

text: <b title="Upgrade available">▲</b>
this-workshop-stands-empty: This workshop stands empty.
who-makes-makes-the: {who}</b> makes {makes}. The station is <b>level {stnOf}</b>: it makes gear for B{stnD} and works
show-patterns-from-lower: Show patterns from lower tiers
for-the-whole-party: For the whole party
recharging-ready-in-stonewait: recharging, ready in {stoneWait}
with-no-recharge: , with no recharge
homeward-stones-part-they: Homeward stones</b> · {part}. They teleport the party home once they turn back and no monsters are near{part2}.
bows-and-crossbows: bows and crossbows
leather-and-furs: leather and furs
cloth-and-capes: cloth and capes
staves-and-wands: staves and wands

## povCard

max-level-gear-level: Max level · gear level {gearLv}

## resHTML

drag-someone-up-to: Drag someone up to join the party.
drag-someone-up-to-2: Drag someone up to swap them into the party.
the-party-is-away: The party is away. You can swap once they are back.
empty-spot-drag-someone: Empty spot · drag someone here
they-stay-at-the: They stay at the inn and earn no XP.

## crewHTML

below-in-the-dungeon: · {below} in the dungeon

## compare

needs-one-handed-weapon: Needs a one-handed weapon. They hold {nm} in both hands.
with-nm-from-the: With {nm} from the stash
replaces-nm-no-off: Replaces {nm}. No off hand in the stash to go with it

## swapLine

needs-one-handed-weapon: Needs a one-handed weapon

## slotCell

held-by-the-two: : held by the two-handed weapon
held-by-the-two-2: Held by the two-handed weapon

## gearBack

all-pieces-of-their: All {n} pieces of their gear go
their-one-piece-of: Their one piece of gear goes
back-to-the-stash: back to the stash.
they-have-no-gear: They have no gear to return.

## disBox

dismiss-name-for-good: <b>Dismiss {name} for good?</b><br>{gearBack}

## sheetHTML

with-one-handed-weapon: with a one-handed weapon
nope-item-in-the: {nope} item{s} in the stash {part} for other classes.
their-two-handed-weapon: Their two-handed weapon takes up this hand too. An off hand needs a one-handed weapon beside it.
nothing-equipped-here: Nothing equipped here.
equip-best-from-stash: Equip best from stash

## mealBar

choose-food-and-drink: Choose food and drink for the party
choose-meal-for-the: Choose a meal for the party

## partyHTML

data-drag-id-aria: data-drag="{id}" aria-keyshortcuts="Alt+ArrowUp Alt+ArrowDown"
open-name-character-sheet: Open {name}'s character sheet
drag-to-change-the: . Drag to change the order

## TUT

meet.t: Meet the bard
meet.say: New to innkeeping? Pell the bard knows every song about this place, and how it all works.
meet.goals: Click Pell in the common room
meet.more: Anyone or anything in the inn with a blue outline can be clicked.
beds.t: Build two beds
beds.say: Nobody stays at an inn without beds. Wick, the steward, builds them for gold.
beds.more: Each bed houses one adventurer, up to five.
hire.t: Hire two adventurers
hire.say: Adventurers pin their notes to the recruiting board. A Warrior and a Cleric are looking for work: one takes the hits, the other heals them. Hire both.
hire.more: Warriors and Rogues fight at the front. Mages and Rangers strike from behind them. Clerics heal.
hire.more.the-coloured-box-shows: The coloured box shows their personality: one perk and one drawback.
hire.more.these-two-wait-until: These two wait until you hire them. After that, new faces arrive every morning, and they get stronger as you go deeper.
sheet.t: Get to know them
sheet.say: Click one of your adventurers in the inn to open their character sheet. Summary shows what they are good at. Specialization shows their abilities.
sheet.goals: Click an adventurer in the inn
sheet.goals.look-at-their-specialization: Look at their Specialization
sheet.more: They use their abilities by themselves. The quick one comes at level 1, the main one at level 3 and the ultimate at level 6. The passive always works.
sheet.more.point-at-any-ability: Point at any ability, stat or piece of gear to see what it does. On a touchscreen, press and hold.
sheet.more.equipment-shows-what-they: Equipment shows what they wear. Click a slot to swap it.
sheet.more.some-people-have-trait: Some people have a trait: one perk and one drawback, shown on their Summary.
send.t: Send the party down
send.say: Time to see the Deepwell. The cellar stairs lead down to it. Click them to give the party their orders.
send.goals: Click the cellar stairs
send.goals.send-the-party-to: Send the party to B1
send.more: They explore, fight and loot on their own. You choose how deep they go.
send.more.each-of-them-takes: Each of them takes one potion from the stash before leaving. The tailor can sew belts that hold more.
lead.t: Choose who leads
lead.say: Whoever is at the top of the party list leads: they walk in front and the rest follow. Drag someone else to the top and watch the party fall in behind them.
lead.goals: Drag a new leader to the top
lead.more: The leader wears a small gold crown ♛ in the list.
lead.more.drag-anywhere-on-card: Drag anywhere on a card with a mouse, or by the dots ⠿ on a touchscreen. On a phone the list runs sideways, and the first card leads. On a keyboard, hold Alt and press an arrow key.
lead.more.someone-sturdy-is-good: Someone sturdy is a good choice: a Warrior at the front meets trouble first.
lead.more.you-can-change-the: You can change the order at any time, even while they are in the dungeon.
watch.say: Fights run by themselves. Red ground means a blow is about to land there, and people step out if they notice in time. A gold bar over a monster is a move that can be interrupted. A red bar can only be dodged or braced for.
watch.goals: See a fight through
watch.more: Everyone close by joins in, and so do the monsters around them. A big pack is more dangerous than any one monster.
watch.more.know-the-monsters-brutes: Know the monsters. Brutes slam the ground, healers mend their friends, shooters aim big shots at whoever is worst hurt, and stalkers leap at the person with the least armour.
watch.more.below-health-people-drink: Below 35% health, people drink a potion, if they have one.
watch.more.defence-takes-share-off: Defence takes a share off every hit. Point at Defence on the Equipment tab to see how much.
watch.more.drag-the-dungeon-map: Drag the dungeon map to look around, and use + and − to zoom.
home.t: Wait for them to come home
home.say: Gold, gear and materials only count once they are carried back to the inn. Recall brings the party home early. A summary opens once they are all back.
home.goals: Finish the first delve
home.more: If someone comes out of a fight in bad shape, with no potions or healing left, the party turns back.
home.more.each-person-carries-up: Each person carries up to 8 pieces of gear. Once every pack is full, they head home.
home.more.gold-pays-for-nearly: Gold pays for nearly everything. Materials are for crafting and potions.
home.more.every-dawn-you-pay: Every dawn you pay board: 2 gold for each adventurer.
stash.t: Sort the loot
stash.say: Everything they found is in the stash chests. A green ▲ marks something better than what somebody is wearing.
stash.goals: Equip any ▲ upgrades
stash.more: Select an item to compare it with what each person wears. You can only swap gear while they are at the inn.
stash.more.two-handed-weapon-is: A two-handed weapon is compared with a one-handed weapon and off hand together. "Equip both" puts on the pair.
stash.more.keep-armour-up-to: Keep armour up to date. Old armour stops less and less as you go deeper.
stash.more.character-sheet-also-has: A character sheet also has "Equip best from stash", which does it in one click.
stash.more.sell-non-upgrades-clears: "Sell non-upgrades" clears out whatever nobody needs.
report.t: Read the battle report
report.say: The Battle report adds up every fight of the delve: who did the damage, who did the healing, and which monsters hurt you most. Find it under the map's zoom buttons. Check it whenever a delve goes badly.
report.goals: Open the Battle report
report.more: If one person takes most of the damage, give them better armour, or have someone protect them.
report.more.if-slams-or-big: If slams or big shots hurt you most, have someone interrupt them.
report.more.if-monsters-keep-getting: If monsters keep getting healed, set someone to attack healers and shooters first.
report.more.it-is-also-in: It is also in the summary when the party comes home, and on the stats board under Last delve.
style.t: Choose how they fight
style.say: Open someone's Specialization. Each class has two paths with different abilities, and Attacks sets who they go for. Start with your Warrior: have them go for whoever threatens the back line, so monsters are pulled off your Cleric.
style.goals: Look at someone's other path
style.goals.set-your-warrior-to: Set your Warrior to "Whoever threatens the back line"
style.more: Warrior: a Guardian braces for blows and draws monsters in. A Berserker heals by hitting, and spins through crowds.
style.more.cleric-lightbringer-heals-the: Cleric: a Lightbringer heals the party steadily. An Inquisitor heals by hurting monsters, and can interrupt.
style.more.rogue-an-assassin-poisons: Rogue: an Assassin poisons and finishes off the wounded. A Scoundrel blinds groups and finds better loot.
style.more.mage-pyromancer-burns-groups: Mage: a Pyromancer burns groups. A Frost Mage freezes them, and a heavy blow shatters the ice for extra damage.
style.more.ranger-marksman-shoots-from: Ranger: a Marksman shoots from far off and marks targets. A Beastmaster fights beside a wolf.
style.more.healers-and-shooters-first: "Healers and shooters first" suits Rogues and Rangers, who can reach them.
style.more.switching-paths-is-free: Switching paths is free, but has to wait until they are at the inn. Tactics can change at any time, even in a fight.
healer.t: Stock up on potions
healer.say: Sister Maren has moved in. She brews potions from herbs, and can do it without being asked.
healer.goals: Talk to Sister Maren
healer.goals.turn-on-auto-brew: Turn on auto-brew
healer.more: Potions keep people alive in a hard fight. Clerics also tend wounds between fights, but only so many times per delve.
healer.more.auto-brew-keeps-enough: Auto-brew keeps enough ready for everyone, as long as you have the herbs.
healer.more.each-person-carries-one: Each person carries one potion. The tailor can sew belts that hold more.
healer.more.if-everyone-falls-maren: If everyone falls, Maren brings the party's leader back for free.
staff.t: Hire your first artisan
staff.say: The common room was full after your first delve, so there is gold to spend. The workshops in the crafting hall are empty. Wick can hire an artisan to fill one, and they make gear for your party.
staff.goals: Hire someone from Wick
staff.more: Blacksmith: metal weapons and armor. Leatherworker: bows, leather and bigger packs. Tailor: cloth. Jeweler: rings and amulets.
staff.more.look-at-who-is: Look at who is in your party, then hire whoever makes gear for them. The blacksmith can outfit both a Warrior and a Cleric.
staff.more.each-hire-costs-more: Each hire costs more than the last, and later ones wait until you have been deeper.
craft.say: Click your artisan and make a piece of gear. A note shows what you made and who it is an upgrade for. Click the note to find the piece in the stash.
craft.goals: Craft a piece of gear
craft.more: Crafting takes gold and materials from your delves. If you are short, send the party to B2 for more.
craft.more.point-at-pattern-to: Point at a pattern to see everything it can turn out.
craft.more.quality-goes-from-common: Quality goes from Common to Uncommon, Rare, Epic and Legendary. A higher station level means better chances.
craft.more.new-patterns-turn-up: New patterns turn up in the dungeon, and with every station upgrade.
auto.t: Send them deeper
auto.say: The same orders are under the party list. Raise the floor as they get stronger, with + or by clicking the number to pick from a list. Then send them down again once they have rested.
auto.goals: Set the floor to B2 or deeper
auto.more: The floor list shows the level each floor is meant for.
auto.more.from-now-on-they: From now on they stay on the floor to hunt once they have explored it. The longer they stay, the bigger the packs that come for them.
auto.more.they-come-home-after: They come home after half a day of hunting, or a day and a half from B5 down, and sooner if somebody is badly hurt.
auto.more.let-everyone-rest-in: Let everyone rest in bed before the next delve. Wounds go down with them.
auto.more.floors-far-above-their: Floors far above their level teach them little.
crew.t: See the whole party
crew.say: Oswin, the party manager, sits at the left table in the adventurers' room. He shows everyone's health, stats and gear level at a glance, with a tab for each person.
crew.goals: Talk to Oswin
crew.more: Gear level is the average level of what they wear. If it falls far behind the floor, find or craft better gear.
crew.more.there-means-the-stash: A ▲ there means the stash holds something better for them.
crew.more.you-can-drag-people: You can drag people into a new order here too.
third.t: Grow the party
third.say: Two is enough for the first floors, but not for long. Build another bed and fill the gap in your team before you push deeper.
third.goals: Have three adventurers
third.more: The board tells you which classes your party is missing.
third.more.bring-someone-who-can: Bring someone who can interrupt. Guardians, Inquisitors, Assassins, Scoundrels, Marksmen and Beastmasters all can, from level 3.
third.more.warrior-in-front-cleric: A Warrior in front, a Cleric behind and someone who hits hard is a solid team. Add someone who hits groups next.
third.more.the-party-holds-five: The party holds five.
cal.t: Check the calendar
cal.say: Some days are special: markets, feasts and stranger things. The calendar hangs in the adventurers' room.
cal.goals: Open the calendar
cal.more: Click today's event at the top of the screen to see what it does.
cal.more.you-are-told-the: You are told the evening before, so you can plan around it.
b5.say: With a bigger party, push deeper. Tick Auto progress under the party list, and the target moves down a floor whenever they are strong enough. You still send them down each time. Keep their gear and potions topped up.
b5.goals: Turn on Auto progress
b5.more: Keep adding people as you can afford the beds. Four or five make the deeper floors much safer.
b5.more.it-stops-before-each: It stops before each guardian, so that fight is your call. Untick "Stop before guardians" to let them go on by themselves.
b5.more.ignore-level-and-gear: It also waits until the party is strong enough for the next floor. Tick "Ignore level and gear" to go deeper as soon as a floor is clear. It is riskier.
b5.more.deeper-floors-hold-more: Deeper floors hold more monsters, not just stronger ones. Abilities that hit groups matter more and more.
b5.more.chests-and-elites-give: Chests and elites give the best loot. Elites are tougher than the rest of their pack.
b5.more.traps-hurt-rogue-disarms: Traps hurt. A Rogue disarms the ones they spot.
b5.more.when-someone-dies-what: When someone dies, what was in their pack stays where they fell. The gear they wore comes home with them.
board.t: Improve the recruiting board
board.say: Old Brannoc, the innkeeper, looks after the recruiting board. Pay for a better one before you fill your next bed, and rarer adventurers start to answer.
board.goals: Upgrade the board to level 2
board.more: Rarity works like it does for gear: Common, Uncommon, Rare, Epic and Legendary.
board.more.rarer-adventurers-have-more: Rarer adventurers have more health, attack and defence, and learn their abilities levels early. They also cost more to hire.
board.more.each-upgrade-brings-new: Each upgrade brings new faces right away, and at least one is Uncommon or better. The chances stay better every morning after that.
board.more.short-on-gold-send: Short on gold? Send the party out again, or sell spare gear from the stash.
board.more.each-later-upgrade-waits: Each later upgrade waits until you have been deeper.
staff2.t: Hire a second hand
staff2.say: Word of your delves is spreading, and more skilled people will work for you. See who Wick has found.
staff2.goals: Have two hired staff
staff2.more: Another artisan covers more of your party's gear. You will be able to hire all four in time.
upgrade.say: Wick upgrades your artisans too. A higher level brings new patterns and stronger gear, and good quality comes up more often.
upgrade.goals: Upgrade any artisan to level 2
upgrade.more: Upgrades need gold, materials and gems. Each artisan levels up separately.
upgrade.more.the-window-shows-how: The window shows how your chances will change before you pay.
stats.t: See how you are doing
stats.say: The stats board keeps count of everything, with each adventurer's record and your trophies.
stats.goals: Open the stats board
stats.more: The plaques on the left side of that wall show your proudest kills.
prep.t: Prepare for the guardian
prep.say: A guardian waits on B10 and blocks the stairs. It is far tougher than anything above it, so level up for a while on B8 and B9 and find better gear first.
prep.goals: Have a party of four
prep.goals.set-someone-to-hold: Set someone to "Hold it to interrupt or shatter"
prep.more: You find "Hold it to interrupt or shatter" under Specialization, below the main ability of a Guardian, Inquisitor, Grovewarden, Dirgesinger, Assassin, Scoundrel, Marksman or Beastmaster. It stops Dread pulse, and wins far more guardian fights.
prep.more.fill-all-the-beds: Fill all the beds you can afford, and have enough potions to fill everyone's belt.
prep.more.equip-your-upgrades-before: Equip your upgrades before you go.
prep.more.warrior-and-cleric-make: A Warrior and a Cleric make this fight much easier. Without either, expect to lose people.
boss.t: Defeat the guardian of B10
boss.say: Set the floor to B10 and send them down rested. He holds Hilde, a cook, in chains: beat him and bring her home. Red ground means a crushing blow. A gold bar is a move to interrupt: Dread pulse hits everyone, and Grave call, below half health, brings his fallen helpers back.
boss.goals: Defeat the B10 guardian
boss.more: A Guardian braces against the crushing blow. Others try to step out of it.
boss.more.more-monsters-arrive-at: More monsters arrive at 70% and 35% health, so bring people who hit groups and someone who goes for healers first.
boss.more.below-quarter-health-he: Below a quarter health he hits harder and faster. Potions and ultimates matter most then.
boss.more.he-heals-once-you: He heals once you leave, so he has to fall in one go. If you lose, read the Battle report, then level up, improve your gear and try again.
end.t: The Deepwell is yours
end.say: You did it! The Deepwell goes down 100 floors, with a guardian on every tenth, and each has a move of its own. Beating one opens the way into a new part of the dungeon.
end.more: Come back to a guardian's floor and it will be there again, to fight for more loot. The way past it stays open.
end.more.before-each-guardian-do: Before each guardian, do the same again: level up for a while, better gear, full belts.
end.more.rare-gear-starts-to: Rare gear starts to appear now, Epic from B50 and Legendary from B70.
end.more.will-still-have-quick: I will still have a quick word when something new turns up. Ask me any time if you want to hear any of this again.

## SIDE

death.t: Someone has fallen
death.say: It happens to every inn. Vesk, in the crypt by the cellar stairs, can bring them back, for a price.
death.goals: Talk to Vesk
death.more: They come back with the gear they died in. You need a free bed for them.
death.more.every-fifth-day-is: Every fifth day is the Day of Returning, when it costs nothing.
death.more.you-can-also-lay: You can also lay someone to rest and keep their gear.
debt.t: A little in the red
debt.say: Board cost more than you had. Nobody minds, but you cannot buy anything until the party brings more gold home.
debt.more: If the party is deep down with full packs, Recall gets their gold home sooner. Selling spare gear from the stash helps too.
debt.more.board-is-gold-for: Board is 2 gold for each adventurer every dawn, plus any meal you serve.
debt.more.going-back-to-plain: Going back to plain fare in the kitchen saves money.
shop.t: The stall is open
shop.say: Sabira heard how deep you have been, and has set up outside the front door. Have a look at what she has brought.
shop.goals: Visit the trader
shop.more: She brings new stock every fourth day. Once something is sold, it is gone until then.
shop.more.materials-here-can-save: Materials here can save you a trip when you are one short.
retry.t: The guardian won
retry.say: Most parties lose their first try. Read the Battle report, under the map's zoom buttons, to see what hurt them. Then go back a few floors to level up and find better gear.
retry.more: Hurt by Dread pulse? Bring someone who can interrupt, and set them to "Hold it to interrupt or shatter".
retry.more.hurt-by-crushing-blow: Hurt by Crushing blow? A Guardian braces for it, and Rogues, Rangers and Warriors are good at stepping out.
retry.more.hurt-by-its-helpers: Hurt by its helpers? Bring more abilities that hit groups, and someone on "Healers and shooters first".
retry.more.the-floor-list-shows: The floor list shows the level each guardian is meant for.
hurt.t: They came home hurt
hurt.say: The party turned back because somebody was badly hurt and out of potions. It happens, and they kept what they found. If it keeps happening, spend a few days on a shallower floor, levelling up and finding better gear.
hurt.more: Let them rest in bed before you send them again.
hurt.more.keep-auto-brew-on: Keep auto-brew on, and have Linnet the tailor sew potion belts once you have been to B4.
hurt.more.the-battle-report-under: The Battle report, under the map's zoom buttons, shows what did the damage.
hurt.more.cleric-tends-wounds-between: A Cleric tends wounds between fights, so the party lasts longer.
cap.t: The top level
cap.say: Someone has reached level 100, the most anyone can. From here, gear is what makes them stronger. Their card now shows their gear level, the average level of what they wear. Below B50, gear levels keep climbing, about 2 a floor.
cap.more: Gear from below B50 grows faster than gear above it, and its armour adds health.
cap.more.below-auto-progress-goes: Below B50, Auto progress goes deeper once the party's gear level is high enough, not their level.
cap.more.an-empty-slot-counts: An empty slot counts as 0, so fill every one.
trap.t: A trap went off
trap.say: Someone stepped on a hidden trap. What it took is a deep wound, the dark stripe at the end of their health bar: the Cleric can't heal it, only a potion or getting home. About a third of traps also ring an alarm, and a pack comes running.
trap.more: A Rogue disarms traps within 3 tiles before anyone steps on them.
trap.more.wounds-add-up-over: Wounds add up over a delve, so a party that walks into several turns home sooner.
trap.more.sprung-or-disarmed-trap: A sprung or disarmed trap shows on the map and is harmless from then on.
skill.say: At level 3, people learn their main ability. Some of these interrupt: used while a gold bar fills over a monster, they stop the move and leave it reeling, so it takes more damage.
skill.goals: Look at it under Specialization
skill.more: "Use it as soon as it is ready" does the most damage.
skill.more.hold-it-to-interrupt: "Hold it to interrupt or shatter" keeps it for the moves that matter, or for a frozen monster. Good against healers, shooters and guardians.
skill.more.with-two-people-who: With two people who interrupt, set one to hold and let the other use theirs freely.
skill.more.abilities-that-dont-interrupt: Abilities that don't interrupt follow a rule of their own, written under them.
ult.t: The first ultimate
ult.say: At level 6, people learn an ultimate. It charges as they fight, and the charge carries over to the next fight. Under Specialization, choose when they use it.
ult.more: "When it matters most" waits for a crowd or a friend in trouble. The exact rule is written under it.
ult.more.save-for-brutes-and: "Save for brutes and guardians" keeps the charge for the biggest monsters.
ult.more.ability-ranks-keep-coming: Ability ranks keep coming after this: one of the three goes up at level 10, 15, 20 and so on.
kit.t: Upgrades for everyone
kit.say: Each artisan can make something for the whole party. Look for "For the whole party" at the top of their workshop.
kit.goals: Look in a workshop
kit.more: Linnet, the tailor: potion belts, so everyone carries more potions. Get these first if they keep coming home hurt.
kit.more.tove-the-leatherworker-bigger: Tove, the leatherworker: bigger packs, so more loot comes home each delve.
kit.more.ozric-the-jeweler-homeward: Ozric, the jeweler: homeward stones, which teleport the party home once it turns back.
kit.more.garrick-the-blacksmith-training: Garrick, the blacksmith: a training dummy, which lets you keep extra adventurers in reserve.
kit.more.they-cover-people-you: They cover people you hire later too. Each can be improved again deeper down.
reserve.t: People in reserve
reserve.say: You can now hire more people than the party holds. Reserves stay at the inn. Open the party overview and drag someone between the party and the reserves to swap them.
reserve.goals: Open the party overview
reserve.more: Reserves need no bed, board or meals, but they earn no XP.
reserve.more.you-can-only-swap: You can only swap while the party is at the inn.
reserve.more.keep-someone-with-different: Keep someone with a different path for a guardian that needs it.
zone.say: Every ten floors is a new part of the dungeon, with its own monsters and materials. Your artisans can't work the new materials until Wick upgrades them.
zone.goals: See what Wick needs
zone.more: A waystone now links B1 to B11. The party uses it by themselves, both ways, and each guardian you beat opens another.
zone.more.new-gear-is-big: New gear is a big step up. Replace the old pieces as soon as you can.
zone.more.maren-can-brew-stronger: Maren can brew a stronger potion from the new herb.
zone.more.banner-names-each-new: A banner names each new part of the dungeon, and says what is different there.
rescue.t: Someone to bring home
rescue.say: Beating that guardian freed someone it held in its hall. They follow the party now, and join the inn once everyone gets home. If the whole party falls first, they are dragged back to their chains, and the guardian must be beaten again.
rescue.more: The status card under the map says who the party is bringing home.
rescue.more.some-guardians-hold-someone: Some guardians hold someone, some don't. When a party walks into a guardian's hall, the log says who is chained there.
rescue.more.recalling-the-party-is: Recalling the party is the safest way to get them home.
kitchen.t: Feed the party
kitchen.say: Hilde is home and runs the kitchen now. Talk to her to serve one food and one drink to the whole party. Each gives a bonus for the day.
kitchen.goals: Visit the kitchen
kitchen.more: A meal costs gold each day, so serve one once you can spare it.
kitchen.more.new-dishes-open-up: New dishes open up as you reach new parts of the dungeon.
matron.say: Vesk's old apprentice, Morrow, went down to learn more of the dead and never came back. The guardian of B40 keeps him in its hall. If your party beats it, bring him home.
matron.more: Bring him home and he can send word to other bonecallers, who can then join you from the recruiting board.
morrow.t: Raising the fallen
morrow.say: Morrow, the bonecaller your party freed on B40, stands in the crypt beside Vesk. Click him and send word to the bonecallers: from then on they can turn up on the recruiting board.
morrow.goals: Talk to Morrow
morrow.more: Gravecaller: raises skeletons where monsters fell. Each spot can only be raised once, by anyone.
morrow.more.bloodbinder-drains-life-from: Bloodbinder: drains life from monsters, and pays its own health to heal others with Blood Pact.
morrow.more.bonecallers-wear-cloth-and: Bonecallers wear cloth and fight with staves and wands.
tide.t: A voice in the chapel
tide.say: The guardian of B30 keeps a singer chained in its chapel: Ondine, who sang beside me for years. If your party beats it, please bring her home.
tide.more: Bring her home and she can send word to other bards, who can then join you from the recruiting board.
ondine.say: Ondine, the bard your party freed on B30, sits beside me now. Click her and send word to the bards: from then on they can turn up on the recruiting board.
ondine.goals: Talk to Ondine
ondine.more: Every Bard plays one song in each fight, heard within 5 tiles. Pick it under Specialization.
ondine.more.warchanter-songs-that-make: Warchanter: songs that make allies stronger, Quickstep Reel to speed them up, and Anthem of the Deep, which recharges everyone's abilities 50% faster.
ondine.more.dirgesinger-songs-that-weaken: Dirgesinger: songs that weaken monsters, Hush to interrupt and silence one, and Lullaby to put a crowd to sleep.
ondine.more.bards-wear-leather-and: Bards wear leather and fight with daggers and wands.
druid.t: A druid at the table
druid.say: Sorrel, the druid your party freed on B20, has taken a table in the common room. Click her and send word to the druids: from then on they can turn up on the recruiting board.
druid.goals: Talk to Sorrel
druid.more: Grovewarden: every Thorn Lash heals whoever is worst hurt, Entangle roots and interrupts a group, and Wild Growth heals everyone at once. Each of those heals also heals another 40% of its total over the next 3 seconds.
druid.more.shapeshifter-bear-that-holds: Shapeshifter: a bear that holds the front. Roar makes monsters nearby attack it, Ursine Form adds health that soaks up hits, and part of every hit taken comes back as health.
druid.more.druids-wear-leather-and: Druids wear leather and fight with staves and spears.
soul.t: The soul forger
soul.say: Ysra, the soul forger your party freed on B50, has settled in. Click her in the adventurers' room. She can remake a level 100 adventurer one rarity higher, for a high price: stronger for good, and quicker to learn abilities, but back at level 1.
soul.goals: Talk to Ysra
soul.more: Gear, trait and path are kept; levels, experience and ability ranks are not.
soul.more.her-price-rises-with: Her price rises with the rarity: 20,000g for Uncommon up to 150,000g for Legendary.
soul.more.each-rarity-up-gives: Each rarity up gives more health, attack and defence, and learns abilities earlier.
soul.more.legendary-is-the-rarest: Legendary is the rarest. Nobody goes past it.
dice.t: A goblin at the bar
dice.say: Nix, the goblin your party freed on B60, has taken the end stool at the bar, and she likes to gamble. Pick how much to bet, then call what two dice will add up to: under 7, exactly 7 or over 7.
dice.goals: Talk to Nix
dice.goals.pick-bet-and-call: Pick a bet and a call, or walk away
dice.more: Under 7 and Over 7 win as much as you bet. Exactly 7 wins four times your bet, but comes up less often.
dice.more.wrong-call-loses-the: A wrong call loses the whole bet. The odds are a little in her favor, so do not bet what you need.
dice.more.the-stats-board-keeps: The stats board keeps count of what you have won and lost to her.
hazard.t: Cold, webs and fire
hazard.say: From here down, some parts of the dungeon have a danger of their own. Your artisans can make a piece of gear that protects its wearer from each one.
hazard.more: The Frozen Deep: hits can freeze people for a moment. A Frostward Cloak stops it.
hazard.more.the-webbed-dark-webs: The Webbed Dark: webs hold whoever walks in. A Silkspinner Band stops it.
hazard.more.the-infernal-furnace-hits: The Infernal Furnace: hits set people alight. A Salamander Charm stops it.
hazard.more.the-abyss-monsters-heal: The Abyss: monsters heal by hurting you. A Voidheart Band stops it.
hazard.more.upgrade-the-artisan-to: Upgrade the artisan to work that part's materials, and they learn the pattern.

## tutNext

pell-strikes-up-new: ♪ Pell strikes up a new song: "The Keeper of the Deepwell". The tutorial is finished.

## TUTG

gear-and-supplies: Gear and supplies
guardians-and-beyond: Guardians and beyond

## bardHTML

no-more-tips: No more tips
end-the-tutorial: End the tutorial
want-me-to-show: "Want me to show you how everything works? I will start with whatever you have not done yet."
start-the-tutorial: Start the tutorial

## renderUI

day-of-returning: ☥ Day of Returning
the-name-guards-the: · the {name} guards the stairs down
unexplored-click-the-cellar: Unexplored. Click the cellar stairs in the inn to send your party down.
nobody-to-send-down: Nobody to send down yet. Click the recruiting board in the inn to hire adventurers.
nobody-to-send-down-2: Nobody to send down yet. Talk to Wick, the steward, in the inn to build a bed.

## LOGS

nothing-from-the-dungeon: Nothing from the dungeon yet.
nothing-at-the-inn: Nothing at the inn yet.

## savePname

pname-is-now-called: {pname} is now called {v}.

## setParty

name-splits-off-into: {name} splits off into {pname}.
name-joins-pname-and: {name} joins {pname} and takes the lead.
name-joins-pname-led: {name} joins {pname}, led by {name2}.

## placeAt

name-now-leads-part: {name} now leads {part}.

## innLine

day-day-gold-gold: day {day}, {gold} gold, deepest floor B{deepest}, {count} {part}

## expBtn

your-inn-line: Your inn: {line}.
keep-the-file-or: Keep the file or the text somewhere safe. Import save, in this same menu, brings the inn back in any browser.
saving-name-if-no: Saving {name}. If no file appears, copy the text instead.
press-ctrl-or-copy: Press Ctrl+C, or Copy on a phone: the text is selected.

## impBtn

choose-save-file-or: Choose a save file, or paste the text of one.
use-pasted-text: Use pasted text
that-isnt-complete-deepwell: That isn't a complete Deepwell Inn save. Your inn hasn't changed.
paste-the-text-of: Paste the text of a save first.
replace-your-inn: Replace your inn?
from-the-save-innline: <b>From the save:</b> {innLine}.
your-inn-now-innline: <b>Your inn now:</b> {innLine}.
your-inn-now-will: Your inn now will be lost. To keep it, cancel and export it first.
that-save-cant-be: That save can't be opened. Your inn hasn't changed.

## newBtn

start-new-game: Start a new game?
your-inn-adventurers-and: Your inn, adventurers and every dungeon floor will be lost.

## tipItem

nobody-here-can-use: Nobody here can use it. For: {usersText}

## tipSwap

from-the-stash: · from the stash
the-name-needs-one: The {name} needs a one-handed weapon beside it.

## tipStat

against-ordinary-gear-for: Against ordinary gear for {part}
stoppc-of-each-hit: <b>{stopPc}% of each hit</b>
xp-to-level: XP to level
level-maxlv-is-the: Level {MAXLV} is the most anyone can reach
gear-level-the-average: Gear level: the average level of what they wear

## tipCraft

always-added-on-top: Always added on top of the stats above.
on-epic-or-better: , 2 on Epic or better
random-bonus-on-uncommon: <b>Random bonus:</b> 1 on Uncommon or Rare

## tipMeal

food-and-drink: <b>Food and drink</b>
helps-the-whole-party: Helps the whole party.
click-to-change-the: Click to change the menu.

## tipHTML

teleports-the-party-home: Teleports the party home once they turn back and no monsters are near.
charged-by-by: Charged by {by}.
found-in-matwhere: Found in {matWhere}.
takes-up-to-beltn: Takes up to {beltN}
packed-when-they-set: Packed when they set off.
no-potions-to-pack: No potions to pack.
