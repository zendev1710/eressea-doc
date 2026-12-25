---
# cSpell:locale fr
alias: cmd-attack-fr
---

[](){ #cmd-attack-fr-id }

# `ATTACK`

**ATTACK**&nbsp;&lt;unit-id&gt; [^1]  

Ordre pseudo-long [^1].  

Cet ordre déclenche l'attaque de l'unité spécifiée présente dans la région de l'attaquant.  
Un ordre `ATTACK` doit être donné pour chaque unité à attaquer.  

Les unités qui ne [combattent][cmd-combat-fr-id] ni à l'avant (`COMBAT` ou `COMBAT AGGRESSIVE`) ni à l'arrière (`COMBAT REAR` ou `COMBAT DEFENSIVE`) ne peuvent pas attaquer.  

Au cours des premiers tours, une faction est [immunisée][puppy-protection-fr-id] contre les attaques.  

## Voir aussi

- [La guerre][guerre]
- Ordre [`COMBAT`][cmd-combat-fr-id]

[^1]: `ATTACK` est un [ordre pseudo-long][short-and-long-orders-fr-id] : c'est un ordre court dans le sens où plusieurs ordres  `ATTACK` peuvent être donnés;
c'est un ordre long parce qu'il exclut d'autres ordres longs si un combat « long » se produit effectivement.
Le moment où un combat « long » se produit est expliqué dans la section [fin de la bataille][end-of-battle-fr-id].

<!-- From [https://wiki.eressea.de/index.php?title=ATTACK&oldid=16719] -->
