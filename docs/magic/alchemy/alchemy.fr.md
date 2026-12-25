---
# cSpell:locale fr
---

[](){ #alchemy-fr-id }

# Alchimie

Dans Eressea, l'alchimie est l'art de transformer des substances naturelles (plantes) en potions.

[](){ #potions-fr-id }

## Potions

Dans le monde d'Eressea, les potions ne sont pas de simples breuvages.
Ce sont de puissants outils capables de renverser le cours des événements et d'influencer grandement le destin d'un peuple, par exemple pour soutenir la production, renforcer les troupes au combat ou aider un peuple à prospérer.  

Les potions sont préparées à l'aide de [plantes][herbs-fr-id], et peuvent ensuite être utilisées par n'importe quelle **unité**.  

Une potion ne pèse rien.

### Fabrication

Seule une personne suffisamment compétente en [alchimie][alchemy-fr-id]{title="Alchemy"}, appelée alchimiste, peut fabriquer une potion.  

!!! warning "Remarque"
    Une faction compte au plus **3 alchimistes**.

Les potions sont concoctées avec l'ordre [`MAKE "<nom de la potion>"`][cmd-make-fr-id].  

Une potion nécessite plusieurs ingrédients.  
La recette de préparation d'une potion est dévoilée à l'alchimiste quand son niveau de compétence vient d'augmenter et qu'il correspond au niveau d'une nouvelle potion.  

!!! tip "Astuce"
    La recette peut être ensuite retrouvée à tout moment avec l'ordre [`SHOW "<nom potion>"`][cmd-show-fr-id].  

Pour pouvoir concocter une potion, le niveau de l'alchimiste doit être **2 fois plus élevé** que celui de la potion.  
Un alchimiste de niveau T pourra donc produire à chaque tour un nombre de potions N calculé ainsi :
$$
N = \frac{T_{\text{unité}}}{Niveau_{\text{potion}}*2}
$$

*Ex. Un alchimiste **T6** peut produire 1 potion N3 ($6\,/\,(3\,\times\,2)=1$), 1 potion N2 ($6\,/\,(2\,\times\,2)=1$) ou 3 potions N1 ($6\,/\,(1\,\times\,2)=3$).*  

!!! note "Note"
    Les plantes peuvent être [découvertes][cmd-research-fr-id] dans une région puis [récoltées][cmd-make-fr-id] par une unité compétente en [herboristerie][skill-herbalism-fr-id]{title="Herbalism"}.

### Utilisation

L'ordre [`USE [<quantité>] "<nom potion>" [<unit-id>]`][cmd-use-fr-id] permet d'utiliser une ou plusieurs potions en sa possession.  

Remarque: l'identifiant d'unité `<unit-id>` est à renseigner **uniquement** pour le **[pain d'andouille][potions-duncebun-fr-id]{title="Duncebun"}**.  

Une potion ne peut pas être partagée entre plusieurs unités.  
On peut cependant diviser une unité de plusieurs membres en plusieurs unités plus petites après l'utilisation de la potion en en conservant les effets.  

Les potions ont toutes un effet positif, à l'exception du [pain d'andouille][potions-duncebun-fr-id]{title="Duncebun"}.  

La plupart des potions profitent à l'unité qui les utilise.  
Mais certaines s'appliquent à une région. Dans ce cas, l'effet est obtenu dans la région où se trouve l'unité au début du tour - ou celles qui affectent d'autres unités ([pain d'andouille][potions-duncebun-fr-id]{title="Duncebun"}).  

En général, une potion affecte 10 personnes ou 10 objets pendant le tour où elle est utilisée, comme indiqué dans sa recette.  
Les potions qui affectent les objets d'une unité expirent si elles ne peuvent pas être utilisées parce que l'unité ne possède plus ces objets.  
De nombreuses potions fonctionnent de telle sorte qu'un trop grand nombre de personnes dans l'unité importe peu, c'est-à-dire qu'avec 12 personnes et une potion (qui fonctionne pour 10), l'effet n'affecte que 10 des 12 personnes.  

Cela n'est pas possible avec le [sang de berserker][potions-berserkers-blood-fr-id]{title="Berserkers blood"}, car les personnes n'agissent pas comme une unité au combat.  
Ici, il est nécessaire que toutes les personnes de l'unité aient l'effet de la potion avant le combat, sinon cela ne fonctionnera pas !  

L'effet "résiduel" des potions n'expire pas pour toutes les potions.  
Par exemple, une personne peut bénéficier de l'effet de l'[huile de cervelle][potions-brain-wax-fr-id]{title="Brain wax"} ou du [breuvage de labeur][potions-busybeer-fr-id]{title="Busybeer"} pendant 10 tours après l'avoir utilisé.  

## Liste des potions

Vous trouverez ci-dessous la liste des potions par ordre croissant de niveau.

### Niveau 1

[](){ #potions-goliath-water-fr-id }

#### Eau de Goliath

<!-- cspell:disable -->
*Goliath water (EN), Goliathwasser (DE)*.
<!-- cspell:enable -->

:   10 personnes peuvent porter autant que 10 chevaux.

*Objectif :* augmenter la capacité de transport.  
*Niveau :* **1**.  
*Cible :* **unité**.  

Plantes nécessaires pour concocter cette potion :

- [champignon des fjords][herbs-fjord-fungus-fr-id]{title="Fjord fungus"}
- [herbe de clairon][herbs-bugleweed-fr-id]{title="Bugleweed"}

[](){ #potions-water-of-life-fr-id }

#### Eau de vie

<!-- cspell:disable -->
*Water of life (EN), Wasser des Lebens (DE)*.
<!-- cspell:enable -->

:   Transforme 10 bois (ou mallorn) en 10 pousses (ou pousses de mallorns).

*Objectif :* augmenter les ressources d'une région (arbres et mallorns).  
*Niveau :* **1**.  
*Cible :* **région**.  

Plantes nécessaires pour concocter cette potion :

- [amour d'Elfes][herbs-elvendear-fr-id]{title="Elvendear"}
- [racine de nœud][herbs-knotroot-fr-id]{title="Knotroot"}

[](){ #potions-potion-of-truth-fr-id }

#### Potion de vérité

<!-- cspell:disable -->
*Potion of truth (EN), Trank der Wahrheit (DE)*.
<!-- cspell:enable -->

:   ***Cette potion n'a plus aucune fonction***.

*Niveau :* 1.  
*Cible :* région.  

Plantes nécessaires pour concocter cette potion :

- [champignon des fjords][herbs-fjord-fungus-fr-id]{title="Fjord fungus"}
- [racine plate][herbs-flatroot-fr-id]{title="Flatroot"}

[](){ #potions-seven-mile-tea-fr-id }

#### Thé des sept lieues

<!-- cspell:disable -->
*Seven mile tea (EN), Siebenmeilentee (DE)*.
<!-- cspell:enable -->

:   10 personnes à pied peuvent se déplacer **aussi vite qu'à cheval**.

*Objectif :* augmenter la vitesse de déplacement.  
*Niveau :* **1**.  
*Cible :* **unité**.  

Plantes nécessaires pour concocter cette potion :

- [champignon cobalt][herbs-cobalt-fungus-fr-id]{title="Cobalt fungus"}
- [gousse][herbs-windbag-fr-id]{title="Windbag"}

### Niveau 2

[](){ #potions-busybeer-fr-id }

#### Breuvage de labeur

<!-- cspell:disable -->
*Busybeer (EN), Schaffenstrunk (DE)*.
<!-- cspell:enable -->

:   **Double la productivité** de 10 hommes utilisant l'ordre **`MAKE`**.

*Objectif :* augmenter la productivité.  
*Niveau :* **2**.  
*Cible :* **unité**.  

Plantes nécessaires pour concocter cette potion :

- [cire fissurée][herbs-gapgrowth-fr-id]{title="Gapgrowth"}
- [mandragore][herbs-mandrake-fr-id]{title="Mandrake"}
- [témérité piquante][herbs-tangy-temerity-fr-id]{title="Tangy temerity"}

[](){ #potions-ointment-fr-id }

#### Onguent de soin

<!-- cspell:disable -->
*Ointment (EN), Wundsalbe (DE)*.
<!-- cspell:enable -->

:   Soigne jusqu'à 400 points de vie.

*Objectif :* soigner une unité.  
*Niveau :* **2**.  
*Cible :* **unité**.  

Plantes nécessaires pour concocter cette potion :

- [champignon cobalt][herbs-cobalt-fungus-fr-id]{title="Cobalt fungus"}
- [témérité piquante][herbs-tangy-temerity-fr-id]{title="Tangy temerity"}
- [tsuga blanc][herbs-white-hemlocks-fr-id]{title="White hemlocks"}

[](){ #potions-peasant-blood-fr-id }

#### Sang de paysan

<!-- cspell:disable -->
*Peasant blood (EN), Bauernblut (DE)*.
<!-- cspell:enable -->

:   Jusqu'à 100 démons peuvent se passer de tuer des paysans.

*Objectif :* augmenter les ressources d'une région (paysans) où des démons sont présents.  
*Niveau :* **2**.  
*Cible :* **unité**.  

!!! warning "Remarque"
    Pour la préparation de cette potion, un paysan doit être sacrifié.

Éléments nécessaires pour concocter cette potion :

- [champignon cobalt][herbs-cobalt-fungus-fr-id]{title="Cobalt fungus"}
- [champignon des fjords][herbs-fjord-fungus-fr-id]{title="Fjord fungus"}
- [lichen des cavernes][herbs-cave-lichen-fr-id]{title="Cave lichen"}
- paysan

!!! note
    Cette potion agit sur l'unité, mais tous les démons de la faction de la région l'utilisent s'il en reste.  
    Il vous suffit donc d'équiper une seule unité (par région), à condition qu'elle boive suffisamment de cette potion pour tous les démons.

### Niveau 3

[](){ #potions-horsepower-potion-fr-id }

#### Bien-être des chevaux

<!-- cspell:disable -->
*Horsepower potion (EN), Pferdeglück (DE)*.
<!-- cspell:enable -->

:   Potion qui procure un état de grâce aux chevaux qui, incidemment, favorise les naissances.  
    **50 chevaux** mettent au monde jusqu'à **4 poulains**.

*Objectif :* augmenter les ressources d'une région (chevaux).  
*Niveau :* **3**.  
*Cible :* **région**.  

Plantes nécessaires pour concocter cette potion :

- [Champignon cobalt][herbs-cobalt-fungus-fr-id]{title="Cobalt fungus"}
- [Peyote][herbs-peyote-fr-id]{title="Peyote"}
- [Pourriture de sable][herbs-sand-reeker-fr-id]{title="Sand reeker"}
- [Racine de nœud][herbs-knotroot-fr-id]{title="Knotroot"}

[](){ #potions-potion-of-nest-warmth-fr-id }

#### Chaleur du nid

<!-- cspell:disable -->
*Potion of nest warmth (EN), Nestwärme (DE)*.
<!-- cspell:enable -->

:   Permet aux [**insectes**][insects-fr-id]{title="Insects"} de recruter **même en hiver**.

*Objectif :* permettre le recrutement d'Insectes en hiver.  
*Niveau :* **3**.  
*Cible :* **région**.  

Plantes nécessaires pour concocter cette potion :

- [bégonia des glaces][herbs-ice-begonia-fr-id]{title="Ice begonia"}
- [cire fissurée][herbs-gapgrowth-fr-id]{title="Gapgrowth"}
- [lierre d'araignée][herbs-spider-ivy-fr-id]{title="Spider ivy"}
- [peyote][herbs-peyote-fr-id]{title="Peyote"}

[](){ #potions-brain-wax-fr-id }

#### Huile de cervelle

<!-- cspell:disable -->
*Brain wax (EN), Gehirnschmalz (DE)*.
<!-- cspell:enable -->

:   Augmente les chances **d'apprentissage d'une compétence**.

*Objectif :* accélérer l'apprentissage.  
*Niveau :* **3**.  
*Cible :* **au plus 10 membres d'une unité**.  

Plantes nécessaires pour concocter cette potion :

- [gousse][herbs-windbag-fr-id]{title="Windbag"}
- [herbe de clairon][herbs-bugleweed-fr-id]{title="Bugleweed"}
- [herbe de roche][herbs-rock-weed-fr-id]{title="Rock weed"}
- [tamaris][herbs-waterfinder-fr-id]{title="Waterfinder"}

[](){ #potions-duncebun-fr-id }

#### Pain d'andouille

<!-- cspell:disable -->
*Duncebun (EN), Dumpfbackenbrot (DE)*.
<!-- cspell:enable -->

:   Bloque l'apprentissage, l'enseignement, ou provoque l'oubli de la meilleure compétence pendant un tour.

*Objectif :* ralentir l'apprentissage d'une unité.  
*Niveau :* **3**.  
*Cible :* **10 membres d'une unité (logiquement adverse)**.  

Plantes nécessaires pour concocter cette potion :

- [champignon des fjords][herbs-fjord-fungus-fr-id]{title="Fjord fungus"}
- [lichen des cavernes][herbs-cave-lichen-fr-id]{title="Cave lichen"}
- [lierre d'araignée][herbs-spider-ivy-fr-id]{title="Spider ivy"}
- [œil de chouette][herbs-owlsgaze-fr-id]{title="Owlsgaze"}

[À l'utilisation][cmd-use-fr-id], l'effet de la potion peut durer jusqu'à **10 tours** par personne.

!!! note
    Vous pouvez l'appliquer à une unité avec l'ordre `USE "Duncebun" <id unité cible>`.  
    L'effet de la potion échoue si le niveau de [discrétion][skill-stealth-fr-id]{title="Stealth"} de l'unité agissante est inférieur ou égal **au niveau de [perception][skill-perception-fr-id]{title="Perception"} + 2** de la victime.  
    Dans ce cas, vous obtenez un message d'erreur et le [pain d'andouille][potions-duncebun-fr-id]{title="Duncebun"} n'est pas consommé (il reste à l'unité).

[](){ #potions-berserkers-blood-fr-id }

#### Sang de berserker

<!-- cspell:disable -->
*Berserkers blood (EN), Berserkerblut (DE)*.
<!-- cspell:enable -->

:   L'unité reçoit un modificateur d'attaque de **+1** au combat.

*Objectif :* renforcer l'attaque.  
*Niveau :* **3**.  
*Cible :* **au plus 10 membres d'une unité**.  

Plantes nécessaires pour concocter cette potion :

- [mandragore][herbs-mandrake-fr-id]{title="Mandrake"}
- [pourriture de sable][herbs-sand-reeker-fr-id]{title="Sand reeker"}
- [racine plate][herbs-flatroot-fr-id]{title="Flatroot"}
- [tsuga blanc][herbs-white-hemlocks-fr-id]{title="White hemlocks"}

### Niveau 4

[](){ #potions-peasant-love-potion-fr-id }

#### Amour des paysans

<!-- cspell:disable -->
*Peasant love potion (EN), Bauernlieb (DE)*.
<!-- cspell:enable -->

:   1&nbsp;000 paysans **croissent deux fois plus vite** que la normale.

*Objectif :* augmenter les ressources d'une région (paysans).  
*Niveau*: **4**.  
*Cible*: **région**.  

Plantes nécessaires pour concocter cette potion :

- [amour d'Elfes][herbs-elvendear-fr-id]{title="Elvendear"}
- [herbe de roche][herbs-rock-weed-fr-id]{title="Rock weed"}
- [mandragore][herbs-mandrake-fr-id]{title="Mandrake"}
- [morille][herbs-bubblemorel-fr-id]{title="Bubblemorel"}
- [pétale de cristal de neige][herbs-snowcrystal-petal-fr-id]{title="Snowcrystal petal"}

[](){ #potions-elixir-of-power-fr-id }

#### Élixir de pouvoir

<!-- cspell:disable -->
*Elixir of power (EN), Elixier der Macht (DE)*.
<!-- cspell:enable -->

:   Les **Points de Vie sont multipliés par 5**.

*Objectif :* augmenter les Points de Vie d'une unité.  
*Niveau :* **4**.  
*Cible :* **au plus 10 membres d'une unité**.  

Plantes nécessaires pour concocter cette potion :

- [Amour d'Elfes][herbs-elvendear-fr-id]{title="Elvendear"}
- [Gousse][herbs-windbag-fr-id]{title="Windbag"}
- [Lierre d'araignée][herbs-spider-ivy-fr-id]{title="Spider ivy"}
- [Morille][herbs-bubblemorel-fr-id]{title="Bubblemorel"}
- [Sang de dragon][dragonblood-fr-id]{title="Dragonblood"}
- [Tamaris][herbs-waterfinder-fr-id]{title="Waterfinder"}

[](){ #potions-healing-potion-fr-id }

#### Potion de guérison

<!-- cspell:disable -->
*Healing potion (EN), Heiltrank (DE)*.
<!-- cspell:enable -->

:   Une personne survit à des dommages mortels (une seule fois par personne et par tour).

*Objectif :* augmenter les chances de survie au combat.  
*Niveau :* **4**.  
*Cible :* **unité**.  

Plantes nécessaires pour concocter cette potion :

- [Amour d'Elfes][herbs-elvendear-fr-id]{title="Elvendear"}
- [Bégonia des glaces][herbs-ice-begonia-fr-id]{title="Ice begonia"}
- [Cire fissurée][herbs-gapgrowth-fr-id]{title="Gapgrowth"}
- [Gousse][herbs-windbag-fr-id]{title="Windbag"}
- [Herbe de clairon][herbs-bugleweed-fr-id]{title="Bugleweed"}

## Potions - Synthèse

<div class="sortable" markdown="1">

| Potion                                                                               | Niv. | Cible               |
|--------------------------------------------------------------------------------------|:----:|---------------------|
| [Eau de Goliath][potions-goliath-water-fr-id]{title="Goliath water"}                 |  1   | Unité               |
| [Eau de vie][potions-water-of-life-fr-id]{title="Water of life"}                     |  1   | Région              |
| [Potion de vérité][potions-potion-of-truth-fr-id]{title="Potion of truth"}           |  1   | Région              |
| [Thé des sept lieues][potions-seven-mile-tea-fr-id]{title="Seven mile tea"}          |  1   | Unité               |
| [Breuvage de labeur][potions-busybeer-fr-id]{title="Busybeer"}                       |  2   | Unité               |
| [Onguent de soin][potions-ointment-fr-id]{title="Ointment"}                          |  2   | Unité               |
| [Sang de paysan][potions-peasant-blood-fr-id]{title="Peasant blood"}                 |  2   | Unité[^1]           |
| [Bien-être des chevaux][potions-horsepower-potion-fr-id]{title="Horsepower potion"}  |  3   | Région              |
| [Chaleur du nid][potions-potion-of-nest-warmth-fr-id]{title="Potion of nest warmth"} |  3   | Région              |
| [Huile de cervelle][potions-brain-wax-fr-id]{title="Brain wax"}                      |  3   | Unité               |
| [Pain d'andouille][potions-duncebun-fr-id]{title="Duncebun"}                         |  3   | Unité étrangère[^2] |
| [Sang de berserker][potions-berserkers-blood-fr-id]{title="Berserkers blood"}        |  3   | Unité               |
| [Amour des paysans][potions-peasant-love-potion-fr-id]{title="Peasant love potion"}  |  4   | Région              |
| [Élixir de pouvoir][potions-elixir-of-power-fr-id]{title="Elixir of power"}          |  4   | Unité               |
| [Potion de guérison][potions-healing-potion-fr-id]{title="Healing potion"}           |  4   | Unité               |

</div>

## Plantes et leur utilisation

<div class="sortable" markdown="1">

| Plante                                                                                 | [SM][potions-seven-mile-tea-fr-id]{title="Thé des sept lieues (Seven mile tea)"} | [GW][potions-goliath-water-fr-id]{title="Eau de Goliath (Goliath water)"} | [WL][potions-water-of-life-fr-id]{title="Eau de vie (Water of life)"} | [PB][potions-peasant-blood-fr-id]{title="Sang de paysan (Peasant blood)"} | [BZ][potions-busybeer-fr-id]{title="Breuvage de labeur (Busybeer)"} | [OM][potions-ointment-fr-id]{title="Onguent de soin (Ointment)"} | [BK][potions-berserkers-blood-fr-id]{title="Sang de berserker (Berserkers blood)"} | [DB][potions-duncebun-fr-id]{title="Pain d'andouille (Duncebun)"} | [BW][potions-brain-wax-fr-id]{title="Huile de cervelle (Brain wax)"} | [HP][potions-horsepower-potion-fr-id]{title="Bien-être des chevaux (Horsepower potion)"} | [NW][potions-potion-of-nest-warmth-fr-id]{title="Chaleur du nid (Potion of nest warmth)"} | [PL][potions-peasant-love-potion-fr-id]{title="Amour des paysans (Peasant love potion)"} | [EP][potions-elixir-of-power-fr-id]{title="Élixir de pouvoir (Elixir of power)"} | [HL][potions-healing-potion-fr-id]{title="Potion de guérison (Healing potion)"} |
|----------------------------------------------------------------------------------------|:--------------------------------------------------------------------------------:|:-------------------------------------------------------------------------:|:---------------------------------------------------------------------:|:-------------------------------------------------------------------------:|:-------------------------------------------------------------------:|:----------------------------------------------------------------:|:----------------------------------------------------------------------------------:|:-----------------------------------------------------------------:|:--------------------------------------------------------------------:|:----------------------------------------------------------------------------------------:|:-----------------------------------------------------------------------------------------:|:----------------------------------------------------------------------------------------:|:--------------------------------------------------------------------------------:|:-------------------------------------------------------------------------------:|
| [Amour d'Elfes][herbs-elvendear-fr-id]{title="Elvendear"}                              |                                                                                  |                                                                           |                      :material-check:{ .success }                     |                                                                           |                                                                     |                                                                  |                                                                                    |                                                                   |                                                                      |                                                                                          |                                                                                           |                               :material-check:{ .success }                               |                           :material-check:{ .success }                           |                           :material-check:{ .success }                          |
| [Bégonia des glaces][herbs-ice-begonia-fr-id]{title="Ice begonia"}                     |                                                                                  |                                                                           |                                                                       |                                                                           |                                                                     |                                                                  |                                                                                    |                                                                   |                                                                      |                                                                                          |                                :material-check:{ .success }                               |                                                                                          |                                                                                  |                           :material-check:{ .success }                          |
| [Champignon des fjords][herbs-fjord-fungus-fr-id]{title="Fjord fungus"}                |                                                                                  |                        :material-check:{ .success }                       |                                                                       |                        :material-check:{ .success }                       |                                                                     |                                                                  |                                                                                    |                    :material-check:{ .success }                   |                                                                      |                                                                                          |                                                                                           |                                                                                          |                                                                                  |                                                                                 |
| [Cire fissurée][herbs-gapgrowth-fr-id]{title="Gapgrowth"}                              |                                                                                  |                                                                           |                                                                       |                                                                           |                     :material-check:{ .success }                    |                                                                  |                                                                                    |                                                                   |                                                                      |                                                                                          |                                :material-check:{ .success }                               |                                                                                          |                                                                                  |                           :material-check:{ .success }                          |
| [Herbe de clairon][herbs-bugleweed-fr-id]{title="Bugleweed"}                           |                                                                                  |                        :material-check:{ .success }                       |                                                                       |                                                                           |                                                                     |                                                                  |                                                                                    |                                                                   |                     :material-check:{ .success }                     |                                                                                          |                                                                                           |                                                                                          |                                                                                  |                           :material-check:{ .success }                          |
| [Herbe de roche][herbs-rock-weed-fr-id]{title="Rock weed"}                             |                                                                                  |                                                                           |                                                                       |                                                                           |                                                                     |                                                                  |                                                                                    |                                                                   |                     :material-check:{ .success }                     |                                                                                          |                                                                                           |                               :material-check:{ .success }                               |                                                                                  |                                                                                 |
| [Lichen des cavernes][herbs-cave-lichen-fr-id]{title="Cave lichen"}                    |                                                                                  |                                                                           |                                                                       |                        :material-check:{ .success }                       |                                                                     |                                                                  |                                                                                    |                    :material-check:{ .success }                   |                                                                      |                                                                                          |                                                                                           |                                                                                          |                                                                                  |                                                                                 |
| [Lierre d'araignée][herbs-spider-ivy-fr-id]{title="Spider ivy"}                        |                                                                                  |                                                                           |                                                                       |                                                                           |                                                                     |                                                                  |                                                                                    |                    :material-check:{ .success }                   |                                                                      |                                                                                          |                                :material-check:{ .success }                               |                                                                                          |                           :material-check:{ .success }                           |                                                                                 |
| [Mandragore][herbs-mandrake-fr-id]{title="Mandrake"}                                   |                                                                                  |                                                                           |                                                                       |                                                                           |                     :material-check:{ .success }                    |                                                                  |                            :material-check:{ .success }                            |                                                                   |                                                                      |                                                                                          |                                                                                           |                               :material-check:{ .success }                               |                                                                                  |                                                                                 |
| [Morille][herbs-bubblemorel-fr-id]{title="Bubblemorel"}                                |                                                                                  |                                                                           |                                                                       |                                                                           |                                                                     |                                                                  |                                                                                    |                                                                   |                                                                      |                                                                                          |                                                                                           |                               :material-check:{ .success }                               |                           :material-check:{ .success }                           |                                                                                 |
| [Œil de chouette][herbs-owlsgaze-fr-id]{title="Owlsgaze"}                              |                                                                                  |                                                                           |                                                                       |                                                                           |                                                                     |                                                                  |                                                                                    |                    :material-check:{ .success }                   |                                                                      |                                                                                          |                                                                                           |                                                                                          |                                                                                  |                                                                                 |
| [Peyote][herbs-peyote-fr-id]{title="Peyote"}                                           |                                                                                  |                                                                           |                                                                       |                                                                           |                                                                     |                                                                  |                                                                                    |                                                                   |                                                                      |                               :material-check:{ .success }                               |                                :material-check:{ .success }                               |                                                                                          |                                                                                  |                                                                                 |
| [Pourriture de sable][herbs-sand-reeker-fr-id]{title="Sand reeker"}                    |                                                                                  |                                                                           |                                                                       |                                                                           |                                                                     |                                                                  |                            :material-check:{ .success }                            |                                                                   |                                                                      |                               :material-check:{ .success }                               |                                                                                           |                                                                                          |                                                                                  |                                                                                 |
| [Pétale de cristal de neige][herbs-snowcrystal-petal-fr-id]{title="Snowcrystal petal"} |                                                                                  |                                                                           |                                                                       |                                                                           |                                                                     |                                                                  |                                                                                    |                                                                   |                                                                      |                                                                                          |                                                                                           |                               :material-check:{ .success }                               |                                                                                  |                                                                                 |
| [Racine de nœud][herbs-knotroot-fr-id]{title="Knotroot"}                               |                                                                                  |                                                                           |                      :material-check:{ .success }                     |                                                                           |                                                                     |                                                                  |                                                                                    |                                                                   |                                                                      |                               :material-check:{ .success }                               |                                                                                           |                                                                                          |                                                                                  |                                                                                 |
| [Racine plate][herbs-flatroot-fr-id]{title="Flatroot"}                                 |                                                                                  |                                                                           |                                                                       |                                                                           |                                                                     |                                                                  |                            :material-check:{ .success }                            |                                                                   |                                                                      |                                                                                          |                                                                                           |                                                                                          |                                                                                  |                                                                                 |
| [Tamaris][herbs-waterfinder-fr-id]{title="Waterfinder"}                                |                                                                                  |                                                                           |                                                                       |                                                                           |                                                                     |                                                                  |                                                                                    |                                                                   |                     :material-check:{ .success }                     |                                                                                          |                                                                                           |                                                                                          |                           :material-check:{ .success }                           |                                                                                 |
| [Témérité piquante][herbs-tangy-temerity-fr-id]{title="Tangy temerity"}                |                                                                                  |                                                                           |                                                                       |                                                                           |                     :material-check:{ .success }                    |                   :material-check:{ .success }                   |                                                                                    |                                                                   |                                                                      |                                                                                          |                                                                                           |                                                                                          |                                                                                  |                                                                                 |
| [Tsuga blanc][herbs-white-hemlocks-fr-id]{title="White hemlocks"}                      |                                                                                  |                                                                           |                                                                       |                                                                           |                                                                     |                   :material-check:{ .success }                   |                            :material-check:{ .success }                            |                                                                   |                                                                      |                                                                                          |                                                                                           |                                                                                          |                                                                                  |                                                                                 |
| [Champignon cobalt][herbs-cobalt-fungus-fr-id]{title="Cobalt fungus"}                  |                           :material-check:{ .success }                           |                                                                           |                                                                       |                        :material-check:{ .success }                       |                                                                     |                   :material-check:{ .success }                   |                                                                                    |                                                                   |                                                                      |                               :material-check:{ .success }                               |                                                                                           |                                                                                          |                                                                                  |                                                                                 |
| [Gousse][herbs-windbag-fr-id]{title="Windbag"}                                         |                           :material-check:{ .success }                           |                                                                           |                                                                       |                                                                           |                                                                     |                                                                  |                                                                                    |                                                                   |                     :material-check:{ .success }                     |                                                                                          |                                                                                           |                                                                                          |                           :material-check:{ .success }                           |                           :material-check:{ .success }                          |

</div>

Poursuivre la lecture : [plantes][herbs-fr-id].

[^1]: Le [sang de paysan][potions-peasant-blood-fr-id]{title="Peasant blood"} agit sur l'unité, mais tous les démons de la faction dans la région s'en servent s'il en reste.  
    Il suffit donc d'en équiper une unité (par région), tant qu'elle boit assez de sang de paysan pour tous les démons.
[^2]: la potion agit à une unité ciblée avec l'ordre `USE Duncebun <unit-id>`.  
    À cet égard, il convient de noter que si le **niveau de [discrétion][skill-stealth-fr-id]{title="Stealth"}** de l'utilisateur est **inférieur ou égal** au **niveau de [perception][skill-perception-fr-id]{title="Perception"} + 2** de la victime, la tentative échoue.  
    Si la tentative échoue, le [pain d'andouille][potions-duncebun-fr-id]{title="Duncebun"} reste chez l'utilisateur et il reçoit un message d'erreur.

<!-- From [https://wiki.eressea.de/index.php?title=Tränke/fr&oldid=16931] -->
