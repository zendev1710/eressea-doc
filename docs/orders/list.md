---
# cSpell:locale en-GB
---

[](){ #list-of-orders-id }

# List of orders

Under `S`/`L` it is noted whether the [order][orders-id] is a Short or Long order.  
A unit can only execute one long order per round, but can execute any number of short ones.  

`PL` denotes one [Pseudo-Long order][orders-id], which can be given multiple times to a unit.  
However, no other long order can be executed.  

More information: [orders][orders-id].  

<!-- A link containing brackets (e.g. [BEWACHE  &#91;NICHT&#93;) cannot be used as a reference link -->
<!-- instead, replace by HTML escape codes (e.g. [BEWACHE &#91;[NICHT&#93;) or use inline link [...](<link>) -->

<div class="sortable" markdown="1">

| Order                                                                                     | Description                                  | S/L      |
| ----------------------------------------------------------------------------------------- | -------------------------------------------- | -------- |
| [//][cmd-comment-with-slashes-id]                                                         | Lasting comment                              | S        |
| [ATTACK &lt;unit id&gt;][cmd-attack-id]                                                   | Attacks the unit                             | PL[^1]   |
| [BANNER "&lt;text&gt;"][cmd-banner-id]                                                    | Sets text for address list                   | S        |
| [BUY &lt;number&gt; &lt;luxury item&gt;][cmd-buy-id]                                      | Buy luxury goods                             | PL[^3]   |
| [CARRY &lt;unit id&gt;][cmd-carry-id]                                                     | Take other units with you                    | S        |
| [CAST &#91;REGION x y&#93; &#91;LEVEL n&#93; "&lt;spell&gt;"...][cmd-cast-id]             | Magic                                        | PL[^4]   |
| [CLAIM &lt;number&gt; &lt;item&gt;][cmd-claim-id]                                         | Retrieves items from faction pool            | S        |
| [COMBAT][cmd-combat-id]                                                                   | Sets behaviour in combat                     | S        |
| [COMBAT AGGRESSIVE][cmd-combat-id]                                                        |                                              | S        |
| [COMBAT DEFENSIVE][cmd-combat-id]                                                         |                                              | S        |
| [COMBAT FLEE][cmd-combat-id]                                                              |                                              | S        |
| [COMBAT HELP &#91;NOT&#93;][cmd-combat-id]                                                | The unit is not helped in battle             | S        |
| [COMBAT NOT][cmd-combat-id]                                                               |                                              | S        |
| [COMBAT REAR][cmd-combat-id]                                                              |                                              | S        |
| [COMBATSPELL &#91;LEVEL n&#93; "zauberspruch" &#91;NOT&#93;][cmd-combatspell-id]          | Sets spells for fights                       | S        |
| [CONTACT &lt;unit id&gt;][cmd-contact-id]                                                 | Contact foreign units                        | S        |
| [DEFAULT "Orders"][cmd-default-id]                                                        | Sets default order for the next round        | S        |
| [DESCRIBE BUILDING "&lt;text&gt;"][cmd-describe-id]                                       |                                              | S        |
| [DESCRIBE PRIVATE "&lt;text&gt;"][cmd-describe-id]                                        |                                              | S        |
| [DESCRIBE REGION "&lt;text&gt;"][cmd-describe-id]                                         |                                              | S        |
| [DESCRIBE SHIP "&lt;text&gt;"][cmd-describe-id]                                           |                                              | S        |
| [DESCRIBE UNIT "&lt;text&gt;"][cmd-describe-id]                                           | Describes objects                            | S        |
| [DESTROY &#91;level&#93;][cmd-destroy-id]                                                 | Reduce the size of a building or ship        | L        |
| [DESTROY &#91;level&#93; STREET direction][cmd-destroy-id]                                | Tear down the road                           | L        |
| [EMAIL email@adresse][cmd-email-id]                                                       | Sets the email address                       | S        |
| [END][cmd-end-id]                                                                         | Completed MAKE TEMP                          | S        |
| [ENTER BUILDING &lt;building id&gt;][cmd-enter-id]                                        | Enters building                              | S        |
| [ENTER SHIP &lt;ship id&gt;][cmd-enter-id]                                                | Enters ships                                 | S        |
| [ENTERTAIN &#91;amount&#93;][cmd-entertain-id]                                            | Earned 20 or more silver                     | L        |
| [ERESSEA &lt;faction id&gt; "password"][cmd-eressea-id]                                   | Begins orders for faction                    | S        |
| [FOLLOW SHIP &lt;ship id&gt;][cmd-follow-id]                                              | Follows a ship                               | PL[^2]   |
| [FOLLOW UNIT &lt;unit id&gt;][cmd-follow-id]                                              | Follows a unit                               | PL[^2]   |
| [FORGET &lt;skill&gt;][cmd-forget-id]                                                     | Forgets the skill                            | S        |
| [GIVE &lt;unit id&gt; &#91;EACH&#93; &lt;number&gt; &lt;item&gt;][cmd-give-id]            | Hands over items                             | S        |
| [GIVE &lt;unit id&gt; &#91;EACH&#93; &lt;number&gt; MEN][cmd-give-id]                     | Hands over people                            | S        |
| [GIVE &lt;unit id&gt; &#91;EACH&#93; &lt;number&gt; SHIP][cmd-give-id]                    | Passes SHIP to form convoys                  | S        |
| [GIVE &lt;unit id&gt; &#91;EACH&#93; &lt;number&gt; silver][cmd-give-id]                  | Hands over silver                            | S        |
| [GIVE &lt;unit id&gt; herb][cmd-give-id]                                                  | Gives a unit all herbs                       | S        |
| [GIVE &lt;unit id&gt; COMMAND][cmd-give-id]                                               | Hands over command of ship/building          | S        |
| [GIVE &lt;unit id&gt; UNIT][cmd-give-id]                                                  | Transfers unit to foreign faction            | S        |
| [GIVE 0 &lt;number&gt; &lt;item&gt;][cmd-give-id]                                         |                                              | S        |
| [GIVE 0 &lt;number&gt; MEN][cmd-give-id]                                                  |                                              | S        |
| [GIVE 0 &lt;number&gt; silver][cmd-give-id]                                               | Gives items to the farmers                   | S        |
| [GROUP &#91;"&lt;name&gt;"&#93;][cmd-group-id]                                            | Grouping units                               | S        |
| [GROW HORSES][cmd-group-id]                                                               | Breed horses - only in horse breeding        | L        |
| [GUARD &#91;NOT&#93;][cmd-guard-id]                                                       | Guards the region                            | S        |
| [HELP &lt;faction id&gt; ALL &#91;NOT&#93;][cmd-help-id]                                  | Sets/deletes one-sided alliance              | S        |
| [HELP &lt;faction id&gt; COMBAT &#91;NOT&#93;][cmd-help-id]                               |                                              | S        |
| [HELP &lt;faction id&gt; GIVE &#91;NOT&#93;][cmd-help-id]                                 |                                              | S        |
| [HELP &lt;faction id&gt; GUARD &#91;NOT&#93;][cmd-help-id]                                |                                              | S        |
| [HELP &lt;faction id&gt; PARTEITARNUNG &#91;NOT&#93;][cmd-help-id]                        |                                              | S        |
| [HELP &lt;faction id&gt; SILVER &#91;NOT&#93;][cmd-help-id]                               |                                              | S        |
| [HIDE &#91;level&#93;][cmd-hide-id]                                                       | Set camouflage level                         | S        |
| [HIDE FACTION &#91;NOT&#93;][cmd-hide-id]                                                 | Disguise faction as anonymous                | S        |
| [HIDE FACTION NUMBER &lt;faction id&gt;][cmd-hide-id]                                     | Disguise faction as another faction          | S        |
| [HIDE race][cmd-hide-id]                                                                  | Demons: disguise as another race             | S        |
| [LANGUAGE en/de][cmd-language-id]                                                         | changes the language of the faction          | S        |
| [LEARN &lt;skill&gt;][cmd-learn-id]                                                       | Learn skill                                  | L        |
| [LEARN AUTO &lt;skill&gt;][cmd-learn-auto-id]                                             | Learning or teaching skill                   | L        |
| [LEAVE][cmd-leave-id]                                                                     | Schiff oder Gebäude verlassen                | S        |
| [LOCALE en/de][cmd-locale-id]                                                             | displays the language of the orders          | S        |
| [MAKE][cmd-make-id]                                                                       | Continue to build buildings/ships            | L        |
| [MAKE &#91;&lt;amount&gt;&#93; &lt;item&gt;][cmd-make-id]                                 | MAKE an item or mine resources               | L        |
| [MAKE &#91;&lt;amount&gt;&#93; &lt;HERBS&gt;][cmd-make-id]                                | Look for local herbs                         | L        |
| [MAKE &#91;&lt;amount&gt;&#93; potion][cmd-make-id]                                       | MAKE an alchemical potion                    | L        |
| [MAKE &#91;level&#93; &lt;building type&gt; &#91;&lt;building id&gt;&#93;][cmd-make-id]   | Expand or build new building                 | L        |
| [MAKE &#91;level&#93; &lt;ship-type&gt;][cmd-make-id]                                     | Build new ships                              | L        |
| [MAKE &#91;level&#93; SHIP &#91;&lt;ship id&gt;&#93;][cmd-make-id]                        | Continue building the ship                   | L        |
| [MAKE &#91;level&#93; STREET direction][cmd-make-id]                                      | Build roads                                  | L        |
| [MAKE TEMP unit-alias-id &#91;"&lt;name&gt;"&#93;][cmd-make-id]                           | Create new unity                             | S        |
| [MESSAGE BUILDING &lt;building id&gt; "&lt;text&gt;"][cmd-message-id]                     | Sends messages                               | S        |
| [MESSAGE FACTION &lt;faction id&gt; "&lt;text&gt;"][cmd-message-id]                       |                                              | S        |
| [MESSAGE REGION "&lt;text&gt;"][cmd-message-id]                                           | Sends messages                               | S        |
| [MESSAGE SHIP &lt;ship id&gt; "&lt;text&gt;"][cmd-message-id]                             | Sends messages                               | S        |
| [MESSAGE UNIT &lt;unit id&gt; "&lt;text&gt;"][cmd-message-id]                             |                                              | S        |
| [MOVE direction &#91;direction&#93;...][cmd-move-id]                                      | Travel                                       | L        |
| [NAME BUILDING "&lt;name&gt;"][cmd-name-id]                                               |                                              | S        |
| [NAME FACTION "&lt;name&gt;"][cmd-name-id]                                                |                                              | S        |
| [NAME FOREIGN FACTION &lt;faction id&gt; "&lt;name&gt;"][cmd-name-id]                     |                                              | S        |
| [NAME FOREIGN UNIT &lt;unit id&gt; "&lt;name&gt;"][cmd-name-id]                           | Names foreign and unnamed objects            | S        |
| [NAME FOREIGN BUILDING building "&lt;name&gt;"][cmd-name-id]                              |                                              | S        |
| [NAME FOREIGN SHIP &lt;ship id&gt; "&lt;name&gt;"][cmd-name-id]                           |                                              | S        |
| [NAME REGION "&lt;name&gt;"][cmd-name-id]                                                 |                                              | S        |
| [NAME SHIP "&lt;name&gt;"][cmd-name-id]                                                   |                                              | S        |
| [NAME UNIT "&lt;name&gt;"][cmd-name-id]                                                   | Names objects                                | S        |
| [NEXT][cmd-next-id]                                                                       | Terminates orders                            | S        |
| [NUMBER BUILDING &#91;neue-nr&#93;][cmd-number-id]                                        |                                              | S        |
| [NUMBER FACTION &#91;neue-nr&#93;][cmd-number-id]                                         |                                              | S        |
| [NUMBER SHIP &#91;neue-nr&#93;][cmd-number-id]                                            |                                              | S        |
| [NUMBER UNIT &#91;neue-nr&#93;][cmd-number-id]                                            | Assigns new id                               | S        |
| [OPTION ADRESSEN &#91;NOT&#93;][cmd-option-id]                                            |                                              | S        |
| [OPTION AUSWERTUNG &#91;NOT&#93;][cmd-option-id]                                          | Different settings                           | S        |
| [OPTION BZIP2 &#91;NOT&#93;][cmd-option-id]                                               |                                              | S        |
| [OPTION COMPUTER &#91;NOT&#93;][cmd-option-id]                                            |                                              | S        |
| [OPTION MATERIALPOOL &#91;NOT&#93;][cmd-option-id]                                        |                                              | S        |
| [OPTION PUNKTE &#91;NOT&#93;][cmd-option-id]                                              |                                              | S        |
| [OPTION SILBERPOOL &#91;NOT&#93;][cmd-option-id]                                          |                                              | S        |
| [OPTION STATISTIK &#91;NOT&#93;][cmd-option-id]                                           |                                              | S        |
| [OPTION SHOWSKCHANGE &#91;NOT&#93;][cmd-option-id]                                        |                                              | S        |
| [OPTION ZIPPED &#91;NOT&#93;][cmd-option-id]                                              |                                              | S        |
| [OPTION ZUGVORLAGE &#91;NOT&#93;][cmd-option-id]                                          |                                              | S        |
| [ORIGIN x y][cmd-origin-id]                                                               | Sets the coordinate origin                   | S        |
| [PASSWORD "neues-password"][cmd-password-id]                                              | Sets new password                            | S        |
| [PAY NOT &#91;&lt;building id&gt;&#93;][cmd-pay-not-id]                                   | Does not pay the maintenance of a building   | S        |
| [PIRACY &#91;faction 1&#93; &#91;faction 2&#93;...][cmd-piracy-id]                        | Set piracy                                   | L        |
| [PLANT &#91;&lt;number&gt;&#93; TREES][cmd-plant-id]                                      | Plants seeds                                 | L        |
| [PLANT &#91;&lt;number&gt;&#93; herb][cmd-plant-id]                                       | Plants herbs                                 | L        |
| [PLANT &#91;&lt;number&gt;&#93; MALLORNSEEDS][cmd-plant-id]                               | Plants seeds                                 | L        |
| [PLANT &#91;&lt;number&gt;&#93; SEEDS][cmd-plant-id]                                      | Plants seeds                                 | L        |
| [PREFIX &#91;prefix&#93;][cmd-prefix-id]                                                  | Gives the breed name a prefix                | S        |
| [PROMOTE][cmd-promote-id]                                                                 | Turns unity into heroes                      | S        |
| [QUIT "&lt;password&gt;" &#91;FACTION &lt;faction id&gt;&#93;][cmd-quit-id]               | Leave the game                               | S        |
| [RECRUIT &lt;number&gt;][recruiting-id]                                                   | Recruits more people                         | S        |
| [REGION x,y][cmd-region-id]                                                               | No function (only for tools)                 | S        |
| [RESEARCH HERBS][cmd-research-id]                                                         | Looking for herbs                            | L        |
| [RESERVE &lt;number&gt; "&lt;item&gt;"][cmd-reserve-id]                                   | Gegenstände reservieren                      | S        |
| [RESERVE &lt;number&gt; silver][cmd-reserve-id]                                           | Reserve silver                               | S        |
| [RIDE &lt;unit id&gt;][cmd-ride-id]                                                       | Can be transported                           | L        |
| [ROUTE direction &#91;direction&#93;...][cmd-route-id]                                    | Travel                                       | L        |
| [SELL ALL &lt;luxury item&gt;][cmd-sell-id]                                               |                                              |          |
| [SELL &lt;amount&gt; &lt;luxury item&gt;][cmd-sell-id]                                    | Sells luxury goods                           | PL[^3]   |
| [SHOW "&lt;potion&gt;"][cmd-show-id]                                                      | Shows description of the potion              | S        |
| [SHOW "&lt;race&gt;"][cmd-show-id]                                                        | Shows description of the unit's race         | S        |
| [SHOW "&lt;spell&gt;"][cmd-show-id]                                                       | Shows description of the spell               | S        |
| [SHOW "&lt;item&gt;"][cmd-show-id]                                                        | Shows description of an item                 | S        |
| [SHOW ALL POTIONS][cmd-show-id]                                                           | Shows description of all known potions       | S        |
| [SHOW ALL SPELLS][cmd-show-id]                                                            | Shows description of all known spells        | S        |
| [SORT AFTER &lt;unit id&gt;][cmd-sort-id]                                                 |                                              | S        |
| [SORT BEFORE &lt;unit id&gt;][cmd-sort-id]                                                | Sort unit in report                          | S        |
| [SPY &lt;unit id&gt;][cmd-spy-id]                                                         | Spy unit                                     | L        |
| [STEAL &lt;unit id&gt;][cmd-steal-id]                                                     | Steals 50 silver or more                     | L        |
| [TAX &#91;amount&#93;][cmd-tax-id]                                                        | Collect taxes                                | L        |
| [TEACH &lt;unit id&gt; &#91;&lt;unit id&gt;&#93;...][cmd-teach-id]                        | Teach units                                  | L        |
| [UNIT &lt;unit id&gt;][cmd-unit-id]                                                       | Begins orders for a unit                     | S        |
| [USE  &#91;&lt;number&gt;&#93; potion][cmd-use-id]                                        | Uses alchemical potion                       | S        |
| [WORK][cmd-work-id]                                                                       | Earns 10 silver or more                      | L        |

</div>

[^1]: the order is not always long, see [The end of the battle][end-of-battle-id]
[^2]: if the tracked unit does not move, another long order can be executed instead
[^3]: a `BUY` and several `SELL` orders can be combined
[^4]: a unit can cast multiple spells

## See also

- [Orders][orders-id]
- [Orders sequence][orders-sequence-id]

Continue reading: [the first round][first-round-id].

<!-- From [https://wiki.eressea.de/index.php?title=Kurzbeschreibung&oldid=16741] -->
