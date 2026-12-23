# The party and delving

Your adventurers go down as one party of up to five, and the party follows one set of orders. You choose how deep they go. They do the rest. Anyone beyond five waits at the inn [in reserve](adventurers.md#reserves).

## The leader

Whoever is at the top of the party list leads, and wears a small gold crown ♛. The leader picks the route and the others follow. You can drag people into a new order at any time, even mid-delve.

If the whole party dies, Sister Maren brings back the one who led them down.

### Staying together

- Everyone keeps within two steps of the leader, on the way down, while exploring and on the way home. They only step away for loot close by.
- The leader stops when someone falls more than four steps behind, and waits for them to catch up.
- At stairs and waystones, and at the cellar stairs in the inn, the leader waits until everyone is there. Then the leader goes first.
- Anyone who isn't in a fight runs to join it, even back up or down a flight of stairs.
- If someone can't get through, the leader moves on after about four hours. They never leave a friend who is fighting.

## Orders

| Control | What it does |
| --- | --- |
| **−** and **+** | Sets the target floor, one at a time. You can aim one floor past the deepest you have reached |
| **The floor number** | Opens a menu of every floor you can pick, with the level each is meant for. ☠ marks a guardian |
| **Send party down** | Starts a delve |
| **Stay** | Cancels while they are still walking to the stairs |
| **Recall** | Brings the party home now |
| **Auto progress** | Raises the target floor by itself when the party is ready |

While the party is below, a card at the bottom left of the dungeon map shows what they are doing right now: heading down, exploring (and how much of the floor they have seen), hunting (and the time left before they come home), or heading home, with the reason and anything holding them up, such as a fight. The floor's name sits just above it. It also shows their health, how full their packs are, and the potions they have left.

## What happens on a delve

1. Each person takes as many potions as their [belt](supplies.md#potion-belts) holds, strongest first.
2. They walk down to the target floor. On the way they grab loot they can see. They use any linked [waystone](dungeon.md#waystones) to skip ahead.
3. On the target floor they explore everything, fight, loot and open chests. Then they [stay and hunt](#hunting).
4. They turn for home, all together, when something in the next table happens.

### Why a party turns back

| Reason | Details |
| --- | --- |
| Someone is badly hurt after a fight | They have no potions left, and no Cleric has healing left. Badly hurt means below 59% at level 1, falling a point a level to 40% from level 20 on |
| The whole party is worn down | They average below 45% health after a fight, with no potions or healing left between them |
| Someone is badly wounded on the way | They have no potions left and are below 40% at level 1, falling 2 points a level to 25% from level 9 on. Near a guardian it is 35% |
| They have hunted long enough | Half a day on B1 to B4, and a day and a half from B5 down |
| Every pack is full | Only on the target floor, and only once nobody has room |
| The floor is explored | Only on your very first delve. After that they stay and hunt |
| Someone dies | The survivors leave at once |
| A guardian bars the way | The target is below a guardian that still stands |
| You press Recall | |

Going home, they pick up loot within a short walk if they are above half health, and climb the stairs or use waystones. [Homeward stones](supplies.md#homeward-stones) can carry them home instead.

You start every delve yourself. The party goes when you send them, even if they are still hurt, so let them rest in bed first.

## Hunting

The party doesn't leave the target floor when it is cleared. They hunt what is left, then patrol while new packs come to them. Those packs grow the longer they stay. See [Noise](dungeon.md#noise).

After **half a day** of hunting on B1 to B4, or **a day and a half** from B5 down, they bring home what they have. Wounds or full packs can send them home sooner.

## Auto progress

Tick **Auto progress** and, during a delve or at the end of one, the target goes one floor deeper when both of these are true:

- The floor is cleared with everyone above 60% health, **or** a delve came home with every pack full and nobody lost.
- Down to B50: the party's average level is no more than 2 below the next floor's level.
- Below B50: the party's average [gear level](adventurers.md#what-each-level-gives) is at least that of gear from 5 floors above the next one, or 3 floors above a guardian.

A note under the button says what it is waiting for.

**Stop before guardians** appears under it once it is ticked:

| Setting | What happens at a guardian's floor |
| --- | --- |
| **On**, as it starts | They wait on the floor before a guardian you haven't beaten. They skip the floor of one you have beaten: they come home, then take the waystone past it |
| **Off** | They go on and fight the guardian, beaten before or not, once their average level reaches the [level for that floor](guardians.md). If they win, they carry on deeper |

**Ignore level and gear** sits below that, and starts off. Tick it and the party no longer waits for a level or gear level: a cleared floor, or a delve home with every pack full and nobody lost, is enough to go deeper. They still need to be above 60% health to press on during a delve, and **Stop before guardians** still holds them if it is on.

## Packs

- A pack holds **8 pieces of gear** to start. Tove can make [bigger ones](supplies.md#bigger-packs).
- Gold, potions and materials take no space.
- If one pack is full, the piece goes to a teammate with room.
- If nobody has room, the worst piece is scrapped for half its value in gold.
- On the way down, half of each pack is kept free for the target floor.

## The summary

A window opens when the last person is home, and the game waits until you close it. It shows the deepest floor, kills, gold, gear, materials, each person's experience and damage, and any upgrades found. **Battle report** opens [how the fights went](combat.md#the-battle-report). The latest one is always on the stats board under **Last delve**.

---

[Wiki home](README.md) · Previous: [The inn and its people](the-inn.md) · Next: [Classes and abilities](classes.md)
