---
# cSpell:locale fr
alias: cmd-comment-with-slashes-fr
---

[](){ #cmd-comment-with-slashes-fr-id }

# `//`

**`//`**` `*`<commentaire>`*  

Contrairement à un commentaire qui suit un [`;`][cmd-comment-fr-id], ce commentaire est inclus dans le **modèle d'évaluation du prochain tour**.  

```text
UNIT 123; Cent vingt-trois [20,450$]
// Entretien de la Tour de mage
@GIVE xyz 1000 silver
// Apprendre de temps en temps le combat à l'arme d'hast
TAX
```

`//` doit être traité comme un ordre; donc vous ne pouvez **pas** faire :

```text
@GIVE xyz 100 silver // pour la scierie
```

!!! note
    Un caractère d'espacement doit suivre l'instruction `//`.

<!-- From  [https://wiki.eressea.de/index.php?title=KOMMENTAR&oldid=3993] -->
