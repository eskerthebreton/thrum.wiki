**Previous:** [Combat and Utility Arts](Combat-and-Utility-Arts) | **Next:** [Basic Combat Abilities](Basic-Combat-Abilities) |
----------------------------------|-----------------------------:|

<figure>
<img style="display: block; text-align: center" src="https://images.metmuseum.org/CRDImages/dp/original/DP875888.jpg" width=100%></img>  
</figure>

## Rounds and Turns

Combat is divided into **Rounds**, in which each character (PC and NPC) participating in the combat (that round) takes a **Turn**. When a combatant enters the fight, they make a REF roll (rolling 2d6 and adding their REF modifier). This total determines their **Initiative**. 

Turns within a round take place in descending order of initiative. This order remains the same round after round unless a character elects to **Delay** their turn. A player (or the GM) can choose to delay acting in a round until a specified point in the initiative order. If they do, their turns take place at that later position for the rest of the combat. This can only be done once per round, so if for instance Bob rolled the highest initiative total, and elects to delay their turn until after Alice, Alice could choose in turn to delay her turn until after Bob, but at that point Bob would have to act (he cannot delay again).

At the start of combat a special **Round Zero** occurs, in which characters take no actions, but on their turn can position themselves within the **Deployment Zone** designated by the GM, and enter a **Stance** (see Action Economy).

### The Structure of a Turn

On a normal turn (i.e., after the setup round), a character can **Move**, **Act**, and take a **Stance**, in that order. Once a character stops moving to take an action, they cannot continue moving afterwards unless their action tells them they can. Following the resolution of their action, they can choose to remain in their current stance or switch to a different one. All characters have access to several **Basic Actions** and **Basic Stances**, in addition to those granted by abilities they choose during character creation and leveling up.


<figure>
<img style="display: block; text-align: center" src="https://images.metmuseum.org/CRDImages/as/original/DP136957.jpg" width=70%></img>  
</figure>

## Movement and the Grid

Combat takes place on a square grid. Movement is measured in **squares**, and orthogonal and diagonal steps count the same (1 square each).

### Range 

A square counts as **adjacent** to another square if it is one step away (i.e., each square has 8 adjacent squares surrouding it). The distance between two squares is equal to the movement that would be needed to travel from one square to the other when moving unhampered. This produces a simple rule: The disttance between any two squares is always the longer of the two of the horizontal and vertical separation between them: if a square is 7 squares to the "west" and 4 squares to the "north", it is 7 squares away, because the shortest path to it requires 7 steps. A target is valid for an ability with Range X if the distance between them is X or less.

### Areas of Effect

When something targets an area, its area of effect is either listed as **Area X** or as an **Aura X** (where X is an integer). An **Area X** consists of a square on the grid which is X unit squares on a side. So, an Area 2 is a 2x2 square, Area 3 is a 3x3, and so on. The area must have at least one of its spaces within the range of the ability that places it.

An **Aura X** area consists of all squares at a distance X or less from the ability user and remains centered on the target even if they move. So, an Aura 1 effect impacts a 3x3 square centered on the source, an Aura 2 effect impacts a 5x5 square, etc.

### Elevation, Difficult Terrain, and Cover

#### Elevation 

The default is that map squares are at Elevation 0. Squares that are higher or lower are labeled in discrete increments above or below this baseline, (+1, +2, -1, -2, etc). Characters can ascend or descend one elevation level as part of moving to an adjacent square. For each increment beyond the first, it costs +1 square of movement to ascend or descend. Characters wishing to descend to an adjacent square which is 2 or more elevations below without expending extra movement may make an END or REF roll, contested by the environment rolling with a bonus equal to the difference in elevation. On a success they land on the lower terrain with no adverse effect. On a fail they are **+1 Slowed**.

#### Difficult Terrain

Moving into a space designated as **Difficult Terrain** costs +1 square of movement.

#### Cover

Characters adjacent to terrain which is +2 or more levels of elevation higher than their space have **Cover** against Physical Attacks originating from spaces on the opposite side of and at a lower elevation level than the source of cover. To determine whether cover applies, draw a line perpendicular to the one connecting the target and the adjacent source of cover (whether cardinal or diagonal). If the attacker is on the opposite side of the line, then cover applies. For example, if the target is directly to the right of the higher ground, then they would have cover from attacks originating anywhere to the left of the vertical line squares containing the higher terrain. If the target is directly adjacent down and to the right, the dividing diagonal would run through higher terrain from the lower left to the upper right.

Attackers targeting a character who has **Cover** roll at +1 Bane.

## Action Types and Properties

### Physical and Mental Attacks

When a character is targeted by an ability with the Attack type, they always have the chance to defend themselves using either a standard defensive roll (their choice of **Resilience** or **Evasion** for Physical Attacks, or **Resolve** for Mental Attacks), or an ability that provides an alternative defensive option. This is the only time characters act outside their turn, unless their current stance has a **Triggered Effect** that can occur outside their turn.

### Overexert

Some abilities allow the ability user to voluntarily take **Stress** in order to increase the impact of the ability. The additional effects or enhanced effects are tagged with **Overexert** in the ability description.

### Terrain Effects and Buffs

Some abilities create **Terrain Effects**, which are areas that exert an ongoing influence on characters in or passing through them but do not directly target characters. A particular character can only have one Terrain Effect in place at a time: if they create a new one any previously placed Terrain Effects disappear.

Other abilities are tagged as **Buffs**. These generally target the ability user themselves or an allied character and persist until the end of combat unless they specify a condition under which they end sooner. A particular character can have any number of buffs created by their abilities active at a time, but a particular target can benefit from only one at a time. If a target who is already benefitting from a Buff effect is targeted by another one, they may choose whether to end the previous one or decline the new one.

## Outside of Your Turn

### Standard Defensive Rolls

When a character is targeted by a Physical Attack they may choose to defend using their choice of **Resilience** or **Evasion**, but must choose which to use before the offensive roll is made. This choice involves tradeoffs, with Evasion representing more of a "gamble" whereas Resilience provides more of a "hedge".

When targeted by a Mental Attack, **Resolve** is analogous to **Resilience**, whereas **Evasion** presents the same "high-risk, high reward" tradeoff.

#### Resilience

Resilience uses your **END** modifier.

* **Success**: Avoid the effect.
* **Failure**: Take the effect, but unless the roll against you is a Critical, delay the incapacity roll until the end of your next turn.

#### Resolve

Resolve uses your **FOC** modifier.

* **Success**: Avoid the effect
* **Failure**: Take the effect

#### Evasion 

Evasion rolls use your **REF** modifier and is made with **+1 Boon** but also confers **+1 Vulnerable** unless the result is a **Critical**

* **Critical**: Avoid the effect
* **Success**: Avoid the effect but take **+1 Vulnerable**
* **Failure**: Take the effect and take **+1 Vulnerable**

### Triggered Effects

In some cases, an ability may list a **Trigger**. In these cases any effect listed after the trigger occurs only when the triggering condition is satisfied. In the event multiple characters have effects triggered by a common trigger, they resolve in initiative order (from the top of the order down). If an effect is triggered by the effect of another triggered effect, they resolve in **last-in-first-out** order (i.e., as a "stack"). In other words, triggered effects preempt the remaining resolution of any abilities that create their trigger.

<figure>
<img style="display: block; width=50%" src="https://images.metmuseum.org/CRDImages/rl/original/DP-13666-004.jpg" width=50%></img>  
</figure>


## Incapacity and Death

Unlike in many other games, characters do not have hit points (or a health pool). Instead, when a foe is successful in hitting them with an attack, offensive spell, or similar, the target often receives a point of either **Fatigue** or **Stress**. Whenever Fatigue or Stress is added, the GM rolls 2d6, adding the total points of Fatigue or Stress carried by the character (including the new source). If the total exceeds (not ties) the character's corresponding **Tolerance**, they are **Incapacitated (Fatigue)** or **Incapacitated (Stress)** and cannot move, act, or take stances until they are no longer Incapacitated.

Upon becoming Incapacitated, and at the end of each of their turns while Incapacitated, a character's corresponding Tolerance score (Fatigue or Stress depending on which was the source of the incapacity) is reduced by 1 as is their points of Fatigue or Stress. If either of a character's tolerance scores ever reaches zero, they die. 

Incapacity ends if the corresponding load score (Fatigue/Stress) is reduced to zero, at the end of combat, if another character targets them with the **Resuscitate** action, or another ability is used that ends Incapacitated.

Although current Fatigue and Stress are relatively easy to reduce, diminished Tolerance scores can only be restored by an extended period convalescence or by powerful magic.
