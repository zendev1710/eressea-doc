---
# cSpell:locale en-GB
alias: cmd-enter
---

[](){ #cmd-enter-id }

# `ENTER`

**`ENTER`**` BUILDING `*`building-id`*  
**`ENTER`**` SHIP `*`ship-id`*  

Enter the specified [building][buildings-id] or [ship][ships-id].  

The unit [in command][units-and-buildings] of the building or ship must allow entry.
She does this if she belongs to her own faction, has set [`HELP GUARD`][cmd-help-id] for her own faction or gives the [`CONTACT`][cmd-contact-id] order for the unit this round.
Otherwise access will be denied.

An ENTER implies [`LEAVE`][cmd-leave-id] if the unit is on a ship or in a building.

<!-- From [https://wiki.eressea.de/index.php?title=ENTER&oldid=7174] -->
