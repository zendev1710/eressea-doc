---
# cSpell:locale fr
alias: cmd-reserve-fr
---

[](){ #cmd-reserve-fr-id }

# `RESERVE`

**`RESERVE`**` `*`number`*` `*`Item`*  
**`RESERVE`**` ALL `*`Item`*  
**`RESERVE`**` EACH `*`number`*` `*`Item`*  

Cela permet à une unité de prendre et de « sauvegarder » des objets ou de l’argent provenant d’autres unités de la région.  
L'unité prend ses marchandises dans n'importe quelle unité (généralement de haut en bas selon l'ordre dans le NR), à moins que cette unité n'ait réservé cet objet (voir [réserve d'objets][items-pool-fr-id] !).  

Avec l'ordre `RESERVE ALL <Item>`, une unité réserve tout ce qu'elle possède de l'élément spécifié.  

Avec l'ordre `RESERVE EACH <quantité> <Item>`, le nombre d'items spécifié est réservé **par personne dans l'unité**.  

```text
RESERVE EACH 100 Silver
```

Pour une unité de 10 personnes, 100 silver sont réservés pour chaque personne, soit 1&nbsp;000 silver réservés au total pour l'unité.  

## Sources d'erreur

- Une unité `TEMP` ne peut pas réserver ! Les objets tout comme l'argent doivent leur être donnés en utilisant l'ordre [`GIVE`][cmd-give-fr-id]
- L'ordre `RESERVE` s'exéute avanr les ordres [`GIVE`][cmd-give-fr-id] et [`RECRUIT`][cmd-recruit-fr-id] dans la [séquence des ordres][orders-sequence-fr-id].
  Donc l'instruction `EACH` s'applique sur le nombre de personnes **avant** passation et recrutement
- Si les unités d'une faction réservent plus d'un objet donné que ce qui est disponible dans la région (dans la réserve d'objets) dans son ensemble, le résultat est difficile à prédire.
  Pour plus de détails, voir [Réserve d'objets¶][items-pool-fr-id]
- Si le même article est réservé plusieurs fois par une même unité, seule le dernier ordre est valable et pris en compte

## Exemples

Avec :

```text
RESERVE EACH 1 Sword
RESERVE EACH 1 Shield
GIVE depo ALL
```

Une unité peut conserver une arme et un bouclier par personne, même après une bataille perdue, et donner tout le reste (butin) à une unité de dépôt.  

Avec :

```text
@RESERVE 100 Silver
RESERVE 1 Sword
RESERVE 50 Silver
```

L'unité réservera une épée et 50 Silver.  

## Voir aussi

- [Réserve d'objets][items-pool-fr-id]
- [`GIVE`][cmd-give-fr-id]

<!-- From [https://wiki.eressea.de/index.php?title=RESERVE&oldid=14809] -->
