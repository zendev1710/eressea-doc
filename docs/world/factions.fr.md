---
# cSpell:locale fr
---

[](){ #factions-fr-id }

# Faction

Dans Eressea, un joueur dirige ce que l'on appelle une **faction**.  

Une faction est au départ composée d'une seule **unité** d'une personne, puis progressivement d'un grand nombre d'unités.  

Une unité est composée d'une, de quelques ou même de milliers de personnes du **[peuple][races-fr-id]** de la faction.  

Chaque unité peut posséder autant d'objets et [d'argent][money-fr-id] (***silver***) qu'elle le souhaite, et peut apprendre toutes les [compétences][skills-fr-id] d'Eressea.  
Vous pouvez donner aux unités des [ordres][orders-fr-id] à chaque tour, qu'elles exécuteront du mieux possible.

Vous êtes éliminé du jeu lorsque votre faction n'a plus aucun membre, c'est-à-dire lorsque toutes les unités ont été détruites ou dissoutes, ou lorsque aucun ordre n'a été reçu pendant cinq tours consécutifs (5 NMR).

[](){ #units-fr-id }

## Unités

La faction commence la partie avec une **unité**, composée d'une personne avec 2&nbsp;500 Silver, 10 Bois, 4 Pierres et un [cadeau de bienvenue spécifique au peuple choisi][start-of-the-6th-world-fr-id].

!!! Tip "Astuce"
    Si vous ne savez pas à quoi sert l'objet cadeau, essayez l'ordre [`SHOW <Item>`][cmd-show-fr-id].

Cette première personne n'est en aucun cas spéciale;  
il s'agit simplement de la première personne appartenant à votre nouvelle faction.  
Vous pouvez [recruter][recruiting-fr-id] de nouvelles personnes, également [produire des objets][items-fr-id], construire des [bâtiments][buildings-fr-id] ou des [bateaux][ships-fr-id], capturer des [chevaux][horse-and-carriage-fr-id], forger des [armes][weapons-fr-id] et ainsi de suite.  

Les nouvelles unités sont créées en les générant avec une unité existante à l'aide de l'ordre [`MAKE TEMP`][cmd-make-fr-id].  
Une nouvelle unité n'a pas encore de personnes : vous devez d'abord y [transférer][cmd-give-fr-id] les personnes d'une autre unité ou en recruter, ce qui nécessite de [l'argent][expenses-fr-id].  
Les unités créées par des unités sur des bateaux ou dans des bâtiments commenceront à l'intérieur du même bateau ou bâtiment.  

Une faction ne peut pas avoir plus d'un certain nombre d'unités, connu sous le nom de **limite d'unités**.  
Celle-ci est actuellement de 2&nbsp;500 unités et est également affichée dans le rapport.  
La limite d'unités empêche la création de nouvelles unités.  
Cela n'a pas d'importance si des unités sont dissoutes plus tard dans le tour.  
Dans certaines circonstances, il est possible qu'une faction ait plus d'unités que la limite d'unités.  
Les unités en trop ne sont pas supprimées; il n'est alors plus possible de créer de nouvelles unités jusqu'à ce que le nombre d'unités soit à nouveau inférieur à la limite.  

Exemple d'unités :
<!-- TODO translate comments in french -->
```text
  * Konrad Rabenhelm (tb2), 1 human, front, guard the region, skills:
    melee 1, taxation 2, has: sword, 20 silver, "TAX";

    Konrad Rabenhelm is a typical knight of his Order. The Order of the 
    Justice is known for being dark and reserved
    members. They all seem to be gnawing at a dark experience.
       
  - Clan Ambassador (2ow), anonymous, 1 dwarf, has: horse,
    silverbag; The ambassador is looking for friendly peoples
    and those who want to become friends.
       
  + Pebble Noses (kies), Rock Friends (135), 4 trolls, has: 1 cart, 30 gems.
```

Vos propres unités sont marquées du caractère '*'.  
Les unités des autres factions sont marquées d'un '-', ou '+' si vous [êtes allié][alliances-fr-id] à cette faction.

Chaque unité possède un identifiant unique (ID) attribué par le système et utilisé pour tous les ordres.  
Dans le premier cas ici l'ID est ***tb2***.  
Dans Eressea, les identifiants des unités sont définis en *base 36*, donc constitués uniquement de caractères alphanumériques en minuscules.  

Chaque unité a également un nom ("Konrad Rabenhelm") ainsi peut-être qu'une description (après le point-virgule).  
Ensuite, les possessions visibles et, si l'information.  
La plupart des descriptions que vous rencontrerez au cours du jeu seront en allemand, car la majorité des joueurs est également allemande.  
Vous pouvez utiliser la langue qui vous convient pour nommer et décrire vos unités, mais gardez à l'esprit l'impact que cela peut avoir sur l'expérience de vos co-joueurs.est disponible, les compétences sont indiquées.

Cette première unité de l'exemple est l'unité de la faction qui a reçu ce rapport.  
Elle est composée d'un Humain de sa propre faction (non affiché), possède 20 Silver et peut se battre en [mêlée][skill-melee-fr-id]{title="Melee"}, compétence dans laquelle l'unité est de niveau 1.  
Il maîtrise [taxation][cmd-tax-fr-id] au niveau 2 (pour plus de détails : les [compétences][skills-fr-id]).  
Comme vous pouvez le voir, Konrad a également une [épée][sword-fr-id]{title="Sword"}.  
"`TAX`" est ce qu'on appelle un ordre par [défaut][cmd-default-fr-id].  
Si l'unité ne reçoit pas de nouveaux ordres pour le prochain tour, elle continuera à collecter des taxes.  
Un seul ordre par défaut est donné dans le NR, mais les unités peuvent parfois en avoir plus d'un.  
Ils ne seront listés que dans le CR ou dans les modèles d'ordres.  
Plus d'informations à ce sujet dans le chapitre [ordres][orders-fr-id].

Les unités ont un statut de combat (posture en combat), qui dans ce cas est "front" (devant).  
Les détails sont expliqués dans le chapitre sur la [guerre][war-fr-id] dans la section sur [lignes de combat][combat-rows-fr-id] et l'explication de l'ordre [`COMBAT`][cmd-combat-fr-id].

Une unité peut garder une région (pour plus de détails sur les conséquences, voir [`GUARD`][cmd-guard-fr-id]).  
Cela sera noté par `guards the region` dans le rapport.

Enfin, une unité peut [perdre en vitalité][health-status-fr-id] lors d'un [combat][war-fr-id] ou d'une [famine][starvation-fr-id].  

L'unité suivante porte l'identifiant ***2ow***, est composée d'un nain, d'un cheval et d'une [bourse d'argent][silverbag-fr-id]{title="Silverbag"}.  
Cela signifie qu'elle possède au moins 500 silver.  
Si elle avait plus de 5&nbsp;000 silver, vous verriez un coffre d'argent.  
Vous ne pouvez pas voir à quelle faction appartient l'unité car elle est [masquée][cmd-hide-fr-id], c'est-à-dire qu'elle ne révèle pas la faction à laquelle elle appartient.  
Ce n'est probablement pas un choix très judicieux pour un "Botschafter" (ambassadeur), car vous n'avez même pas l'adresse e-mail de la faction.  
La seule chose que vous pouvez faire est de lui envoyer un [`MESSAGE`][cmd-message-fr-id].

Enfin, des alliés [Trolls][trolls-fr-id]{title="Trolls"} transportent des [gemmes][gem-fr-id]{title="Gems"}.  
En plus des [Humains][humans-fr-id]{title="Humans"}, [Nains][dwarves-fr-id]{title="Dwarves"}, et [Trolls][trolls-fr-id]{title="Trolls"}, il y a beaucoup d'autres peuples en Eressea.  
Plus d'information : [les peuples][races-fr-id].

Vous ne disposez que d'informations limitées sur les unités étrangères.  
Leur statut au combat, leurs blessures, leurs compétences, leur groupe, leur camouflage de faction ou de peuple, leur statut de héros et leurs sorts sont cachés.  
La plupart des objets sont visibles, mais l'argent, les herbes et les objets magiques ne sont pas visibles en détail.

[](){ #dissolving-units-fr-id }

### Dissolution des unités

Si une unité se retrouve sans personne à la [fin du tour][orders-sequence-fr-id] (que ce soit à cause de la famine, en donnant des personnes ou en ne les obtenant jamais), elle sera dissoute.  
Ses objets vont à une unité de votre faction, s'il y en a une, ou à une faction alliée sinon (elle doit avoir [`HELP silver`][cmd-help-fr-id] envers cette faction, qui elle doit avoir `HELP GIVE` envers la notre).  
En général, c'est à la première unité dans l'ordre du rapport que tout revient.  
Si les deux options ne sont pas possibles, l'argent et les chevaux vont à la région et tous les autres objets sont perdus.

Expérience de jeu (Solthar) :

Il est arrivé que des objets magiques spéciaux produisent une énergie impie qui maintenait leurs porteurs dans un état entre la vie et la mort.  
Cependant, ils n'étaient plus sous le contrôle de leur ancienne faction.

## Voir aussi

- [Réserve de faction][faction-pool-fr-id]
- [Ordres][orders-fr-id]

Poursuivre la lecture : [les peuples][races-fr-id].

<!-- From [https://wiki.eressea.de/index.php?title=Parteien/fr&oldid=16447] -->
