---
# cSpell:locale de
alias: bef-botschaft
---

[](){ #cmd-message-de-id }

# `BOTSCHAFT`

**`BOTSCHAFT`**` EINHEIT `*`einh-nr`*`"`*`text`*`"`  
**`BOTSCHAFT`**` PARTEI `*`partei-nr`*`"`*`text`*`"`  
**`BOTSCHAFT`**` SCHIFF `*`schiff-nr`*`"`*`text`*`"`  
**`BOTSCHAFT`**` GEBÄUDE `*`gebäude-nr`*`"`*`text`*`"`  
**`BOTSCHAFT`**`REGION "`*`text`*`"`  

Hiermit können Botschaften an andere Einheiten, an andere Parteien, oder an alle Parteien in einer Region geschickt werden.  

Absender und Empfänger müssen in der selben Region sein.  
Schickt man eine Botschaft an eine Einheit, dann wird die Botschaft anonymisiert, wenn der Empfänger die absendende Einheit nicht sehen kann.

Mit `BOTSCHAFT GEBÄUDE` und `BOTSCHAFT SCHIFF` geht die Botschaft an alle Einheiten, die in dem Gebäude bzw.  
auf dem Schiff sind, allerdings nur eine Einheit pro Partei.

Wie alle anderen Texte auch, kann die Botschaft mit dem `\` (Backslash) umgebrochen werden.

```text
BOTSCHAFT EINHEIT z14 "Zahlt sofort je 100 Silber an Jonan \
den Zöllner (9i6), sonst werden unsere Wachen sich \
um euch kümmern!"
```

<!-- From [https://wiki.eressea.de/index.php?title=BOTSCHAFT&oldid=5960] -->
