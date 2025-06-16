**Previous:** [Conditions](Character-Creation-and-Progression) | **Next:** [Combat Abilities by Art](Combat-Abilities-by-Art) |
----------------------------------|-----------------------------:|

<figure>
<img style="display: block;" src="https://images.metmuseum.org/CRDImages/dp/original/DP808889.jpg" width=100%></img>  
</figure>

## Character Sheet

A dynamic character sheet is available here for
* [Libre Office Calc](https://github.com/eskerthebreton/thrum/raw/refs/heads/main/resources/character-sheet.ods)
* [Google Sheets](https://docs.google.com/spreadsheets/d/1s5NREOoGnZYZ-7b9nH2zNnYfsEdsdeS6FJpP3gtM444)
* Excel (at least on Windows) messes up some formatting (Windows uses a different line break convention, so ability descriptions don't display properly), but with some judicious Find and Replace it can probably be addressed.

## Steps to Create a Character

Creating a new character at Level 1 involves the following mechanically impactful steps (in addition to purely narrative choices like name, background, etc.)

1. Allocating **General Attribute** points (start with 1)
2. Allocating **Specific Attribute** points (start with 2)
3. Allocating **Utility Training** points (start with 3)
4. Allocating **Combat Training** points (start with 3)
5. Allocating **Utility Ability** (start with 3) to select **Utility Abilities**
6. Allocating **Combat Ability** (start with 3) to select and/or upgrade **Combat Abilities**

### Alternative Level 0 Start

If the table is new to TTRPGs and/or wants a simplified start, they can start with characters at **Level 0**, leveling up to Level 1 after the first session or two. To start at Level 0, reduce the number of **Training** and **Ability** points from 3 to 2. Characters then gain their third point of each of these types when they become Level 1.

### Starting at Higher Levels

For a one shot or campaign beginning with more powerful characters, consult the table under [Leveling Up](#Leveling-Up) for the number of points of each type.

## General Attributes

Each General Attribute point invested adds +1 to one of Physique (PHY), Nimbleness (NIM) and/or Cognition (COG). This in turn raises the modifiers for the two 
**Specific Attributes** associated with that General Attribute. Characters start with 1 General Attribute point.

## Specific Attributes

Next, Specific Attribute points are used to further raise the modifiers for **Might (MIG)**, **Endurance (END)**, **Finesse (FIN)**, **Reflex (REF)**, **Reasoning (REA)** and **Focus (FOC)**. 
These are added to any points these attributes inherit from their corresponding General Attribute. Level 1 characters start with 2 Specific Attribute points.

Unless a character is intended to be an offensive specialist with low defenses in combat, it is generally advisable to allocate at least one of the Specific Attribute points to one of the three "reactive" Attribute.

### Calculating Derived Attributes

Derived attributes are not raised directly, but inherit their modifiers from three "Reactive" Specific Attribute modifiers:

* **Initiative** and **Evasion** are both equal to REF
* **Resilience** is equal to END
* **Resolve** is equal to FOC
* **Maximum Fatigue Tolerance** is 2 plus END
* **Maximum Stress Tolerance** is 2 plus FOC

In addition, **Speed** and **Maximum Effort** start at 4 regardless of Attribute modifiers.

## Utility and Combat Training

Each Training point is used to raise the **Training Level** for a Utility or Combat Art. Level 1 characters start with 3 Utility Training points and 3 Combat Training points.

### Modifiers for Utility and Combat Arts

The actual modifer for each Utility and Combat Art is a mix of attributes and training, and is the sum of three components: 

* The full modifier of its **Primary Attribute**
* Half of the modifier (rounded down) of its **Secondary Attribute**
* Half (rounded down) of its **Training Level**

On the Combat Arts side, it is likely a good idea to try to start with a modifier of at least +3 in at least one Combat Art in which you plan to select an Attack. This can be accomplished in a few ways:

* +1 or more in the Primary Attribute, +2 or more in the Secondary Attribute and 2 or more Training
* +2 more more in the Primary Attribute, and 2 or more Training
* +3 in the Primary Attribute and 1 Training

This target allows for some investment in a second Art, "unlocking" Stance or Passive options there, and for having reasonably solid defenses.

## Ability Selection

Finally, abilities associated with [Utility Arts](Utility-Abilities-by-Art) and [Combat Arts](Combat-Abilities-by-Art) are selected and/or upgraded by spending Ability Points.

In both cases, the number of Ability Points available is equal to the total Training Level across all Arts of that kind. This number starts at 3 and increases as characters level up. 

Some [Combat Abilities](Combat-Abilities-by-Art) can be upgraded by spending additional points on an ability that has already been selected. These abilities refer to [Tier] in their description. The Tier of an ability is equal to the number of Ability Points invested in it.

The only restriction on spending Ability Points is that the maximum Tier that an ability can have is equal to the character's **Training Level** in the corresponding Art. This means Abilities cannot be selected in an Art until at least 1 Training point has been allocated to it. Investing even a single point in an Art unlocks all of the abilities associated with that Art at Tier 1, even if no further points are allocated there, though they cannot be upgraded until additional Training points have been allocated there.

## Worked Example

Suppose Sid is creating a Level 1 character, and the concept they have in mind is a rakish Swashbuckler type that has a little bit of magic.

### General Attributes

They start with 1 **General Attribute** point, which they put in **Nimbleness (NIM)**. This indirectly raises their modifiers for **Finesse (FIN)** and **Reflex (REF)**.

### Specific Attributes

Sid wants their character to be light on their feet, but figure they'll probably be in the thick of danger, so they want to be able to take some hits.

They decide to put their 2 **Specific Attribute** points in  **FIN** and **END**. 

Their specific attributes are then:

* +0 for **MIG** (no indirect or direct investment)
* +1 for **END** (from the direct investment)
* +2 for **FIN** (+1 from both indirect and direct investment)
* +1 for **REF** (+1 from indirect investment)
* +0 for **REA** (no investment)
* +0 for **FOC** (no investment)

### Derived Attributes

Their **Derived Attributes** are as follows:

* **Initiative** is +1 (inherited from **REF**)
* **Resilience** is +1 (inherited from **END**)
* **Evasion** is +1 (inherited from **REF**)
* **Resolve** is +0 (inherited from **FOC**)
* **Fatigue Tolerance** is 3 (2 + **END**)
* **Stress Tolerance** is 2 (2 + **FOC**)

### Combat Arts

Sid figures a magical swashbuckler will probably carry a light sword and weave through the battlefield, so they decide to allocate 2 Training points to **Dueling** and 1 to **Kineticism**. 

Their **Dueling** modifier is equal to the full **FIN** modifier (its primary attribute), half the **END** modifier (its secondary attribute), and half of the Training Level. 

For now, this is equal to 2 + 0 + 1 = 3, as half of the +1 from **END** rounds down to 0, whereas half of the +2 from Dueling Training contributes a +1.

Their **Kineticism** modifier has **REA** as its primary attribute and **REF** as its secondary. Sid has not raised **REA**, and **REF** is at +1. Since the primary ability modifier is 0 and the secondary modifier and the training level are both only 1, which rounds down to 0 after halving, Sid's character still has a +0 modifier in Kineticism; however, by spending the Training point there, they can select one or more Kineticism abilities, many of which do not rely on the modifier.

They also have +2 in Ninjutsu and Mesmerism (both of which have **FIN** as their primary attribute), however they cannot yet select abilities from these disciplines until they invest at least one direct point (see [**Ability Selection**](#Ability-Selection)).

### Utility Arts

Sid decides they want their character to be quick witted, good with their hands, and versatile, so they allocate their Utility Arts points to three different Arts: Influence, representing their capacity to deftly navigate social interactions, Craft, representing their manual dexterity, and Problem Solving, because they will use their wits to get into and out of trouble.

* **Influence** is governed by **FIN** and **FOC**, so they have a +2 there (+2 from **FIN** and +1 halved to 0 from the direct investment)
* **Craft** is governed by **FIN** and **REF**, so they have a +2 there as well (+2 from **FIN** and +1 halved from each of **REF** and the direct investment)
* **Problem Solving** is governed by **REA** and **REF**. They have +0 for now, but both **REF** and the direct investment are poised to increase this soon

### Ability Choices

Sid can choose any three Combat Abilities divided in any way they like between **Dueling** and **Kineticism**. Alternatively they could choose only two abilities if they want to take a Dueling Ability to Tier 2 (they can't upgrade a Kineticism ability yet as their Training Level in Kineticism is only 1) 

<figure>
<img style="display: block; width=50%" src="https://images.metmuseum.org/CRDImages/as/original/DP341225.jpg" width=50%></img>  
</figure>

## Leveling Up

Characters can raise modifiers and gain and upgrade abilities as they level up. The table below indicates the cumulative number of Attribute Points and Training Points a character should have by any given level. The number Combat Ability Points is always equal to the total Combat Training level, and likewise for  Utility Ability points.

Level | General Attribute | Specific Attribute | Utility Training | Combat Training
:----:|:-----------------:|:------------------:|:----------------:|:--------------:  
   0  |     **1**         |        **2**       |      **2**       |     **2**   
   1  |     **1**         |        **2**       |      **3**       |     **3**   
   2  |       1           |          2         |        3         |     **4**   
   3  |       1           |        **3**       |      **4**       |       4    
   4  |       1           |          3         |        4         |     **5**   
   5  |     **2**         |          3         |      **5**       |       5    
   6  |       2           |          3         |        5         |     **6**   
   7  |       2           |        **4**       |      **6**       |       6    
   8  |       2           |          4         |        6         |     **7**    
   9  |     **3**         |          4         |      **7**       |       7    
  10  |       3           |          4         |        7         |     **8**  
  11  |       3           |        **5**       |      **8**       |       8    
  12  |       3           |          5         |      **9**       |     **9**   

**Previous:** [Conditions](Character-Creation-and-Progression) | **Next:** [Combat Abilities by Art](Combat-Abilities-by-Art) |
----------------------------------|-----------------------------:|
