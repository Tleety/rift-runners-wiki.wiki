Heroes: [Wanderer](Heroes-Wanderer) · [Frostfire Magus](Heroes-Frostfire-Magus) · [Gravecaller](Heroes-Gravecaller) · [Blood Knight](Heroes-Blood-Knight) · [Ranger](Heroes-Ranger) · [Paladin](Heroes-Paladin)

# Paladin

<img src="images/btnheropaladin.png" width="64" alt="Paladin">

*Map version 1.6*

> A holy knight who keeps his allies standing.

His casts and hits build **Faith**; at full, his next skill's heal, shield, buff or debuff is doubled. His aura follows the build he has the most skills in. Every slot offers a Mercy (healing), a Valor (buffs for allies) and a Judgement (debuffs on enemies) skill.

| | |
|---|---|
| Starting life | 610 (about +40 per level) |
| Attack | Melee |
| Primary attribute | Strength |
| Availability | Free from the start |

## Resource and innate

**Faith** (0-100): every skill you cast gives 25, every auto attack hit 5. At full Faith your next skill's heal, shield, buff or debuff is doubled
(heals and shields twice as big, buffs, debuffs and stuns twice as long; Avatar's effect twice as strong; never its damage) and Faith empties.

<img src="images/pasbtndevotion.png" width="32" alt="Paladin's Aura"> **Paladin's Aura** (innate): an aura within 600 of you that follows
the build you have the most skills in (a tie goes to your newest skill). It starts with your first skill.

- **Mercy**: you and your allies inside heal 0.6% of their max life per second.
- **Valor**: you and your allies inside (and their minions) deal 8% more damage.
- **Judgement**: enemies inside take 8% more damage from the party.

## Builds

Every slot has a skill per build. The three share a move (a strike, a hammer slam, a charge, a shield, Avatar of Light) and its damage, and each has its own effect.
You can mix them freely; your aura follows whichever build you have most of.

| Slot | Mercy | Valor | Judgement |
|---|---|---|---|
| Q | <img src="images/btnholybolt.png" width="24" alt="Strike of Mercy"> Strike of Mercy | <img src="images/btninnerfire.png" width="24" alt="Strike of Valor"> Strike of Valor | <img src="images/btnstormhammer.png" width="24" alt="Strike of Judgement"> Strike of Judgement |
| W | <img src="images/btnheal.png" width="24" alt="Hammer of Mercy"> Hammer of Mercy | <img src="images/btnbloodlust.png" width="24" alt="Hammer of Valor"> Hammer of Valor | <img src="images/btnthunderclap.png" width="24" alt="Hammer of Judgement"> Hammer of Judgement |
| E | <img src="images/btnrejuvenation.png" width="24" alt="Charge of Mercy"> Charge of Mercy | <img src="images/btnwindwalkon.png" width="24" alt="Charge of Valor"> Charge of Valor | <img src="images/btnstormbolt.png" width="24" alt="Charge of Judgement"> Charge of Judgement |
| D | <img src="images/btndivineintervention.png" width="24" alt="Shield of Mercy"> Shield of Mercy | <img src="images/btndefend.png" width="24" alt="Shield of Valor"> Shield of Valor | <img src="images/btntaunt.png" width="24" alt="Shield of Judgement"> Shield of Judgement |
| R | <img src="images/btnresurrection.png" width="24" alt="Avatar of Mercy"> Avatar of Mercy | <img src="images/btnavatar.png" width="24" alt="Avatar of Valor"> Avatar of Valor | <img src="images/btnstarfall.png" width="24" alt="Avatar of Judgement"> Avatar of Judgement |

- **Mercy** heals. A single heal goes to whoever has the lower share of life: you or the closest ally within 900 (solo: always you).
  Area heals reach you and every ally in the area.
- **Valor** buffs. A single buff goes to the closest ally within 900, or to you when no ally is near.
- **Judgement** debuffs enemies. **Judged** enemies take more damage from everyone.

## Skills

Numbers written as **a→b** are the skill at level 1 → level 10. Regular skills have 10 levels, ultimates 3. At levels 3 and 6 (ultimates: 2 and 3) you pick an upgrade path instead of bigger numbers, so level 10 has eight steps of growth. Ultimate numbers never grow: their levels are all path picks.

**Masteries.** Every second-level path of a regular skill has a mastery: at level 10 that path gets a bigger version of itself (listed under it). A skill's button border shows its progress: bronze with its first path, silver with its second, gold once mastered.

**Judged** enemies take more damage from everyone. **Weakened** enemies deal 25% less damage (unless a path says otherwise). Damage cuts from different Paladin effects don't add up: the biggest one counts.

### Q - Light

#### Strike of Mercy

<img src="images/btnholybolt.png" width="40" alt="Strike of Mercy"> *Mercy · cooldown 4.75→4.36 s, range 250*

Strike an enemy with holy light for 40→126 damage, and heal whoever has the lower share of life, you or the closest ally within 900, for 32→101.

Upgrade paths (pick one at level 3, then one of its two at level 6):

- **Radiance**: The heal also reaches every other ally within 300 of the healed one, for 50% of it.
  - **Halo**: Everyone it heals takes 20% less damage for 3 seconds.
    - **Mastery** (level 10): They take 35% less damage.
  - **Mending Light**: Everyone it heals is healed 50% of it again over 4 seconds.
    - **Mastery** (level 10): They are healed 100% of it again.
- **Smite**: Deals 50% more damage.
  - **Absolution**: A kill resets its cooldown.
    - **Mastery** (level 10): A kill also gives 25 Faith.
  - **Lay on Hands**: The heal is doubled on a hero below 40% life.
    - **Mastery** (level 10): Doubled on a hero below 60% life.

#### Strike of Valor

<img src="images/btninnerfire.png" width="40" alt="Strike of Valor"> *Valor · cooldown 4.75→4.36 s, range 250*

Strike an enemy with holy light for 40→126 damage and rally the closest ally within 900 (or yourself, with no ally near): they attack 30% faster for 4→4.8 seconds.

Upgrade paths (pick one at level 3, then one of its two at level 6):

- **Rally**: The hero it buffs also deals 15% more damage for the same time.
  - **Shared Glory**: The buff also goes to you.
    - **Mastery** (level 10): The buff also goes to every ally within 500 of you.
  - **Battle Cry**: The buff lasts 2 seconds longer.
    - **Mastery** (level 10): The buff lasts 4 seconds longer.
- **Swift Justice**: Its cooldown is 30% shorter.
  - **Twin Strike**: It also hits the closest other enemy within 300 of the target.
    - **Mastery** (level 10): It also hits the 3 closest other enemies.
  - **Zeal**: Each cast gives 10 more Faith.
    - **Mastery** (level 10): Each cast gives 20 more Faith.

#### Strike of Judgement

<img src="images/btnstormhammer.png" width="40" alt="Strike of Judgement"> *Judgement · cooldown 4.75→4.36 s, range 250*

Strike an enemy with holy light for 40→126 damage and pass judgement on it: for 4→4.8 seconds it is Judged and takes 15% more damage from everyone.

Upgrade paths (pick one at level 3, then one of its two at level 6):

- **Condemn**: Its Judged enemies take 25% more damage instead of 15%.
  - **Sentence**: Hitting an enemy that is already Judged deals 50% more damage.
    - **Mastery** (level 10): Deals 100% more damage.
  - **Verdict**: When an enemy it Judged dies, the Judgement jumps to the closest enemy within 500.
    - **Mastery** (level 10): The Judgement jumps to the 2 closest enemies.
- **Denounce**: Also Judges every enemy within 250 of the target.
  - **Expose**: Enemies it Judges also deal 25% less damage for the same time.
    - **Mastery** (level 10): Its Judgement lasts twice as long.
  - **Inquisition**: You deal 5% more damage for every Judged enemy within 600 of you (up to 5).
    - **Mastery** (level 10): You deal 8% more damage per Judged enemy.

### W - Heavy

#### Hammer of Mercy

<img src="images/btnheal.png" width="40" alt="Hammer of Mercy"> *Mercy · cooldown 9.5→8.7 s*

Slam the ground with a burst of holy light: enemies within 300 take 60→190 damage, and you and every ally within 500 are healed for 45→135.

Upgrade paths (pick one at level 3, then one of its two at level 6):

- **Blessed Ground**: Leaves holy ground within 300 for 4 seconds that heals allies on it 3% of their max life per second.
  - **Sanctuary**: Allies on the holy ground take 20% less damage.
    - **Mastery** (level 10): Allies on it take 35% less damage.
  - **Wide Blessing**: The holy ground is 50% bigger and lasts 6 seconds.
    - **Mastery** (level 10): The holy ground is twice as big and lasts 8 seconds.
- **Shockwave**: Hits enemies within 450.
  - **Healing Echo**: Heals 10% more for every enemy hit (up to 5).
    - **Mastery** (level 10): Heals 20% more per enemy hit.
  - **Repel**: Knocks enemies hit 150 away (not bosses).
    - **Mastery** (level 10): Knocks them 300 away.

#### Hammer of Valor

<img src="images/btnbloodlust.png" width="40" alt="Hammer of Valor"> *Valor · cooldown 9.5→8.7 s*

Slam the ground with a war cry, dealing 60→190 damage to enemies within 300. You and every ally within 500 deal 20% more damage for 4.5→5.3 seconds (their minions too).

Upgrade paths (pick one at level 3, then one of its two at level 6):

- **War Banner**: Plants a banner for 6 seconds: you and allies within 400 of it keep the damage buff.
  - **Hold the Line**: Allies at the banner also take 15% less damage.
    - **Mastery** (level 10): Allies at the banner take 30% less damage.
  - **Standard Bearer**: The banner lasts 10 seconds.
    - **Mastery** (level 10): The banner lasts 15 seconds.
- **Battle Hymn**: The buff also gives 30% attack speed.
  - **Crescendo**: Every enemy hit makes the buffs last 1 second longer (up to 5).
    - **Mastery** (level 10): Up to 10 seconds longer.
  - **Righteous Fury**: The damage buff is 30% instead of 20%.
    - **Mastery** (level 10): The damage buff is 40%.

#### Hammer of Judgement

<img src="images/btnthunderclap.png" width="40" alt="Hammer of Judgement"> *Judgement · cooldown 9.5→8.7 s*

Bring the hammer down on the enemies within 300, dealing 60→190 damage and weakening them: they deal 25% less damage for 3.5→4.3 seconds.

Upgrade paths (pick one at level 3, then one of its two at level 6):

- **Aftershock**: Slams again 1 second later for 50% damage.
  - **Tremor**: The aftershock stuns enemies for 0.5 seconds (not bosses).
    - **Mastery** (level 10): The aftershock stuns for 1 second.
  - **Quake**: Slams twice more instead of once.
    - **Mastery** (level 10): Slams 3 more times.
- **Brand**: Enemies hit are also Judged (15%) for the same time.
  - **Shame**: Its weakened enemies deal 40% less damage instead of 25%.
    - **Mastery** (level 10): Its weakened enemies deal 55% less damage.
  - **Gather**: First pulls enemies within 500 to you (not bosses).
    - **Mastery** (level 10): Pulls enemies within 700.

### E - Movement

#### Charge of Mercy

<img src="images/btnrejuvenation.png" width="40" alt="Charge of Mercy"> *Mercy · cooldown 11.5→10.7 s, instant*

Rush up to 700 toward the target point to someone's aid. Enemies within 220 of where you land take 40→126 damage, and whoever has the lower share of life, you or the closest ally within 900, is healed for 35→104.

Upgrade paths (pick one at level 3, then one of its two at level 6):

- **Path of Light**: Also heals every ally within 300 of the line you charged along, for the same amount.
  - **Guardian**: Everyone it heals also gets a shield for 50% of the heal for 4 seconds.
    - **Mastery** (level 10): The shield is 100% of the heal.
  - **Swift Mercy**: Its cooldown is 30% shorter.
    - **Mastery** (level 10): Its cooldown is 50% shorter.
- **Second Blessing**: The heal comes again 2 seconds later.
  - **Intercept**: The healed hero takes 30% less damage for 3 seconds.
    - **Mastery** (level 10): The healed hero takes 50% less damage.
  - **Selfless**: When it heals an ally, you are healed for 50% of it too.
    - **Mastery** (level 10): You are healed for all of it.

#### Charge of Valor

<img src="images/btnwindwalkon.png" width="40" alt="Charge of Valor"> *Valor · cooldown 11.5→10.7 s, instant*

Lead the charge up to 700 toward the target point, dealing 40→126 damage to enemies within 220 of where you land. You and every ally within 500 of you there get +100 movement speed for 2.8→3.3 seconds.

Upgrade paths (pick one at level 3, then one of its two at level 6):

- **Trample**: Enemies along the charge take its damage too.
  - **Overrun**: Enemies along the charge are knocked 150 aside (not bosses).
    - **Mastery** (level 10): Knocks them 300 aside.
  - **Momentum**: The charge deals 100% more damage.
    - **Mastery** (level 10): The charge deals 200% more damage.
- **Rallying Charge**: The heroes also get 30% attack speed for the same time.
  - **Vanguard**: They also take 20% less damage for the same time.
    - **Mastery** (level 10): They take 35% less damage.
  - **Warpath**: Its buffs last 2 times as long.
    - **Mastery** (level 10): Its buffs last 3 times as long.

#### Charge of Judgement

<img src="images/btnstormbolt.png" width="40" alt="Charge of Judgement"> *Judgement · cooldown 11.5→10.7 s, instant*

Crash down up to 700 toward the target point: enemies within 220 of where you land take 40→126 damage and are stunned for 0.8→1 second. Bosses aren't stunned; they are Judged for 3 seconds instead (15% more damage taken).

Upgrade paths (pick one at level 3, then one of its two at level 6):

- **Impact**: Hits enemies within 350 of where you land.
  - **Crater**: Enemies hit are weakened (deal 25% less damage) for 3 seconds.
    - **Mastery** (level 10): They are weakened for 6 seconds.
  - **Pull In**: Enemies within 500 are pulled to you as you land (not bosses).
    - **Mastery** (level 10): Pulls enemies within 700.
- **Pursuit**: Enemies hit are also Judged (15%) for 4 seconds.
  - **Execution**: Enemies hit below 25% life take 3 times the damage.
    - **Mastery** (level 10): Enemies below 35% life take 3 times the damage.
  - **Relentless**: If it hits a Judged enemy, its cooldown is halved.
    - **Mastery** (level 10): If it hits a Judged enemy, its cooldown resets.

### D - Defense

#### Shield of Mercy

<img src="images/btndivineintervention.png" width="40" alt="Shield of Mercy"> *Mercy · cooldown 17→15.4 s, instant*

Wrap yourself in a shield for 20%→49% of your max life for 5 seconds. When it ends, it breaks into healing light: you and every ally within 500 are healed for what is left of it, at least 40% of its full size.

Upgrade paths (pick one at level 3, then one of its two at level 6):

- **Prayer**: The heal when it ends is 50% bigger.
  - **Martyr**: While it holds, 25% of the damage allies within 500 of you take goes to your shield instead.
    - **Mastery** (level 10): 40% of their damage goes to your shield.
  - **Renewal**: Everyone it heals is healed 50% of it again over 4 seconds.
    - **Mastery** (level 10): They are healed 100% of it again.
- **Bastion**: The shield is 50% bigger.
  - **Holy Bulwark**: The shield lasts 8 seconds.
    - **Mastery** (level 10): The shield lasts 12 seconds.
  - **Devout**: Its cooldown is 25% shorter.
    - **Mastery** (level 10): Its cooldown is 40% shorter.

#### Shield of Valor

<img src="images/btndefend.png" width="40" alt="Shield of Valor"> *Valor · cooldown 17→15.4 s, instant*

Shield yourself and the closest ally within 900 for 20%→49% of your max life each, for 5 seconds. With no ally near, your own shield is twice as big.

Upgrade paths (pick one at level 3, then one of its two at level 6):

- **Linked Shields**: The copy goes to every ally within 600 instead of the closest one.
  - **Steadfast**: Heroes with its shield deal 15% more damage while it holds.
    - **Mastery** (level 10): They deal 30% more damage.
  - **Reinforce**: Its shields are 30% bigger.
    - **Mastery** (level 10): Its shields are 60% bigger.
- **Bulwark of Valor**: Its shields last 8 seconds.
  - **Retaliate**: Enemies that hit its shields take 30% of the damage absorbed.
    - **Mastery** (level 10): Attackers take 60% of the damage absorbed.
  - **Quick Guard**: Its cooldown is 25% shorter.
    - **Mastery** (level 10): Its cooldown is 40% shorter.

#### Shield of Judgement

<img src="images/btntaunt.png" width="40" alt="Shield of Judgement"> *Judgement · cooldown 17→15.4 s, instant*

Raise your shield and call out the enemies within 500: they attack you for 2.2→2.5 seconds (not bosses), and the shield absorbs 20%→49% of your max life for 5 seconds.

Upgrade paths (pick one at level 3, then one of its two at level 6):

- **Retribution**: When it ends, enemies within 400 take the damage it absorbed.
  - **Wrath**: That damage is 50% bigger.
    - **Mastery** (level 10): That damage is 100% bigger.
  - **Penance**: Enemies it hits are Judged (15%) for 4 seconds.
    - **Mastery** (level 10): They are Judged for 8 seconds.
- **Provoke**: Taunts enemies within 700.
  - **Defiance**: You take 20% less damage while the taunt lasts.
    - **Mastery** (level 10): You take 35% less damage.
  - **Challenge**: Taunted enemies deal 25% less damage.
    - **Mastery** (level 10): Taunted enemies are also Judged (15%).

### R - Ultimate

#### Avatar of Mercy

<img src="images/btnresurrection.png" width="40" alt="Avatar of Mercy"> *Mercy · cooldown 52.5 s*

Become an avatar of mercy for 10 seconds: you grow, your aura reaches 1100 and is twice as strong, and each of your hits heals you and every ally in it for 3% of their max life (at most every 0.5 seconds).

Upgrade paths (pick one at level 2, then one of its two at level 3):

- **Choir**: Heal pulses can come every 0.25 seconds.
  - **Hymn**: Pulses also shield for 50% of the heal for 4 seconds.
  - **Saint**: Lasts 4 seconds longer.
- **Beacon**: Each pulse also heals the party hero lowest on life, anywhere, for the same amount.
  - **Divine Favor**: Your Faith fills when it starts.
  - **Devotion**: Each pulse gives 5 Faith.

#### Avatar of Valor

<img src="images/btnavatar.png" width="40" alt="Avatar of Valor"> *Valor · cooldown 52.5 s*

Become an avatar of valor for 10 seconds: you grow, your aura reaches 1100 and is twice as strong, and you and every ally in it attack 35% faster.

Upgrade paths (pick one at level 2, then one of its two at level 3):

- **Crusade**: You and allies in your aura also deal 15% more damage.
  - **Unstoppable**: You and allies in your aura get +100 movement speed.
  - **Glorious**: Lasts 4 seconds longer.
- **Herald**: Your attacks also hit enemies within 200 of the target for 40% of the hit.
  - **Wide Swings**: Those hits reach 350.
  - **Zealot**: Each of your attack hits gives 5 more Faith.

#### Avatar of Judgement

<img src="images/btnstarfall.png" width="40" alt="Avatar of Judgement"> *Judgement · cooldown 52.5 s*

Become an avatar of judgement for 10 seconds: you grow, your aura reaches 1100 and is twice as strong, and enemies in it burn for 30 damage per second and take 10% more damage from everyone.

Upgrade paths (pick one at level 2, then one of its two at level 3):

- **Pyre**: The burn is 50% stronger.
  - **Purge**: Enemies that die in your aura explode for 10% of their max life to enemies within 300.
  - **Immolate**: Lasts 4 seconds longer.
- **Doom**: Enemies in your aura take 20% more damage instead of 10%.
  - **Final Verdict**: When it ends, enemies in your aura are stunned for 1.5 seconds; bosses are weakened for 4 instead.
  - **Wither**: Enemies in your aura deal 25% less damage.

## Tips

- Keep Faith in mind: a full bar turns your next heal, shield or stun into a big one. Save it for when it counts.
- Your aura is short (600), so fight close to your allies, especially as Mercy or Valor.
- Shield of Judgement pulls enemies off a hurt ally; Hammer of Judgement makes the next wave of hits hurt less.
- His 15 own relics are on the [Relics](Relics) page.
