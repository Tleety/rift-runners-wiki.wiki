# Runs and Rooms

*Map version 1.6*

## A run

1. **Hero pick.** Every player picks a hero from 3 random cards (only heroes you have unlocked). In co-op each player
   is offered heroes nobody has picked yet; if someone takes a hero you still have on your cards, your cards are rolled again.
   The **Shard Shop** button sits under the cards, with the **Difficulty** button above it (see [Difficulty](#difficulty)).
2. **Start room.** You get your hero's innate skill and **1 free New Ability pick** (more with Prepared), then any Heirloom
   relic picks. Gold starts at 0 (plus Fortune).
3. **Rooms.** Every room is built in the same arena with a new layout. Clear it, take your rewards, then choose the next room through a portal.
4. **Floors.** Each floor has 10 rooms and ends with a boss. Beating the boss moves you to the next floor.
5. **The end.** The run ends when no hero is left standing. A new run starts with a new hero pick. Shards you earned are kept.

There is no last floor: the three floor themes repeat (floor 4 is the Whispering Woods again) with stronger creeps,
tougher enemies and bosses that bring their later moves sooner. See [Bosses](Bosses).

## Floor layout

| Room | What it is |
|---|---|
| 1-4 | Fights (Combat or Elite), chosen by their reward |
| 5 | **Miniboss** (its reward is a relic pick) |
| 6-9 | Fights |
| Shop | Always the **Shop** after room 9 (an extra room between the last fight and the boss; enemies don't scale up for it) |
| 10 | **Boss** (a relic pick after the fight, and your hero heals to full) |

After the boss, two portals lead to room 1 of the next floor.

The **floor map** at the top of the screen shows the floor: a dot per room, big circles for the miniboss and the boss. Cleared rooms fill in gold and a ring marks the room you are in. It hides during miniboss and boss fights.

## Portals and rewards

After a clear, portals appear at the north end of the arena. Each is labelled with the **reward** you get when you
**clear the room behind it** (for example "Cash", "Elite: New Ability x2", "Miniboss: Relic", "Shop").

| Reward | What you get |
|---|---|
| **New Ability** | Learn a skill for an empty slot: pick 1 of 3 cards (4 with Wider Choice). With every slot already filled, you upgrade a skill instead. |
| **Upgrade Ability** | Raise one of your regular skills by a level: pick 1 of 3 cards (ultimates only level up in the Shop). |
| **Relic** | Pick 1 of 3 relics. Rare: drawn a quarter as often as each other reward. |
| **Supplies** | 3 consumable picks. |
| **Cash** | 100 gold. |

- Fights usually offer two portals with **different** rewards, and a reward is not offered right after you just got it (unless nothing else is left).
- New Ability only appears while a slot is free, Upgrade Ability while a regular skill can still level, Relic while a relic is left to offer. In co-op a reward shows up if any hero can use it; a hero with no free slot takes a New Ability reward as an upgrade.
- **Every hero gets their own reward** in their own window. The portals appear once everyone is done.

### Skills, levels and paths

- Skills sit on **Q W E D R**: light (Q), heavy (W), movement (E), defense (D) and ultimate (R). Each slot holds one skill, picked from the hero's three builds.
- The ultimate (R) is only offered once Q, W, E and D are all filled.
- Regular skills have 10 levels, ultimates 3. At skill level 3 and 6 (ultimates: 2 and 3) an upgrade asks you to pick one of two **upgrade paths** instead of raising numbers; the second pick is one of the two branches under your first.
- Upgrade cards show every number that changes as old » new.
- Hero levels come only from clears (Combat +1, Elite +2, Miniboss +2) and only raise stats. Skills come only from rewards.

## Elite rooms

From room 3 on, each offered fight has a 25% chance to be **Elite**:

- **elites** instead of normal creeps (fewer of them),
- **two waves**: half the pack first; once half of it is dead (or after 20 seconds) circles mark where
  the rest arrive 2 seconds later, led by an **elite leader**,
- **double reward** (two skill or relic picks, 200 gold, 6 consumable picks),
- 2 hero levels and twice the Shards of a normal fight,
- the Gravecaller's golem gets a body part.

Every elite stands in a **dark ring**, so you can tell them apart at a glance. There are two kinds, and the
Champion's Banner champion (see Room events) is the second kind too:

| | Elite (the pack) | Elite leader / Champion |
|---|---|---|
| Creep | one tier above the room's | two tiers above the room's |
| Life | +30% | 4 times (scaled like a miniboss for the party size) |
| Damage | normal | +50% |
| Size | 15% bigger | 40% bigger |
| Affixes | 1, always one that changes how it fights (Molten, Frostbound, Arcane or Enraged) | 2 different ones, the first always one that changes how it fights |
| Shown with | "Elite" in front of its name | a name card when it appears and the big life bar at the top of the screen |

Creep tiers stop at the fourth (creep level 7+), so late in a run the pack comes from the same creeps as normal
rooms; the extra life and the affix still make it elite. Like minibosses, leaders and champions can't be pushed,
pulled or held by skills that skip bosses.

| Affix | Effect |
|---|---|
| Hasted | 35% faster moves, a third more attacks |
| Shielded | a shield of 35% of its max life soaks damage first (a leader or champion: 15%); on those it shows under the life bar |
| Vampiric | heals for 60% of the damage it deals |
| Explosive | 1.2 s after it dies, a red circle blows up for 3 times its attack (radius 260) |
| Molten | leaves burning patches (radius 110, 4 s) behind as it walks; standing in one burns for 60% of its attack per second |
| Frostbound | every 7 s, with a hero near, it stops and a red circle (radius 300) marks a frost nova 1.3 s later: 2 times its attack and a 2.5 s slow |
| Arcane | every 6 s, with a hero within 800, it stops and a red line marks a beam at the nearest one (800 long), firing 1.2 s later for 2.5 times its attack |
| Enraged | below 35% life it grows and turns red: 50% more damage, attacks two thirds more often and moves 25% faster |

The first Frostbound or Arcane cast comes 2-5 s after the enemy appears. Minibosses and bosses never get an affix.

## Room events

From room 2 of a floor, Combat and Elite rooms can hold an event.

**During the fight** (one at most):

| Event | Chance | What happens |
|---|---|---|
| Treasure Goblin | 12% | 5 s into the fight a goblin appears in the middle of the arena (shouting "Full speed ahead!", with its name across the middle of the screen) and runs from you. It stands on a gold ring with its name and the seconds until it escapes over its head. Every 10% of its life you take off pays every hero 6 + 3 × floor gold. Killing it pays 40 + 20 × floor gold each and gives everyone a consumable pick after the clear. After 15 s it escapes. 10% of goblins are **golden** (50% more life): their kill gives a relic pick instead. The room isn't cleared while the goblin is still out. |
| Hermit's House | 10% | A house stands in the arena and every second enemy goes for it. If it still stands when the room is clear, the hermit teaches everyone an upgrade (an Upgrade Ability pick). |

**After the clear** (30% of the rooms without a fight event): something waits between the portals.
Stand at it (every player's hero, for 1.5 s) to use it, or ignore it and take a portal.

| Event | What happens |
|---|---|
| Cursed Chest | Everyone picks a relic, but the next fight room is **cursed** (the curse shows under the portal labels): either *Hardened* (enemies have 50% more life) or every enemy gets the same affix (Hasted, Shielded, Vampiric or Explosive). Minibosses and bosses are never cursed. |
| Blood Altar | Personal: each player may use it once. You lose 30% of your max life (it never kills) and click one of your relics at the top left to give it up; you get 2 random relics for it. Only shows when someone has a relic. |
| Champion's Banner | A champion steps in: built like an elite leader (two tiers stronger than the room's creeps, 4 times the life, 50% more damage, two affixes), in gold, with a name card and a life bar. Beat it and everyone picks a relic. |
| Horde Brazier | Up to 4 waves (5, 7, 9 and 11 enemies solo, stronger every second wave). Each cleared wave adds to the spoils: 100 gold, then 3 consumable picks, then an upgrade, then a relic. After a wave, stand at the brazier for the next one or at the chest to take the spoils. |

If the whole party falls against a champion or a horde, nobody dies: the enemies leave, everyone gets up and the
challenge's reward (all the spoils) is lost. Bots never use these; they only show when a person plays.

## The Shop

Between room 9 and the boss of every floor there is always a Shop. The merchant has a separate stock for each player, and each item can be bought once:

| Item | Price |
|---|---|
| 2 relics | 200 gold each |
| 2 consumables | 50 gold each |
| 1 skill upgrade (the only way to upgrade your ultimate) | 100 gold |

Bargain (Shard Shop) lowers the prices by 20% per rank. The window opens when you enter; select the merchant to open it again (with **Keep Hero Selected** on, your hero stays selected and clicking other units selects it again; the button sits where Patrol was, hotkey P, and turns it on and off).
Gold comes from Cash rewards, Fortune, Bounty, Lucky Chest and Greedy Idol, and is only spent here. It does not carry over to the next run.

## Voting on portals (co-op)

- Every active hero (alive and not downed) standing on a portal votes for it.
- If every active hero stands on the same portal for 1 second, it is taken at once (solo: stand on it for 1 second).
- Otherwise the first vote starts a **10 second** countdown; when it ends, the portal with the most votes wins (ties at random). If everyone steps off the portals, the countdown stops; the next vote starts it again.
- A hero standing on a portal when it appears only votes for it after stepping off once, so nobody walks into the next room by accident.

## Down and revive (co-op)

- A killing blow on a hero while another hero is still fighting puts that hero **down** instead: it lies in a green revive circle (radius 180), can't act and can't be hurt.
- Stand in the circle to revive: one ally takes 4 seconds; each extra ally adds 50% speed (up to twice as fast). An empty circle drains back to 0 over 8 seconds.
- Each hero can be revived **twice per fight**: with 60% life the first time, 30% the second. The next killing blow kills it until the room is cleared.
- Getting up gives 1 second of invulnerability.
- Clearing the room gets every downed and fallen hero back up with at least 50% life.
- The last hero standing is never downed: its killing blow kills it. When no hero is active, the run ends.
- Second Chance (Shard Shop) and Phoenix Feather (relic) save you before you would go down.

## Enemies and scaling

**Run progress.** Enemies start soft and grow every room. Progress counts rooms across floors (10 per floor).

| Room of the run | Enemy life | Enemy damage |
|---|---|---|
| Floor 1, room 1 | 211% | 136% |
| Floor 1, room 5 (first miniboss) | 325% | 228% |
| Floor 1, boss | 467% | 272% |
| Floor 2, boss | 1116% | 419% |
| Floor 3, boss | 2669% | 646% |
| Floor 4, miniboss | 9445% | 1414% |
| Floor 4, boss | 33418% | 3094% |
| Floor 5, boss | 418356% | 14824% |

After the first miniboss, life grows 7.5% and damage 3.6% per room, compounding. From floor 2 on every room adds another
1.5% life and 0.8% damage on top, and after the floor 3 boss it gets much steeper: every room adds another 18% life and
12% damage, also compounding. Creeps also step up one tier per floor
and once more after each miniboss (elites one tier higher still). Bosses have 5 times the life of their base unit on top.

## Difficulty

There are three difficulties. From the first room on, they multiply the life and damage of every enemy, miniboss and boss
(on top of everything in the scaling table) and the Shards cleared rooms pay:

| Difficulty | Unlocked by | Enemy life | Enemy damage | Shards |
|---|---|---|---|---|
| Normal | always | 0.6x, rising to 1x (see below) | 0.6x, rising to 1x | 1x |
| Medium | beating the **floor 2 boss** once | 1.2x | 1.04x | +25% |
| **Hard** | beating the **floor 3 boss** once (every floor theme cleared) | 1.8x | 1.28x | +50% |

**Normal eases the first floors.** Enemy life and damage start at 60% of the scaling table in the first room (about 40%
easier) and rise evenly every room until they reach the full table at the **floor 3 boss** (the dragon): about 66% at the
first miniboss, 72% at the floor 1 boss and 86% at the floor 2 boss. Medium and Hard don't ease.

Quick runs don't unlock anything; unlocking Hard also opens Medium. The **Difficulty** button on the hero pick steps through
the difficulties the clicking player has unlocked (Normal, Medium, Hard, back to Normal). The choice is for the whole party,
anyone with an unlock can change it, and it stays as set for the next runs of the game. Old Mossback's Ground Pound is Hard only.

**Room sizes (solo).** Combat rooms hold 2 + floor number + (room ÷ 4) enemies, up to 10. Elite rooms hold 1 + floor ÷ 2 + room ÷ 4 pack enemies (2-6) plus the leader.
Minibosses come with a few adds; bosses start alone and bring their own adds.

**Party size.** Rooms are tuned for one hero. Every extra hero (downed ones too) adds:

| Heroes | Enemies per room (cap) | Enemy life | Miniboss / boss life |
|---|---|---|---|
| 1 | 10 | 100% | 100% |
| 2 | 15 | 130% | 184% |
| 3 | 20 | 160% | 268% |
| 4 | 25 | 190% | 352% |
| 5 | 30 | 220% | 436% |
| 6 | 30 | 250% | 520% |

Enemy counts grow 50% per extra hero; enemy damage stays the same (every hero has their own life).

**Kill credit.** A kill counts for the last hitter and for every hero who dealt at least 20% of the party's damage to that enemy.
On-kill effects (relics, Lucky Chest) use it.

## Rewards per clear at a glance

| Room | Hero levels | Shards | Consumable picks | Other |
|---|---|---|---|---|
| Combat | +1 | 1 x floor | 25% chance of 1 | its portal reward |
| Elite | +2 | 2 x floor | 25% chance of 1 | its portal reward x2 |
| Miniboss | +2 | 5 x floor | 1 | a relic pick |
| Boss | - | 10 x floor | 2 | a relic pick, full heal |

Recovery (Shard Shop) heals you on every clear. A damage meter (top right) ranks the party by damage, healing and damage taken,
per room or per run, and shows a breakdown when you click a player. The in-game quest log (F9) explains how to show or hide it.
