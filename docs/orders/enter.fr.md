---
# cSpell:locale fr
alias: cmd-enter-fr
---

[](){ #cmd-enter-fr-id }

# `ENTER`

**`ENTER`**` BUILDING `*`building-id`*  
**`ENTER`**` SHIP `*`ship-id`*  

Permet d'entrer dans le [bâtiment][buildings-fr-id] ou le [bateau][ships-fr-id] spécifié.  

L'unité qui [contrôle][units-and-buildings-fr-id] le bâtiment ou le bateau doit autoriser l'accès.  
L'entrée réussit si l'unité propriétaire appartient à une autre faction mais a défini [`HELP GUARD`][cmd-help-fr-id] pour la faction demandant l'entrée, ou si elle donne l'ordre [`CONTACT`][cmd-contact-fr-id] pour l'unité requérante au même tour de jeu.  
Dans le cas contraire, l'accès sera refusé.

Un ordre `ENTER` nécessite au préalable un ordre [`LEAVE`][cmd-leave-fr-id] si l'unité requérante est déjà sur un bateau ou dans un bâtiment.

<!-- From [https://wiki.eressea.de/index.php?title=ENTER&oldid=7174] -->
