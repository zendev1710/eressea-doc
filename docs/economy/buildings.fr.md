---
# cSpell:locale fr
alias: batiments
---

[](){ #batiments-id }

# Bâtiments

Il existe différents types de bâtiments dans Eressea qui offrent de multiples avantages.  

[](){ #buildings-maintenace-fr-id }

## Maintenance

À l'exception des [châteaux][chateaux]{title="Castles"} et des [monuments][monument-fr-id]{title="Monuments"}, tous les bâtiments ont un coût de maintenance récurrent pour assurer leur fonctionnement.  

Ces coûts de maintenance sont généralement indépendants de la taille du bâtiment et doivent être acquittés au début du tour par le propriétaire du bâtiment, entre l'ordre [`GIVE`][cmd-give-fr] et les ordres longs (voir [Séquence des ordres][sequence-des-ordres]).  
Une unité ne peut donc pas collecter des impôts puis ensuite s'acquitter des coûts de maintenance d'un bâtiment dont il est propriétaire avec l'argent ainsi collecté.  
S'il n'y a pas suffisamment d'argent avant la collecte des impôts, le bâtiment ne fonctionnera pas.  

La maintenance est entièrement dûe dès que le bâtiment est construit; mais pas au tour où il est commencé avec l'ordre [`MAKE`` `*`type bâtiment`*][cmd-make-fr].  
Cela a pour conséquence que les bâtiments qui sont achevés en un seul tour ne fonctionnent pas pendant la semaine de construction, car aucune maintenance n'a été payée au début de la semaine.  

Si l'on manque de Silver, ou si l'on n'utilise pas un certain bâtiment au cours d'une semaine et que l'on souhaite économiser sa maintenance, l'unité commandant le bâtiment (voir section suivante) peut faire en sorte que la maintenance ne soit pas payée ce tour en utilisant l'ordre [`PAY-NOT`][cmd-pay-not-fr].  
Le bâtiment n'a alors bien sûr aucune utilité pendant cette semaine.  

## Unités et bâtiments

Sous un bâtiment sont listées toutes les unités qui se trouvent à l'intérieur.  
La première unité en a le commandement du bâtiment, elle est le propriétaire.  
Elle détermine quelles autres unités peuvent y entrer, et elle peut renommer et décrire le bâtiment.  
L'unité propriétaire du plus grand château d'une région peut même renommer et décrire la région sur laquelle elle règne.  

L'effet des bâtiments (y compris les châteaux) est comptabilisé unité par unité.  
Les unités qui ne rentrent plus - même partiellement - dans la capacité encore disponible ne reçoivent donc pas de bonus grâce au bâtiment - même si elles sont la seule unité !  

S'il y a plusieurs unités dans un bâtiment, elles sont interrogées dans l'ordre, de haut en bas.  
La première unité trop grande "verrouille" alors le bâtiment pour celles qui suivent, même si les unités suivantes pourraient rentrer si la trop grande n'était pas là.  
L'ordre [`SORT`][cmd-sort-fr] permet de remédier à cette situation.  

## Construction

Les bâtiments sont construits et améliorés (agrandis) avec l'ordre [`MAKE`` `*`type bâtiment`*][cmd-make-fr].  

Comme pour les autres ordres de production, la capacité de construction dépend du niveau de compétence en [maçonnerie][maconnerie]{title="Masonry"}, de la taille de l'unité qui bâtit, et du niveau de compétence minimum requis.  

Une unité peut construire (niveau de compétence x personnes / niveau minimum) points de "taille" par tour;  

Vous pouvez donc facilement construire une tour en un tour avec une unité suffisamment compétente et des pierres en quantité suffisante.  

## Voir aussi

- [Châteaux][chateaux]{title="Castle"}
- [Bâtiments spéciaux][batiments-speciaux]
- [Production][production-fr-id]
- [Dépenses][depenses]

Poursuivre la lecture : [les châteaux][chateaux]{title="Castle"}.

<!-- From [https://wiki.eressea.de/index.php?title=Gebäude/fr&oldid=16680] -->

[cmd-give-fr]: [[cmd-give-fr]]
[cmd-make-fr]: [[cmd-make-fr]]
[cmd-pay-not-fr]: [[cmd-pay-not-fr]]
[cmd-sort-fr]: [[cmd-sort-fr]]
