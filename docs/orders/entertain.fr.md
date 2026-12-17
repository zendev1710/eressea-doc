---
# cSpell:locale fr
alias: cmd-entertain-fr
---

# `ENTERTAIN`

**`ENTERTAIN`**`[`*`Amount`*`]`  

L'unité passera le tour à divertir les paysans.  

Vous pouvez gagner jusqu'à 20 silver par personne et par niveau de compétence en [divertissement][skill-divertissement-id]{title="Entertainment"}.  
Mais les paysans ne dépensent que 5 % de leur argent en divertissement.
Si plus d'unités tentent d'entretenir les paysans que ce que ces derniers peuvent payer, l'argent sera réparti entre toutes les unités d'entretien.  
Si vous spécifiez un montant, l'unité gagnera au maximum ce montant.  

Supposons que les paysans d'une région possèdent 1&nbsp;200 silver.
Les artistes pourront alors gagner un maximum de 1&nbsp;200 ÷ 20 = 60 silver.  

Considérons maintenant deux unités : A a 1 personne avec un niveau 1 en divertissement, et B a 2 personnes avec un niveau 2 en divertissement.  
A pourrait gagner 1×1×20=20 silver, B pourrait gagner 2×2×20=80 silver; total 100 silver.  

Puisque seulement 60 silver sont disponibles, ceux-ci seront divisés en proportion d'environ 20 / 80.  
Ainsi, l’unité A reçoit environ 1/5 et l’unité B environ 4/5 de l’argent disponible.  
Cela fait environ 12 silver pour A et 48 silver pour B.  

Les unités à bord d'un bateau présent dans une région gardée ne peuvent ni [travailler][cmd-work-fr] ni divertir (voir [`GUARD`][cmd-guard-fr] et [`HELP`][cmd-help-fr]).

La limite de collecte des impôts d'une région indique la quantité totale d'argent qui peut être retirée aux paysans (hors [commerce][le-commerce]) sans qu'ils partent.  
Il est aussi élevé que le surplus de revenu des paysans.

## Voir aussi

- [Argent][argent]

<!-- From [https://wiki.eressea.de/index.php?title=ENTERTAIN&oldid=16748] -->

[cmd-work-fr]: [[cmd-work-fr]]
[cmd-guard-fr]: [[cmd-guard-fr]]
[cmd-help-fr]: [[cmd-help-fr]]
