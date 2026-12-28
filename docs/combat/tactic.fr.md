<!-- cSpell:locale fr -->

[](){ #tactics-fr-id }

# Tactique

## Tacticien

Avant la bataille, le meilleur tacticien de toutes les unités participantes est désigné.  
Le camp ayant le meilleur tacticien gagne [le tour de tacticien][tactician-round-fr-id] :
par une manœuvre habile, il attire l'ennemi dans une embuscade et ses alliés peuvent frapper par surprise avant le premier tour de combat avec une certaine chance, sans que l'ennemi puisse aussi attaquer pendant ce tour.  

Si deux tacticiens ou plus de différents camps sont aussi bons l'un que l'autre, ils peuvent tous frapper lors du tour de tacticien.  
La chance de porter ce coup est de 10 % pour chaque point de compétence entre le meilleur tacticien de son camp et le meilleur tacticien du camp adverse, bonus ou malus inclus.  
À partir d'une différence de compétence de 10, tous les alliés frappent une fois.  
Pour le rechargement, le tour du tacticien compte également, une arbalète qui a tiré pendant le tour du tacticien tire donc une 2^e^ fois au tour 3 au lieu du tour 4.  
Le tour de tactique permet également une tentative de fuite supplémentaire.  

## Bonus de tactique en fonction de la situation

Un tacticien qui [combat][cmd-combat-fr-id] en 1^re^ ligne reçoit un bonus de +1 à son niveau de compétence en [Tactique][tactics-fr-id].  
S'il se trouve en 3^e^ ou 4^e^ ligne, sa compétence est réduite de 1.  

La compétence en [Tactique][tactics-fr-id] bénéficie également de quelques bonus raciaux qui dépendent du terrain.  

<!-- TODO: vérifier dans les règles pour la dernière ligne (autres peuples ?) -->
<!-- TODO: adapter la table pour pouvoir trier sur le type de terrain -->

<div class="sortable" markdown="1">

| Peuple  | Terrain           | +/-Tactique |
|---------|-------------------|:-----------:|
| Elfe    | Forêt             |     +2      |
| Nain    | Montagne, Glacier |     +1      |
| Insecte | Marais, Désert    |     +1      |
|         | Montagne, Glacier |     -1      |

</div>

Les insectes reçoivent également un bonus supplémentaire à la Tactique lorsqu'ils apparaissent en masse.  
Un tacticien insecte reçoit un bonus de log10(nombre de combattants dans son armée)-1 pour la Tactique.  
Cela peut aussi donner un malus si le nombre de combattants est très faible !  

Important : seuls les combattants de l'armée comptent réellement.  
Il faut donc éviter de faire des groupes différents.  
Les troupes des alliés ne comptent pas.  

| Nombre d'insectes combattants | 1-9 | 10-99 | 100-999 | 1&nbsp;000-9&nbsp;999 | 10&nbsp;000-99&nbsp;999 | 100&nbsp;000-999&nbsp;999 |
|-------------------------------|:---:|:-----:|:-------:|:---------------------:|:-----------------------:|:-------------------------:|
| +/-TactiUE                    | -1  |   -   |   +1    |          +2           |           +3            |            +4             |

<!-- TODO :formule -->

## Inspiration

Afin d'introduire un peu "d'inspiration" et de chance, chaque tacticien reçoit un bonus aléatoire qui commence à 0 et peut devenir très important, avec une probabilité de plus en plus faible au fur et à mesure que le bonus augmente.  
Si une unité de tacticiens est composée de plusieurs personnes, le dé est lancé une fois pour chaque personne.

<div class="sortable" markdown="1">

| Probabilité | +Tactique | Autre                |
|------------:|:---------:|----------------------|
|   40&nbsp;% |    +0     |                      |
|   30&nbsp;% |    +1     |                      |
|   20&nbsp;% |    +2     |                      |
|    7&nbsp;% |    +3     |                      |
|    3&nbsp;% |    +3     | nouveau lancé de dés |

</div>

Il en résulte, selon le nombre de tacticiens, les bonus d'inspiration moyens suivants :

| Nombre de tacticiens | 1    | 3    | 12   | 44   | 129  | 410  | 1&nbsp;480 |
|----------------------|------|------|------|------|------|------|------------|
| Bonus  moyen         | 1,03 | 1,96 | 3,05 | 4,03 | 5,03 | 6,03 | 7,03       |

Cela signifie que 12 tacticiens de niveau N atteignent en moyenne le même niveau qu'un tacticien de niveau N+2.  
On peut donc (aussi) remplacer le manque de niveau des tacticiens par la masse, mais cela devient relativement vite très cher.

## Voir aussi

- [La guerre][tactician-round-fr-id]

<!-- From [https://wiki.eressea.de/index.php?title=Taktik/fr&oldid=13466] -->
