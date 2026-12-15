---
# cSpell:locale fr
alias: batiments-speciaux
---

# Bâtiments spéciaux

Les bâtiments construits dans une région **procurent des avantages** importants aux unités qui les occupent.

Ils sont construits avec l'ordre [`MAKE <type de bâtiment>`][cmd-make-fr] et peuvent être agrandis avec l'ordre [`MAKE <type de bâtiment> <id bâtiment>`][cmd-make-fr].

Exemple : `MAKE`&nbsp;[Lighthouse] (création) ou `MAKE`&nbsp;[Harbour]&nbsp;`xyz` (agrandissement).

!!! info
    La construction d'un bâtiment nécessite un niveau de compétence minimal en [maçonnerie][maconnerie]{title="Masonry"}.

!!! note "Remarque"
    Certains bâtiments sont d'une taille maximale déterminée, d'autres non.

!!! warning "Attention"

    **Un bâtiment est actif uniquement** si :

    - Ses [coûts de maintenance][buildings-maintenacce-fr-id] ont été **payés** en début de tour
    - Le nombre de personnes qui l'occupent est **inférieur ou égal** à sa taille (cette règle ne s'applique pas à certains bâtiments, comme le [phare][phare]{title="Lighthouse"})

Voir aussi : [Construction d'un château][chateaux].

## Les bâtiments

[](){ #buildings-academy-fr-id }

### Académie

<!-- cspell:disable -->
*Academy (EN), Akademie (DE)*.
<!-- cspell:enable -->

| Coûts par point de taille             | Niveau requis | Maintenance par tour | Taille max. | Capacité (nb. personnes) |
|---------------------------------------|:-------------:|:--------------------:|:-----------:|--------------------------|
| 5 pierres, 5 bois, 1 fer, 500 silvers |      T3       |    1 000 silvers     |     25      | *taille du bâtiment*     |

Le coût **total** d'una académie (de taille 25) est de 125 pierres, 125 bois, 12500 silvers.  

- Les unités qui apprennent dans une académie ont 1/3 de chance d'apprendre une fois de plus dans le tour, et si elles ont un professeur, elles ont 2/3 de chance.
- Apprendre dans une académie coûte 50 silvers par personne pour les compétences qui peuvent normalement être apprises sans aucun frais et le double de la somme d'argent pour les compétences qui coûtent quelque chose pour les apprendre.
- Les enseignants qui enseignent aux élèves d'une académie ont également une chance d'apprendre, qui peut aller jusqu'à 1/3 en fonction du nombre de leurs élèves.
  Ils n’ont pas besoin d’être eux-mêmes dans une académie pour cela.
- Une académie ne fonctionnera que si elle est entièrement construite !

[](){ #buildings-inn-fr-id }

### Auberge

<!-- cspell:disable -->
*Inn (EN), Taverne (DE)*.
<!-- cspell:enable -->

| Coûts par point de taille             | Niveau requis |     Maintenance par tour      | Taille max. | Capacité (nb. personnes) |
|---------------------------------------|:-------------:|:-----------------------------:|:-----------:|--------------------------|
| 4 pierres, 3 bois, 1 fer, 200 silvers |      T2       | 5 silvers par point de taille |     --      | *taille du bâtiment*     |

- Les unités à l'intérieur d'une auberge se régénèrent 50 % plus rapidement.
- Toutes les personnes à l'intérieur d'une auberge ont besoin de 14 silvers par tour pour vivre au lieu des 10 silvers habituels.

[](){ #buildings-dam-fr-id }

### Barrage

<!-- cspell:disable -->
*Dam (EN), Damm (DE)*.
<!-- cspell:enable -->

| Coûts par point de taille              | Niveau requis | Maintenance par tour  | Taille max. | Capacité (nb. personnes) |
|----------------------------------------|:-------------:|:---------------------:|:-----------:|--------------------------|
| 5 pierres, 10 bois, 1 fer, 500 silvers |      T4       | 1 000 silvers, 3 bois |     50      | *taille du bâtiment*     |

Le coût **total** d'un barrage (de taille 50) est de 250 pierres, 500 bois, 50 fers, 25 000 silvers.  

- Un barrage vous permet de construire des routes dans les marécages.
  Si le barrage est détruit, la moitié des routes seront également détruites.
  Une route achevée demeure si l'entretien du bâtiment n'est pas payé.
- Le barrage ne fonctionnera que s’il est entièrement construit !

[](){ #buildings-caravanserai-fr-id }

### Caravansérail

<!-- cspell:disable -->
*Caravanserai (EN), Karawanserei (DE)*.
<!-- cspell:enable -->

| Coûts par point de taille            | Niveau requis |   Maintenance par tour   | Taille max. | Capacité (nb. personnes) |
|--------------------------------------|:-------------:|:------------------------:|:-----------:|--------------------------|
| 1 pierre, 5 bois, 1 fer, 500 silvers |      T2       | 3 000 silvers, 2 chevaux |     10      | *taille du bâtiment*     |

Le coût **total** d'un caravansérail (de taille maximale 10) est de 10 pierres, 50 bois, 10 fers, 5 000 silvers.  

- Un caravansérail permet de construire des routes dans les [déserts][desert-fr-id]{title="Desert"}.
  Si le caravansérail est détruit, la moitié des routes seront également détruites.
  Une route achevée demeure si l'entretien du bâtiment n'est pas payé.
- Dans les déserts, double le volume du commerce possible.
  Le propriétaire reçoit une part des recettes des ventes, à l'image d'un [propriétaire de château][chateaux-tableau-synthese-fr-id].
- Un caravansérail ne fonctionnera que s’il est entièrement construit !

[](){ #buildings-quarry-fr-id }

### Carrière

<!-- cspell:disable -->
*Quarry (EN), Steinbruch (DE)*.
<!-- cspell:enable -->

| Coûts par point de taille            | Niveau requis | Maintenance par tour | Taille max. | Capacité (nb. personnes) |
|--------------------------------------|:-------------:|:--------------------:|:-----------:|--------------------------|
| 1 pierre, 5 bois, 1 fer, 250 silvers |      T2       |     250 silvers      |     --      | *taille du bâtiment*     |

- Seule la moitié de la pierre extraite par les unités situées à l'intérieur de la carrière est déduite des ressources de la région.
  Cet effet fonctionne de manière cumulative avec tous les avantages raciaux correspondants.
- Les unités à l'intérieur de la carrière ont **un bonus de +1** en [extraction de pierres][extraction-de-pierres]{title="Quarrying"}, mais ceci ne s'applique pas au niveau requis pour atteindre une couche plus profonde.

**Exemple :**

10 trolls produisent 40 pierres dans une région.  
En raison des capacités spéciales des trolls, la réserve de la région n'est réduite que de 30 pierres.  

Si les trolls sont à l'intérieur d'une carrière, la réserve sera réduite de 15 pierres.  

S'il ne reste que 7 pierres dans la région, les trolls ne peuvent produire que 9 pierres mais 18 dans une carrière.  

[](){ #buildings-stonecircle-fr-id }

### Cercle de Pierres

<!-- cspell:disable -->
*Stonecircle (EN), Steinkreis (DE)*.
<!-- cspell:enable -->

| Coûts par point de taille | Niveau requis | Maintenance par tour | Taille max. | Capacité (nb. personnes) |
|---------------------------|:-------------:|:--------------------:|:-----------:|--------------------------|
| 5 pierres, 5 bois         |      T2       |          --          |     --      | 3                        |

Le coût **total** d'un Cercle de Pierres (de taille 100) est de 500 pierres, 500 bois.  

- Un Cercle de Pierres peut être béni grâce à [ce puissant sort][g-benediction-du-cercle-de-pierres-id]{title="Bless Stone Circle"} (Gwyrrd).
  Cela développe alors des effets étranges.
  Entre autres choses, il semble attirer les chevaux elfiques extrêmement rares.
  De plus, les mages présents dans le bâtiment peuvent interrompre la connexion entre l'Astral et le monde réel.
- Dans un Cercle de Pierres béni, un mage régénère 50 % d’aura en plus.
- La puissance de tout sort lancé dans un Cercle de Pierres béni augmente comme si le sort avait été lancé avec un niveau supplémentaire.
- Les occupants ont 30 % de résistance à la magie supplémentaire.
- Un Cercle de Pierres ne fonctionnera que s’il est entièrement construit et béni !

[](){ #buildings-smithy-fr-id }

### Forge

<!-- cspell:disable -->
*Smithy (EN), Schmiede (DE)*.
<!-- cspell:enable -->

| Coûts par point de taille             | Niveau requis | Maintenance par tour | Taille max. | Capacité (nb. personnes) |
|---------------------------------------|:-------------:|:--------------------:|:-----------:|--------------------------|
| 5 pierres, 5 bois, 2 fers, 200 silver |      T3       |  300 silver, 1 bois  |     --      | *taille du bâtiment*     |

- Les unités à l'intérieur n’ont besoin que de la moitié de la quantité normale de fers pour fabriquer des armes et des armures en fers.
  Le Laen n'est pas économisé.
- Les unités à l'intérieur d'une forge bénéficient d'un bonus de +1 à leur compétence weaponsmithing et armoursmithing.

[](){ #buildings-stable-fr-id }

### Haras

<!-- cspell:disable -->
*Stable (EN), Pferdezucht (DE)*.
<!-- cspell:enable -->

| Coûts par point de taille            | Niveau requis | Maintenance par tour | Taille max. | Capacité (nb. personnes) |
|--------------------------------------|:-------------:|:--------------------:|:-----------:|--------------------------|
| 2 pierres, 4 bois, 1 fer, 100 silver |      T2       |      150 silver      |     --      | *taille du bâtiment*     |

- Les unités à l'intérieur d'un haras peuvent reproduire des chevaux en utilisant l'ordre [`GROW HORSES`][cmd-grow-fr].
  Pour cela l'unité doit maîtriser l'[apprivoisement][apprivoisement]{title="Taming"} et d'au moins 2 chevaux (en sa possession).
- La chance d'élever des chevaux correspond à la compétence de l'unité.
  De plus, l'unité dispose d'un nombre de tentatives égal à son niveau.
  Si une unité est T5, il dispose de 5 tentatives à 5 % chacune pour élever un cheval.
- Pour chaque tentative l'unité a besoin d'un cheval.
  Si le nombre de chevaux disponibles est insuffisant, les tentatives sont annulées.
  5 chevaux sont nécessaires dans l'exemple précédent.

[](){ #buildings-mine-fr-id }

### Mine

<!-- cspell:disable -->
*Mine (EN), Bergwerk (DE)*.
<!-- cspell:enable -->

| Coûts par point de taille             | Niveau requis | Maintenance par tour | Taille max. | Capacité (nb. personnes) |
|---------------------------------------|:-------------:|:--------------------:|:-----------:|--------------------------|
| 5 pierres, 10 bois, 1 fer, 250 silver |      T4       |      500 silver      |     --      | *taille du bâtiment*     |

- Seule la moitié du fer extrait par les unités situées à l'intérieur de la mine est déduite des ressources de la région.
  Cet effet fonctionne de manière cumulative avec tous les avantages raciaux correspondants.
- Les unités à l'intérieur de la mine ont +1 en [extraction minière][extraction-miniere]{title="Mining"}, mais ceci ne s'applique pas au niveau requis pour atteindre une couche plus profonde.
- Pour extraire du laen il est nécessaire d'être dans une mine.

**Exemple :**

- Dans une mine, un humain T2 en [extraction minière][extraction-miniere]{title="Mining"} peut extraire 3 fers à la couche 1 ou 2.
  Cependant, en raison de l'arrondi, 2 fers sont déduits de la réserve de la région.
- 1 unité d'humain de 2 personnes T4.
  Elle produit 8 fers et prélève 8 fers des ressources de la région.
  Dans une mine la même unité produit 10 fers (4+1x2) et prélève seulement 5 fers (10/2).
- 1 unité de 2 nains T4.
  Elle produit 8 fers et prélève 5 fers des ressources de la région (don spécial des nains 60 %).
  Dans une mine la même unité de nains produit 10 fers (4+1x2) et prélève seulement 3 fers (10 x 60 % / 2).

[](){ #buildings-monument-fr-id }

### Monument

<!-- cspell:disable -->
*Monument (EN), Monument (DE)*.
<!-- cspell:enable -->

| Coûts par point de taille           | Niveau requis | Maintenance par tour | Taille max. | Capacité (nb. personnes) |
|-------------------------------------|:-------------:|:--------------------:|:-----------:|--------------------------|
| 1 pierre, 1 bois, 1 fer, 400 silver |      T4       |          --          |     --      | *taille du bâtiment*     |

- Le nom et la description du monument ne peuvent être renseignés qu'une seule fois. Cela ne pourra plus jamais être modifié.
- Un monument n'a aucune fonctionnalité.

[](){ #buildings-lighthouse-fr-id }

### Phare

<!-- cspell:disable -->
*Lighthouse (EN), Leuchtturm (DE)*.
<!-- cspell:enable -->

| Coûts par point de taille            | Niveau requis | Maintenance par tour | Taille max. | Capacité     |
|--------------------------------------|:-------------:|:--------------------:|:-----------:|--------------|
| 2 pierres, 1 bois, 1 fer, 100 silver |      T3       |      100 silver      |     --      | 4 **unités** |

<div class="sortable" markdown="1">

| Taille | Perception | Visibilité |
|-------:|-----------:|:----------:|
|     10 |          3 |     1      |
|     10 |          6 |     2      |
|    100 |          9 |     3      |
|   1000 |         12 |     4      |
|    ... |            |            |

</div>

Les avantages d'un phare :

- Débutant à la taille 10, Le phare réduit la possibilité qu'un bateau dérive suite à une tempête.
  Cet effet s'étend à log10 (taille du phare) + 1 régions autour du bâtiment.
- Le phare donne aux occupants (jusqu'à 4 unités seulement) des informations sur les bateaux visibles dans un rayon de log10 (taille du phare) + 1 régions.
  L'unité doit avoir une perception d'au moins distance × 3.
  Un rapport provenant d'une région océanique située à trois hexagones de distance ne peut être obtenu que si le phare est d'au moins une taille de 100 et que l'unité a au moins une perception de 9.

[](){ #buildings-harbour-fr-id }

### Port

<!-- cspell:disable -->
*Harbour (EN), Hafen (DE)*.
<!-- cspell:enable -->

| Coûts par point de taille     | Niveau requis | Maintenance par tour | Taille max. | Capacité (nb. personnes) |
|-------------------------------|:-------------:|:--------------------:|:-----------:|--------------------------|
| 5 pierres, 5 bois, 250 silver |      T3       |      250 silver      |     25      | *taille du bâtiment*     |

Le coût **total** d'un port (de taille 25) est de 125 pierres, 125 bois, 6250 silvers.  

- Permet aux bateaux plus gros qu'une [barque][barque]{title="Boat"} d'accoster dans des régions qui ne sont ni des plaines ni des forêts.
- Une région avec un port peut être utilisée comme une « région canal », c'est-à-dire qu'un bateau dans le port peut naviguer dans n'importe quelle autre direction maritime.
- Dans les deux cas, la condition préalable est que le propriétaire du port soit membre de la même faction ou qu'il ait paramétré un ordre [`HELP GUARD`][cmd-help-fr] avec la faction du Capitaine.
- Le propriétaire du port reçoit 10 % de tout l'argent gagné grâce au commerce, en plus des éventuels revenus provenant des châteaux.
- Le propriétaire reçoit également (2 x Trade) % de tous les biens de luxe qui se trouvent à bord des bateaux entrants.
  Sauf si l'unité qui transporte les marchandises a un niveau de dissimulation supérieur au niveau de perception du propriétaire du port, ou si le capitaine du bateau est allié avec le propriétaire du port.
- Dans une région dotée d'un port, les prix des biens de luxe augmenteront avec une probabilité de 20 % au lieu des 10 % normaux.
- Un port ne fonctionnera que s’il est entièrement construit.
  Il ne peut y avoir qu'un seul port par région. Celui qui termine un port en premier en est le propriétaire.
  Un port à moitié terminé peut être détruit avec l'ordre [`DESTROY`][cmd-destroy-fr].

Le nombre de bateaux dans un port est illimité.  

[](){ #buildings-sawmill-fr-id }

### Scierie

<!-- cspell:disable -->
*Sawmill (EN), Sägewerk (DE)*.
<!-- cspell:enable -->

| Coûts par point de taille             | Niveau requis | Maintenance par tour | Taille max. | Capacité (nb. personnes) |
|---------------------------------------|:-------------:|:--------------------:|:-----------:|--------------------------|
| 5 pierres, 5 bois, 3 fers, 200 silver |      T3       |      250 silver      |     --      | *taille du bâtiment*     |

- Seule la moitié du bois (des [pousses][jeunes-arbres-ou-pousses]{title="Saplings"}, des mallorns) produit par les unités dans une scierie est déduite des ressources de la région.
  Ce nombre est arrondi au supérieur : quand une unité produit 11 bois dans une scierie, 6 arbres sont abattus.
- Les unités à l'intérieur d'une scierie bénéficient d'un bonus de +1 en [sylviculture][sylviculture]{title="Forestry"}.

**Exemple :**

Avec une potion d'[eau de vie][eau-de-vie]{title="Water of life"} et 10 bois vous pouvez créer du bois dans une scierie.  
Avec l'ordre [`USE 1 water~of~life`][cmd-use-fr] vous créez 10 [pousses][jeunes-arbres-ou-pousses]{title="Saplings"} en utilisant 10 bois.  
Vous les coupez instantanément dans la scierie, produisant ainsi 20 bois.

[](){ #buildings-mage-tower-fr-id }

### Tour de mage

<!-- cspell:disable -->
*Mage Tower (EN), Magierturm (DE)*.
<!-- cspell:enable -->

| Coûts par point de taille                               | Niveau requis | Maintenance par tour | Taille max. | Capacité (nb. personnes) |
|---------------------------------------------------------|:-------------:|:--------------------:|:-----------:|--------------------------|
| 5 pierres, 3 bois, 3 fer, 2 mallorn, 2 laen, 500 silver |      T5       |     1000 silver      |     50      | 2                        |

Le coût **total** d'una académie (de taille 25) est de 250 pierres, 150 bois, 150 fers, 100 mallorn, 100 laen, 25000 silvers.  

- Dans une tour de mage, un mage régénère 75 % d'aura en plus.
- La puissance de chaque sort lancé à l’intérieur d’une tour de mage est augmentée comme si le sort était lancé d’un niveau supérieur.
- Les erreurs arrivent beaucoup moins souvent.
- Le bâtiment lui-même a une résistance à la magie augmentée de 40 %.
- Une tour de mage ne fonctionnera que si elle est entièrement construite !

[](){ #buildings-tunnel-fr-id }

### Tunnel

<!-- cspell:disable -->
*Tunnel (EN), Tunnel (DE)*.
<!-- cspell:enable -->

| Coûts par point de taille             | Niveau requis | Maintenance par tour  | Taille max. | Capacité (nb. personnes) |
|---------------------------------------|:-------------:|:---------------------:|:-----------:|--------------------------|
| 10 pierres, 5 bois, 1 fer, 300 silver |      T6       | 100 silver, 2 pierres |     100     | *taille du bâtiment*     |

Le coût **total** d'un tunnel (de taille 100) est de 1 000 pierres, 500 bois, 100 fers, 30 000 silvers.  

- Un tunnel permet de construire des routes sur des glaciers.
  Si le tunnel est détruit, la moitié des routes seront également détruites.
  Une route achevée demeure si l'entretien du bâtiment n'est pas payé.
- Un tunnel ne fonctionnera que s’il est entièrement construit !

[](){ #buildings-table-building-fr-id }

## Construction

Le tableau récapitulatif ci-dessous définit pour chaque type de bâtiment :

- Le niveau requis en maçonnerie pour la construction
- Les coûts de construction par unité de taille : nombre de pierres, bois, fers et silvers
- Sa taille maximale
- Sa capacité : elle se rapporte uniquement aux personnes pouvant bénéficier du bâtiment

<div class="sortable" markdown="1">

| Bâtiment                                                              | Niv. | Pierres | Bois | Fers | Silver | Taille max. | Nb pers. max. |
|-----------------------------------------------------------------------|-----:|--------:|-----:|:----:|-------:|------------:|:-------------:|
| [Académie][buildings-academy-fr-id]{title="Academy"}                  |   T3 |       5 |    5 |  1   |    500 |          25 |       -       |
| [Auberge][buildings-inn-fr-id]{title="Inn"}                           |   T2 |       4 |    3 |  1   |    200 |           - |       -       |
| [Barrage][buildings-dam-fr-id]{title="Dam"}                           |   T4 |       5 |   10 |  1   |    500 |          50 |       -       |
| [Caravansérail][buildings-caravanserai-fr-id]{title="Caravanserai"}   |   T2 |       1 |    5 |  1   |    500 |          10 |       -       |
| [Carrière][buildings-quarry-fr-id]{title="Quarry"}                    |   T2 |       1 |    5 |  1   |    250 |           - |       -       |
| [Cercle de Pierres][buildings-stonecircle-fr-id]{title="Stonecircle"} |   T2 |       5 |    5 |  -   |      - |         100 |       3       |
| [Forge][buildings-smithy-fr-id]{title="Smithy"}                       |   T3 |       5 |    5 |  2   |    200 |           - |       -       |
| [Haras][buildings-stable-fr-id]{title="Stable"}                       |   T2 |       2 |    4 |  1   |    100 |           - |       -       |
| [Mine][buildings-mine-fr-id]{title="Mine"}                            |   T4 |       5 |   10 |  1   |    250 |           - |       -       |
| [Monument][buildings-monument-fr-id]{title="Monument"}                |   T4 |       1 |    1 |  1   |    400 |           - |       -       |
| [Phare][buildings-lighthouse-fr-id]{title="Lighthouse"}               |   T3 |       2 |    1 |  1   |    100 |           - |       4       |
| [Port][buildings-harbour-fr-id]{title="Harbour"}                      |   T3 |       5 |    5 |  -   |    250 |          25 |       -       |
| [Scierie][buildings-sawmill-fr-id]{title="Sawmill"}                   |   T3 |       5 |    5 |  3   |    200 |           - |       -       |
| [Tour de mage][buildings-mage-tower-fr-id]{title="Mage Tower"}[^1]    |   T5 |       5 |    3 |  3   |    500 |          50 |       2       |
| [Tunnel][buildings-tunnel-fr-id]{title="Tunnel"}                      |   T6 |      10 |    5 |  1   |    300 |         100 |       -       |

</div>

[](){ #buildings-table-maintenance-fr-id }

## Coûts de maintenance

Le tableau récapitulatif ci-dessous définit les **coûts de maintenance par tour** pour chaque type de bâtiment.

<div class="sortable" markdown="1">

| Bâtiment                                                              |    Silvers | Bois | Pierres | Chevaux |
|-----------------------------------------------------------------------|-----------:|:----:|:-------:|:-------:|
| [Académie][buildings-academy-fr-id]{title="Academy"}                  |      1 000 |  -   |    -    |    -    |
| [Auberge][buildings-inn-fr-id]{title="Inn"}                           | 5 X taille |  -   |    -    |    -    |
| [Barrage][buildings-dam-fr-id]{title="Dam"}                           |      1 000 |  3   |    -    |    -    |
| [Caravansérail][buildings-caravanserai-fr-id]]{title="Caravanserai"}  |      3 000 |  -   |    -    |    2    |
| [Carrière][buildings-quarry-fr-id]{title="Quarry"}                    |        250 |  -   |    -    |    -    |
| [Cercle de Pierres][buildings-stonecircle-fr-id]{title="Stonecircle"} |          - |  -   |    -    |    -    |
| [Forge][buildings-smithy-fr-id]{title="Smithy"}                       |        300 |  1   |    -    |    -    |
| [Haras][buildings-stable-fr-id]{title="Stable"}                       |        150 |  -   |    -    |    -    |
| [Mine][buildings-mine-fr-id]{title="Mine"}                            |        500 |  -   |    -    |    -    |
| [Monument][buildings-monument-fr-id]{title="Monument"}                |          - |  -   |    -    |    -    |
| [Phare][buildings-lighthouse-fr-id]{title="Lighthouse"}               |        100 |  -   |    -    |    -    |
| [Port][buildings-harbour-fr-id]{title="Harbour"}                      |        250 |  -   |    -    |    -    |
| [Scierie][buildings-sawmill-fr-id]{title="Sawmill"}                   |        250 |  -   |    -    |    -    |
| [Tour de mage][buildings-mage-tower-fr-id]]{title="Mage Tower"}[^1]   |      1 000 |  -   |    -    |    -    |
| [Tunnel][buildings-tunnel-fr-id]{title="Tunnel"}                      |        100 |  -   |    2    |    -    |

</div>

## Voir aussi

- [Bâtiments][batiments-id]
- [Châteaux][chateaux]{title="Castle"}
- [Production][production-fr-id]

Poursuivre la lecture : [réserve de faction][reserve-de-faction].

[^1]: nécessite également 2 mallorns et 2 laens par point de taille.

[cmd-grow-fr]: [[cmd-grow-fr]]
[cmd-help-fr]: [[cmd-help-fr]]
[cmd-make-fr]: [[cmd-make-fr]]
[cmd-use-fr]: [[cmd-use-fr]]
[cmd-destroy-fr]: [[cmd-destroy-fr]]
