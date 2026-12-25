---
# cSpell:locale fr
alias: liste-des-competences
---

[](){ #list-of-skills-fr-id }

# Liste des compétences

Les compétence s'acquièrent progressivement avec l'ordre [`LEARN`][cmd-learn-fr-id].  

Elles peuvent être acquises plus rapidement à l'aide d'un [maître enseignant][cmd-teach-fr-id]{title="TEACH"}.  

Une unité peut apprendre une ou plusieurs des compétences décrites ci-dessous, à l'exception du [combat à mains nues][skill-unarmed-combat-fr-id]{title="Unarmed combat"}.

[](){ #skill-alchemy-fr-id }

## [Alchimie][alchemy-fr-id]

<!-- cspell:disable -->
*Alchemy (EN), Alchemie (DE)*.
<!-- cspell:enable -->

Cette compétence permet de concocter des [potions][potions-fr-id] à partir de [plantes][herbs-fr-id]{title="Herbs"}.  

L'apprentissage de l'alchimie coûte 200 silver par tour et par personne.  

Une personne (ou unité) ayant acquis cette compétence est appelée un alchimiste.  

!!! note "Important"
    Une [faction][factions-fr-id] ne peut compter que **3 alchimistes** au plus.

Plus d'information :

- Chapitre dédié : [l'alchimie][alchemy-fr-id]
- Ordre [`MAKE`][cmd-make-fr-id]
- Ordre [`USE`][cmd-use-fr-id]

[](){ #skill-taming-fr-id }

## Apprivoisement

<!-- cspell:disable -->
*Taming (EN), Pferdedressur (DE)*.
<!-- cspell:enable -->

Cette compétence permet d'obtenir des [chevaux][horse-fr-id]{title="Horses"}.  

On peut l'utiliser de deux façons.  

L'ordre [`MAKE HORSE`][cmd-make-fr-id] permet de capturer des chevaux présents dans la région, à raison d'un cheval par personne et par niveau.  
Bien sûr, il n'est possible de capturer qu'au maximum le nombre de chevaux présents dans la région.  

L'ordre [`GROW HORSES`][cmd-grow-fr-id], donné par une unité se trouvant dans un [haras][buildings-stable-fr-id]{title="Stable"}, permet la reproduction de chevaux.  

Une personne (ou unité) ayant acquis cette compétence est appelée un dresseur (de chevaux).  

[](){ #skill-polearm-fr-id }

## Combat à l'arme d'hast

<!-- cspell:disable -->
*Polearm (EN), Stangenwaffen (DE)*.
<!-- cspell:enable -->

Cette compétence permet de se battre avec une [arme d'hast][weapons-polearms-fr-id].  

Une unité ayant acquis cette compétence et équipée d'arme(s) d'hast peut [collecter les impôts][cmd-tax-fr-id], à condition d'avoir également acquis la compétence de [taxation][skill-taxation-fr-id].  

[](){ #skill-unarmed-combat-fr-id }

## Combat à mains nues

<!-- cspell:disable -->
*Unarmed combat (EN), Waffenloser Kampf (DE)*.
<!-- cspell:enable -->

Cette compétence **ne peut être acquise par aucune unité jouée**.  

Seuls les monstres et autres peuples spéciaux ont cette compétence de combat à main nue (sans armes).

[](){ #skill-trade-fr-id }

## Commerce

<!-- cspell:disable -->
*Trade (EN), Handeln (DE)*.
<!-- cspell:enable -->

Cette compétence permet d'acheter et de vendre des [biens de luxe][luxury-goods-fr-id], dans les **régions comportant un [château][chateaux]{title="Castle"}**.  

10 biens de luxe peuvent être échangés par personne, niveau de compétence et tour.  

Une personne (ou unité) ayant acquis cette compétence est appelée un marchand.

Plus d'information :

- [Le commerce][silver-trade-fr-id]
- Ordre [`BUY`][cmd-buy-fr-id]
- Ordre [`SELL`][cmd-sell-fr-id]

[](){ #skill-roadwork-fr-id }

## Construction de routes

<!-- cspell:disable -->
*Roadwork (EN), Straßenbau (DE)*.
<!-- cspell:enable -->

Cette compétence permet de construire des [routes][roads-fr-id] avec des [pierres][stone-fr-id].  

Une pierre peut être posée par personne, par niveau de compétence et par tour.

[](){ #skill-shipcraft-fr-id }

## Construction navale

<!-- cspell:disable -->
*Shipcraft (EN), Schiffbau (DE)*.
<!-- cspell:enable -->

Cette compétence permet de construire et de réparer un [nateau][ships-fr-id] en [bois][wood-fr-id].

[](){ #skill-stealth-fr-id }

## Discrétion

<!-- cspell:disable -->
*Stealth (EN), Tarnung (DE)*.
<!-- cspell:enable -->

Cette compétence augmente la furtivité d'une unité.  

Une unité ayant acquis cette compétence est visible uniquement pour celles ayant un niveau de [perception][skill-perception-fr-id]{title="Perception"} supérieur ou égal à son niveau de discrétion.  
Elle n'est pas visible des autres unités.  

Une unité dissimulée grâce à sa discrétion peut aussi [voler][theft-of-silver-fr-id] ou déjouer la [vigilance][cmd-guard-fr-id] des gardes de région.  

Plus d'information :  [compétence de discrétion en détail][stealth-fr-id].  

[](){ #skill-entertainment-fr-id }

## Divertissement

<!-- cspell:disable -->
*Entertainment (EN), Unterhaltung (DE)*.
<!-- cspell:enable -->

Capacité à divertir la population.  

Si les paysans ont suffisamment d'argent, il est possible de gagner 20 Silver par personne, par niveau de compétence et par tour.

Une personne (ou unité) ayant acquis cette compétence est appelée un artiste.  

[](){ #skill-endurance-fr-id }

## Endurance

<!-- cspell:disable -->
*Endurance (EN), Ausdauer (DE)*.
<!-- cspell:enable -->

Cette capacité permet à une unité d'encaisser plus de points de dégâts au combat et de mieux résister à la [famine][starvation-fr-id].  

En pratique, une unité [bénéficie d'un bonus de PV][table-endurance-fr-id], dont la valeur est fonction de son **niveau en endurance** et de **son peuple**.  

[](){ #skill-riding-fr-id }

## Équitation

<!-- cspell:disable -->
*Riding (EN), Reiten (DE)*.
<!-- cspell:enable -->

Aptitude à monter à cheval.  

Une personne équipée d'un [cheval][horse-fr-id]{title="Horse"} :

- se déplace plus **rapidement** dès qu'elle est **T1**
- bénéficie d'un **bonus de cavalerie au combat** dès qu'elle est **T2**

Par personne et par niveau de compétence, il est possible :

- De mener `(4 X Niveau) + 1` chevaux sur une région (sur 2 régions avec une route praticable)
- De monter `2 X Niveau` chevaux sur 2 régions (sur 3 régions avec une route praticable)

Une personne (ou unité) ayant acquis cette compétence est appelée un cavalier.  

[](){ #skill-espionage-fr-id }

## Espionnage

<!-- cspell:disable -->
*Espionage (EN), Spionage (DE)*.
<!-- cspell:enable -->

Nécessaire pour utiliser l'ordre [`SPY`][cmd-spy-fr-id] et ainsi obtenir des informations secrètes sur les unités des autres factions (compétences, véritable appartenance à une faction...).  

Apprendre l'espionnage coûte 100 Silver par personne pour chaque tentative d'apprentissage.  

Une personne (ou unité) ayant acquis cette compétence est appelée un espion.  

[](){ #skill-quarrying-fr-id }

## Extraction de pierres

<!-- cspell:disable -->
*Quarrying (EN), Steinbau (DE)*.
<!-- cspell:enable -->

Capacité à extraire des pierres à partir d'une carrière.  

Une pierre peut être extraite par personne, par niveau de compétence et par tour.

À partir du niveau **3**, la compétence permet de produire des grosses pierres utilisées comme projectiles (munitions) de catapulte.

Les gisements à exploiter sont limités par niveau (voir [ressources minières][about-mining-fr-id]) : on voit uniquement le nombre de pierres qui se trouvent dans la couche supérieure.  
S'il n'y a pas de pierres dans la couche (niveau de compétence X 2), on ne voit rien.  

Une personne (ou unité) ayant acquis cette compétence est appelée un carrier mais aussi un tailleur de pierre.  

[](){ #skill-mining-fr-id }

## Extraction minière

<!-- cspell:disable -->
*Mining (EN), Bergbau (DE)*.
<!-- cspell:enable -->

Cette compétence permet d'extraire du [fer][iron-fr-id]{title="Iron"}, du [laen][laen-fr-id]{title="Laen"} ou de l'[adamantium][adamantium-fr-id]{title="Adamantium"}.  
Il est possible d'extraire **un fer par personne, par niveau de compétence et par tour**.  

Notez que les [gisements sont limités][about-mining-fr-id] par niveau.
On ne voit que la quantité de fer qui se trouve sur la couche supérieure.
Pour la prospection, on ne voit pas plus que la couche (niveau en extraction minière X 2). Si la couche est plus profonde on ne verra rien.

!!! note
    L'extraction de [laen][laen-fr-id]{title="Laen"} nécessite une [mine][buildings-mine-fr-id]{title="Mine"} et une compétence de **niveau 7**.  
    L'extraction d'[adamantium][adamantium-fr-id] nécessite une [mine][buildings-mine-fr-id]{title="Mine"} et une compétence de **niveau 7**.

Une personne (ou unité) ayant acquis cette compétence est appelée un mineur.  

[](){ #skill-weaponsmithing-fr-id }

## Fabrication d'armes

<!-- cspell:disable -->
*Weaponsmithing (EN), Waffenbau (DE)*.
<!-- cspell:enable -->

Permet la [fabrication d'armes][items-fr-id] en [bois][wood-fr-id] et en [métal][iron-fr-id].  

Une personne (ou unité) ayant acquis cette compétence est appelée un forgeron d'armes mais aussi un armurier.  

[](){ #skill-armoursmithing-fr-id }

## Fabrication d'armures

<!-- cspell:disable -->
*Armoursmithing (EN), Rüstungsbau (DE)*.
<!-- cspell:enable -->

Permet la [fabrication d'armures][items-fr-id] en [fer][iron-fr-id], en [laen][laen-fr-id]{title="Laen"} ou en [adamantium][adamantium-fr-id].  

Une personne (ou unité) ayant acquis cette compétence est appelée un forgeron d'armures mais aussi un heaumier.  

[](){ #skill-cartmaking-fr-id }

## Fabrication de chariots

<!-- cspell:disable -->
*Cartmaking (EN), Wagenbau (DE)*.
<!-- cspell:enable -->

Permet la fabrication de chariots et de catapultes avec du bois.  

5 bois sont nécessaires pour fabriquer un chariot.  
Une unité peut fabriquer un chariot par personne et niveau de compétence.  

À partir du niveau **5**, il faudra 10 bois pour fabriquer une catapulte.  

Une personne (ou unité) ayant acquis cette compétence est appelée un charron.  

[](){ #skill-herbalism-fr-id }

## Herboristerie

<!-- cspell:disable -->
*Herbalism (EN), Kräuterkunde (DE)*.
<!-- cspell:enable -->

Permet de récolter des [plantes][herbs-fr-id] pour concocter des [potions][alchemy-fr-id].  

Le coût d'apprentissage est de **200 silver par semaine et par personne**.  

À un niveau élevé on peut aussi utiliser les ordres [`RESEARCH HERBS`][cmd-research-fr-id] et [`MAKE SEEDS`][cmd-make-fr-id] (voir [Production][production-fr-id]) et [`PLANT`][cmd-plant-fr-id].  
Même avec un niveau élevé on peut ne trouver que peu ou pas de plantes.  

Une personne (ou unité) ayant acquis cette compétence est appelée un herboriste.  

[](){ #skill-masonry-fr-id }

## Maçonnerie

<!-- cspell:disable -->
*Masonry (EN), Burgenbau (DE)*.
<!-- cspell:enable -->

Permet de construire des [bâtiments spéciaux][batiments-speciaux] et des [châteaux][chateaux]{title="Castle"}.  

Une personne (ou unité) ayant acquis cette compétence est appelée un maçon (ou bâtisseur).  

[](){ #skill-magic-fr-id }

## [Magie][magie-fr-id]

<!-- cspell:disable -->
*Magic (EN), Magie (DE)*.
<!-- cspell:enable -->

Permet de lancer des sorts de combat et d'autres types de sorts.  

L'apprentissage de la magie [coûte de l'argent][magie] par personne et par tour, en fonction du niveau.  

Une personne (ou unité) ayant acquis cette compétence est appelée un mage.  

[](){ #skill-melee-fr-id }

## Mêlée

<!-- cspell:disable -->
*Melee (EN), Hiebwaffen (DE)*.
<!-- cspell:enable -->

Capacité à se battre avec une arme de mêlée (épée, claymore, hache de guerre, épée en laen).  

Une unité ayant acquis cette compétence et équipée d'arme(s) de mêlée peut [collecter les impôts][cmd-tax-fr-id], à condition d'avoir également acquis la compétence de [taxation][skill-taxation-fr-id].  

[](){ #skill-perception-fr-id }

## Perception

<!-- cspell:disable -->
*Perception (EN), Wahrnehmung (DE)*.
<!-- cspell:enable -->

Capacité à détecter les unités [dissimulées][stealth-fr-id].  

Cette compétence permet également d'éviter le [vol][theft-of-silver-fr-id].  

Une personne (ou unité) ayant acquis cette compétence est appelée un guetteur.  

[](){ #skill-forestry-fr-id }

## Sylviculture

<!-- cspell:disable -->
*Forestry (EN), Holzfällen (DE)*.
<!-- cspell:enable -->

Capacité à abattre des arbres et des mallorns pour faire du [bois][wood-fr-id]{title="Wood"}.  

!!! note "Note"
    Veillez à bien gérer les [ressources forestières][deep-in-the-forest-fr-id] des régions que vous [gardez][cmd-guard-fr-id].

Une personne (ou unité) ayant acquis cette compétence est appelée un bûcheron.  

[](){ #skill-tactics-fr-id }

## [Tactique][tactics-fr-id]

<!-- cspell:disable -->
*Tactics (EN), Taktik (DE)*.
<!-- cspell:enable -->

Cette compétence permet de former un [tacticien][tactics-fr-id].  

Lors d'un combat, le camp avec le meilleur tacticien [bénéficie d'attaques supplémentaires][tactician-round-fr-id].  

L'apprentissage de la tactique coûte 200 silver par tour et par personne.  

!!! warning "Important"
    Un expert tacticien peut modifier le cours et l'issue d’une bataille.  

[](){ #skill-taxation-fr-id }

## Taxation

<!-- cspell:disable -->
*Taxation (EN), Steuereintreiben (DE)*.
<!-- cspell:enable -->

Cette compétence permet de collecter les impôts auprès des paysans.  

Une unité peut collecter 20 silver auprès des paysans, par niveau de compétence et par personne **[armée][armed-fr-id]**.  

Cette compétence n'augmente pas en l'utilisant, pas plus que la compétence d'arme correspondante.  

[](){ #skill-crossbow-fr-id }

## Tir à l'arbalète

<!-- cspell:disable -->
*Crossbow (EN), Armbrustschießen (DE)*.
<!-- cspell:enable -->

Permet de combattre en deuxième ligne en tirant à l'arbalète.  
Avec en plus la compétence taxation : collecte les impôts (TAX).  

Une personne (ou unité) ayant acquis cette compétence est appelée un arbalétrier.  

[](){ #skill-bow-fr-id }

## Tir à l'arc

<!-- cspell:disable -->
*Bow (EN), Bogenschießen (DE)*.
<!-- cspell:enable -->

Permet de combattre en deuxième ligne en tirant à l'arc.  
Avec en plus la compétence taxation : collecter les impôts (TAX).  

Une personne (ou unité) ayant acquis cette compétence est appelée un archer.  

[](){ #skill-catapult-fr-id }

## Tir à la catapulte

<!-- cspell:disable -->
*Catapult (EN), Katapultbedienung (DE)*.
<!-- cspell:enable -->

Permet de combattre en deuxième ligne en tirant à la catapulte (nécessite des munitions).  

Une personne (ou unité) ayant acquis cette compétence est appelée un artilleur.  

<!-- TODO ->
<!-- La maîtrise de cette compétence associée à une catapulte ne permet pas de [collecter les impôts][skill-taxation-fr-id]. -->

[](){ #skill-sailing-fr-id }

## Voile

<!-- cspell:disable -->
*Sailing (EN), Segeln (DE)*.
<!-- cspell:enable -->

Capacité à naviguer.  

Avec un bateau : permet de [naviguer][naviguer]..  

Une personne (ou unité) ayant acquis cette compétence est appelée un marin.  

Tous les marins sont pris en compte dans le calcul du niveau de compétence pour l'équipage.  

<!-- From [https://wiki.eressea.de/index.php?title=Liste\_der\_Talente/fr&oldid=15211] -->
