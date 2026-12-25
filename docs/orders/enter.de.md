---
# cSpell:locale de
---

[](){ #cmd-enter-de-id }

# `BETRETE`

**`BETRETE`**` BURG `*`gebäude-nr`*  
**`BETRETE`**` SCHIFF `*`schiff-nr`*  

Betritt das angegebene [Gebäude][buildings-de-id] oder [Schiff][ships-de-id].  
Die Einheit mit dem [Kommando][units-and-buildings-de-id] über das Gebäude oder Schiff muss den Zutritt erlauben.  
Das tut sie, wenn sie zur eigenen Partei gehört, [`HELFE BEWACHE`][cmd-help-de-id] für die eigene Partei gesetzt hat oder in dieser Runde den [`KONTAKTIERE`][cmd-contact-de-id] Befehl für die Einheit gibt.  
Anderenfalls wird der Zutritt verweigert.

Ein BETRETE impliziert [`VERLASSE`][cmd-leave-de-id], wenn die Einheit sich auf einem Schiff oder in einem Gebäude befindet.

<!-- TODO: exclude E3 from documentation -->
**[E3A — Das Dritte Zeitalter][the-third-age-de-id]**

Ein Ausnahme sind Gebäudebesitzer. Diese müssen entweder ein explizites [`VERLASSE`][cmd-leave-de-id] setzen, oder [GIB][cmd-give-de-id] KOMMANDO verwenden.

BETRETE hat immer Vorrang vor [`VERLASSE`][cmd-leave-de-id], wenn beide Befehle gegeben werden.

Es ist durchaus möglich, auf hoher See von einem Schiff auf ein anderes zu wechseln.

Spielererfahrung: Solthar Um in E3 ein Gebäude zu verlassen und gleichzeitig das Kommando weiterzugeben, kann man Folgendes machen:

```text
VERLASSE
BETRETE BURG b2
GIB u2 KOMMANDO
```

<!-- From [https://wiki.eressea.de/index.php?title=BETRETE&oldid=7174] -->
