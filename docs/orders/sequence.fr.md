---
# cSpell:locale fr
alias: orders-sequence-fr-id
---

[](){ #orders-sequence-fr-id }

# Séquence des ordres

Les ordres d'Eressea sont exécutés dans un ordre fixe.  
Les ordres qui sont dans une même séquence sont exécutés en même temps ou l'ordre d'exécution n'a aucune importance.

<!-- TODO: add piracy in sequence? -->
<!-- TODO: a word about commands which are not orders (next, unit, locale, eressea)? about learn auto? -->
1. Les nouveaux ordres par défaut sont définis
2. [`GROUP`][cmd-group-fr-id], [`MAKE TEMP`][cmd-make-fr-id]
3. [`NAME`][cmd-name-fr-id], [`DESCRIBE`][cmd-describe-fr-id], [`GUARD NOT`][cmd-guard-fr-id], [`HELP`][cmd-help-fr-id], [`COMBAT`][cmd-combat-fr-id], [`COMBATSPELL`][cmd-combatspell-fr-id], [`HIDE`][cmd-hide-fr-id], [`ORIGIN`][cmd-origin-fr-id], [`SHOW`][cmd-show-fr-id]
4. [`BANNER`][cmd-banner-fr-id], [`EMAIL`][cmd-email-fr-id], [`OPTION`][cmd-option-fr-id], [`PASSWORD`][cmd-password-fr-id]
5. [`CONTACT`][cmd-contact-fr-id]
6. [`MESSAGE`][cmd-message-fr-id]
7. [`ENTER`][cmd-enter-fr-id]; 1er essai
8. [`USE`][cmd-use-fr-id]
9. [`LEAVE`][cmd-leave-fr-id]
10. [`ENTER`][cmd-enter-fr-id]; 2ème essai
11. [`ATTACK`][cmd-attack-fr-id]
12. [`RESERVE`][cmd-reserve-fr-id], [`CLAIM`][cmd-claim-fr-id]
13. [`ENTER`][cmd-enter-fr-id]; 3ème essai
14. [`GIVE CONTROL`][cmd-give-fr-id]
15. [`FORGET`][cmd-forget-fr-id]
16. [`GIVE`][cmd-give-fr-id]
17. [`RECRUIT`][cmd-recruit-fr-id][^1]
18. [`DESTROY`][cmd-destroy-fr-id]
19. [`FOLLOW`][cmd-follow-fr-id] est défini
20. [`PROMOTE`][cmd-promote-fr-id]
21. [`PAY NOT`][cmd-pay-not-fr-id] définit pour la fonctionnalité et les coûts d'entretien du bâtiment concerné.
22. Les coûts d'entretien des bâtiments soumis à l'obligation d'entretien s'appliquent ; sinon, ils n'ont aucune fonctionnalité !
23. [`QUIT`][cmd-quit-fr-id]
24. [`CAST`][cmd-cast-fr-id]
25. [`TEACH`][cmd-teach-fr-id]
26. [`LEARN`][cmd-learn-fr-id]
27. [`MAKE TEMP`][cmd-make-fr-id][^1]
28. [`RESEARCH`][cmd-research-fr-id], [`PLANT`][cmd-plant-fr-id], [`SPY`][cmd-spy-fr-id], [`GROW`][cmd-grow-fr-id]
29. [`ENTERTAIN`][cmd-entertain-fr-id][^1]
30. [`WORK`][cmd-work-fr-id][^1]
31. [`TAX`][cmd-tax-fr-id][^1]
32. [`BUY`][cmd-buy-fr-id][^1]
33. [`SELL`][cmd-sell-fr-id][^1]
34. [`STEAL`][cmd-steal-fr-id][^1]
35. Les bateaux dont l'équipage est insuffisant subissent des dommages
36. [`ENTER`][cmd-enter-fr-id]; 4ème essai
37. [`MOVE`][cmd-move-fr-id] et [`ROUTE`][cmd-route-fr-id], incluant [`RIDE`][cmd-ride-fr-id] et [`CARRY`][cmd-carry-fr-id] sont exécutés et les unités ayant reçu l'ordre `FOLLOW` d'autres unités le font.
38. [`GUARD`][cmd-guard-fr-id] cela n'est possible que si l'unité n'a pas bougé.
39. Les bateaux dérivent en haute mer
40. [`DEFAULT`][cmd-default-fr-id]
41. Les unités vides sont supprimées
42. Les paysans, les chevaux et les forêts se multiplient, si possible ; des paysans se déplacent vers d'autres régions.
43. Les Silver pour l'entretien des unités est déduit
44. [`SORT`][cmd-sort-fr-id]
45. [`NUMBER`][cmd-number-fr-id]

Les ordres ne doivent toutefois pas nécessairement être saisis dans cet ordre.  
Il est tout à fait permis d'écrire :

```text
GIVE TEMP xyz 300 Silver
MAKE TEMP xyz
    RECRUIT 1
    COMBAT NOT
    LEARN FORESTRY
END
```

La nouvelle unité est d'abord créée, ne se bat pas, reçoit 300 Silver, recrute 1 personne et apprend finalement la [sylviculture][skill-forestry-fr-id]{title="Forestry"} - bien que cela ne corresponde pas à l'ordre dans lequel les ordres ont été saisis.

[](){ #notes-fr-id }

## Notes explicatives

Les ordres de rang égal émanant de différentes unités sont normalement traités dans l'ordre dans lequel ils apparaissent dans le rapport.  
Ainsi, par exemple, d'abord tous les ordres `GIVE` de la première unité, puis tous les ordres `GIVE` de la deuxième unité, ensuite tous les ordres `RECRUIT` de la première unité, puis de la seconde et ainsi de suite.  
La [réserve d'objets][items-pool-fr-id] fonctionne également généralement dans cet ordre : les unités placées en premier dans l'ordre au NR sont d'abord « interrogées » pour savoir si elles peuvent donner un objet.  
Cependant, la prévalence peut être modifiée par certains ordres.  
Ceux-ci incluent `ENTER, LEAVE, MAKE TEMP, GIVE CONTROL` et `GIVE SHIP`.  
Le comportement exact n'est pas garanti ! Par conséquent, en cas de doute, vous devez donner des ordres de telle manière que l'ordre des unités ne joue aucun rôle.

Pour les ordres dont le résultat a une limite supérieure, par exemple la quantité maximale d'arbres dans la région pour `MAKE wood`, le nombre maximal de recrues pour `recruter` ou l'argent de la région pour `ENTERTAIN` et `TAX`, il peut arriver que plusieurs unités soient en concurrence.  
Dans ce cas, on essaie de répartir le bien rare au prorata de la quantité que chaque unité pourrait produire s'il était illimité.  
Dans ce cas, il peut y avoir des écarts et une unité peut éventuellement se retrouver sans rien.  
Les ordres `SELL`, `BUY` et `WORK` sont également concernés.

ENTER - 1er / 2ème / 3ème / 4ème essai  
Cela signifie qu'il est encore possible d'entrer dans un château avant une attaque.  
Après le combat, on peut réessayer, car les anciens propriétaires peuvent être morts entre-temps ou avoir pris la fuite.

Cela ne signifie pas que les unités qui quittent un bateau peuvent attaquer dans le même tour, car le serveur se souvient de qui a quitté un bateau et en conséquence l'en empêche.

## Voir aussi

- [Ordres][ordres]

Poursuivre la lecture : [tableau récapitulatif des ordres][list-of-orders-fr-id].

[^1]: ordres divisés "équitablement"; voir les [notes explicatives][notes-fr-id].

<!-- From [https://wiki.eressea.de/index.php?title=Befehlsreihenfolge/fr&oldid=13985] -->
