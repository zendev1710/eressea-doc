---
# cSpell:locale en-GB
---

[](){ #alchemy-id }

# Alchemy

In Eressea, alchemy is the art of transforming natural substances (herbs) into potions.

[](){ #potions-id }

## Potions

Alchemical **potions** are prepared using [herbs][herbs-id] and other ingredients, and can then be used by any unit.  

A potion weighs nothing.

### Making

To make a potion, you need units with the [alchemy][skill-alchemy-id] skill, and to find the required herbs, you need units with the [herbalism][skill-herbalism-id] skill.

!!! warning "Remark"
    A faction has at most **3 alchemists**.

Potions are make with the order [`MAKE "<potion name>"`][cmd-make-id].  

Each potion requires several ingredients.  
Recipes are given each time you reach the level required to concoct them.  

!!! tip "Astuce"
    Later, you can find them using the [`SHOW "<nom potion>"`][cmd-show-id] order.

To be able to make a potion, the alchemist's level must be **twice** as high as the potion's level.  
Each turn, an alchemist can make N potions, calculated as follows:
$$
N = \frac{T_{\text{unit}}}{Level_{\text{potion}}*2}
$$

*For example, a T6 alchemist can therefore make a maximum of 1 L3 potion ($6\,/\,(3\,\times\,2)=1$), 1 L2 potion ($6\,/\,(2\,\times\,2)=1$) or 3 L1 potions ($6\,/\,(1\,\times\,2)=3$).*

!!! note "Note"
    Herbs can be [discovered][cmd-research-id] in a region and then [harvested][cmd-make-id] by a competent unit in [herbalism][skill-herbalism-id].

### Using

If you want to use a potion, you do so with [`USE [<amount>] "<potion name>" [<unit-id>]`][cmd-use-id] order.  

Remark: *Unit ID* is required **only** for **[duncebun][potions-duncebun-id]** potion.  

A potion cannot be divided between several units.  
However, a large unit can be divided into several smaller units after the potion has been used, retaining its effects.  

All the potions have a positive effect, with the exception of [duncebun][potions-duncebun-id].  

Most potions give their benefits to the unit giving the order.  
Exceptions are potions which affect a region -then the region where the unit was at the beginning of turn is affected- or those that affect other units (duncebun potion).  

Usually a potion affects 10 people or 10 goods during the turn it is used, as mentioned in its recipe.  
Potions that affect a unit's items expire if they cannot be used because the unit no longer has these items.  
Many potions work in such a way that too many people in the unit make no difference, i.e. with 12 people and a potion (works for 10) the effect only affects 10 of the 12 people.  

This is not possible with [berserkers blood][potions-berserkers-blood-id] potion, as the persons do not act as a unit in battle.  
Here it is necessary that all persons in the unit have the effect of the potion before the fight, otherwise it will not work!  

The "residual effect" of potions does not expire with all potions.  
For example, a person can benefit from the effect of a [brain wax][potions-brain-wax-id] or [busybeer][potions-busybeer-id] for ten weeks after using it.  

## List of potions

Below you will find the list of potions in ascending order of level.

### Level 1

[](){ #potions-goliath-water-id }

#### Goliath water

:   10 men can carry as much as 10 horses.

*Goal:* to increase transport capacity.  
*Level:* **1**.  
*Target:* **unit**.  

To prepare this potion, you will need the following herbs:

- [bugleweed][herbs-bugleweed-id]
- [fjord fungus][herbs-fjord-fungus-id]

[](){ #potions-potion-of-truth-id }

#### Potion of truth

:   *This potion hasn't had a function for a long time*.

*Level:* **1**.  
*Target:* **region**.  

To prepare this potion, you will need the following herbs:

- [fjord fungus][herbs-fjord-fungus-id]
- [flatroot][herbs-flatroot-id]

[](){ #potions-seven-mile-tea-id }

#### Seven mile tea

:   10 men on foot can travel as fast as if mounted.

*Goal:* to increase the speed of movement.  
*Level:* **1**.  
*Target:* **unit**.  

To prepare this potion, you will need the following herbs:

- [cobalt fungus][herbs-cobalt-fungus-id]
- [windbag][herbs-windbag-id]

[](){ #potions-water-of-life-id }

#### Water of life

:   Transforms 10 pieces of wood or Mallorn into 10 mallorn/saplings.

*Goal:* to increase the resources of a region (trees and mallorns).  
*Level:* **1**.  
*Target:* **region**.  

To prepare this potion, you will need the following herbs:

- [elvendear][herbs-elvendear-id]
- [knotroot][herbs-knotroot-id]

### Level 2

[](){ #potions-busybeer-id }

#### Busybeer

:   **Doubles the productivity of 10 men** when using **`MAKE`** order.

*Goal:* to increase productivity.  
*Level:* **2**.  
*Target:* **unit**.  

To prepare this potion, you will need the following herbs:

- [gapgrowth][herbs-gapgrowth-id]
- [mandrake][herbs-mandrake-id]
- [tangy temerity][herbs-tangy-temerity-id]

[](){ #potions-ointment-id }

#### Ointment

:   Heals up to 400 hit points.

*Goal:* heal a unit.  
*Level:* **2**.  
*Target:* **unit**.  

To prepare this potion, you will need the following herbs:

- [cobalt fungus][herbs-cobalt-fungus-id]
- [tangy temerity][herbs-tangy-temerity-id]
- [white hemlocks][herbs-white-hemlocks-id]

[](){ #potions-peasant-blood-id }

#### Peasant blood

:   Up to 100 demons can do without killing peasants.

*Goal:* to increase the resources of a region (peasants) where demons are present.  
*Level:* **2**.  
*Target:* **unit**.  

To prepare this potion, you will need the following ingredients:

- [cave lichen][herbs-cave-lichen-id]
- [cobalt fungus][herbs-cobalt-fungus-id]
- [fjord fungus][herbs-fjord-fungus-id]
- peasant

!!! note
    A peasant blood acts on the unit, but all the faction's demons in the region use it if there are any left.  
    So you only need to equip one unit (per region), as long as it drinks enough peasant blood for all the demons.  

### Level 3

[](){ #potions-berserkers-blood-id }

#### Berserkers blood

:   10 men receive a **+1 attack** modifier in combat.

*Goal:* to strengthen the attack.  
*Level:* **3**.  
*Target:* **unit**.  

To prepare this potion, you will need the following herbs:

- [flatroot][herbs-flatroot-id]
- [mandrake][herbs-mandrake-id]
- [sand reeker][herbs-sand-reeker-id]
- [white hemlocks][herbs-white-hemlocks-id]

[](){ #potions-brain-wax-id }

#### Brain wax

:   Increases the chances for up to **10 men** of **learning a skill**.

*Goal:* to accelerate learning.  
*Level:* **3**.  
*Target:* **unit**.  

To prepare this potion, you will need the following herbs:

- [bugleweed][herbs-bugleweed-id]
- [rock weed][herbs-rock-weed-id]
- [waterfinder][herbs-waterfinder-id]
- [windbag][herbs-windbag-id]

[](){ #potions-duncebun-id }

#### Duncebun

:   for 10 people: no learning or teacher brings nothing or forget 1 week of the best skill.

*Goal:* slow down the learning of a unit.  
*Level:* **3**.  
*Target:* **foreign unit**.  

To prepare this potion, you will need the following herbs:

- [cave lichen][herbs-cave-lichen-id]
- [fjord fungus][herbs-fjord-fungus-id]
- [owlsgaze][herbs-owlsgaze-id]
- [spider ivy][herbs-spider-ivy-id]

!!! note
    You can apply it to a unit with the order `USE "Duncebun"`&nbsp;&lt;`unit−id`&gt;.  
    The application of the potion fails if the `Stealth` skill of the acting unit is less or equal to the victim's `Perception` level **+ 2**.  
    In this case, you get an error message and the duncebun is not used up (thus it remains to the unit).

[](){ #potions-horsepower-potion-id }

#### Horsepower potion

:   50 horses give birth to up to **4 foals**.

*Goal:* to increase the resources of a region (horses).  
*Level:* **3**.  
*Target:* **region**.  

To prepare this potion, you will need the following herbs:

- [cobalt fungus][herbs-cobalt-fungus-id]
- [knotroot][herbs-knotroot-id]
- [peyote][peyote-id]
- [sand reeker][herbs-sand-reeker-id]

[](){ #potions-potion-of-nest-warmth-id }

#### Potion of nest warmth

:   Allows [Insects][insects-id] to recruit men **even in winter**.

*Goal:* to allow the recruitment of [Insects][insects-id] in winter.  
*Level:* **3**.  
*Target:* **region**.  

To prepare this potion, you will need the following herbs:

- [gapgrowth][herbs-gapgrowth-id]
- [ice begonia][herbs-ice-begonia-id]
- [peyote][peyote-id]
- [spider ivy][herbs-spider-ivy-id]

### Level 4

[](){ #potions-elixir-of-power-id }

#### Elixir of power

:   10 men get **5 times their normal hit points**.

*Goal:* to increase a unit's Hit Points.  
*Level:* **4**.  
*Target:* **unit**.  

To prepare this potion, you will need the following herbs:

- [bubblemorel][herbs-bubblemorel-id]
- [Dragonblood][dragonblood-id]
- [elvendear][herbs-elvendear-id]
- [spider ivy][herbs-spider-ivy-id]
- [waterfinder][herbs-waterfinder-id]
- [windbag][herbs-windbag-id]

[](){ #potions-healing-potion-id }

#### Healing potion

:   one person survives otherwise fatal damage; only possible once per person per week.

*Goal:* to increase the chances of survival in combat.  
*Level:* **4**.  
*Target:* **unit**.  

To prepare this potion, you will need the following herbs:

- [bugleweed][herbs-bugleweed-id]
- [elvendear][herbs-elvendear-id]
- [gapgrowth][herbs-gapgrowth-id]
- [ice begonia][herbs-ice-begonia-id]
- [windbag][herbs-windbag-id]

[](){ #potions-peasant-love-potion-id }

#### Peasant love potion

:   1000 peasants grow twice as fast as usual.

*Goal:* to increase the resources of a region (farmers).  
*Level:* **4**.  
*Target:* **region**.  

To prepare this potion, you will need the following herbs:

- [bubblemorel][herbs-bubblemorel-id]
- [elvendear][herbs-elvendear-id]
- [mandrake][herbs-mandrake-id]
- [rock weed][herbs-rock-weed-id]
- [snowcrystal petal][herbs-snowcrystal-petal-id]

## Potions - Summary table

<div class="sortable" markdown="1">

| Name                                                      |  Abbr  |  Level  | Target             |
| --------------------------------------------------------- | :----: | :-----: | ------------------ |
| [Goliath water][potions-goliath-water-id]                 |   GW   |    1    | Unit               |
| [Potion of truth][potions-potion-of-truth-id]             |   PT   |    1    | Region             |
| [Seven mile tea][potions-seven-mile-tea-id]               |   SM   |    1    | Unit               |
| [Water of life][potions-water-of-life-id]                 |   WL   |    1    | Region             |
| [Busybeer][potions-busybeer-id]                           |   BZ   |    2    | Unit               |
| [Ointment][potions-ointment-id]                           |   OM   |    2    | Unit               |
| [Peasant blood][potions-peasant-blood-id]                 |   PB   |    2    | Unit[^1]           |
| [Berserkers blood][potions-berserkers-blood-id]           |   BK   |    3    | Unit               |
| [Brain wax][potions-brain-wax-id]                         |   BW   |    3    | Unit               |
| [Duncebun][potions-duncebun-id]                           |   DB   |    3    | Foreign unit[^2]   |
| [Horsepower potion][potions-horsepower-potion-id]         |   HP   |    3    | Region             |
| [Potion of nest warmth][potions-potion-of-nest-warmth-id] |   NW   |    3    | Region             |
| [Elixir of power][potions-elixir-of-power-id]             |   EP   |    4    | Unit               |
| [Healing potion][potions-healing-potion-id]               |   HL   |    4    | Unit               |
| [Peasant love potion][potions-peasant-love-potion-id]     |   PL   |    4    | Region             |

</div>

## Herbs table

<div class="sortable" markdown="1">

<!-- TODO: not possible to display this table without horizontal scroll bar !? min column width is too high -->
| Herb                                            | [SM][potions-seven-mile-tea-id]{title="Seven mile tea"} | [GW][potions-goliath-water-id]{title="Goliath water"} | [WL][potions-water-of-life-id]{title="Water of life"} | [PB][potions-peasant-blood-id]{title="Peasant blood"} | [BZ][potions-busybeer-id]{title="Busybeer"} | [OM][potions-ointment-id]{title="Ointment"} | [BK][potions-berserkers-blood-id]{title="Berserkers blood"} | [DB][potions-duncebun-id]{title="Duncebun"} | [BW][potions-brain-wax-id]{title="Brain wax"} | [HP][potions-horsepower-potion-id]{title="Horsepower potion"} | [NW][potions-potion-of-nest-warmth-id]{title="Potion of nest warmth"} | [PL][potions-peasant-love-potion-id]{title="Peasant love potion"} | [EP][potions-elixir-of-power-id]{title="Elixir of power"} | [HL][potions-healing-potion-id]{title="Healing potion"} |
| ----------------------------------------------- | :-----------------------------------------------------: | :---------------------------------------------------: | :---------------------------------------------------: | :---------------------------------------------------: | :-----------------------------------------: | :-----------------------------------------: | :---------------------------------------------------------: | :-----------------------------------------: | :-------------------------------------------: | :-----------------------------------------------------------: | :-------------------------------------------------------------------: | :---------------------------------------------------------------: | :-------------------------------------------------------: | :-----------------------------------------------------: |
| [bubblemorel][herbs-bubblemorel-id]             |                                                         |                                                       |                                                       |                                                       |                                             |                                             |                                                             |                                             |                                               |                                                               |                                                                       |                         :material-check:                          |                     :material-check:                      |                                                         |
| [bugleweed][herbs-bugleweed-id]                 |                                                         |                   :material-check:                    |                                                       |                                                       |                                             |                                             |                                                             |                                             |               :material-check:                |                                                               |                                                                       |                                                                   |                                                           |                    :material-check:                     |
| [cave lichen][herbs-cave-lichen-id]             |                                                         |                                                       |                                                       |                   :material-check:                    |                                             |                                             |                                                             |              :material-check:               |                                               |                                                               |                                                                       |                                                                   |                                                           |                                                         |
| [cobalt fungus][herbs-cobalt-fungus-id]         |                    :material-check:                     |                                                       |                                                       |                   :material-check:                    |                                             |              :material-check:               |                                                             |                                             |                                               |                       :material-check:                        |                                                                       |                                                                   |                                                           |                                                         |
| [elvendear][herbs-elvendear-id]                 |                                                         |                                                       |                   :material-check:                    |                                                       |                                             |                                             |                                                             |                                             |                                               |                                                               |                                                                       |                         :material-check:                          |                     :material-check:                      |                    :material-check:                     |
| [fjord fungus][herbs-fjord-fungus-id]           |                                                         |                   :material-check:                    |                                                       |                   :material-check:                    |                                             |                                             |                                                             |              :material-check:               |                                               |                                                               |                                                                       |                                                                   |                                                           |                                                         |
| [flatroot][herbs-flatroot-id]                   |                                                         |                                                       |                                                       |                                                       |                                             |                                             |                      :material-check:                       |                                             |                                               |                                                               |                                                                       |                                                                   |                                                           |                                                         |
| [gapgrowth][herbs-gapgrowth-id]                 |                                                         |                                                       |                                                       |                                                       |              :material-check:               |                                             |                                                             |                                             |                                               |                                                               |                           :material-check:                            |                                                                   |                                                           |                    :material-check:                     |
| [ice begonia][herbs-ice-begonia-id]             |                                                         |                                                       |                                                       |                                                       |                                             |                                             |                                                             |                                             |                                               |                                                               |                           :material-check:                            |                                                                   |                                                           |                    :material-check:                     |
| [knotroot][herbs-knotroot-id]                   |                                                         |                                                       |                   :material-check:                    |                                                       |                                             |                                             |                                                             |                                             |                                               |                       :material-check:                        |                                                                       |                                                                   |                                                           |                                                         |
| [mandrake][herbs-mandrake-id]                   |                                                         |                                                       |                                                       |                                                       |              :material-check:               |                                             |                      :material-check:                       |                                             |                                               |                                                               |                                                                       |                         :material-check:                          |                                                           |                                                         |
| [owlsgaze][herbs-owlsgaze-id]                   |                                                         |                                                       |                                                       |                                                       |                                             |                                             |                                                             |              :material-check:               |                                               |                                                               |                                                                       |                                                                   |                                                           |                                                         |
| [peyote][peyote-id]                             |                                                         |                                                       |                                                       |                                                       |                                             |                                             |                                                             |                                             |                                               |                       :material-check:                        |                           :material-check:                            |                                                                   |                                                           |                                                         |
| [rock weed][herbs-rock-weed-id]                 |                                                         |                                                       |                                                       |                                                       |                                             |                                             |                                                             |                                             |               :material-check:                |                                                               |                                                                       |                         :material-check:                          |                                                           |                                                         |
| [sand reeker][herbs-sand-reeker-id]             |                                                         |                                                       |                                                       |                                                       |                                             |                                             |                      :material-check:                       |                                             |                                               |                       :material-check:                        |                                                                       |                                                                   |                                                           |                                                         |
| [snowcrystal petal][herbs-snowcrystal-petal-id] |                                                         |                                                       |                                                       |                                                       |                                             |                                             |                                                             |                                             |                                               |                                                               |                                                                       |                         :material-check:                          |                                                           |                                                         |
| [spider ivy][herbs-spider-ivy-id]               |                                                         |                                                       |                                                       |                                                       |                                             |                                             |                                                             |              :material-check:               |                                               |                                                               |                           :material-check:                            |                                                                   |                     :material-check:                      |                                                         |
| [tangy temerity][herbs-tangy-temerity-id]       |                                                         |                                                       |                                                       |                                                       |              :material-check:               |              :material-check:               |                                                             |                                             |                                               |                                                               |                                                                       |                                                                   |                                                           |                                                         |
| [waterfinder][herbs-waterfinder-id]             |                                                         |                                                       |                                                       |                                                       |                                             |                                             |                                                             |                                             |               :material-check:                |                                                               |                                                                       |                                                                   |                     :material-check:                      |                                                         |
| [white hemlocks][herbs-white-hemlocks-id]       |                                                         |                                                       |                                                       |                                                       |                                             |              :material-check:               |                      :material-check:                       |                                             |                                               |                                                               |                                                                       |                                                                   |                                                           |                                                         |
| [windbag][herbs-windbag-id]                     |                    :material-check:                     |                                                       |                                                       |                                                       |                                             |                                             |                                                             |                                             |               :material-check:                |                                                               |                                                                       |                                                                   |                     :material-check:                      |                    :material-check:                     |

</div>

Continue reading: [herbs][herbs-id].

[^1]: Acts on the unit, but all the faction's demons in the region use it if there are any left.  
So you only need to equip one unit (per region), as long as it drinks enough peasant blood for all the demons.  
[^2]: You can apply it to a unit with the order `USE Duncebun <unit−id>`.  
The application of the potion fails if the [stealth][skill-stealth-id] skill of the acting unit is **less or equal** to the victim's **[perception][skill-perception-id] level + 2**.
In this case, you get an error message and the [duncebun][potions-duncebun-id] is not used up (thus it remains to the unit).

<!-- From [https://wiki.eressea.de/index.php?title=Tränke/en&oldid=16929] -->
