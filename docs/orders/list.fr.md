---
# cSpell:locale fr
---

[](){ #list-of-orders-fr-id }

# Tableau récapitulatif des ordres

`C`/`L`indique si l'[ordre][orders-fr-id] est un ordre Court ou Long.  
Une unité ne peut exécuter qu’un seul ordre long par tour, mais peut exécuter n’importe quel nombre d’ordres courts.

`PL` désigne un [ordre Pseudo-Long][orders-fr-id], qui peut être donné plusieurs fois à une unité.  
Toutefois, aucun autre ordre long ne peut être exécuté.  

Plus d'information : [ordres][orders-fr-id].

<div class="sortable" markdown="1">

| Ordre                                                                    | Description                                            | C/L      |
| ------------------------------------------------------------------------ | ------------------------------------------------------ | -------- |
| [//][cmd-comment-fr-id]                                                  | Commentaire durable                                    | C        |
| [`ATTACK <unit-id>`][cmd-attack-fr-id]                                   | Attaque l'unité                                        | PL[^1]   |
| [`BANNER "<texte>"`][cmd-banner-fr-id]                                   | Définit le texte pour la liste d'adresses              | C        |
| [`BUY <quantité> <bien de luxe>`][cmd-buy-fr-id]                         | Acheter des produits de luxe                           | PL[^3]   |
| [`CARRY <unit-id>`][cmd-carry-fr-id]                                     | Emportez d'autres unités avec vous                     | C        |
| [`CAST [REGION <x> <y>] [LEVEL <n>] "<sort>" ...`][cmd-cast-fr-id]       | Magie                                                  | PL[^4]   |
| [`CLAIM <quantité> <item>`][cmd-claim-fr-id]                             | Récupère les objets du pool de faction                 | C        |
| [`COMBAT`][cmd-combat-fr-id]                                             | Définit le comportement au combat                      | C        |
| [`COMBAT AGGRESSIVE`][cmd-combat-fr-id]                                  |                                                        | C        |
| [`COMBAT DEFENSIVE`][cmd-combat-fr-id]                                   |                                                        | C        |
| [`COMBAT FLEE`][cmd-combat-fr-id]                                        |                                                        | C        |
| [`COMBAT HELP [NOT]`][cmd-combat-fr-id]                                  | L'unité n'est pas aidée au combat                      | C        |
| [`COMBAT NOT`][cmd-combat-fr-id]                                         |                                                        | C        |
| [`COMBAT REAR`][cmd-combat-fr-id]                                        |                                                        | C        |
| [`COMBATSPELL [LEVEL <niveau>] "<sort>" [NOT]`][cmd-combatspell-fr-id]   | Définit des sorts pour les combats                     | C        |
| [`CONTACT <unit-id>`][cmd-contact-fr-id]                                 | Contacter les unités étrangères                        | C        |
| [`DEFAULT "<ordres>"`][cmd-default-fr-id]                                | Définit l'ordre par défaut pour le prochain tour       | C        |
| [`DESCRIBE BUILDING "<texte>"`][cmd-describe-fr-id]                      |                                                        | C        |
| [`DESCRIBE PRIVATE "<texte>"`][cmd-describe-fr-id]                       |                                                        | C        |
| [`DESCRIBE REGION "<texte>"`][cmd-describe-fr-id]                        |                                                        | C        |
| [`DESCRIBE SHIP "<texte>"`][cmd-describe-fr-id]                          |                                                        | C        |
| [`DESCRIBE UNIT "<texte>"`][cmd-describe-fr-id]                          | Décrit des objets                                      | C        |
| [`DESTROY [<niveau>]`][cmd-destroy-fr-id]                                | Réduire la taille d'un bâtiment ou d'un bateau         | L        |
| [`DESTROY [<niveau>] STREET <direction>`][cmd-destroy-fr-id]             | Démolir la route                                       | L        |
| [`EMAIL <email@adresse>`][cmd-email-fr-id]                               | Définit l'adresse e-mail                               | C        |
| [`END`][cmd-end-fr-id]                                                   | Termine l'ordre `MAKE TEMP`                            | C        |
| [`ENTER BUILDING <building-id>`][cmd-enter-fr-id]                        | Entre dans un bâtiment                                 | C        |
| [`ENTER SHIP <ship-id>`][cmd-enter-fr-id]                                | Entre dans un bateau                                   | C        |
| [`ENTERTAIN [<somme>]`][cmd-entertain-fr-id]                             | Gagne 20 silver ou plus                                | L        |
| [`ERESSEA <faction-id> "<mot de passe>"`][cmd-eressea-fr-id]             | Commence les ordres pour la faction                    | C        |
| [`FOLLOW SHIP <ship-id>`][cmd-follow-fr-id]                              | Suit un bateau                                         | PL[^2]   |
| [`FOLLOW UNIT <unit-id>`][cmd-follow-fr-id]                              | Suit une unité                                         | PL[^2]   |
| [`FORGET <compétence>`][cmd-forget-fr-id]                                | Oublie la compétence                                   | C        |
| [`GIVE <unit-id> [EACH] <quantité> "<item>"`][cmd-give-fr-id]            | Remet des objets                                       | C        |
| [`GIVE <unit-id> [EACH] <quantité> MEN`][cmd-give-fr-id]                 | Remet des personnes                                    | C        |
| [`GIVE <unit-id> [EACH] <quantité> SHIP`][cmd-give-fr-id]                | Passe le bateau pour former des convois                | C        |
| [`GIVE <unit-id> [EACH] <quantité> silver`][cmd-give-fr-id]              | Remet de l’argent                                      | C        |
| [`GIVE <unit-id> HERB`][cmd-give-fr-id]                                  | Donne à une unité toutes les plantes                   | C        |
| [`GIVE <unit-id> COMMAND`][cmd-give-fr-id]                               | Remet le commandement du bateau ou bâtiment            | C        |
| [`GIVE <unit-id> UNIT`][cmd-give-fr-id]                                  | Transfers unit to foreign faction                      | C        |
| [`GIVE 0 <quantité> <item>`][cmd-give-fr-id]                             |                                                        | C        |
| [`GIVE 0 <quantité> MEN`][cmd-give-fr-id]                                |                                                        | C        |
| [`GIVE 0 <quantité> silver`][cmd-give-fr-id]                             | Donne des objets aux paysans                           | C        |
| [`GROUP ["<nom>"]`][cmd-group-fr-id]                                     | Regroupe des unités                                    | C        |
| [`GROW HORSES`][cmd-grow-fr-id]                                          | Élève des chevaux - Seulement dans un haras            | L        |
| [`GUARD [NOT]`][cmd-guard-fr-id]                                         | Garde la région                                        | C        |
| [`HELP <faction-id> ALL [NOT]`][cmd-help-fr-id]                          | Définit ou supprime une alliance unilatérale           | C        |
| [`HELP <faction-id> COMBAT [NOT]`][cmd-help-fr-id]                       |                                                        | C        |
| [`HELP <faction-id> GIVE [NOT]`][cmd-help-fr-id]                         |                                                        | C        |
| [`HELP <faction-id> GUARD [NOT]`][cmd-help-fr-id]                        |                                                        | C        |
| [`HELP <faction-id> PARTEITARNUNG [NOT]`][cmd-help-fr-id]                |                                                        | C        |
| [`HELP <faction-id> SILVER [NOT]`][cmd-help-fr-id]                       |                                                        | C        |
| [`HIDE [<niveau>]`][cmd-hide-fr-id]                                      | Définir le niveau de camouflage                        | C        |
| [`HIDE FACTION [NOT]`][cmd-hide-fr-id]                                   | Déguise la faction en anonyme                          | C        |
| [`HIDE FACTION NUMBER <faction-id>`][cmd-hide-fr-id]                     | Déguise une faction en une autre faction               | C        |
| [`HIDE <peuple>`][cmd-hide-fr-id]                                        | Démons : déguisés en un autre peuple                   | C        |
| [`LANGUAGE en\|de`][cmd-language-fr-id]                                  | change la langue de la faction                         | C        |
| [`LEARN <compétence>`][cmd-learn-fr-id]                                  | Apprend une compétence                                 | L        |
| [`LEARN AUTO <compétence>`][cmd-learn-fr-id]                             | Apprentissage ou enseignement d'une compétence         | L        |
| [`LEAVE`][cmd-leave-fr-id]                                               | Schiff oder Gebäude verlassen                          | C        |
| [`LOCALE en\|de`][cmd-locale-fr-id]                                      | Affiche la langue des ordres                           | C        |
| [`MAKE`][cmd-make-fr-id]                                                 | Fabrique un objet ou exploite une ressource            | L        |
| [`MAKE [<quantité>] <item>`][cmd-make-fr-id]                             |                                                        | L        |
| [`MAKE [<quantité>] <HERBS>`][cmd-make-fr-id]                            | Récolte la plante locale                               | L        |
| [`MAKE [<quantité>] <potion>`][cmd-make-fr-id]                           | Produit une potion alchimique                          | L        |
| [`MAKE [<niveau>] <building type> [<building-id>]`][cmd-make-fr-id]      | Agrandit ou construit un nouveau bâtiment              | L        |
| [`MAKE [<niveau>] <ship-type>`][cmd-make-fr-id]                          | Construit un nouveau bateau                            | L        |
| [`MAKE [<niveau>] SHIP [<ship-id>]`][cmd-make-fr-id]                     | Continue à construire le bateau                        | L        |
| [`MAKE [<niveau>] STREET direction`][cmd-make-fr-id]                     | Construit une routes                                   | L        |
| [`MAKE TEMP unit-alias-id ["<nom>"]`][cmd-make-fr-id]                    | Crée une nouvelle unité                                | C        |
| [`MESSAGE BUILDING <building-id> "<texte>"`][cmd-message-fr-id]          | Envoie un message                                      | C        |
| [`MESSAGE FACTION <faction-id> "<texte>"`][cmd-message-fr-id]            |                                                        | C        |
| [`MESSAGE REGION "<texte>"`][cmd-message-fr-id]                          | Envoie un message                                      | C        |
| [`MESSAGE SHIP <ship-id> "<texte>"`][cmd-message-fr-id]                  | Envoie un message                                      | C        |
| [`MESSAGE UNIT <unit-id> "<texte>"`][cmd-message-fr-id]                  |                                                        | C        |
| [`MOVE <direction> [<direction>]...`][cmd-move-fr-id]                    | Se déplace                                             | L        |
| [`NAME BUILDING "<nom>"`][cmd-name-fr-id]                                |                                                        | C        |
| [`NAME FACTION "<nom>"`][cmd-name-fr-id]                                 |                                                        | C        |
| [`NAME FOREIGN FACTION <faction-id> "<nom>"`][cmd-name-fr-id]            |                                                        | C        |
| [`NAME FOREIGN UNIT <unit-id> "<nom>"`][cmd-name-fr-id]                  | Nomme des objets étrangers et sans nom                 | C        |
| [`NAME FOREIGN BUILDING building "<nom>"`][cmd-name-fr-id]               |                                                        | C        |
| [`NAME FOREIGN SHIP <ship-id> "<nom>"`][cmd-name-fr-id]                  |                                                        | C        |
| [`NAME REGION "<nom>"`][cmd-name-fr-id]                                  |                                                        | C        |
| [`NAME SHIP "<nom>"`][cmd-name-fr-id]                                    |                                                        | C        |
| [`NAME UNIT "<nom>"`][cmd-name-fr-id]                                    | Nomme des objets                                       | C        |
| [`NEXT`][cmd-next-fr-id]                                                 | Termine les ordres                                     | C        |
| [`NUMBER BUILDING [<nouvel-id>]`][cmd-number-fr-id]                      |                                                        | C        |
| [`NUMBER FACTION [<nouvel-id>]`][cmd-number-fr-id]                       |                                                        | C        |
| [`NUMBER SHIP [<nouvel-id>]`][cmd-number-fr-id]                          |                                                        | C        |
| [`NUMBER UNIT [<nouvel-id>]`][cmd-number-fr-id]                          | Attribue un nouvel identifiant                         | C        |
| [`OPTION ADRESSEN [NOT]`][cmd-option-fr-id]                              |                                                        | C        |
| [`OPTION AUSWERTUNG [NOT]`][cmd-option-fr-id]                            | Différents paramètres                                  | C        |
| [`OPTION BZIP2 [NOT]`][cmd-option-fr-id]                                 |                                                        | C        |
| [`OPTION COMPUTER [NOT]`][cmd-option-fr-id]                              |                                                        | C        |
| [`OPTION MATERIALPOOL [NOT]`][cmd-option-fr-id]                          |                                                        | C        |
| [`OPTION PUNKTE [NOT]`][cmd-option-fr-id]                                |                                                        | C        |
| [`OPTION SILBERPOOL [NOT]`][cmd-option-fr-id]                            |                                                        | C        |
| [`OPTION STATISTIK [NOT]`][cmd-option-fr-id]                             |                                                        | C        |
| [`OPTION TALENTVERSCHIEBUNG [NOT]`][cmd-option-fr-id]                    |                                                        | C        |
| [`OPTION ZIPPED [NOT]`][cmd-option-fr-id]                                |                                                        | C        |
| [`OPTION ZUGVORLAGE [NOT]`][cmd-option-fr-id]                            |                                                        | C        |
| [`ORIGIN <x> <y>`][cmd-origin-fr-id]                                     | Définit l'origine des coordonnées                      | C        |
| [`PASSWORD "neues-password"`][cmd-password-fr-id]                        | Définit un nouveau mot de passe                        | C        |
| [`PAY NOT [<building-id>]`][cmd-pay-not-fr-id]                           | Ne paie pas l'entretien d'un bâtiment                  | C        |
| [`PIRACY [faction 1] [faction 2]...`][cmd-piracy-fr-id]                  | Définit le piratage                                    | L        |
| [`PLANT [<quantité>] TREES`][cmd-plant-fr-id]                            | Sème des graines                                       | L        |
| [`PLANT [<quantité>] HERB`][cmd-plant-fr-id]                             | Sème des plantes                                       | L        |
| [`PLANT [<quantité>] MALLORNSEEDS`][cmd-plant-fr-id]                     | Sème des graines                                       | L        |
| [`PLANT [<quantité>] SEEDS`][cmd-plant-fr-id]                            | Sème des graines                                       | L        |
| [`PREFIX [<préfixe>]`][cmd-prefix-fr-id]                                 | Donne un préfixe au nom du peuple                      | C        |
| [`PROMOTE`][cmd-promote-fr-id]                                           | Transforme l'unité en héros                            | C        |
| [`QUIT "<password>" [FACTION <faction-id>]`][cmd-quit-fr-id]             | Quitte le jeu                                          | C        |
| [`RECRUIT <quantité>`][cmd-recruit-fr-id]                                | Recrute plus de personnes                              | C        |
| [`REGION <x>,<y>`][cmd-region-fr-id]                                     | Aucune fonction (uniquement pour les outils)           | C        |
| [`RESEARCH HERBS`][cmd-research-fr-id]                                   | Recherche des plantes                                  | L        |
| [`RESERVE <quantité> "<item>"`][cmd-reserve-fr-id]                       | Gegenstände reservieren                                | C        |
| [`RESERVE <quantité> silver`][cmd-reserve-fr-id]                         | Reserve silver                                         | C        |
| [`RIDE <unit-id>`][cmd-ride-fr-id]                                       | Peut être transporté                                   | L        |
| [`ROUTE <direction1> [PAUSE] [<direction2>] ...`][cmd-route-fr-id]       | Se déplace                                             | L        |
| [`SELL ALL "<bien de luxe>"`][cmd-sell-fr-id]                            |                                                        |          |
| [`SELL <quantité> "<bien de luxe>"`][cmd-sell-fr-id]                     | Vend des produits de luxe                              | PL[^3]   |
| [`SHOW "<potion>"`][cmd-show-fr-id]                                      | Affiche la description d'un objet                      | C        |
| [`SHOW "<peuple>"`][cmd-show-fr-id]                                      | Affiche la description d'une potion                    | C        |
| [`SHOW "<sort>"`][cmd-show-fr-id]                                        | Affiche la description du peuple de l'unité            | C        |
| [`SHOW "<item>"`][cmd-show-fr-id]                                        | Affiche la description d'un sort                       | C        |
| [`SHOW ALL POTIONS`][cmd-show-fr-id]                                     | Affiche la description de toutes les potions connues   | C        |
| [`SHOW ALL SPELLS`][cmd-show-fr-id]                                      | Affiche la description de tous les sorts connus        | C        |
| [`SORT AFTER <unit-id>`][cmd-sort-fr-id]                                 |                                                        | C        |
| [`SORT BEFORE <unit-id>`][cmd-sort-fr-id]                                | Tri l'unité dans le rapport                            | C        |
| [`SPY <unit-id>`][cmd-spy-fr-id]                                         | Espionne une unité                                     | L        |
| [`STEAL <unit-id>`][cmd-steal-fr-id]                                     | Vole 50 silver ou plus                                 | L        |
| [`TAX [<somme>]`][cmd-tax-fr-id]                                         | Collecte les impôts                                    | L        |
| [`TEACH <unit1-id> [<unit2-id>]...`][cmd-teach-fr-id]                    | Enseigne à des unités                                  | L        |
| [`UNIT <unit-id>`][cmd-unit-fr-id]                                       | Commence les ordres d'une unité                        | C        |
| [`USE  [<quantité>] "<potion>"`][cmd-use-fr-id]                          | Utilise une potion alchimique                          | C        |
| [`WORK`][cmd-work-fr-id]                                                 | Gagne 10 silver ou plus                                | L        |

</div>

[^1]: l'ordre n'est pas toujours long, voir [Fin de la bataille][end-of-battle-fr-id]
[^2]: si l'unité suivie ne bouge pas, un autre ordre long peut être exécuté à la place
[^3]: un ordre `BUY` et plusieurs ordres `SELL` peuvent être combinés
[^4]: une unité peut lancer plusieurs sorts

## Voir aussi

- [Ordres][orders-fr-id]
- [Séquence des ordres][orders-sequence-fr-id]

Poursuivre la lecture : [premier tour][first-round-fr-id].

<!-- From [https://wiki.eressea.de/index.php?title=Kurzbeschreibung&oldid=16741] -->
