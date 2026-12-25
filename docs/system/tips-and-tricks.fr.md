---
# cSpell:locale fr
---

[](){ #tips-and-tricks-fr-id }

# Trucs et astuces

[](){ #you-dont-always-have-to-be-able-to-ride-a-horse-fr-id }

## Il n'est pas toujours nécessaire de savoir monter à cheval

Le commerce et le transport deviennent rentables dès le début de la partie.  
Même sans savoir monter à cheval, on peut emmener un cheval par personne, ce qui augmente la capacité de l'unité de 5,4 à 25,4 lbs.  
4 [trolls][trolls-fr-id]{title="Trolls"} peuvent même transporter un chariot et, avec 4 chevaux, atteindre une capacité de 223,2 lbs.  

Cela permet même à un petit groupe de transporter des pierres, des marchandises et autres objets lourds.  

## Comment équiper mes troupes

La meilleure armure est composée d'une [armure de plaques][platemail-fr-id] et d'un bouclier.  
Un calcul rapide montre qu'un guerrier équipé d'un bouclier, d'une armure et d'une épée pèse 6 lbs et est immobilisé.  
C'est pourquoi, autrefois, les chevaliers avaient des écuyers – et dans Eressea, des chevaux.  

Pour chaque tranche de 20 lbs de poids excédentaire, on équipe l'unité d'un cheval, et les troupes peuvent à nouveau se déplacer.  
Comme [déjà mentionné][you-dont-always-have-to-be-able-to-ride-a-horse-fr-id], il n'est même pas nécessaire de savoir monter à cheval.  
On peut également équiper 100 hommes de 70 armure de plaques et de 30 [cotte de mailles][chainmail-fr-id]; l'équipement de l'unité pèse alors exactement 540 lbs, soit sa capacité de charge maximale.  

!!! note
    Si l'adversaire inflige des dégâts très élevés par coup, il peut être préférable de remplacer l'armure de plates par une cotte de mailles, voire de l'omettre complètement, car sinon la probabilité de coup plus élevée n'est pas compensée par la protection de l'armure.

## Que doivent apprendre mes troupes ?

Les troupes apprennent l'[endurance][skill-endurance-fr-id]{title="Endurance"} et la [maîtrise des armes][combat-skills-fr-id].  
Selon le peuple, il arrive un moment où il est plus avantageux d'apprendre l'endurance que la maîtrise des armes.  
Finalement, chaque nouveau niveau de maîtrise des armes coûte autant de temps d'apprentissage que plusieurs niveaux d'endurance.  
Vous pouvez calculer quand ce point est atteint, ou vous baser sur la maîtrise des armes de vos ennemis – car il est absolument crucial de ne pas prendre beaucoup de retard sur eux.  

L'avantage de maîtriser deux compétences réside aussi dans le fait qu'il est plus facile d'avoir toujours des instructeurs disponibles, pour enseigner l'une ou l'autre compétence.  

## De quoi ai-je absolument besoin au premier tour ?

Peu importe le peuple et le besoin qui en découle en artistes ou collecteurs d'impôts par exemple, vous devez absolument former au moins une unité en [perception][skill-perception-fr-id]{title="Perception"} et peut-être une unité en [discrétion][skill-stealth-fr-id]{title="Stealth"} dès le premier tour pour éviter d'être distancé, car les peuples particulièrement doués en camouflage exploitent souvent leur capacité à voler lorsqu'elles en ont l'occasion.  

## Acheter de la marchandise

Bien que l'achat excessif augmente temporairement le prix d'une marchandise, il est conseillé d'en acheter davantage tant que ce prix reste inférieur au prix de vente.  
En général, une marchandise peut être vendue dans bien plus de régions que vous ne pouvez l'acheter, et les marchands peuvent vendre plusieurs marchandises différentes par tour.  
Il existe même des situations où il est judicieux d'acheter des marchandises à un prix supérieur au prix de vente maximal, mais c'est probablement aller trop loin.  

Le commerce te permet de gagner d'importantes sommes d'argent créées « à partir de rien », c'est-à-dire sans puiser dans les ressources régionales des paysans;  
c'est une opportunité à ne surtout pas manquer.  

## Nombre maximal d'unités dans une faction

**Une faction peut compter au plus 2&nbsp;500 unités**.  
Pour en créer de nouvelles lorsque la limite est atteinte, il faut d’abord dissoudre certaines unités en fusionnant plusieurs unités (les laisser mourir de faim, perdre des batailles ou utiliser l'ordre `GIVE 0` sont également possibles).  
Cependant, comme les unités vides ne sont dissoutes que peu de temps avant la fin de la séquence d'ordres, il est impossible de créer de nouvelles unités de cette manière avant la semaine suivante.  

Parfois, avec une petite astuce, on peut faire les deux en un seul tour : l’unité A transfère tout son personnel à l’unité B. L’unité A, désormais vide, peut recruter immédiatement (après l’ordre `GIVE`).  
La condition préalable est bien sûr de disposer de deux unités dans la région où l’on souhaite recruter et de pouvoir les combiner.  

## Les paysans comme éclaireurs

Les [paysans nomades][peasants-hike-fr-id] apportent des informations précieuses des régions voisines.  
Si le nombre de paysans dans une région augmente soudainement et bien plus vite que ne le permettrait la [croissance naturelle de la population rurale][population-growth-fr-id], la cause est la [migration de paysans][peasants-hike-fr-id] venus des régions voisines.  
Souvent, des monstres ayant élu domicile dans les environs et chassant les paysans en sont responsables.  
Une autre possibilité est que certains paysans ne trouvent pas de travail dans leur région d'origine.  

Conclusion : quiconque s'intéresse aux tendances démographiques jette également un œil aux régions voisines.  

## Entrepôt

Dans une région, un entrepôt est géré par une unité prioritaire (par exemple, le seigneur du plus ancien château) qui reçoit les marchandises excédentaires.  
Si une autre unité a besoin de ces marchandises, elle peut les récupérer (avec la réserve de ressources activée) grâce à l'ordre [`RESERVE`][cmd-reserve-fr-id].  
Il est important que l'entrepôt soit prioritaire car [`RESERVE`][cmd-reserve-fr-id] parcourt les unités de la région et prélève les objets nécessaires auprès de la première unité disponible qui les possède.  
De plus, cela permet de visualiser en un coup d'œil les objets disponibles.  

!!! tip
    Si l'entrepôt adopte un camouflage permanent, le stock devrait échapper à un espion peu compétent, errant ou nageant, appartenant à une faction hostile.  
    Une autre théorie suggère un niveau de perception élevé pour rendre l'entrepôt difficile à piller;  
    toutefois, un bon observateur de la même faction, en plus de la présence de l'entrepôt lui-même, suffirait également à empêcher le vol.  

[](){ #escaping-death-by-starvation-fr-id }

## Échapper à la mort par famine

L'ordre d'affichage des unités d'une faction dans un rapport définit la priorité à s'accaparer la nourriture.  
Les mages, les percepteurs, les tacticiens et autres unités importantes doivent donc être placés le plus haut possible.  
L'argent est presque toujours distribué du haut vers le bas (bien que cela ne soit pas garanti par le Maître de Jeu !).  

Si une région manque d'argent pour nourrir tout le monde, par négligence ou vol, les unités de rang supérieur s'accapareront la nourriture en premier, laissant les suivantes [mourir de faim][starvation-fr-id].  

Si un seul membre d'une unité souffre de la faim, l'unité entière subit le désavantage de voir ses compétences réduites de moitié.  
Par conséquent, placer une unité de 100 collecteurs d'impôts tout en bas d'une région n'est peut-être pas la meilleure stratégie.  

Les unités peuvent être triées dans l'ordre souhaité à l'aide de l'ordre' [`SORT`][cmd-sort-fr-id].

## Routes maritimes sûres

Avec de grandes factions, il est facile de perdre le fil dans la gestion de sa flotte.  
Un oubli d'ordre [`ROUTE`][cmd-route-fr-id] (ou NMR) peut facilement entraîner la poursuite du trajet d'un bateau déjà arrivé à destination, et qui finira par s'échouer contre une montagne au tour suivant.  
Pour éviter cela, termine les ordres [`ROUTE`][cmd-route-fr-id] par une double `PAUSE`, par exemple :

`ROUTE NE NE NE NE E E E E E E NW NW NW SE PAUSE PAUSE`

Cela a pour effet de définir l'ordre par défaut pour le tour suivant sur `ROUTE PAUSE NE NE NE NE E E E E E E NW NW NW SE PAUSE` lorsque le dernier ordre `PAUSE` est atteint.  
Un message d'erreur s'affiche alors, mais le bateau ne bouge plus.  

## Unités `TEMP`

Avec les unités `TEMP`, vous pouvez faire toutes sortes de choses et contourner les restrictions que le jeu impose par excès de prudence.  
Par exemple, vous pouvez quitter un bâtiment ou un bateau et vous ne savez pas ce qui va se passer ? C'est très simple.  

```text
GIVE TEMP 123 ALL
GIVE TEMP 123 ALL MEN
MAKE TEMP 123
    ; ... NAME et autres nouveaux ordres de l'unité
END
GIVE neu COMMAND
```

L'unité vide transmet fidèlement le commandement à l'unité appropriée et la nouvelle unité `TEMP` prend le relais de l'ancienne (avec un nouvel identifiant).  

## Mon bateau échoue à prendre la mer alors qu'il n'est pas surchargé

Il arrive parfois qu'un message indique qu'un bateau n'a pas pu partir en raison d'une surcharge.  
Cependant, après vérification, il s'avère que le bateau n'est en réalité pas surchargé.  

Il ne s'agit généralement pas d'un bug, mais plutôt d'une surcharge du bateau liée à un volume trop important d'argent, ensuite dépensé.  
Comme l'ordre `MOVE` précède la maintenance des unités dans la [séquence des ordres][orders-sequence-fr-id], le bateau était encore surchargé lors de sa tentative de départ.  
Parfois, l'erreur est également due à des unités exécutant l'ordre `WORK`.  
Tout semble normal dans le rapport, mais l'unité surcharge le bateau en argent, qu'elle consomme ensuite après la phase de déplacement.  

## Voir aussi

- [Code de conduite][code-of-conduct-fr-id]

<!-- From [https://wiki.eressea.de/index.php?title=Tipps\_und\_Tricks&oldid=6990] -->
