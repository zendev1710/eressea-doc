---
# cSpell:locale en-GB
---

[](){ #items-id }

# Items

## Production of items

Finished products can be manufactured in any quantity.  
The only limits are, on the one hand, the raw materials available and, on the other, the number and skill level of the persons making the products.  

The following table shows the items available on Eressea.  
They can only be produced if the unit has the corresponding skill at a sufficiently high level.  
The total of the skill levels is always divided by the skill level required to produce these items (see [these examples][production-id]).  
The same applies to raw materials!  
A miner with a 4 mine in a region with "20 iron/4" can extract 4 iron per turn (and not just 1 iron).  

Weight, skill and raw material requirements.  

<div class="sortable" markdown="1">

| Item                                    |   Weight | Skill                                       |   min. |           raw material |
| --------------------------------------- | -------: | ------------------------------------------- | -----: | ---------------------: |
| [silver][money-id]                      |     0,01 | --                                          |     -- |                     -- |
| [gem][gem-id]                           |        1 | [trade][skill-trade-id]                     |      1 |                     -- |
| [incense][incense-id]                   |        2 | [trade][skill-trade-id]                     |      1 |                     -- |
| [balm][balm-id]                         |        2 | [trade][skill-trade-id]                     |      1 |                     -- |
| [spice][spice-id]                       |        2 | [trade][skill-trade-id]                     |      1 |                     -- |
| [myrrh][myrrh-id]                       |        2 | [trade][skill-trade-id]                     |      1 |                     -- |
| [oil][oil-id]                           |        3 | [trade][skill-trade-id]                     |      1 |                     -- |
| [silk][silk-id]                         |        3 | [trade][skill-trade-id]                     |      1 |                     -- |
| [Herbs][herbs-id]                       |        0 | [herbalism][skill-herbalism-id]             |      1 |                     -- |
| [seed][seeds-id]                        |      0,1 | [herbalism][skill-herbalism-id]             |      3 |                     -- |
| [mallorn seed][mallornseeds-id]         |      0,1 | [herbalism][skill-herbalism-id]             |      4 |                     -- |
| [iron][iron-id]                         |        5 | [mining][skill-mining-id]                   |      1 |                     -- |
| [laen][laen-id][^1]                     |        2 | [mining][skill-mining-id]                   |      7 |                     -- |
| [adamantium][adamantium-id][^1]         |        2 | [mining][skill-mining-id]                   |      8 |                     -- |
| [wood][wood-id]                         |        5 | [forestry][skill-forestry-id]               |      1 |                     -- |
| [mallorn][mallorn-id]                   |        5 | [forestry][skill-forestry-id]               |      2 |                     -- |
| [stone][stone-id]                       |       60 | [quarrying][skill-quarrying-id]             |      1 |                     -- |
| [ammunition][ammunition-id]             |       10 | [quarrying][skill-quarrying-id]             |      3 |                1 stone |
| [horse][horse-id]                       |       50 | [taming][skill-taming-id]                   |      1 |                     -- |
| [cart][cart-id]                         |       40 | [cartmaking][skill-cartmaking-id]           |      1 |                 5 wood |
| [catapult][weapon-catapult-id]          |      100 | [cartmaking][skill-cartmaking-id]           |      5 |                10 wood |
| [spear][spear-id]                       |        1 | [weaponsmithing][skill-weaponsmithing-id]   |      2 |                 1 wood |
| [bow][weapon-bow-id]                    |        1 | [weaponsmithing][skill-weaponsmithing-id]   |      2 |                 1 wood |
| [lance][lance-id]                       |        2 | [weaponsmithing][skill-weaponsmithing-id]   |      2 |                 2 wood |
| [sword][sword-id]                       |        1 | [weaponsmithing][skill-weaponsmithing-id]   |      3 |                 1 iron |
| [crossbow][weapon-crossbow-id]          |        1 | [weaponsmithing][skill-weaponsmithing-id]   |      3 |                 1 wood |
| [axe][axe-id]                           |        2 | [weaponsmithing][skill-weaponsmithing-id]   |      3 |         1 iron, 1 wood |
| [halberd][halberd-id]                   |        2 | [weaponsmithing][skill-weaponsmithing-id]   |      3 |         1 iron, 2 wood |
| [claymore][weapon-claymore-id]          |        2 | [weaponsmithing][skill-weaponsmithing-id]   |      4 |                 2 iron |
| [mallorn bow][mallorn-bow-id]           |        1 | [weaponsmithing][skill-weaponsmithing-id]   |      5 |              1 mallorn |
| [mallorn crossbow][mallorn-crossbow-id] |        1 | [weaponsmithing][skill-weaponsmithing-id]   |      5 |              1 mallorn |
| [mallorn spear][mallorn-spear-id]       |        1 | [weaponsmithing][skill-weaponsmithing-id]   |      5 |              1 mallorn |
| [mallorn lance][mallorn-lance-id]       |        1 | [weaponsmithing][skill-weaponsmithing-id]   |      5 |              2 mallorn |
| [elven bow][elven-bow-id][^2]           |        1 | [weaponsmithing][skill-weaponsmithing-id]   |      5 |              2 mallorn |
| [laen sword][laen-sword-id]             |        1 | [weaponsmithing][skill-weaponsmithing-id]   |      8 |                 1 laen |
| [adamantium axe][adamantium-axe-id]     |        1 | [weaponsmithing][skill-weaponsmithing-id]   |      8 |   1 adamantium, 1 wood |
| [shield][shield-id]                     |        1 | [armoursmithing][skill-armoursmithing-id]   |      2 |                 1 iron |
| [chainmail][chainmail-id]               |        2 | [armoursmithing][skill-armoursmithing-id]   |      3 |                 3 iron |
| [platemail][platemail-id]               |        4 | [armoursmithing][skill-armoursmithing-id]   |      4 |                 5 iron |
| [laen shield][laen-shield-id]           |        0 | [armoursmithing][skill-armoursmithing-id]   |      7 |                 1 laen |
| [laen chainmail][laen-chainmail-id]     |        1 | [armoursmithing][skill-armoursmithing-id]   |      9 |                 3 laen |
| [adamantium plate][adamantium-plate-id] |        1 | [armoursmithing][skill-armoursmithing-id]   |     10 |           3 adamantium |
| [potions][potions-id]                   |        0 | [alchemy][skill-alchemy-id]                 |      2 |                  herbs |

</div>

[^1]: laen and adamantium require a mine for extraction.
[^2]: Elven bows can only be crafted by elves.

## See also

- [These examples][production-id]
- [Resources][resources-id]
- [Roads][roads-id]
- [Buildings][buildings-id]
- [War tables][tables-war-id]

Continue reading: [roads][roads-id].

<!-- From [https://wiki.eressea.de/index.php?title=Waren/en&oldid=16685] -->
