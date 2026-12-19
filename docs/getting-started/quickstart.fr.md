---
# cSpell:locale fr
alias: quickstart-fr
---

[](){ #quickstart-fr-id }

# Démarrage rapide

Cette page présente le minimum nécessaire pour jouer vos premières semaines à Eressea.  
Pour un exemple guidé complet, avec un véritable rapport et un fichier d'ordres, consultez [Le premier tour][premier-tour].  
Pour des conseils généraux, voir [Conseils aux débutants][conseils-pour-debutants].

## 1. S'inscrire

Envoyez un courriel à [eressea-server@kn-bremen.de](mailto:eressea-server@kn-bremen.de), avec pour objet `ERESSEA SUB` et en indiquant le peuple souhaité (voir [Peuples][races-fr-id]).  
Vous recevrez votre premier rapport, qui indiquera le numéro et le mot de passe de votre [faction][factions-fr-id], ainsi que votre unité de départ.

## 2. Lire son rapport

Chaque semaine, vous recevez deux rapports contenant les mêmes données :

- le **rapport normal** (NR) — un fichier texte lisible avec n'importe quel éditeur ;
- le **rapport informatique** (CR) — un fichier lisible par des outils comme [Magellan][magellan-fr-id] et [CSMap][csmap-fr-id].

Les débutants devraient commencer avec le rapport normal et un éditeur de texte : les premiers ordres dépassent rarement une douzaine de lignes.

## 3. Rédiger ses ordres

Répondez au serveur avec l'objet `ERESSEA <faction> ORDERS` et le contenu suivant :

```text
ERESSEA 37wj "votre-mot-de-passe"
REGION 0,0
UNIT vdko
    NAME FACTION "Le clan des Dragons"
    PASSWORD "un-nouveau-mot-de-passe"
    LEARN Forestry
    WORK
```

Une unité ne peut effectuer qu'**un seul ordre long** par semaine, mais peut donner autant d'ordres courts qu'elle le souhaite.  
Voir les [ordres longs et courts][armed-fr-id] et la [liste des ordres][tableau-recapitulatif-des-ordres].

!!! warning "Attention"
    Le [combat][guerre] peut constituer une action longue, même si vous n'avez pas attaqué vous-même : une bataille dans une région que vous ne [gardez][cmd-guard-fr] bloque l'ordre long de **toutes** les unités attaquées. Gardez vos régions dès la première semaine où votre faction peut être attaquée.

## 4. Survivre

- **La faim tue** : chaque personne a besoin de 10 pièces d'argent par semaine pour son entretien. Évitez la [famine][starvation-fr-id] à tout prix.
- **Gagner de l'argent** : [`ENTERTAIN`][cmd-entertain-fr] et [`TAX`][cmd-tax-fr] sont les moyens les plus rapides d'en gagner ; n'utilisez [`WORK`][cmd-work-fr] qu'en cas d'urgence.
- **Recruter et apprendre** : créez des unités avec [`MAKE TEMP`][cmd-make-fr] + [`RECRUIT`][cmd-recruit-fr] + [`LEARN`][cmd-learn-fr].
- **Explorer** : envoyez des unités d'une seule personne découvrir les régions montagneuses et forestières (minerai et bois).

## 5. Utiliser les outils

- [Magellan][magellan-fr-id] lit le CR, le présente clairement et aide à rédiger les ordres.
- [ECheck][echeck-fr-id] vérifie l'orthographe et l'ordre des paramètres de vos ordres ; le serveur l'exécute automatiquement à la réception des ordres.

## Pour continuer

- [Le premier tour][premier-tour] — un exemple complet avec un véritable rapport et un fichier d'ordres.
- [Conseils aux débutants][conseils-pour-debutants] — que faire (et éviter) pendant les premières semaines.
- [Séquence des ordres][sequence-des-ordres] — l'ordre fixe dans lequel le serveur évalue vos ordres.
- [Compétences][competences] — comment fonctionnent l'apprentissage et l'enseignement.

[cmd-entertain-fr]: [[cmd-entertain-fr]]
[cmd-guard-fr]: [[cmd-guard-fr]]
[cmd-learn-fr]: [[cmd-learn-fr]]
[cmd-make-fr]: [[cmd-make-fr]]
[cmd-tax-fr]: [[cmd-tax-fr]]
[cmd-work-fr]: [[cmd-work-fr]]
[cmd-recruit-fr]: [[cmd-recruit-fr]]
