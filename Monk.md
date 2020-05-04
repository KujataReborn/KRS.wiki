## Abilities

### Overview

|  Level  |        Name        |
| :-----: | :----------------: |
| **01**  | **Hundred Fists**  |
|   05    |       Boost        |
|   15    |       Dodge        |
|   25    |       Focus        |
|   35    |       Chakra       |
|   41    |     Chi Blast      |
|   45    |   Counterstance    |
|   65    |      Footwork      |
| *Merit* |      *Mantra*      |
| *Merit* | *Formless Strikes* |

### Hundred Fists

- Speeds up attacks.
- **Recast Time:** 02:00:00
- **Duration:** 00:00:45
- **Enmity:**
  - **CE:** 1
  - **VE:** 300
- **Notes:**
  - Upon usage, character's melee attack delay is greatly reduced, similar to a massive Haste effect. The effect does not kick in until the next melee strike is made, as attack delay is calculated immediately following each attack round.
  - Gives the effect of 74% haste, not affected by magical hastes (i.e. marches, haste spell) and also not affected by gear haste.
  - Usage of any job abilities, magic, or weapon skills normally adds a small amount of delay toward your next attack. This added delay is not reduced by Hundred Fists, meaning that repeated use of any of these while Hundred Fists is active might actually serve to greatly slow down the damage you can inflict.

### Boost

- Enhances user's next attack.
- **Recast Time:** 00:00:15
- **Duration:** 00:03:00
- **Enmity:**
  - **CE:** 1
  - **VE:** 300
- **Notes:**
  - Upon usage, character's attack is raised by 12.5%.
  - Boosting multiple times without attacking will further increase attack.
  - Directly increases the damage output of Chi Blast.
  - Wears off upon next attack, or when user speaks to a NPC.
  - Does not wear when the user counters an attack.
  - Usage while engaged in combat will slightly delay the user's next attack.
  - If no attack is made within three minutes of a user's first Boost, the entire effect wears off.

### Dodge

- Enhances user's evasion.
- **Recast Time:** 00:05:00
- **Duration:** 00:02:00
- **Enmity:**

  - **CE:** 1
  - **VE:** 300
- **Notes:**
  - Upon usage, character's evasion stat is raised 20 points.

### Focus

- Enhances accuracy and critical hit rate.
- **Recast Time:** 00:05:00
- **Duration:** 00:02:00
- **Enmity:**

  - **CE:** 1
  - **VE:** 300
- **Notes:**
  - Upon usage, character's accuracy stat is raised 20 points.

### Chakra

- Cures certain status effects and restores a small amount of HP to user.
- **Recast Time:** 00:05:00

- **Enmity:**
  - **CE:** 1
  - **VE:** 300
- **Notes:**
  - Restores an amount of HP to user equal to twice the character's VIT, and removes poison and blind, but not flash.

### Chi Blast

- Releases Chi to attack an enemy.
- **Recast Time:** 00:03:00
- **Enmity:** - D -
- **Notes:**
  - Chi Blast cannot miss, but Stoneskin will absorb it.
  - This ability does not cause user or target to gain any TP.
  - The damage output of Chi Blast is greatly affected by the MND stat.
  - The damage output of Chi Blast is greatly affected by the number of times a character uses the Boost ability prior to activation.
  - The generally accepted damage formula for Chi Blast is as follows:
    - **DMG** = floor( floor( **MND** × **Rand** ) × ( **#Boost** × **BoostIncrease%** + 1 ) )
    - **MND** is the player's MND stat
    - **Rand** is a game determined number between 0.5 to 1.0, represented to least to 10-bit precision
    - **#Boost** is the number of times the player has boosted
    - **BoostIncrease%** is the percentage increase in Chi Blast damage given by each Boost usage. This is always 4 times the percentage increase in Attack given by Boost, so without any enhancing gear Boost will give +12.5% Attack and +50% BoostIncrease%.

### Counterstance

- Increases chance to counter but lowers defense.
- **Recast Time:** 00:05:00
- **Duration:** 00:05:00
- **Enmity:**
  - **CE:** 1
  - **VE:** 900
- **Notes:**
  - Increase counter chance rating by 45%.
  - Equation for calculating Def based on VIT after using Counterstance is VIT/2 + 1.

### Footwork

- Makes kicks your primary mode of attack.
- **Recast Time:** 00:05:00
- **Duration:** 00:05:00
- **Enmity:**
  - **CE:** 1
  - **VE:** 80
- **Notes:**
  - In exchange for a penalty to attack delay, the monk receives an increase to damage and attack power, as well as a bonus to the amount of TP gained per kick. The monk must have a Hand-to-Hand weapon equipped to receive these bonuses.
  - Basic Information:
    - Footwork Adds 18 DMG to the base damage of your kicks.
    - An attack bonus of 100/1024 (slightly under 10%) is granted
    - Delay is modified by Haste spells and Haste equipment, but Hand-to-Hand Weapon delay has no impact on base delay.
    - During Weapon Skills, you will receive full TP return for the first two hits, any additional hits will return 1.0% TP.
    - The Weaponskills Dragon Kick and Tornado Kick will use the DMG rating set by Footwork, plus any equipment which boosts the DMG rating of Kick Attacks.
  - Additional Information:
    - Using Jump or High Jump whilst Footwork is active will result in a 2-Hit Hand-to-Hand based Jump.
      - The damage of this is calculated using the DMG rating of your Hand-to-Hand weapon, not Footwork.
      - The TP return of hits inside of Jump or High Jump are calculated based on your Footwork TP return.
      - EG: a 75MNK/37DRG using Jump would get 26.0% TP return (13.0 x 2).
    - Zanshin can activate during Footwork.
      - The TP return and DMG rating of Zanshin hits during Footwork are based on your Hand-to-Hand weapon.
    - Treats your base TP as 6.4%, such that mobs receive a base 9.4% per kick. At the 20% Subtle Blow Monk has from 60-75, mobs only earn 7.5% TP.
    - Counter can activate during Footwork.
      - The normal Counter animation is used.
      - Counter during Footwork uses the DMG rating of your Hand-to-Hand weapon.
    - Guard can activate and skill up during Footwork.
      - The normal Guard animation is used.
    - Hundred Fists can be used during Footwork.
      - During Hundred Fists, the effect of Footwork is not applied, although the status will remain.
      - Any effects granted by Footwork, be it from the ability itself, or Latent and Hidden Effects that are triggered by Footwork will not be applied during Hundred Fists.
    - Kick Attacks and Double Attack can activate during Footwork.
      - When Kick Attacks or Double Attack procs during Footwork, you will perform one Footwork kick, then a secondary Kick Attacks/Double Attack kick.
      - Equipment that increases Kick Attack Rate or Double Attack Rate will increase the proc rate in the same manner as when Footwork is not active.
    - Hand-to-Hand Trials weapons which occasionally attack 2 to 3 times will NOT translate to feet resulting in kicking 2 to 3 times per attack round. Kicks under the effect of Footwork max out at 2 kicks per round.
    - Zoning and KO causes Footwork to be lost.

## Traits

### Overview

|  Level  |       Name       |
| :-----: | :--------------: |
|   01    |   Martial Arts   |
|   05    |   Subtle Blow    |
|   10    |     Counter      |
|   15    |   Max HP Boost   |
|   16    | Martial Arts II  |
|   25    |  Subtle Blow II  |
|   31    | Martial Arts III |
|   35    | Max HP Boost II  |
|   45    | Subtle Blow III  |
|   46    | Martial Arts IV  |
|   51    |   Kick Attacks   |
|   55    | Max HP Boost III |
|   61    |  Martial Arts V  |
|   65    |  Subtle Blow IV  |
|   70    | Max HP Boost IV  |
|   71    | Kick Attacks II  |
|   75    | Martial Arts VI  |
| *Merit* |   *Invigorate*   |
| *Merit* |    *Penance*     |

### Martial Arts

Speeds up Hand-to-Hand attacks.

- Base Hand-to-hand delay without this trait is set at 480.
- **Tier I:** Lowers base Hand-to-Hand delay to 400.
- **Tier II:** Lowers base Hand-to-Hand delay to 380.
- **Tier III:** Lowers base Hand-to-Hand delay to 360.
- **Tier IV:** Lowers base Hand-to-Hand delay to 340.
- **Tier V: **Lowers base Hand-to-Hand delay to 320.
- **Tier VI:** Lowers base Hand-to-Hand delay to 300.

### Subtle Blow

Reduces amount of TP gained by enemies when striking them.

- **Tier I: **TP Reduction -5%
- **Tier II:** TP Reduction -10%
- **Tier III: **TP Reduction -15%
- **Tier IV:** TP Reduction -20%

### Counter

May cancel target's attack with an attack of your own.

- **Tier I:** Counter rate 8%

### Max HP Boost

Increases your maximum HP.

- **Tier I:** Max HP +30
- **Tier II:** Max HP +60
- **Tier III:**  Max HP +120
- **Tier IV:**  Max HP +180

### Kick Attacks

Occasionally adds kick attacks.

- **Tier I:** Kick rate 10%
- **Tier II:** Kick rate 12%

## Merits

### Group 1

#### Focus Recast

Each level of this enhancement decreases the recast time of Focus by 00:00:10, to a minimum recast time of 00:04:10.

#### Dodge Recast

Each level of this enhancement decreases the recast time of Dodge by 00:00:10 seconds, to a minimum recast time of 00:04:10.

#### Chakra Recast

Each level of this enhancement decreases the recast time of Chakra by 00:00:10 seconds, to a minimum recast time of 00:04:10.

#### Counter Rate

Each level of this enhancement increases the frequency of countering an attack by 1%, to a maximum bonus of Counter +5%.

#### Kick Attack Rate

Each level of this enhancement increases the frequency of making Kick Attacks by 1%, to a maximum bonus of Kick Attacks +5%.

### Group 2

#### Mantra

- Increases the maximum HP of party members within area of effect.
- **Recast Time:** 00:10:00
- **Duration:** 00:03:00
- **Enmity:**

  - **CE:** 1
  - **VE:** 60
- **Notes:**
  - The increase is based on the HP of the player who receives the effect, not the Monk's.
  - Each additional Merit upgrade increases Hit Points by another 4%, for a total of 20% at the 5 upgrade cap.
  - Mantra overwrites other Max HP boosts such as Body Boost and Giant's Drink.
  - Treats +HP gear as base HP and ignores +HP% gear.

#### Formless Strikes

- While in effect, melee attacks will not be considered physical damage. No effect on weapon skills.
- **Recast Time:** 00:10:00
- **Duration:** 00:03:00
- **Enmity:**
  - **CE:** 1
  - **VE:** 300
- **Notes:**
  - Each additional Merit upgrade of this ability increases its effect by 5%.
  - Attacks with Formless Strikes active are less powerful than physical attacks, but are not affected by physical and/or blunt resistance. Damage through physical-immune statuses such as Invincible is also possible.
  - Attacks are considered non-elemental magical damage instead of Physical damage.
  - Formless Strikes attacks still give the user and the enemy normal TP.
  - Attacks can be "resisted" and deal reduced damage, an effect likely determined by the opponent-player level difference.
  - This ability is unaffected by the Magic Attack Bonus trait.
  - This ability is incapable of being used as a magic burst.
  - Attacks will give enmity as normal.

#### Invigorate

Adds a Regen effect when using Chakra. The Regen granted is 10 Hit Points/tick lasting for 00:00:20, with each Merit upgrade increasing the duration of Regen by 00:00:24 seconds (80HP), to a total of 400 HP over the course of 00:02:00.

#### Penances

Adds an effect to Chi Blast that inhibits an enemy's TP accumulation, reducing TP gain from hitting or being hit by 25%. This trait lasts for 00:00:20, with each additional Merit upgrade increases the effect's duration by 00:00:20, to a total of 00:01:40.

## Skills

|    Skill     | Skill Ranking | Cap at Level 1 | Cap at Level 37 | Cap at Level 75 |
| :----------: | :-----------: | :------------: | :-------------: | :-------------: |
| Hand-to-Hand |      A+       |       6        |       114       |       276       |
|    Staff     |       B       |       5        |       109       |       250       |
|     Club     |      C+       |       5        |       105       |       230       |
|   Throwing   |       E       |       4        |       94        |       200       |
|    Guard     |      A-       |       6        |       114       |       269       |
|   Evasion    |      B+       |       5        |       109       |       256       |
|   Parrying   |       E       |       4        |       94        |       200       |