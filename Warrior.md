## Job Abilities

### Overview

|  Level  | Name               |
| :-----: | ------------------ |
| **01**  | **Mighty Strikes** |
|   05    | Provoke            |
|   15    | Berserk            |
|   25    | Defender           |
|   35    | Warcry             |
|   45    | Aggressor          |
|   60    | Retaliation        |
| *Merit* | *Warrior's Charge* |
| *Merit* | *Tomahawk*         |

### Mighty Strikes

- Turns all melee attacks into critical hits.
- **Obtained:** Level 1
- **Recast Time:** 2:00:00
- **Duration:** 0:00:45
- **Enmity:**
  - **CE:** 1
  - **VE:** 300

### Provoke

- Goads an enemy into attacking you.
- **Recast Time:** 0:00:30
- **Duration:** 0:00:30
- **Enmity:**
  - **CE:** 1
  - **VE:** 1800

### Berserk

- Enhances attacks but weakens defense.
- **Recast Time:** 0:05:00 (Can be reduced to 00:04:10 using Merit Points)
- **Duration:** 0:03:00
- **Enmity:**
  - **CE:** 1
  - **VE:** 80
- **Notes:**
  - When active, the user's attack is increased by 25% and defense is decreased by 25%.

### Defender

- Enhances defense but weakens attacks.
- **Recast Time:** 0:03:00 (Can be reduced to 00:02:30 using Merit Points)
- **Duration:** 0:03:00
- **Enmity:**
  - **CE:** 1
  - **VE:** 80
- **Notes:**
  - When active, the user's defense is increased by 25% and attack is decreased by 25%.

### Warcry

- Enhances attacks of party members within area of effect.
- **Recast Time:** 00:05:00 (Can be reduced to 00:04:10 using Merit Points)
- **Duration:** 00:00:30
- **Enmity:**
  - **CE:** 1
  - **VE:** 300
- **Notes:**
  - This ability raises the attack of all party members within the area of effect by an amount dependent on the WAR's level. Warcry from a WAR37 (or /WAR37) gives +14/256 (+5.46875%) attack while Warcry from a WAR75 gives +23/256 (+8.984375%) attack.
  - Enmity added to the user varies depending on how many people the effect lands on. Adds an amount of enmity to the user equal to that of a Provoke should it land on all 6 party members.
  - Does not stack with Boost. Warcry will have no effect if Boost is active.

### Aggressor

- Enhances accuracy but impairs evasion.
- **Recast Time:** 00:05:00 (Can be reduced to 00:04:10 using Merit Points)
- **Duration:** 00:03:00
- **Enmity:**
  - **CE:** 1
  - **VE:** 80
- **Notes:**
  - When active, the user's accuracy is increased by 25 and evasion is decreased by 25.

### Retaliation

- Allows you to counterattack but reduces movement speed.
- **Recast Time:** 00:03:00
- **Duration:** 00:03:00
- **Enmity:**
  - **CE:** 1
  - **VE:** 80
- **Notes:**
  - Will only activate if a hit is taken (even from 0 damage) from the front with your weapon drawn.
  - All defensive job abilities and skills (except potentially Shield) must be exhausted before Retaliation will take effect, and Retaliation will not negate or otherwise affect damage taken.
  - Unlike Counter, you gain TP from both the Retaliation swing and the damage you take to trigger the swing.
  - Like Counter,
    - Retaliation depends on Accuracy; only retaliations that hit show up in the log (Exception: Perfect Dodge).
    - You can perform a critical hit on a retaliation, but it will not show a critical hit animation or give a different log message.
    - Additional effects such as HP drain from Drain Samba do not occur on retaliation.
    - Double Attack & Triple Attack can not occur on retaliation.
    - You cannot retaliate a Weapon Skill or Ranged Attack.
    - You can gain weapon skill ups from Retaliation attacks.

## Job Traits

|  Level  | Name             |
| :-----: | ---------------- |
|   10    | Defense Bonus    |
|   15    | Resist Virus     |
|   25    | Double Attack    |
|   30    | Attack Bonus     |
|   35    | Resist Virus II  |
|   55    | Resist Virus III |
|   70    | Resist Virus IV  |
| *Merit* | *Savagery*       |
| *Merit* | *Aggressive Aim* |

### Defense Bonus

Increases defense against physical attacks.

- **Tier I:** Defense +10

### Resist Virus

Increases resistance against viruses.

- **Tier I:** Resist +10
- **Tier II:** Resist +15
- **Tier III:** Resist +20
- **Tier IV:** Resist +25

### Double Attack

May double your attacks.

- **Tier I:** 10% activation rate.

### Attack Bonus

Improves power of physical attacks and ranged attacks.

- **Tier I:** Attack +10

## Merits

### Group 1

#### Berserk Recast

Each level decreases the recast time of Berserk by 00:00:10, to a minimum recast time of 00:04:10.

#### Defender Recast

Each level decreases the recast time of Defender by 00:00:06, to a minimum recast time of 00:02:30.

#### Warcry Recast

Each level decreases the recast time of Warcry by 00:00:10, to a minimum recast time of 00:04:10.

#### Aggressor Recast

Each level decreases the recast time of Aggressor by 00:00:10, to a minimum recast time of 00:04:10.

#### Double Attack Rate

Increases your chance of executing an extra attack in each melee round by 1% per level, to a maximum rate bonus of 5%.

### Group 2

#### Warrior's Charge

- Will double your next attack.
- **Recast Time:** 00:15:00 (-0:02:30 with each additional merit, reaching 00:05:00 once maxed)
- **Duration:** 00:01:00 or next attack.
- **Enmity:**
  - **CE:** 1
  - **VE:** 300
- **Notes:**
  - This job ability turns your next melee attack into a Double Attack, just as if the Warrior job trait Double Attack had been activated normally.
  - Stacks with weapon skills but seems to only affect the first hit.
  - Stacks with Mighty Strikes.
  - Stacks with Sneak Attack.

#### Tomahawk

- Expends a throwing tomahawk to inflict a special defense down effect on an enemy.
- **Recast Time:** 00:03:00
- **Duration:** 00:00:30 (+00:00:15 with each additional merit, reaching 00:01:30 once maxed)
- **Enmity:**
  - **CE:** 1
  - **VE:** 600
- **Notes:**
  - Consumes one Throwing Tomahawk per use.
  - "Special Defense Down" means that this ability will lower a mob's physical and magical damage resistance, should it have any. Examples of mobs to use this ability on: Slimes, Elementals, Skeletons, Jailer of Temperance, etc.
  - If the mob has no damage resistance, Tomahawk will have no effect on the mob. It has no effect on buffs that increase a mob's defense such as Protect or Cocoon.
  - Tomahawk has no effect on Stoneskin.

#### Savagery

Adds TP Bonus effect to Warcry. Each Merit upgrade increases the TP Bonus by 10.

#### Aggressive Aim

Adds ranged accuracy bonus to Aggressor. Each Merit upgrade increases the Ranged Accuracy Bonus by 4.

## Combat Skill Ratings

|    Skill     | Skill Ranking | Cap at Lv1 | Cap at Lv37 | Cap at Lv75 |
| :----------: | :-----------: | :--------: | :---------: | :---------: |
|  Great Axe   |      A+       |     6      |     114     |     276     |
|     Axe      |      A-       |     6      |     114     |     269     |
| Great Sword  |      B+       |     5      |     109     |     256     |
|    Scythe    |      B+       |     5      |     109     |     256     |
|    Staff     |       B       |     5      |     109     |     250     |
|    Sword     |       B       |     5      |     109     |     250     |
|   Polearm    |      B-       |     5      |     109     |     240     |
|     Club     |      B-       |     5      |     109     |     240     |
|    Dagger    |      B-       |     5      |     109     |     240     |
| Hand-to-Hand |       D       |     4      |     101     |     210     |
|   Archery    |       D       |     4      |     101     |     210     |
| Marksmanship |       D       |     4      |     101     |     210     |
|   Throwing   |       D       |     4      |     101     |     210     |
|    Shield    |      C+       |     5      |     105     |     230     |
|   Evasion    |       C       |     5      |     105     |     225     |
|   Parrying   |      C-       |     5      |     105     |     220     |